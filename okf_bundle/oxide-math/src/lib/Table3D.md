---
okf_version: "0.2"
type: Class
title: Table3D
description: "A 3D lookup table for engine calibration maps (e.g., VE, spark)."
resource: oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/lib/Table3D
language: rust
---

# Table3D

A 3D lookup table for engine calibration maps (e.g., VE, spark).

## Signature

```rust
pub struct Table3D
```

## Type Parameters

- `T`
- `const X_SIZE: usize`
- `const Y_SIZE: usize`

## Visibility

- `pub`

## Docstring

A 3D lookup table for engine calibration maps (e.g., VE, spark).
X_SIZE and Y_SIZE are the dimensions of the table axes.

## Methods

- `x_axis`
- `y_axis`
- `data`

## Source
Lines 17–24 in `oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-math/src/lib.md) |
