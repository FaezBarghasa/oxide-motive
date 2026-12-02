---
okf_version: "0.2"
type: Function
title: run
resource: oxide-host/src/connectivity/mqtt.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/connectivity/mqtt/run
language: rust
---

# run

## Signature

```rust
impl MqttStreamer { pub fn run(&mut self, mut telemetry_rx: broadcast::Receiver<TelemetryBatch>) }
```

## Visibility

- `pub`

## Source
Lines 32–50 in `oxide-host/src/connectivity/mqtt.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [mqtt](/oxide-host/src/connectivity/mqtt.md) |
