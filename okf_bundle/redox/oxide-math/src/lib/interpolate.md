---
okf_version: "0.2"
type: Function
title: interpolate
description: "[inline(always)]"
resource: redox/oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-math"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-math/src/lib/interpolate
language: rust
---

# interpolate

[inline(always)]

## Signature

```rust
impl LookupTable3D<X_SIZE, Y_SIZE> { pub fn interpolate(&self, x: f32, y: f32) -> f32 }
```

## Type Parameters

- `const X_SIZE: usize`
- `const Y_SIZE: usize`

## Visibility

- `pub`

## Docstring

[inline(always)]

## Source
Lines 11–54 in `redox/oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/redox/oxide-math/src/lib.md) |
