---
okf_version: "0.2"
type: Function
title: get_limit_cycle_data
description: Exposes the current limit cycle data for telemetry streaming
resource: oxide-control/src/autotuner.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/autotuner/get_limit_cycle_data
language: rust
---

# get_limit_cycle_data

Exposes the current limit cycle data for telemetry streaming

## Signature

```rust
impl UpRelayAutotuner { pub fn get_limit_cycle_data(&self) -> LimitCycleData }
```

## Visibility

- `pub`

## Docstring

Exposes the current limit cycle data for telemetry streaming

## Source
Lines 60–67 in `oxide-control/src/autotuner.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [autotuner](/oxide-control/src/autotuner.md) |
