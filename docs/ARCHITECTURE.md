# Architecture

This document describes how IoT-ADS is built: the event-driven backend, the runtime state machine, the ML pipeline that turns raw current samples into anomaly events, and the persistence layer and API. For the project overview and results, see the [README](../README.md).

## Contents

1. [Design principles](#design-principles)
2. [Services](#services)
3. [Runtime state machine](#runtime-state-machine)
4. [Data flow in detection mode](#data-flow-in-detection-mode)
5. [ML pipeline](#ml-pipeline)
6. [Training a device-specific model](#training-a-device-specific-model)
7. [Dataset replay and offline evaluation](#dataset-replay-and-offline-evaluation)
8. [Persistence](#persistence)
9. [API](#api)
10. [Configuration](#configuration)

---

## Design principles

- **Nothing runs on the monitored device.** All computation lives on the edge server. The sensor node only measures and transmits.
- **Each model learns one device's normal behaviour.** Training uses only normal-operation data from that device. No attack data, labels or signatures are needed, so the same method carries over to new hardware.
- **Heavy work never blocks the hot path.** Ingest, inference, training and replay run as separate processes connected by Redis Streams. Each worker pushes CPU-bound ML work onto a thread so its asyncio loop stays responsive.
- **Detection is online and causal.** The live pipeline never looks ahead and never uses statistics computed over the whole signal, unlike the offline notebook in Experiment 1. Filters are causal, and thresholds come from percentiles of the training residuals.

## Services

```mermaid
flowchart TB
    ESP["ESP32 + INA228"] -- "MQTT<br/>sensor/&lt;id&gt;/current" --> MQ["Mosquitto"]
    MQ --> ING["mqtt_ingest<br/>(N async tasks)"]

    ING -- "XADD (DETECTION)" --> SS[["sensor_data_stream"]]
    ING -- "XADD (TRAINING)" --> TS[["training_data_stream"]]
    ING -- "PUBLISH (always)" --> CH1(("sensor_data_channel"))

    RPL["replay_worker"] -- "XADD + label (REPLAY)" --> SS
    RPL -- PUBLISH --> CH1

    SS -- "XREADGROUP" --> INF["inference_worker"]
    TS -- "XREADGROUP" --> TRN["training_worker"]

    INF -- PUBLISH --> CH2(("inference_results_channel"))
    INF -- "open / update / close events" --> PG[("PostgreSQL")]
    TRN -- "bundle files" --> FS[/"ml_models/&lt;name&gt;/"/]
    TRN -- "model_versions row" --> PG
    TRN -- progress --> CH3(("training_progress_channel"))
    RPL -- progress --> CH4(("replay_progress_channel"))

    API["FastAPI"] -- "SUBSCRIBE all channels" --> CH1 & CH2 & CH3 & CH4
    API -- "WebSocket /api/ws/dashboard" --> UI["React SPA"]
    UI -- REST --> API
    API -- "PUBLISH config_updates_channel" --> INF
    API <--> PG
```

| Service | Entry point | Role |
|---|---|---|
| `mosquitto` | `mosquitto/mosquitto.conf` | MQTT broker on port 1883 |
| `mqtt-ingest` | `app/workers/mqtt_ingest.py` | Validates payloads (exactly 2048 samples) and routes them by mode |
| `inference-worker` | `app/workers/inference_worker.py` | Forecasting, residual scoring, anomaly event lifecycle |
| `training-worker` | `app/workers/training_worker.py` | Captures normal data, trains and registers model bundles |
| `replay-worker` | `app/workers/replay_worker.py` | Replays labelled datasets through the live pipeline |
| `api` | `app/main.py` | REST API, WebSocket fan-out, state transitions |
| `redis` | — | Streams (work queues), Pub/Sub (live UI), the `runtime:mode` key |
| `postgres` | — | Configuration, model registry, anomaly events |
| `frontend` | `frontend/` | React SPA served by nginx, which also proxies `/api` and `/api/ws` |

**Streams vs Pub/Sub.** The streams are durable, consumer-group queues: they absorb bursts and survive slow consumers, capped at about 10,000 entries. Pub/Sub channels are fire-and-forget and exist only to feed the dashboard, so dropping a UI frame is harmless.

## Runtime state machine

A single Redis key, `runtime:mode`, is the source of truth that keeps the workers coordinated. Only one mode is active at a time, and the API resets it to `STANDBY` on startup.

```mermaid
stateDiagram-v2
    [*] --> STANDBY
    STANDBY --> DETECTION: PUT /api/state/detection
    DETECTION --> STANDBY: PUT /api/state/standby
    STANDBY --> TRAINING: POST /api/training/start
    TRAINING --> STANDBY: training completed / failed / cancelled
    STANDBY --> REPLAY: POST /api/replay/start
    REPLAY --> STANDBY: replay completed / failed / cancelled
```

| Mode | Ingest writes to | Inference | Training | Replay |
|---|---|---|---|---|
| `STANDBY` | dashboard channel only | idle | idle | idle |
| `DETECTION` | `sensor_data_stream` + dashboard | **active**, using the configured model | idle | idle |
| `TRAINING` | `training_data_stream` + dashboard | idle | **capturing → training** | idle |
| `REPLAY` | dashboard only (live data is muted) | **active**, pinned to the `default` model | idle | **sole stream producer** |

Training and replay can only start from `STANDBY`. When a session finishes, the worker that ran it sets the mode back to `STANDBY`. If a worker restarts mid-session, it marks the orphaned session as failed and also returns the mode to `STANDBY`.

## Data flow in detection mode

```mermaid
sequenceDiagram
    participant ESP as ESP32
    participant ING as Ingest
    participant R as Redis
    participant INF as Inference
    participant PG as PostgreSQL
    participant UI as Dashboard

    ESP->>ING: MQTT frame (2048 samples, 1 s)
    ING->>R: PUBLISH sensor_data_channel
    R-->>UI: live waveform (via API WebSocket)
    ING->>R: XADD sensor_data_stream
    R->>INF: XREADGROUP
    INF->>INF: append to 4096-sample buffer, run 4 windows
    loop each window
        INF->>R: PUBLISH inference_result (residual, alarm, thresholds)
        R-->>UI: residual chart / device status
        alt alarm rising edge
            INF->>PG: INSERT anomaly_event (open)
            UI->>UI: severity toast
        else alarm held
            INF->>PG: UPDATE max_residual if higher
        else alarm falling edge
            INF->>PG: UPDATE ended_at (close)
        end
    end
    INF->>R: XACK
```

## ML pipeline

### Signal path

```mermaid
flowchart LR
    A["Raw current<br/>2048 Hz"] --> B["Causal moving average<br/>(15 taps, lfilter)"]
    B --> C["StandardScaler<br/>(fit at training)"]
    C --> D["Window 2048<br/>stride 512"]
    D --> E["CNN-GRU<br/>forecast 32 steps"]
    E --> F["|y − ŷ|"]
    F --> G["EWMA<br/>span 256"]
    G --> H["3 s trailing mean"]
    H --> I{"log-space<br/>hysteresis<br/>+ dwell"}
    I -- "> t_high" --> J["ALARM"]
    I -- "< t_low" --> K["normal"]
```

**Windowing.** Each 1-second MQTT frame is appended to a per-device buffer. Once the buffer holds 4096 samples (2 s), four windows are taken at offsets 0, 512, 1024 and 1536. Each window predicts the 32 samples that follow it. The worker then keeps the last 2048 samples as context for the next frame. That gives 75 % window overlap and 128 residual points per second.

**Forecaster** (`app/ml/model_architecture.py`):

```
Input (2048, 1)
→ Conv1D 64, k=7, ReLU → BatchNorm
→ Conv1D 64, k=7, dilation 2, ReLU
→ MaxPool 4
→ Bidirectional GRU 128
→ Dropout 0.2 → Dense 64 ReLU → Dense 32
Loss: MAE · Optimizer: Adam
```

The convolutional front end extracts local, morphological features of the current waveform. This is what let the hybrid models catch subtle attacks in Experiment 1. The recurrent layer models the temporal dynamics. Inference runs through a `tf.function` in graph mode and is warmed up when a model loads.

### Detector

Residuals from energy data are skewed and heavy-tailed, so a Gaussian `3σ` rule calibrated on global statistics is both inaccurate and impossible to compute on a live stream. Instead, thresholds are **empirical percentiles of the device's own normal residuals**, taken in **log space**:

- `t_high = percentile(log(train_residuals_agg), p_high)` is the trigger (default p95).
- `t_low = percentile(log(train_residuals_agg), p_low)` is the release (default p85).

Using two thresholds (**hysteresis**) stops the alarm from flickering when the residual hovers around a single cut-off.

What the detector sees: on normal data the absolute residual stays near zero; during an attack it jumps by one to two orders of magnitude (Dragon_Pi Hydra T16, labelled attack intervals in red):

![Absolute CNN-GRU residuals on the Hydra T16 recording with labelled attack intervals shaded](images/residuals_labels.png)

`AggregatedResidualDetector` (`app/ml/anomaly_detection.py`) adds two refinements:

1. **Time aggregation.** The detector thresholds a 3-second trailing mean of the smoothed residual, not the instantaneous value. It calibrates on the *same* aggregation of the training residuals, so live and calibration statistics stay consistent. Brief normal spikes average out, while a sustained attack's level shift survives.
2. **Dwell.** The raised state must persist for 2 consecutive windows before the alarm is confirmed.

**Severity** is computed in the UI from how far the peak residual exceeds the trigger, normalised by the device's hysteresis band:

```
z = (log(max_residual) − t_high) / (t_high − t_low)
```

`z` maps to MEDIUM at ≥ 0.5, HIGH at ≥ 1.5 and CRITICAL at ≥ 3; anything lower is LOW.

## Training a device-specific model

Starting a session from **Configuration → Train New Model** (`POST /api/training/start`) runs four phases. Progress is streamed live to the UI.

```mermaid
flowchart LR
    A["capturing<br/>N minutes of normal data"] --> B["preprocessing<br/>MAF → fit scaler → windows"]
    B --> C["training<br/>time-ordered split, early stopping,<br/>ReduceLROnPlateau"]
    C --> D["finalize<br/>validation residuals → EWMA<br/>save bundle + DB row"]
```

Each model is saved as a **bundle** in `ml_models/<name>/`:

| File | Contents |
|---|---|
| `model.keras` | architecture + weights |
| `scaler.gz` | the fitted `StandardScaler` |
| `train_residuals.npy` | EWMA-smoothed validation residuals, used to calibrate `t_high` / `t_low` |
| `metadata.json` | device, training date, window counts, validation MAE / MSE / RMSE, notes |

The split is time-ordered, without shuffling, so validation residuals reflect genuinely unseen future data. Activating a model (`PUT /api/config`) publishes a config-invalidation message. The inference worker then hot-swaps the bundle without a restart.

## Dataset replay and offline evaluation

The replay worker evaluates the *production* pipeline against labelled data, playing the same role as Experiment 1's notebook but inside the deployed system.

1. **Load.** A Dragon_Pi CSV (48,828 Hz) is loaded and downsampled to 2048 Hz with `resample_poly(512, 12207)`. Per-sample labels are mapped onto the new time base.
2. **Frame.** The signal is cut into 1-second frames. Each frame is labelled anomalous if most of its samples are.
3. **Stream.** Frames go into `sensor_data_stream` together with their label and frame index. The inference worker echoes both back on every result, so the UI can build a time-aligned confusion matrix.
4. **Pace.** The replay worker monitors the inference consumer group's lag. It pauses above 60 pending frames and resumes below 20, so no frames are lost to the stream cap.

Replay always uses the `default` bundle, which was trained on the same Dragon_Pi normal traces. NDJSON captures are also supported; they need no downsampling but carry no labels.

![Replay view: window-level confusion matrix and ground-truth vs. prediction timeline](images/confmatrix.png)

## Persistence

```mermaid
erDiagram
    SYSTEM_CONFIG ||--o| MODEL_VERSIONS : "active_inference_model"
    MODEL_VERSIONS ||--o{ ANOMALY_EVENTS : "model_version"

    SYSTEM_CONFIG {
        int id PK "singleton (id = 1)"
        float p_high "trigger percentile, default 95"
        float p_low "release percentile, default 85"
        varchar active_inference_model FK
        timestamptz updated_at
    }
    MODEL_VERSIONS {
        varchar name PK
        varchar device_id
        timestamptz trained_at
        int epochs_run
        int samples_captured
        int windows_train
        int windows_val
        float val_mae
        float val_mse
        float val_rmse
        varchar notes
    }
    ANOMALY_EVENTS {
        uuid id PK
        varchar device_id
        timestamptz started_at
        timestamptz ended_at "null while open"
        float max_residual
        float threshold
        varchar model_version FK
        json details "window index, t_high, t_low, ..."
    }
```

Workers read `system_config` through a 10-second cache. Any update invalidates the cache across processes via `config_updates_channel`. On startup the inference worker closes any events left open by an earlier crash.

## API

All routes are under `/api`. The OpenAPI schema is served at `/api/openapi.json`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/state` | Current runtime mode |
| `PUT` | `/state/{mode}` | Switch mode (`standby`, `detection`, …) |
| `GET` / `PUT` | `/config` | Read or update `p_high`, `p_low` and the active model (requires `p_low < p_high`) |
| `GET` | `/models` | Registered model versions |
| `POST` | `/training/start` | Start capture + training (`name`, `device_id`, `duration_minutes`, `notes`) |
| `GET` | `/training/status` | Current training session |
| `POST` | `/training/cancel` | Cancel the active session |
| `DELETE` | `/training/session` | Clear a finished session |
| `GET` | `/datasets` | Replayable datasets in `replay_datasets/` |
| `POST` | `/replay/start` | Start a replay (`file`, `device_id`, `speed`, `max_frames`) |
| `GET` | `/replay/status` | Current replay session |
| `POST` | `/replay/cancel` | Cancel the replay |
| `DELETE` | `/replay/session` | Clear a finished replay |
| `GET` | `/anomalies` | Filterable event list (`device_id`, `model_version`, `status`, `since`, `until`, paging) |
| `GET` | `/anomalies/{id}` | One event |
| `GET` | `/health` | API + Redis health |
| `WS` | `/ws/dashboard` | Live stream of `sensor_data`, `inference_result`, training and replay progress messages |

## Configuration

Settings come from environment variables (`app/core/config.py`; Docker uses `.env.docker`).

| Variable | Default | Meaning |
|---|---|---|
| `REDIS_URL`, `POSTGRES_URL` | — | Connection strings (required) |
| `MQTT_BROKER_HOST` / `MQTT_BROKER_PORT` | `localhost` / `1883` | Broker address |
| `MQTT_TOPIC` | `sensor/+/current` | Ingest subscription |
| `INGEST_WORKER_COUNT` | `2` | Concurrent ingest tasks |
| `RESIDUAL_AGG_SECONDS` | `3.0` | Detector aggregation window |
| `ANOMALY_DWELL_WINDOWS` | `2` | Windows the raised state must persist before an alarm is confirmed |
| `TRAINING_DEFAULT_EPOCHS` | `100` | Upper bound on epochs (early stopping usually ends sooner) |
| `TRAINING_BATCH_SIZE` | `32` | |
| `TRAINING_VAL_SPLIT` | `0.2` | Time-ordered validation fraction |
| `REPLAY_DATA_DIR` | `replay_datasets` | Where replayable files live |
| `LOG_LEVEL` | `INFO` | |
