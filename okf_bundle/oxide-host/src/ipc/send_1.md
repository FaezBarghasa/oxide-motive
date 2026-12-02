---
okf_version: "0.2"
type: Function
title: send
resource: oxide-host/src/ipc.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/ipc/send_1
language: rust
---

# send

## Signature

```rust
fn send(&self, msg: &T) -> Result<(), postcard::Error>
```

## Source
Lines 20–26 in `oxide-host/src/ipc.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ipc](/oxide-host/src/ipc.md) |
