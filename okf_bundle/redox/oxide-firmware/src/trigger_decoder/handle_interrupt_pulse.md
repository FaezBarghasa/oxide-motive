---
okf_version: "0.2"
type: Function
title: handle_interrupt_pulse
resource: redox/oxide-firmware/src/trigger_decoder.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/trigger_decoder/handle_interrupt_pulse
language: rust
---

# handle_interrupt_pulse

## Signature

```rust
impl TriggerDecoder { pub fn handle_interrupt_pulse(&mut self, timestamp: u32) -> Option<f32> }
```

## Visibility

- `pub`

## Source
Lines 31–72 in `redox/oxide-firmware/src/trigger_decoder.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [trigger_decoder](/redox/oxide-firmware/src/trigger_decoder.md) |
