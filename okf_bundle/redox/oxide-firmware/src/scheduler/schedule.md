---
okf_version: "0.2"
type: Function
title: schedule
resource: redox/oxide-firmware/src/scheduler.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/scheduler/schedule
language: rust
---

# schedule

## Signature

```rust
impl Scheduler { pub fn schedule(
        &mut self,
        target_angle: f32,
        current_angle: f32,
        rpm: f32,
        duration_us: f32,
        pin: u8,
        event: EventType,
        current_tick: u32,
    ) -> Result<(), SchedulerError> }
```

## Visibility

- `pub`

## Source
Lines 49–78 in `redox/oxide-firmware/src/scheduler.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [scheduler](/redox/oxide-firmware/src/scheduler.md) |
