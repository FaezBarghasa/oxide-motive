---
okf_version: "0.2"
type: Class
title: UnscentedKalmanFilter
description: Unscented Kalman Filter (UKF) for non-linear state estimation.
resource: oxide-math/src/estimation/ukf.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/estimation/ukf/UnscentedKalmanFilter
language: rust
---

# UnscentedKalmanFilter

Unscented Kalman Filter (UKF) for non-linear state estimation.

## Signature

```rust
pub struct UnscentedKalmanFilter
```

## Type Parameters

- `const N: usize`
- `const M: usize`
- `const S: usize`

## Visibility

- `pub`

## Docstring

Unscented Kalman Filter (UKF) for non-linear state estimation.

`N` is the state dimension.
`M` is the measurement dimension.
`S` is the number of sigma points, typically `2 * N + 1`.

## Methods

- `x`
- `p`
- `q`
- `r`
- `alpha`
- `beta`
- `kappa`

## Source
Lines 9–24 in `oxide-math/src/estimation/ukf.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ukf](/oxide-math/src/estimation/ukf.md) |
