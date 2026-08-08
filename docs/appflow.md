# Oxide Motive - Application Flow (App Flow)

## 1. System Overview & Architecture Topology

 Oxide Motive is a modular, high-performance Software-Defined Vehicle (SDV) platform written in Rust. It scales from real-time bare-metal microcontrollers (ECUs) up to Linux edge gateways and cloud servers.

```mermaid
graph TD
    subgraph ECU [MCU / ECU Layer - RTIC & Embassy]
        Crank[Crank Trigger ISR] -->|Angle Event| EngineCore[RTIC Engine Controller]
        Sensors[ADC / HAL Sensors] -->|Raw Readings| MathUKF[oxide-math: UKF & 3D Tables]
        MathUKF -->|Filtered Estimation| PID[oxide-control: PID / SMC]
        PID -->|PWM Schedule| Actuators[Injector / Ignition Timers]
        
        EngineCore -->|Telemetry Frame| COBS[oxide-protocol: COBS Encoder]
        COBS -->|UART Frame| SerialBridge
    end

    subgraph Host [Gateway / Edge Layer - oxide-host]
        SerialBridge[COBS Serial Decoder Task] -->|Parsed Telemetry| StateManager[Host State Engine]
        StateManager -->|UI Event Loop| HMI[oxide-hmi: Slint Dashboard]
        StateManager -->|Async JSON Stream| TelemetryWorker[Async MQTT / Telemetry Task]
        
        UDSClient[UDS Diagnostic Client] <-->|ISO 14229 Requests| UDSServer[oxide-uds Server]
        OTAClient[Ed25519 OTA Manager] <-->|Chunked Transfer| OTAServer[oxide-ota Module]
    end

    subgraph Cloud [Cloud Layer - oxide-cloud]
        TelemetryWorker -->|HTTPS / WSS JSON Ingest| IngestAPI[Actix-Web Ingestion API]
        IngestAPI -->|Batch Persist| DB[(SurrealDB Telemetry Store)]
    end
```

---

## 2. End-to-End Execution Flow

### 2.1 Boot Sequence & Initialization
1. **ECU Boot (`oxide-firmware`)**:
   - Hardware setup via `oxide-hal` (clocks, GPIO, UART, Timers, ADC, CAN).
   - RTIC setup task initializes core data structures (`oxide-core`), PID/SMC controllers (`oxide-control`), and UKF state estimators (`oxide-math`).
   - Diagnostic server (`oxide-uds`) and OTA task (`oxide-ota`) spawn as Embassy async background loops.
2. **Host Gateway Boot (`oxide-host`)**:
   - Tokio runtime spawns serial protocol reader, HMI UI thread (`oxide-hmi`), and cloud forwarding loop.
   - Handshake with ECU performed over COBS UART bridge (`oxide-protocol`).

### 2.2 Main Sensor-to-Actuator Loop (Real-Time Control)
1. **ISR Phase**: Crank sensor triggers hardware interrupt on ECU -> decodes engine position & RPM.
2. **Estimation Phase**: `oxide-math` evaluates 3D lookup tables and Unscented Kalman Filter (UKF) to update manifold absolute pressure (MAP), engine load, and lambda.
3. **Control Phase**: `oxide-control` evaluates PID/SMC routines to calculate injection duration and ignition advance.
4. **Execution Phase**: Timer channels scheduled to fire injectors and spark coils with microsecond precision.

### 2.3 Telemetry & HMI Pipeline
1. **Packing**: ECU serializes vehicle status using `postcard` into zero-allocation buffer and applies COBS framing.
2. **Transmission**: Transmitted over high-speed UART to Edge Gateway (`oxide-host`).
3. **Rendering**: `oxide-host` updates Slint UI properties in `oxide-hmi` at 60 FPS.
4. **Cloud Relay**: `oxide-host` converts `postcard` telemetry into JSON via `oxide-telemetry` and posts to `oxide-cloud` Actix REST API.

### 2.4 Diagnostic & OTA Workflow
1. **UDS Diagnostics**: Host sends UDS service requests (e.g., Read Data By Identifier `0x22`, Security Access `0x27`). ECU UDS engine validates session security and responds.
2. **OTA Update**: Firmware bundle signed with Ed25519 signature streamed in chunks via MQTT/COBS to `oxide-ota`, verified in flash, and staged for dual-bank boot swap.

---

## 3. State Machine Diagrams

### 3.1 ECU Engine Controller State Machine
```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> KeyOn : Power Applied
    KeyOn --> SelfTest : Systems Check
    SelfTest --> Fault : Test Failed
    SelfTest --> Ready : Test Passed
    Ready --> Cranking : RPM > 50 detected
    Cranking --> Running : RPM > 400 & Synced
    Cranking --> Ready : Stall / Timeout
    Running --> LimpHome : Non-Fatal Sensor Fault
    Running --> Shutdown : Fatal Fault / Key Off
    LimpHome --> Shutdown : Key Off
    Shutdown --> Off : Power Cut
```

---

## 4. Error Handling & Recovery Strategies

- **UART Frame Corruption**: COBS frame boundaries with CRC16 validation; corrupt packets dropped silently with counter increment.
- **Sensor Timeout / OOR**: Fallback to default safety lookup tables in `oxide-math` and trigger `LimpHome` state.
- **Flash / OTA Corruption**: Ed25519 signature check failure aborts bootloader bank swap and reverts to known good primary firmware bank.
