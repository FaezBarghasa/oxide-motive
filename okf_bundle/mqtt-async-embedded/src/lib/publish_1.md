---
okf_version: "0.2"
type: Function
title: publish
resource: mqtt-async-embedded/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:mqtt-async-embedded"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: mqtt-async-embedded/src/lib/publish_1
language: rust
---

# publish

## Signature

```rust
pub fn publish(&mut self, topic: &str, payload: &[u8], qos: QoS) -> Result<(), MqttError>
```

## Visibility

- `pub`

## Source
Lines 129–147 in `mqtt-async-embedded/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/mqtt-async-embedded/src/lib.md) |
