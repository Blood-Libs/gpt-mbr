# NOTICE

`gpt_mbr` (`Blood-Libs/gpt-mbr`) is an independent, clean-room pure Blood implementation of
the UEFI GUID Partition Table (GPT) and Legacy/Protective/Hybrid Master Boot Record (MBR)
binary codec, featuring zero-allocation views, IEEE CRC-32 verification, automatic
Primary->Backup fallback, and canonical zero-allocation/owned disk writers.

## Upstream Reference Studied

- **Project:** `google/gpt-disk-rs` (crates `gpt_disk_types 0.16.1`, `gpt_disk_io 0.17.0` /
  `0.16.1`, and `uguid 2.2.1`)
  - **Repository:** <https://github.com/google/gpt-disk-rs>
  - **Commit studied:** `8b61bc5` (`main` HEAD)
  - **Original Copyright:** Copyright 2022 Google LLC
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **UEFI Specification v2.10, Chapter 5 (GUID Partition Table Disk Layout) & Appendix A
  (GUID and Time Formats):**
  - Mixed-endian 128-bit `Guid` representation (`u32` LE, `u16` LE, `u16` LE, `[u8; 8]` BE)
    with RFC 4122 canonical string parsing and formatting (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`),
    plus 22 well-known Partition Type GUID constants (UEFI Table 5-7, Microsoft, Linux /
    Discoverable Partitions Specification, Apple, FreeBSD, ChromeOS).
  - Section 5.2 Legacy, Protective (`0xEE`), and Hybrid Master Boot Records (512-byte layout,
    4 `MbrPartitionRecord`s, CHS/LBA geometry conversion & validation, `0x55 0xAA` signature).
  - Section 5.3 Primary (LBA 1) and Backup/Alternate (last LBA) GPT Headers for `512 B` and
    `4096 B` logical sectors, IEEE CRC-32 (`0xEDB88320`) verification over `header_size >= 92`
    bytes and over the full Partition Entry Array (`size_of_partition_entry >= 128`, power of 2),
    Primary <-> Backup cross-validation, automatic Primary -> Backup fallback, `GptAttributes`,
    NUL-terminated UTF-16LE partition names (BMP + surrogate pairs), and structural validation
    (usable range bounds, non-overlapping partitions, unique `unique_guid`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
