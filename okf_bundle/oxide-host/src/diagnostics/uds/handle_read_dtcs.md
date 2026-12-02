---
okf_version: "0.2"
type: Function
title: handle_read_dtcs
resource: oxide-host/src/diagnostics/uds.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/diagnostics/uds/handle_read_dtcs
language: rust
---

# handle_read_dtcs

## Signature

```rust
impl UdsServer { fn handle_read_dtcs(&self, _payload: &[u8]) -> Vec<u8> }
```

## Source
Lines 60–63 in `oxide-host/src/diagnostics/uds.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [uds](/oxide-host/src/diagnostics/uds.md) |
