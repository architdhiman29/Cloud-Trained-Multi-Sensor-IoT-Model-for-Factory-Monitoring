# Cloud Trained Multi Sensor IoT Model for Factory Monitoring

An edge-to-cloud Internet of Things (IoT) platform for comparative vibration sensor characterisation and environment-aware, cloud-trained calibration on a single **ESP32 DevKit V1** node.

---

## Overview

Low-cost vibration sensors are often trusted solely from datasheet specifications, even though sensitivity, noise floor, and baseline offsets drift with ambient temperature, humidity, and excitation frequency. This project compares three distinct vibration sensing principles—a **MEMS capacitive accelerometer (MPU6050)**, a **piezoelectric disc**, and a **switch-type comparator module (SW-420)**—mounted on a shared rigid base plate alongside environmental context sensors (**DHT11** and **MQ-2**).

All real-time sampling, **512-point FFT** feature extraction, calibration application, and local hazard alarming execute on the **ESP32 DevKit V1** under **FreeRTOS**. Compact JSON window summaries are published directly over **Wi-Fi/MQTT (TLS)** to **AWS IoT Core**, stored in **Amazon DynamoDB** by `site_id`, and used by **AWS Lambda** to train environment-aware calibration models. Validated coefficients are versioned in **Amazon S3** with a **CRC32** checksum and deployed over-the-air (OTA) back to the ESP32's **Non-Volatile Storage (NVS)**.

---

## Key Features

* **Multi-Sensor Edge Acquisition (FreeRTOS):** Deterministic 1 kHz timer-driven sampling of MPU6050 (I2C) and Piezo disc (ADC1) in 512-sample windows, hardware interrupt counting for SW-420 pulses, and periodic DHT11 (2 s) / MQ-2 (1 s) logging.
* **Controlled Excitation & Edge DSP:** Drives a PWM coin vibration motor across 5+ duty-cycle levels and computes RMS amplitude, rest noise floor, and 512-point FFT peak frequency on the edge.
* **Autonomous Offline Safety Alerts:** Triggers local LED and buzzer alarms within 500 ms for fixed MQ-2 gas/smoke or shock thresholds, operating 100% independently of Wi-Fi, cloud services, or calibration updates.
* **Direct Cloud Telemetry & Multi-Site Isolation:** Publishes summaries via MQTT/TLS directly to AWS IoT Core and partitions records in DynamoDB by `site_id`, `device_id`, and ISO-8601 `timestamp`.
* **Cloud-Trained Calibration & Safe OTA:** Scheduled or dashboard-triggered AWS Lambda jobs train calibration models, gate deployment on held-out validation error, and push CRC32-verified updates to NVS—automatically rejecting corrupted payloads and retaining the last-known-good version.
* **Multi-Site Web Dashboard:** Displays live raw vs. calibrated metrics, comparative sensor tables, environmental drift plots, before-vs-after calibration error reductions, and an OTA audit log via a REST API.

---

## System Architecture

```text
[MPU6050 (I2C) | Piezo (ADC1) | SW-420 (IRQ) | DHT11 | MQ-2 | PWM Motor]
                                  │
                                  ▼
                ┌──────────────────────────────────┐
                │   ESP32 DevKit V1 (FreeRTOS)     │
                │  • 1 kHz Sampling & 512-pt FFT   │
                │  • NVS Calibration & CRC32 Check │──► Local LED & Buzzer
                │  • Hardware Watchdog Timer       │    (Offline Safety)
                └─────────────────┬────────────────┘
                                  │ Wi-Fi / MQTT (TLS 1.2)
                                  ▼
                ┌──────────────────────────────────┐
                │           AWS Cloud              │
                │  • AWS IoT Core (MQTT Broker)    │
                │  • Amazon DynamoDB (Multi-Site)  │
                │  • AWS Lambda (Model Training)   │
                │  • Amazon S3 (Versioned Coeffs)  │
                └─────────────────┬────────────────┘
                                  │ HTTPS / REST API
                                  ▼
                ┌──────────────────────────────────┐
                │      Multi-Site Web Dashboard    │
                │  Live Telemetry, Drift Plots &   │
                │  Manual Calibration Trigger      │
                └──────────────────────────────────┘
```

---

## Hardware Bill of Materials (BOM)

| Component | Role | Interface / Notes |
| :--- | :--- | :--- |
| **ESP32 DevKit V1** | Main Controller | FreeRTOS tasks, 512-pt FFT, NVS, Wi-Fi/MQTT |
| **MPU6050** | MEMS Accelerometer | I2C (400 kHz), 1 kHz sampling; amplitude reference |
| **Piezo Disc** | Piezoelectric Sensor | ADC1 (GPIO 32–39) with 1 MΩ resistor, series resistor & clamp diodes |
| **SW-420 (HW-072)** | Switch Vibration Sensor | Digital GPIO external interrupt (pulses/sec) |
| **DHT11** | Temp & Humidity Context | Single-wire GPIO (2 s interval, ±2 °C / ±5% RH) |
| **MQ-2** | Gas / Smoke & Alarm | ADC1 via 5 V → 3.3 V voltage divider (1 s interval after warm-up) |
| **Coin Vibration Motor** | Excitation Actuator | PWM GPIO via transistor driver + flyback diode (~50–250 Hz) |
| **LED & Buzzer** | Local Safety Alert | Digital output GPIOs (works offline) |

---

## Process Model & Workflow

This project follows the **Incremental Process Model with an Evolutionary Workflow**:
1. **Baseline:** Requirement Analysis → Planning & Feasibility → System Design & Architecture.
2. **Incremental Build:** Sensor Interfacing & Data Acquisition → Signal Processing & Feature Extraction → Cloud Integration & Data Storage → Cloud Calibration Model Development.
3. **Verification & Evolution:** System Integration & Testing → Performance Evaluation → Feedback & Refinement loop until all requirements are satisfied, followed by Final Deployment and Documentation.

---

## Academic Context

* **Course:** BCSE301P — Software Engineering Lab (Winter Semester, Slot L55+L56)
* **Institution:** School of Computer Science and Engineering (SCOPE), VIT Vellore
* **Author:** Archit Dhiman (Reg. No.: 24BCT0214)
* **Faculty Advisor:** Dr. Arivoli A
