---
okf_version: "0.2"
type: Function
title: timer_compare
description: "[task(binds = ENGINE_TIMER_IRQ, local = [timer])]"
resource: oxide-firmware/src/rtic_app.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-firmware/src/rtic_app/timer_compare
language: rust
---

# timer_compare

[task(binds = ENGINE_TIMER_IRQ, local = [timer])]

## Signature

```rust
fn timer_compare(mut cx: timer_compare::Context)
```

## Decorators

- `task(binds = ENGINE_TIMER_IRQ, local = [timer])`

## Docstring

[task(binds = ENGINE_TIMER_IRQ, local = [timer])]

## Source
Lines 67–69 in `oxide-firmware/src/rtic_app.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [rtic_app](/oxide-firmware/src/rtic_app.md) |
