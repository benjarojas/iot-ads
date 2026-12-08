# IoT-ADS — Energy Side-Channel Anomaly Detection for IoT Devices

**Detect cyberattacks on IoT devices by watching how much current they draw. No software runs on the device itself.**

![IoT-ADS dashboard monitoring an IP camera in detection mode: live current waveform, smoothed residual against its trigger threshold, and the anomaly event log](docs/images/dashboard.png)

A sensor clipped onto a device's power line streams its current draw to an edge server. A deep-learning model trained only on that device's *normal* behaviour forecasts the next few milliseconds of consumption. When reality stops matching the forecast, the system raises an alert in real time.

This repository holds the working proof of concept from our engineering thesis at Pontificia Universidad Católica de Valparaíso (2026). It includes the event-driven backend, the ML pipeline, the operator dashboard and the attack scripts we used in the lab.

| | |
|---|---|
| **Detection rate in a physical lab** | 55 / 66 attack runs (83.3 %) across 3 different devices |
| **Port scans and SYN floods** | 100 % detected (39 / 39 runs) |
| **Mean time to detect** | ≈ 8.9 s overall (≈ 4.8 s for port scans) |
| **Footprint on the protected device** | None. The sensor sits on the power cable. |

---

## Why the power line?

IoT devices are hard to protect for two reasons:

1. **They have very few spare resources.** Agents and network IDS sensors eat CPU and memory the device doesn't have.
2. **They are wildly heterogeneous.** Signatures and rules written for one architecture or OS don't carry over to another.

Almost everything a device does, including handling a SYN flood, answering a port scan or verifying SSH credentials, costs CPU cycles, and CPU cycles cost current. Measuring that current *outside* the device sidesteps both problems:

- Nothing has to be installed on the device.
- Adding a new device only requires recording a few hours of its normal operation. No attack data and no labels are needed.

<p align="center">
  <img src="docs/images/prototype.png" alt="Hardware prototype: the power supply feeds the IoT device through an INA228 power monitor, which an ESP32 reads over I²C and publishes via MQTT to the edge server" width="720">
  <br><sub>Sensing prototype: the INA228 sits in series with the device's supply; the ESP32 reads it over I²C and streams to the edge server over MQTT. (Labels in Spanish, from the thesis.)</sub>
</p>

## How it works

```mermaid
flowchart LR
    subgraph Field["Monitored device"]
        DEV["IoT device<br/>(RPi / IP camera / TV box)"]
        INA["INA228<br/>power monitor"]
        ESP["ESP32"]
        PSU["Power supply"] --> INA --> DEV
        INA -- I²C --> ESP
    end

    subgraph Edge["Edge server (Docker Compose)"]
        MQ["Mosquitto<br/>MQTT broker"]
        ING["Ingest worker"]
        R[("Redis<br/>streams · pub/sub · state")]
        INF["Inference worker<br/>CNN-GRU forecaster"]
        TRN["Training worker"]
        RPL["Replay worker"]
        API["FastAPI<br/>REST + WebSocket"]
        PG[("PostgreSQL")]
        UI["React dashboard<br/>(nginx)"]
    end

    ESP -- "MQTT · 2048 samples/s" --> MQ --> ING --> R
    R --> INF & TRN
    RPL --> R
    INF --> PG
    TRN --> PG
    INF -. results .-> R
    R -. live stream .-> API
    API <--> PG
    UI <--> API
```

1. **Acquire.** The INA228 samples current at 2048 Hz. The ESP32 publishes one 1-second frame (2048 samples) per MQTT message.
2. **Route.** The ingest worker always forwards frames to the live dashboard. Depending on the system mode it also writes them to a detection stream or a training stream in Redis.
3. **Forecast.** For every frame the inference worker slides 4 windows (2048-sample input, stride 512) through a CNN-GRU model that predicts the next 32 samples.
4. **Score.** The absolute forecast error is smoothed (EWMA), averaged over a few seconds, and compared against thresholds calibrated from that device's own normal residuals. Hysteresis and a short dwell keep the alarm stable.
5. **Alert.** Anomaly events are written to PostgreSQL and pushed over WebSocket to the dashboard, which shows a severity-coded alert.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full pipeline, the runtime state machine, the data model and the API.

## Results

### Experiment 1: model selection on the public Dragon_Pi dataset

We trained four forecasters (LSTM, GRU, CNN-LSTM, CNN-GRU) on the normal Raspberry Pi traces of [Dragon_Pi](https://doi.org/10.3390/fi16030088). We then scored 23 attack recordings by thresholding the prediction residuals.

- **The hybrid CNN-RNN models clearly beat pure recurrent models.** They were the only ones that picked up low-footprint attacks such as slow Nmap scans, where LSTM and GRU scored F1 ≈ 0.
- **CNN-LSTM was the best forecaster** (MAE 0.0038) and reached a peak F1 of 0.872.
- **CNN-GRU had the highest single F1 (0.874, Hydra T16).** It also beat CNN-LSTM on the subtlest scans, with fewer parameters, so we chose it for the edge deployment.

The forecaster tracks normal consumption closely, so the residual stays near zero until an attack starts. During each SSH brute-force burst the residual spikes, and those spikes line up with the labelled attack intervals (red):

![CNN-GRU forecast vs. real current on the Dragon_Pi Hydra T16 recording](docs/images/forecast_real.png)
![Absolute residuals of the CNN-GRU forecaster with the labelled attack intervals shaded in red](docs/images/residuals_labels.png)

<details>
<summary>F1 score per model and attack scenario (23 Dragon_Pi recordings)</summary>

![Heatmap of F1 scores for CNN-LSTM, CNN-GRU, LSTM and GRU across Hydra, SYN flood, CTF and Nmap scenarios](docs/images/heatmap.png)

The hybrid models dominate the Hydra rows. On the slow Nmap scans (T0–T2) pure LSTM/GRU score ≈ 0, while CNN-GRU still picks up a signal.
</details>

### Experiment 2: physical lab, three heterogeneous devices

We attacked the devices from a Kali VM on an isolated network. Each scenario was repeated 3 times, using the scripts in [`scripts/`](scripts/).

<p align="center">
  <img src="docs/images/lab_setup.png" alt="Lab topology: an attacker machine reaches an IP camera, a Raspberry Pi and a TV box through an isolated router; the devices' power consumption is measured by a current sensor and microcontroller that publish via MQTT to the edge server" width="720">
  <br><sub>Lab topology: attacker → isolated router → three target devices, whose power draw is measured and streamed to the edge server. (Labels in Spanish, from the thesis.)</sub>
</p>

| Device | Hardware / OS | Port scan (Nmap T3–T5) | SYN flood | Brute force (Hydra) |
|---|---|---|---|---|
| Raspberry Pi 3B | BCM2837 · Raspberry Pi OS | 9/9 | 3/3 (MQTT 1883) | 7/9 (SSH) |
| Foscam FI9816P IP camera | HiSilicon Hi3518E · stock firmware | 9/9 | 6/6 (RTSP 554, HTTP 88) | 0/9 (HTTP CGI) |
| Android TV box | Cortex-A53 · Android TV 10 | 9/9 | 3/3 (8080) | 9/9 (SSH 2222) |
| **Total** | | **27/27** | **12/12** | **16/27** |

**What the misses tell us.** The side channel is excellent at catching anything that costs CPU. It is blind to attacks that cost almost nothing:

- **Camera brute force (0/9).** The camera's HTTP login is a plain string comparison, which leaves no measurable trace in its power draw.
- **Raspberry Pi Hydra -t32 (1/3).** OpenSSH's `MaxStartups` random early drop throttled most of the connections, so the attack rarely reached full intensity.

With that run excluded, every brute-force attack that hit a cryptographic SSH handshake was detected (15/15). The natural next step is to combine power data with lightweight traffic metrics collected at the gateway, which still leaves the device untouched.

## Tech stack

| Area | Technologies |
|---|---|
| Hardware | TI INA228 (20-bit ΔΣ power monitor), ESP32 |
| Messaging | MQTT (Mosquitto), Redis 7 Streams + Pub/Sub |
| Backend | Python 3.12, FastAPI, Uvicorn, asyncio workers |
| ML | TensorFlow / Keras 3, scikit-learn, SciPy, NumPy |
| Storage | PostgreSQL 16, SQLModel / SQLAlchemy (asyncpg) |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Recharts, Sonner |
| Deployment | Docker Compose, nginx, optional NVIDIA GPU override |

## Dashboard features

- **Live monitoring.** Current waveform, smoothed residual against the trigger threshold, device status and severity-coded alerts (Low / Medium / High / Critical).
- **Anomaly log.** Start and end times, peak residual and the model that fired, with CSV export.
- **On-device training from the UI.** Choose a device and a capture duration. The system records normal data, trains a CNN-GRU, calibrates its residual thresholds and registers a new model version.
- **Threshold tuning.** Trigger and clear percentiles are adjustable per deployment and take effect immediately.
- **Dataset replay.** Stream a labelled Dragon_Pi recording through the real inference pipeline and get a live confusion matrix with precision, recall and F1.

![Replay view: window-level confusion matrix (81 TP, 0 FP, 35 FN, 112 TN; precision 100 %, recall 69.8 %, F1 82.2 %) and a ground-truth vs. prediction timeline](docs/images/confmatrix.png)

## Getting started

### Run the full stack with Docker

```bash
docker compose up -d --build
# GPU (NVIDIA Container Toolkit required):
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

| Service | Address |
|---|---|
| Dashboard | http://localhost |
| MQTT broker | `localhost:1883` |
| OpenAPI schema | http://localhost/api/openapi.json |

The repository ships a `default` model, pre-trained on Dragon_Pi normal Raspberry Pi data. For your own device, use **Configuration → Train New Model** while the device runs normally.

### Send data

Any client that publishes to `sensor/<device_id>/current` with this payload works as a sensor:

```json
{ "device_id": "esp32-01", "timestamp": 1718900000, "samples": [0.351, 0.352, "… 2048 floats (1 s @ 2048 Hz)"] }
```

Switch the system to **DETECTION** in the Configuration view to start scoring.

### Replay a dataset

Copy Dragon_Pi CSV files (and their optional `*_legend.csv`) into `replay_datasets/`, then open the **Replay** view.

### Local development

```bash
# Backend: needs Redis, PostgreSQL and Mosquitto running (e.g. from docker compose)
pip install -r requirements-cpu.txt        # or requirements-gpu.txt
cp .env.docker .env                         # then point hosts at localhost
uvicorn app.main:app --reload
python -m app.workers.mqtt_ingest
python -m app.workers.inference_worker
python -m app.workers.training_worker
python -m app.workers.replay_worker

# Frontend: proxies /api to localhost:8000
cd frontend && pnpm install && pnpm dev
```

## Repository layout

```
app/
  api/          REST + WebSocket routes (config, models, training, replay, anomalies)
  core/         settings, logging, Redis-backed runtime state machine
  ml/           preprocessing, model architecture, detectors, training dataset builder
  models/       SQLModel tables     schemas/  Pydantic request/response models
  services/     Redis, Postgres, model registry, session and dataset services
  workers/      mqtt_ingest · inference_worker · training_worker · replay_worker
frontend/       React dashboard (Dashboard, Configuration, Replay)
ml_models/      model bundles (model.keras, scaler.gz, train_residuals.npy, metadata.json)
mosquitto/      broker config
scripts/        lab attack automation per device
```

## Limitations and future work

- **Low-cost attacks are invisible.** Attacks that don't load the CPU (e.g. HTTP credential checks) leave no power signature. A hybrid detector that adds gateway-side traffic features would cover them.
- **Brief false positives remain.** Short alerts still occur in normal operation.
- **Broader attack coverage.** Mirai-style malware, firmware exploitation and resource-exhaustion attacks are the next scenarios to test.
- **This is a lab PoC, not a hardened product.** The API, the WebSocket and the MQTT broker have no authentication, so deploy only on an isolated network.

## Authors

**Benjamín Rojas Pino** and **Vicente Sarabia Bobadilla**
Advisors: Pamela Hermosilla Monckton and Sebastián Berríos Vásquez, Escuela de Ingeniería Informática, PUCV.

Thesis: *Sistema de detección de anomalías en dispositivos IoT mediante análisis de consumo energético utilizando modelos de Deep Learning* (Ingeniería Civil en Informática, June 2026).

Dataset credit: D. Lightbody et al., "Dragon_Pi: IoT Side-Channel Power Data Intrusion Detection Dataset…", *Future Internet* 16(3), 2024.
