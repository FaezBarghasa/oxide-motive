---
okf_version: "0.2"
type: Function
title: new
description: "Creates a new, zeroed lookup table."
resource: oxide-math/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-math"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-math/src/lib/new
language: rust
---

# new

Creates a new, zeroed lookup table.

## Signature

```rust
impl Table3D<T, X_SIZE, Y_SIZE> { pub fn new() -> Self }
```

## Type Parameters

- `T: Copy + Default`
- `const X_SIZE: usize`
- `const Y_SIZE: usize`

## Visibility

- `pub`

## Docstring

Creates a new, zeroed lookup table.

## Source
Lines 28–34 in `oxide-math/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-math/src/lib.md) |
