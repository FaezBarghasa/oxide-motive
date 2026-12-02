---
okf_version: "0.2"
type: Function
title: get_tunings
description: Calculates PID gains using Tyreus-Luyben rules
resource: oxide-control/src/autotuner.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/autotuner/get_tunings
language: rust
---

# get_tunings

Calculates PID gains using Tyreus-Luyben rules

## Signature

```rust
impl UpRelayAutotuner { pub fn get_tunings(&self) -> Option<(f32, f32, f32)> }
```

## Visibility

- `pub`

## Docstring

Calculates PID gains using Tyreus-Luyben rules

## Source
Lines 142–164 in `oxide-control/src/autotuner.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [autotuner](/oxide-control/src/autotuner.md) |
