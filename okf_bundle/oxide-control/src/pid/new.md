---
okf_version: "0.2"
type: Function
title: new
resource: oxide-control/src/pid.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/pid/new
language: rust
---

# new

## Signature

```rust
impl PidController { pub fn new(kp: f32, ki: f32, kd: f32, output_min: f32, output_max: f32) -> Self }
```

## Visibility

- `pub`

## Source
Lines 28–40 in `oxide-control/src/pid.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [pid](/oxide-control/src/pid.md) |
