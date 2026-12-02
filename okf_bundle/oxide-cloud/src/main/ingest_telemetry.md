---
okf_version: "0.2"
type: Function
title: ingest_telemetry
resource: oxide-cloud/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-cloud"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:40Z"
concept_id: oxide-cloud/src/main/ingest_telemetry
language: rust
---

# ingest_telemetry

## Signature

```rust
fn ingest_telemetry(
    data: web::Data<Mutex<AppState>>,
    telemetry: web::Json<Vec<VehicleTelemetry>>,
) -> impl Responder
```

## Source
Lines 19–33 in `oxide-cloud/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-cloud/src/main.md) |
