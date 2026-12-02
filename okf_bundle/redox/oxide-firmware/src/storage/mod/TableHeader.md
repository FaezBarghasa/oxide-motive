---
okf_version: "0.2"
type: Class
title: TableHeader
description: "[repr(C, packed)]"
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/TableHeader
language: rust
---

# TableHeader

[repr(C, packed)]

## Signature

```rust
pub struct TableHeader
```

## Decorators

- `repr(C, packed)`

## Visibility

- `pub`

## Docstring

[repr(C, packed)]

## Methods

- `magic`
- `version`
- `size`
- `crc32`
- `is_active`
- `padding`

## Source
Lines 7–14 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
