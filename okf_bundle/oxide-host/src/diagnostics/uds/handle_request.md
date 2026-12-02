---
okf_version: "0.2"
type: Function
title: handle_request
resource: oxide-host/src/diagnostics/uds.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/diagnostics/uds/handle_request
language: rust
---

# handle_request

## Signature

```rust
impl UdsServer { pub fn handle_request(&mut self, request: &[u8]) -> Vec<u8> }
```

## Visibility

- `pub`

## Source
Lines 21–34 in `oxide-host/src/diagnostics/uds.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [uds](/oxide-host/src/diagnostics/uds.md) |
