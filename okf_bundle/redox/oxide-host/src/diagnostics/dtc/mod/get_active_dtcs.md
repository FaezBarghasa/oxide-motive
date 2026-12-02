---
okf_version: "0.2"
type: Function
title: get_active_dtcs
resource: redox/oxide-host/src/diagnostics/dtc/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/diagnostics/dtc/mod/get_active_dtcs
language: rust
---

# get_active_dtcs

## Signature

```rust
impl DtcManager<S> { pub fn get_active_dtcs(&self) -> &Vec<Dtc, 16> }
```

## Type Parameters

- `S: Storage`

## Visibility

- `pub`

## Source
Lines 61–63 in `redox/oxide-host/src/diagnostics/dtc/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [dtc](/redox/oxide-host/src/diagnostics/dtc/mod.md) |
