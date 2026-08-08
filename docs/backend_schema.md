# Oxide Motive - Backend & Data Schemas

## 1. Overview & Data Strategy

Oxide Motive uses a unified serialization strategy:
- **Embedded (`no_std`)**: `postcard` (compact binary format) for UART/COBS transport (`oxide-protocol`).
- **Telemetry Bridge (`oxide-telemetry`)**: Transcoding `postcard` telemetry binary frames into JSON payloads (`serde_json_core`).
- **Cloud Backend (`oxide-cloud`)**: Actix-Web endpoints persisting incoming telemetry into SurrealDB.

---

## 2. Low-Level Protocol Binary Schema (COBS Frame Payload)

Binary transport payload serialized via `postcard`:

```rust
// Shared schema definition from oxide-core crate
#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq)]
#[repr(C)]
pub struct TelemetryPacket {
    pub timestamp_us: u64,
    pub rpm: u16,
    pub map_kpa: f32,
    pub tps_percent: f32,
    pub clt_celsius: f32,
    pub iat_celsius: f32,
    pub lambda: f32,
    pub battery_volts: f32,
    pub injection_time_ms: f32,
    pub ignition_angle_deg: f32,
    pub status_flags: u32,
}
```

---

## 3. Cloud JSON Ingestion API Schemas

### 3.1 Telemetry Post Endpoint (`POST /api/v1/telemetry`)
**Request Body (JSON)**:
```json
{
  "device_id": "ecu_stm32h7_01",
  "timestamp_us": 1723108209000000,
  "metrics": {
    "rpm": 3250,
    "map_kpa": 88.5,
    "tps_percent": 35.0,
    "clt_celsius": 87.2,
    "iat_celsius": 24.1,
    "lambda": 0.99,
    "battery_volts": 13.85,
    "injection_time_ms": 4.12,
    "ignition_angle_deg": 18.5
  },
  "status_flags": 1
}
```

**Response Body (JSON)**:
```json
{
  "status": "success",
  "record_id": "telemetry:ecu_stm32h7_01_1723108209000000",
  "received_at": "2026-08-08T12:30:09Z"
}
```

---

## 4. SurrealDB Database Schema

```surrealql
-- Define table for telemetry storing time-series data
DEFINE TABLE telemetry SCHEMAFULL;

DEFINE FIELD device_id ON TABLE telemetry TYPE string;
DEFINE FIELD timestamp_us ON TABLE telemetry TYPE int;
DEFINE FIELD rpm ON TABLE telemetry TYPE int;
DEFINE FIELD map_kpa ON TABLE telemetry TYPE float;
DEFINE FIELD tps_percent ON TABLE telemetry TYPE float;
DEFINE FIELD clt_celsius ON TABLE telemetry TYPE float;
DEFINE FIELD iat_celsius ON TABLE telemetry TYPE float;
DEFINE FIELD lambda ON TABLE telemetry TYPE float;
DEFINE FIELD battery_volts ON TABLE telemetry TYPE float;
DEFINE FIELD injection_time_ms ON TABLE telemetry TYPE float;
DEFINE FIELD ignition_angle_deg ON TABLE telemetry TYPE float;
DEFINE FIELD status_flags ON TABLE telemetry TYPE int;
DEFINE FIELD recorded_at ON TABLE telemetry TYPE datetime DEFAULT time::now();

-- Create Indexes for fast historical queries
DEFINE INDEX idx_device_time ON TABLE telemetry COLUMNS device_id, timestamp_us;
```

---

## 5. Unified Diagnostic Services (UDS) Message Structure

`oxide-uds` implements ISO 14229 services over Embassy async channels:

```rust
#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
pub enum UdsServiceId {
    DiagnosticSessionControl = 0x10,
    ECUReset                 = 0x11,
    ReadDataByIdentifier     = 0x22,
    SecurityAccess           = 0x27,
    WriteDataByIdentifier    = 0x2E,
    RoutineControl           = 0x31,
    RequestDownload          = 0x34,
    TransferData             = 0x36,
    RequestTransferExit      = 0x37,
}

pub struct UdsFrame {
    pub service_id: UdsServiceId,
    pub data_identifier: u16,
    pub payload: heapless::Vec<u8, 256>,
}
```
