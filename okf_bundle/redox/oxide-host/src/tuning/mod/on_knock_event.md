---
okf_version: "0.2"
type: Function
title: on_knock_event
resource: redox/oxide-host/src/tuning/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/tuning/mod/on_knock_event
language: rust
---

# on_knock_event

## Signature

```rust
impl KnockController { pub fn on_knock_event(&mut self, cylinder_id: usize, intensity: f32) }
```

## Visibility

- `pub`

## Source
Lines 65–71 in `redox/oxide-host/src/tuning/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [tuning](/redox/oxide-host/src/tuning/mod.md) |
