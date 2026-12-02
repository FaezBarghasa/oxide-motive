---
okf_version: "0.2"
type: Function
title: pop_ready
resource: redox/oxide-firmware/src/scheduler.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/scheduler/pop_ready
language: rust
---

# pop_ready

## Signature

```rust
impl Scheduler { pub fn pop_ready(&mut self, current_tick: u32) -> Option<ScheduledEvent> }
```

## Visibility

- `pub`

## Source
Lines 80–87 in `redox/oxide-firmware/src/scheduler.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [scheduler](/redox/oxide-firmware/src/scheduler.md) |
