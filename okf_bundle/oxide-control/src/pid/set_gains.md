---
okf_version: "0.2"
type: Function
title: set_gains
resource: oxide-control/src/pid.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/pid/set_gains
language: rust
---

# set_gains

## Signature

```rust
impl PidController { pub fn set_gains(&mut self, kp: f32, ki: f32, kd: f32) }
```

## Visibility

- `pub`

## Source
Lines 43–43 in `oxide-control/src/pid.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [pid](/oxide-control/src/pid.md) |
