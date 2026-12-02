---
okf_version: "0.2"
type: Function
title: recv
resource: oxide-host/src/ipc.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/ipc/recv
language: rust
---

# recv

## Signature

```rust
impl LocalSocketIpc { fn recv(&self) -> Result<T, postcard::Error> }
```

## Type Parameters

- `T: Serialize + DeserializeOwned`

## Source
Lines 28–37 in `oxide-host/src/ipc.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [ipc](/oxide-host/src/ipc.md) |
