# Oxide Motive - Product Requirements Document (PRD)

## 1. Product Overview & Vision

**Oxide Motive** aims to be the leading open-source, modular, memory-safe Software-Defined Vehicle (SDV) platform for automotive powertrain control, telematics, and diagnostics. By leveraging Rust from microcontroller real-time tasks to cloud analytics, Oxide Motive dramatically reduces time-to-market and eliminates software memory safety defects in automotive platforms.

---

## 2. Target Audience & Stakeholders

- **Automotive Tier 1 & OEM Engineers**: Developing next-generation ECU control software.
- **Motorsport & Performance Tuners**: Needing high-speed telemetry logging and customizable ECU control loops.
- **Embedded & SDV Developers**: Seeking end-to-end Rust references for hardware control, HMI, and cloud ingestion.

---

## 3. High-Level Requirements & Features

### 3.1 Functional Requirements (FR)

| Req ID | Module | Feature Description | Priority |
|---|---|---|---|
| **FR-01** | `oxide-firmware` | Decode crank trigger wheel signals (e.g. 60-2, 36-1) and schedule ignition/injection output timers. | P0 |
| **FR-02** | `oxide-math` | 3D table interpolation (Fuel / Ignition maps) with bilinear/trilinear filtering. | P0 |
| **FR-03** | `oxide-control` | Closed-loop Lambda control using PID and Sliding Mode Control (SMC). | P0 |
| **FR-04** | `oxide-protocol` | COBS-encoded zero-allocation binary serial protocol between ECU and Gateway. | P0 |
| **FR-05** | `oxide-uds` | ISO 14229 Unified Diagnostic Services (UDS) server over Embassy async tasks. | P1 |
| **FR-06** | `oxide-ota` | Ed25519-signed cryptographically verified Over-The-Air firmware updates. | P1 |
| **FR-07** | `oxide-hmi` | 60 FPS Slint-based digital dashboard for real-time telemetry rendering. | P1 |
| **FR-08** | `oxide-cloud` | REST ingestion API streaming telemetry into SurrealDB for historical analysis. | P2 |

---

### 3.2 Non-Functional Requirements (NFR)

- **NFR-01 (Memory Safety)**: Critical ECU crates (`oxide-firmware`, `oxide-protocol`, `oxide-control`) must execute with zero dynamic memory allocation (`no_std`).
- **NFR-02 (Real-Time Performance)**: Ignition/injection event scheduling accuracy within $\pm 5\,\mu\text{s}$.
- **NFR-03 (Security)**: All OTA update packages must be signed via Ed25519 keys; unauthenticated updates rejected automatically.
- **NFR-04 (Cross-Target Support)**: Software abstractions (`oxide-hal`) must run seamlessly across STM32H7, NXP S32K, ESP32, and host Linux simulators.

---

## 4. Release Criteria & Milestones

### Phase 1: Core Powertrain & Telemetry Engine (V1.0)
- ✅ Crank trigger decoding & 3D table lookups (`oxide-firmware`, `oxide-math`).
- ✅ COBS UART protocol & basic Slint HMI GUI (`oxide-protocol`, `oxide-host`, `oxide-hmi`).
- ✅ Complete test suite on Mock HAL (`cargo test`).

### Phase 2: Diagnostics & Security (V1.5)
- ✅ ISO 14229 UDS server task (`oxide-uds`).
- ✅ Ed25519 signed OTA update pipeline (`oxide-ota`).

### Phase 3: Cloud Intelligence & Fleet Analytics (V2.0)
- ✅ High-throughput Actix-Web ingestion service (`oxide-cloud`).
- ✅ SurrealDB time-series storage and telemetry analytics.

---

## 5. Risk Assessment & Mitigation

| Risk Description | Severity | Mitigation Strategy |
|---|---|---|
| Microcontroller Interrupt Latency Spike | High | Use RTIC hardware interrupt prioritizing; isolate non-critical comms to lower priority task. |
| COBS Communication Noise / Frame Drop | Medium | Implement mandatory CRC16 check per frame and automatic re-transmission on UDS channels. |
| Flash Memory Partition Exhaustion | Medium | Compress binary updates using `miniz_oxide` and enforce payload size caps in `oxide-ota`. |
