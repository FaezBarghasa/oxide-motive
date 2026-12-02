---
okf_version: "0.2"
type: Function
title: update
description: Updates the state estimate with a new measurement using the measurement function.
resource: oxide-math/src/estimation/ukf.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/estimation/ukf/update
language: rust
---

# update

Updates the state estimate with a new measurement using the measurement function.

## Signature

```rust
impl UnscentedKalmanFilter<N, M, S> { pub fn update(&mut self, z: SVector<f32, M>, h: H) }
```

## Type Parameters

- `H`

## Visibility

- `pub`

## Docstring

Updates the state estimate with a new measurement using the measurement function.

## Source
Lines 93–140 in `oxide-math/src/estimation/ukf.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ukf](/oxide-math/src/estimation/ukf.md) |
