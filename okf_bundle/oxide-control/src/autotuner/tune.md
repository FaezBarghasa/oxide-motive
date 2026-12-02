---
okf_version: "0.2"
type: Function
title: tune
resource: oxide-control/src/autotuner.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-control"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-control/src/autotuner/tune
language: rust
---

# tune

## Signature

```rust
impl UpRelayAutotuner { pub fn tune(&mut self, input: f32, time: f32) -> (bool, f32) }
```

## Visibility

- `pub`

## Source
Lines 69–128 in `oxide-control/src/autotuner.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [autotuner](/oxide-control/src/autotuner.md) |
