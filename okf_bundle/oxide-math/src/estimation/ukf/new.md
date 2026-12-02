---
okf_version: "0.2"
type: Function
title: new
description: Creates a new Unscented Kalman Filter.
resource: oxide-math/src/estimation/ukf.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/estimation/ukf/new
language: rust
---

# new

Creates a new Unscented Kalman Filter.

## Signature

```rust
impl UnscentedKalmanFilter<N, M, S> { pub fn new(
        x0: SVector<f32, N>,
        p0: SMatrix<f32, N, N>,
        q: SMatrix<f32, N, N>,
        r: SMatrix<f32, M, M>,
        alpha: f32,
        beta: f32,
        kappa: f32,
    ) -> Self }
```

## Type Parameters

- `const N: usize`
- `const M: usize`
- `const S: usize`

## Visibility

- `pub`

## Docstring

Creates a new Unscented Kalman Filter.

## Source
Lines 28–46 in `oxide-math/src/estimation/ukf.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ukf](/oxide-math/src/estimation/ukf.md) |
