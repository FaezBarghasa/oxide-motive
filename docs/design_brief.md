# Oxide Motive - Design Brief

## 1. Executive Summary & Vision

**Oxide Motive** is a modern Software-Defined Vehicle (SDV) platform designed to deliver memory safety, real-time determinism, and seamless cloud connectedness. By utilizing Rust across all tiers—from microcontrollers to cloud backends—Oxide Motive eliminates cross-language friction, buffer overflows, and race conditions.

---

## 2. Design Principles & Goals

### 2.1 Core Pillars
1. **Safety & Determinism First**: Zero memory allocations (`no_std`) in critical ECU paths, deterministic RTIC tasks, and memory-safe abstractions.
2. **Modular & Layered Architecture**: Strict boundaries between hardware abstraction (`oxide-hal`), math/control engines, diagnostics, and edge/cloud gateways.
3. **Unified Protocol & Data Types**: Shared data models (`oxide-core`) compile for both `no_std` embedded targets and `std` cloud applications.
4. **Modern High-Performance Visuals**: Slint-based GUI (`oxide-hmi`) providing smooth 60 FPS dashboard graphics on embedded and desktop displays.

---

## 3. System Components & Responsibilities

| Tier | Component | Primary Tech | Role & Responsibilities |
|---|---|---|---|
| **ECU Layer** | `oxide-firmware` | RTIC v2.1, Rust `no_std` | Real-time engine control, crank decoding, injection/ignition timing. |
| **HAL Layer** | `oxide-hal` | Rust Traits | Target abstraction for STM32, NXP S32K, ESP32, and native host mocks. |
| **Control & Math** | `oxide-control`, `oxide-math` | `nalgebra`, `heapless` | PID, SMC autotuning, 3D lookup tables, Unscented Kalman Filters. |
| **Protocol & UDS** | `oxide-protocol`, `oxide-uds` | COBS, ISO 14229 | Framed UART messaging, clock sync, unified diagnostic services. |
| **OTA Subsystem** | `oxide-ota` | Ed25519, `esp-idf-svc` | Cryptographically signed dual-bank OTA bootloader & manager. |
| **Host & HMI** | `oxide-host`, `oxide-hmi` | Tokio, Slint UI v1.5 | Linux gateway daemon, COBS bridge, file logger, interactive desktop HMI. |
| **Cloud Service** | `oxide-cloud` | Actix-Web, SurrealDB | High-throughput telemetry ingestion REST API and temporal telemetry database. |

---

## 4. UI / UX Design Specifications

### 4.1 Aesthetic & Visual Guidelines
- **Theme**: Dark Mode Automotive Cockpit (Cyberpunk/Dark Slate).
- **Color Palette**:
  - Primary Accent: Electric Cyan (`#00E5FF`)
  - Secondary Accent: Neon Red / Orange (`#FF3D00`) for warnings/high RPM
  - Background: Obsidian Slate (`#0F141C`)
  - Surface Panel: Translucent Glass Dark (`#1C2333` with subtle border)
  - Text: Bright White (`#F0F4F8`) & Muted Grey (`#8A99AD`)
- **Typography**: Clean Sans-Serif (Inter / Outfit / Roboto).

### 4.2 HMI Layout Structure
```
+-------------------------------------------------------------------+
|  OXIDE MOTIVE SDV GATEWAY                [MQTT: OK]  [UDS: READY] |
+------------------------------------+------------------------------+
|                                    |                              |
|          GAUGE CLUSTER             |      LIVE DIAGNOSTICS        |
|                                    |                              |
|      (RPM / SPEED / TEMP)          |  - Engine Load: 42%          |
|                                    |  - MAP: 101.3 kPa            |
|       [ 4200 RPM ]                 |  - Lambda: 1.00              |
|                                    |  - Battery: 13.8 V           |
|                                    |                              |
+------------------------------------+------------------------------+
|  LOG MESSAGES / TELEMETRY STREAM                                  |
|  > [12:30:01] COBS Frame Rx (32 bytes) - CRC OK                   |
|  > [12:30:02] UKF State Updated: Load=42%, Lambda=1.00            |
+-------------------------------------------------------------------+
```

---

## 5. Security & Safety Architecture

- **Code Level**: `#![deny(unsafe_code)]` enforced where possible. Safe wrappers around hardware registers.
- **Communications**: COBS packet framing with mandatory CRC checks.
- **OTA Updates**: Firmware image payload verified via Ed25519 public key prior to flash writing.
- **Diagnostics Security**: UDS Security Access service (`0x27`) seed-key challenge required for sensitive operations.
