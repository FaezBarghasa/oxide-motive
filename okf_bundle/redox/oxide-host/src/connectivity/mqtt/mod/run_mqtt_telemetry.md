---
okf_version: "0.2"
type: Function
title: run_mqtt_telemetry
resource: redox/oxide-host/src/connectivity/mqtt/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/connectivity/mqtt/mod/run_mqtt_telemetry
language: rust
---

# run_mqtt_telemetry

## Signature

```rust
pub fn run_mqtt_telemetry(mut rx: tokio::sync::mpsc::Receiver<McuToHost>)
```

## Visibility

- `pub`

## Source
Lines 7–44 in `redox/oxide-host/src/connectivity/mqtt/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [mqtt](/redox/oxide-host/src/connectivity/mqtt/mod.md) |
