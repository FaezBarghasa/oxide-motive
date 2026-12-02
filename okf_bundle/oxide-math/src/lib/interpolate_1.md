---
okf_version: "0.2"
type: Function
title: interpolate
description: Performs bilinear interpolation on the 3D table.
resource: oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/lib/interpolate_1
language: rust
---

# interpolate

Performs bilinear interpolation on the 3D table.

## Signature

```rust
pub fn interpolate(&self, x: f32, y: f32) -> f32
```

## Visibility

- `pub`

## Docstring

Performs bilinear interpolation on the 3D table.

# Arguments
* `x` - The value on the x-axis (e.g., RPM).
* `y` - The value on the y-axis (e.g., Engine Load).

# Returns
The interpolated value from the table.
If the inputs are out of bounds, the value is clamped to the table edges.

## Source
Lines 56–73 in `oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-math/src/lib.md) |
