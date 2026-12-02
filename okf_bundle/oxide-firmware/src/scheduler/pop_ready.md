---
okf_version: "0.2"
type: Function
title: pop_ready
resource: oxide-firmware/src/scheduler.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-firmware/src/scheduler/pop_ready
language: rust
---

# pop_ready

## Signature

```rust
impl AngularScheduler { pub fn pop_ready(&mut self, current_angle: u16) -> Option<ScheduledEvent> }
```

## Visibility

- `pub`

## Source
Lines 32–39 in `oxide-firmware/src/scheduler.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [scheduler](/oxide-firmware/src/scheduler.md) |
