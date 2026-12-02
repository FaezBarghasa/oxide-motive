---
okf_version: "0.2"
type: Class
title: PidController
description: "! Automotive-Grade PID Controller with Derivative-on-Measurement"
resource: oxide-control/src/pid.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/pid/PidController
language: rust
---

# PidController

! Automotive-Grade PID Controller with Derivative-on-Measurement

## Signature

```rust
pub struct PidController
```

## Visibility

- `pub`

## Docstring

! Automotive-Grade PID Controller with Derivative-on-Measurement
! Zero `libm` dependency. Uses hardware FPU via `core::f32`.
![no_std]

## Methods

- `kp`
- `ki`
- `kd`
- `setpoint`
- `output_min`
- `output_max`
- `integral`
- `prev_measurement`
- `prev_d_term_filtered`
- `prev_time`
- `d_filter_alpha`

## Source
Lines 5–25 in `oxide-control/src/pid.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [pid](/oxide-control/src/pid.md) |
