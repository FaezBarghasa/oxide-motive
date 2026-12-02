---
okf_version: "0.2"
type: Function
title: compute
description: Computes the PID output.
resource: oxide-control/src/pid.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/pid/compute
language: rust
---

# compute

Computes the PID output.

## Signature

```rust
impl PidController { pub fn compute(&mut self, measurement: f32, current_time: f32) -> f32 }
```

## Visibility

- `pub`

## Docstring

Computes the PID output.
CRITICAL: Uses Derivative-on-Measurement to prevent derivative kick on setpoint changes.

## Source
Lines 55–100 in `oxide-control/src/pid.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [pid](/oxide-control/src/pid.md) |
