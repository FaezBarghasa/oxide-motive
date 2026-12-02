---
okf_version: "0.2"
type: Function
title: update
resource: redox/oxide-host/src/diagnostics/dtc/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/diagnostics/dtc/mod/update
language: rust
---

# update

## Signature

```rust
impl DtcManager<S> { pub fn update(&mut self, faults: &[(u16, bool)]) }
```

## Type Parameters

- `S: Storage`

## Visibility

- `pub`

## Source
Lines 32–59 in `redox/oxide-host/src/diagnostics/dtc/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [dtc](/redox/oxide-host/src/diagnostics/dtc/mod.md) |
