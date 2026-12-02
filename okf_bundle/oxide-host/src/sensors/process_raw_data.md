---
okf_version: "0.2"
type: Function
title: process_raw_data
resource: oxide-host/src/sensors.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/sensors/process_raw_data
language: rust
---

# process_raw_data

## Signature

```rust
impl SensorManager { pub fn process_raw_data(&mut self, raw_data: &[SensorData]) -> Vec<SensorData> }
```

## Visibility

- `pub`

## Source
Lines 77–107 in `oxide-host/src/sensors.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [sensors](/oxide-host/src/sensors.md) |
