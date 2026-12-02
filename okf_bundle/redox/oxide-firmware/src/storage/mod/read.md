---
okf_version: "0.2"
type: Function
title: read
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/read
language: rust
---

# read

## Signature

```rust
impl MockFlash { fn read(&mut self, addr: u32, buf: &mut [u8]) -> Result<(), Self::Error> }
```

## Source
Lines 114–117 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
