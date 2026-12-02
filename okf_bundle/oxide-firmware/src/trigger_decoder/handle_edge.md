---
okf_version: "0.2"
type: Function
title: handle_edge
description: Called directly from the Hardware Timer Input Capture ISR.
resource: oxide-firmware/src/trigger_decoder.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-firmware/src/trigger_decoder/handle_edge
language: rust
---

# handle_edge

Called directly from the Hardware Timer Input Capture ISR.

## Signature

```rust
impl TriggerDecoder { pub fn handle_edge(&mut self, timestamp_us: u32) -> Option<f32> }
```

## Visibility

- `pub`

## Docstring

Called directly from the Hardware Timer Input Capture ISR.
Returns the calculated RPM if the engine is fully synced.

## Source
Lines 40–90 in `oxide-firmware/src/trigger_decoder.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [trigger_decoder](/oxide-firmware/src/trigger_decoder.md) |
