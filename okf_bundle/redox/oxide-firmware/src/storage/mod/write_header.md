---
okf_version: "0.2"
type: Function
title: write_header
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/write_header
language: rust
---

# write_header

## Signature

```rust
impl MockFlash { fn write_header(&mut self, offset: u32, header: &TableHeader) }
```

## Source
Lines 92–97 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
