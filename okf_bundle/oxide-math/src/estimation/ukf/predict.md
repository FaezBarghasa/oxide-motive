---
okf_version: "0.2"
type: Function
title: predict
description: Predicts the next state using the non-linear transition function.
resource: oxide-math/src/estimation/ukf.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/estimation/ukf/predict
language: rust
---

# predict

Predicts the next state using the non-linear transition function.

## Signature

```rust
impl UnscentedKalmanFilter<N, M, S> { pub fn predict(&mut self, f: F, dt: f32) }
```

## Type Parameters

- `F`

## Visibility

- `pub`

## Docstring

Predicts the next state using the non-linear transition function.

## Source
Lines 49–90 in `oxide-math/src/estimation/ukf.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ukf](/oxide-math/src/estimation/ukf.md) |
