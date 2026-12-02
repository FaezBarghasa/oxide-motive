---
okf_version: "0.2"
type: Function
title: wait_for_pubrec
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/wait_for_pubrec
language: rust
---

# wait_for_pubrec

## Signature

```rust
impl MqttClient<'a, R, W> { fn wait_for_pubrec(&mut self, packet_id: u16) -> Result<(), MqttError> }
```

## Type Parameters

- `'a`
- `R`
- `W`

## Source
Lines 209–236 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
