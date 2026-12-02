---
okf_version: "0.2"
type: Function
title: get_timestamp_log
resource: oxide-firmware/src/trigger_decoder.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-firmware/src/trigger_decoder/get_timestamp_log
language: rust
---

# get_timestamp_log

## Signature

```rust
impl TriggerDecoder { pub fn get_timestamp_log(&mut self) -> &mut Queue<u32, 64> }
```

## Visibility

- `pub`

## Source
Lines 92–94 in `oxide-firmware/src/trigger_decoder.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [trigger_decoder](/oxide-firmware/src/trigger_decoder.md) |
