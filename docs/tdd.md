# Oxide Motive - Technical Design Document (TDD)

## 1. Architectural Overview & Crate Breakdown

The Oxide Motive workspace is designed for maximum separation of concerns, strict `no_std` embedded compliance where needed, and high concurrency on host/cloud environments.

```
oxide-motive/
├── oxide-core       # Data models, telemetry structs, shared enums (no_std)
├── oxide-protocol   # COBS framing, CRC validation, clock synchronization (no_std)
├── oxide-hal        # Hardware abstraction traits & mocks (no_std / std)
├── oxide-firmware   # Engine control app built on RTIC v2.1 framework (no_std)
├── oxide-control    # PID, Sliding Mode Control (SMC), limit cycle autotuner (no_std)
├── oxide-math       # 3D lookup table interpolation & UKF algorithm (no_std)
├── oxide-uds        # ISO 14229 UDS server task for Embassy executor (no_std)
├── oxide-ota        # Ed25519 payload verifier & flash writer (no_std)
├── oxide-telemetry  # Telemetry encoder/decoder bridge (no_std)
├── oxide-host       # Tokio-based host gateway & daemon (std)
├── oxide-hmi        # Slint v1.5 UI engine & dashboard integration (std / no_std)
├── oxide-esp32-host # ESP32 specific MQTT gateway (no_std)
└── oxide-cloud      # Actix-Web + SurrealDB telemetry ingestion backend (std)
```

---

## 2. Core Modules & Implementation Details

### 2.1 Engine Control & Real-Time Framework (`oxide-firmware`)
- Built on **RTIC (Real-Time Interrupt-driven Concurrency) v2.1**.
- Interrupt Priorities:
  - `Priority 4` (Highest): Crank/Cam Position Sensor ISR -> microsecond timing calculations.
  - `Priority 3`: Injection & Ignition Timer Output Compare interrupts.
  - `Priority 2`: ADC DMA completion ISR (MAP, TPS, CLT, IAT, Battery).
  - `Priority 1`: COBS UART Communication & Background Tasks.

### 2.2 Control Systems & Mathematical Engine (`oxide-control` & `oxide-math`)
- **`oxide-math`**:
  - `Table3D`: Trilinear interpolation for fuel/ignition maps over RPM vs. MAP grid.
  - `UnscentedKalmanFilter`: State estimation filtering noisy sensor inputs to compute accurate manifold air mass.
- **`oxide-control`**:
  - `PidController`: Anti-windup clamping, derivative filtering, configurable gains ($K_p, K_i, K_d$).
  - `SlidingModeController`: Chattering reduction via boundary layers for robust air-fuel ratio control.

### 2.3 Protocols & Communications (`oxide-protocol` & `oxide-uds`)
- **COBS Framing**: Consistent Overhead Byte Stuffing ensures deterministic packet delimiter (`0x00`) with zero heap allocations using `heapless`.
- **Clock Sync**: PTP-inspired Kalman Filter synchronization between ECU timestamp clock and Edge Gateway clock.
- **UDS Server**: Implements ISO 14229 services via Embassy async tasks over CAN / Serial transport.

### 2.4 Cryptographic OTA Subsystem (`oxide-ota`)
- Payload verification using **Ed25519** signatures (`ed25519-dalek`).
- Dual-bank flash partitioning (Bank A / Bank B). Flash bootloader swaps boot bank upon signature validation.

---

## 3. Concurrency, Memory & Performance Targets

- **Heap Usage**: $0$ bytes dynamic allocations in `oxide-firmware`, `oxide-protocol`, and `oxide-control`.
- **Crank Angle Jitter**: $< 5\,\mu\text{s}$ response latency on $120\,\text{MHz}+$ Cortex-M7 targets.
- **Serialization Overhead**: $< 15\,\mu\text{s}$ for `postcard` telemetry encoding.
- **HMI Framerate**: 60 FPS on desktop/embedded display targets via Slint hardware acceleration.

---

## 4. Verification & Testing Strategy

1. **Unit Testing**:
   - `oxide-math`: Test 3D table interpolation edge cases and UKF covariance bounds.
   - `oxide-control`: Test PID anti-windup logic and SMC convergence.
   - `oxide-protocol`: Property-based testing (`proptest`) for COBS encoding/decoding round-trips.
2. **Hardware In The Loop (HIL) Mocking**:
   - `oxide-hal` provides mock implementations for ADC, GPIO, and Timers to validate `oxide-firmware` on host CPU targets (`cargo test`).
