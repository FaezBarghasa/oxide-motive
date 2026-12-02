---
okf_version: "0.2"
type: Function
title: receive_frame
resource: oxide-hal/src/mock.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/mock/receive_frame
language: rust
---

# receive_frame

## Signature

```rust
impl MockCanBus { fn receive_frame(&mut self, buffer: &mut CanFrame) -> Result<(), Self::Error> }
```

## Source
Lines 130–137 in `oxide-hal/src/mock.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [mock](/oxide-hal/src/mock.md) |
