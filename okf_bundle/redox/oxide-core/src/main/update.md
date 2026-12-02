---
okf_version: "0.2"
type: Function
title: update
resource: redox/oxide-core/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-core"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-core/src/main/update
language: rust
---

# update

## Signature

```rust
impl StateMachine { pub fn update(
        &mut self,
        rpm: u32,
        tps: f32,
        coolant_temp: f32,
        _oil_pressure: f32,
        host_link_alive: bool,
    ) }
```

## Visibility

- `pub`

## Source
Lines 27–84 in `redox/oxide-core/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/redox/oxide-core/src/main.md) |
