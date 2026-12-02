---
okf_version: "0.2"
type: Function
title: new_from_data
description: Creates a new table from the given 2D data.
resource: oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/lib/new_from_data
language: rust
---

# new_from_data

Creates a new table from the given 2D data.

## Signature

```rust
impl Table3D<T, X_SIZE, Y_SIZE> { pub fn new_from_data(data: [[T; Y_SIZE]; X_SIZE]) -> Self }
```

## Type Parameters

- `T: Copy + Default`
- `const X_SIZE: usize`
- `const Y_SIZE: usize`

## Visibility

- `pub`

## Docstring

Creates a new table from the given 2D data.

## Source
Lines 37–43 in `oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-math/src/lib.md) |
