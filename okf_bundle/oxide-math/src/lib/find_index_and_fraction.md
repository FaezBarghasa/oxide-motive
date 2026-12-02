---
okf_version: "0.2"
type: Function
title: find_index_and_fraction
description: Helper function to find the lower-bound index and the fractional component
resource: oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/lib/find_index_and_fraction
language: rust
---

# find_index_and_fraction

Helper function to find the lower-bound index and the fractional component

## Signature

```rust
impl Table3D<f32, X_SIZE, Y_SIZE> { fn find_index_and_fraction(&self, val: f32, axis: &[f32]) -> (usize, f32) }
```

## Type Parameters

- `const X_SIZE: usize`
- `const Y_SIZE: usize`

## Docstring

Helper function to find the lower-bound index and the fractional component
for a given value on an axis. Clamps to the boundaries.

## Source
Lines 77–103 in `oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-math/src/lib.md) |
