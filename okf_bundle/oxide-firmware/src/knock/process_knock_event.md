---
okf_version: "0.2"
type: Function
title: process_knock_event
resource: oxide-firmware/src/knock.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/knock/process_knock_event
language: rust
---

# process_knock_event

## Signature

```rust
impl KnockController { pub fn process_knock_event(&mut self, cylinder_id: u8, intensity: f32, now: u64) }
```

## Visibility

- `pub`

## Source
Lines 22–28 in `oxide-firmware/src/knock.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [knock](/oxide-firmware/src/knock.md) |
