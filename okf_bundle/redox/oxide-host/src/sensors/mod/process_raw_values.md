---
okf_version: "0.2"
type: Function
title: process_raw_values
resource: redox/oxide-host/src/sensors/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/sensors/mod/process_raw_values
language: rust
---

# process_raw_values

## Signature

```rust
impl SensorManager { pub fn process_raw_values(&mut self, raw_values: &[(u8, u16)]) -> HashMap<u8, f32> }
```

## Visibility

- `pub`

## Source
Lines 49–66 in `redox/oxide-host/src/sensors/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [sensors](/redox/oxide-host/src/sensors/mod.md) |
