---
okf_version: "0.2"
type: Function
title: update
resource: oxide-control/src/smc.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/smc/update
language: rust
---

# update

## Signature

```rust
impl SlidingModeController { pub fn update(&mut self, error: f32, error_dot: f32) -> f32 }
```

## Visibility

- `pub`

## Source
Lines 13–17 in `oxide-control/src/smc.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [smc](/oxide-control/src/smc.md) |
