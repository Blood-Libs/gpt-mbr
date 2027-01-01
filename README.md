# `gpt_mbr` — Pure Blood Zero-Alloc UEFI GPT & Legacy/Protective/Hybrid MBR Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/gpt-mbr/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/gpt-mbr/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/gpt-mbr@v0.1.0 --name gpt_mbr`
> **Docs & Benchmarks:** [blood-libs.github.io/gpt-mbr/](https://blood-libs.github.io/gpt-mbr/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.016 ms | 0.190 ms | **Blood 11.83× faster** |
| WASM32 `Oz` gz | 9.0 KiB | 11.7 KiB | -23% |
| Native ELF / RSS | 160.6 KiB / 1884 KiB | 306.7 KiB / 2200 KiB | -48% ELF |
| LLVM Tests | 30/30 passed (0.70s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for **UEFI Specification v2.10 Chapter 5 GUID
Partition Tables (GPT)** and **Legacy, Protective, and Hybrid Master Boot Records (MBR)**
written in pure **Blood `v0.0.26`**, inspired by [`google/gpt-disk-rs`](https://github.com/google/gpt-disk-rs)
(`gpt_disk_types 0.16.1`, `gpt_disk_io 0.17.0`, `uguid 2.2.1`).

Supported standards & features:

- **UEFI Mixed-Endian GUID (`guid.blood`):**
  - 16-byte `@derive(Copy, Eq, Show)` `Guid` in UEFI mixed-endian wire layout (`u32` LE, `u16` LE,
    `u16` LE, `[u8; 8]` BE) with zero-allocation RFC 4122 canonical parsing (`parse_bytes`, `parse`)
    and formatting (`format_into`, `to_ascii_lower`, `to_str`), RFC 4122 v4 constructor
    (`from_random_bytes`), and `version()` / `variant()` inspection.
  - All **22 well-known Partition Type GUID constants**: `UNUSED`, `EFI_SYSTEM`, `LEGACY_MBR`,
    `BIOS_BOOT`, `MICROSOFT_RESERVED`, `MICROSOFT_BASIC_DATA`, `MICROSOFT_LDM_METADATA`,
    `MICROSOFT_LDM_DATA`, `WINDOWS_RECOVERY`, `LINUX_FILESYSTEM`, `LINUX_SWAP`, `LINUX_LVM`,
    `LINUX_RAID`, `LINUX_HOME`, `LINUX_ROOT_X86_64`, `LINUX_ROOT_ARM64`, `APPLE_HFS_PLUS`,
    `APPLE_APFS`, `FREEBSD_UFS`, `FREEBSD_ZFS`, `CHROMEOS_KERNEL`, and `CHROMEOS_ROOTFS`, plus
    `known_partition_type_name`.
- **Legacy, Protective & Hybrid MBR (`mbr.blood`):**
  - Complete 512-byte MBR codec (`bootstrap_code[440]`, `disk_signature`, `copy_protected`,
    4 `MbrPartitionRecord`s with OS type constants `0xEE`, `0xEF`, `0x07`, `0x0C`, `0x83`,
    `0x05`/`0x0F`, etc., and `0x55 0xAA` boot signature).
  - `DiskGeometry` & `Chs` (`from_lba`, `to_lba`, overflow saturation, `validate_geometry`),
    `is_protective_mbr()`, `is_hybrid_mbr()`, `kind()`, non-overlap validation
    (`validate_partitions`), and zero-allocation `write_mbr_into` / `write_mbr_block_into`.
- **UEFI GPT Header, Partition Array & `GptDiskView` (`gpt.blood`):**
  - Full **`512 B` and `4096 B` (4Kn)** logical sector support (plus `parse_auto` sector-size
    auto-detection).
  - Primary GPT (LBA 1) **and** Backup/Alternate GPT (last LBA) with IEEE CRC-32 verification
    over `header_size >= 92` bytes (with `header_crc32` zeroed) and over the full Partition Entry
    Array (`size_of_partition_entry >= 128`, power of 2), Primary <-> Backup cross-validation,
    and **automatic Primary -> Backup fallback** when the Primary GPT is corrupted.
  - Zero-allocation structural validation: usable LBA bounds (`starting_lba <= ending_lba` inside
    `[first_usable_lba, last_usable_lba]`), pairwise non-overlap of active partitions, and
    `unique_guid` uniqueness.
  - `GptAttributes` (`REQUIRED_PARTITION`, `NO_BLOCK_IO_PROTOCOL`, `LEGACY_BIOS_BOOTABLE`, and
    type-specific bits `48..63`) and zero-alloc NUL-terminated UTF-16LE <-> UTF-8 partition labels
    (BMP + surrogate pairs, plus strict and lossy U+FFFD decoders).
  - Zero-copy `GptDiskView`, `GptPartitionEntryView`, `GptPartitionIter`, and `partition_data_slice`.
- **Canonical Writers (`writer.blood`):**
  - `SliceGptWriter`: **100% zero-allocation** (`@budget(max_heap_allocs: 0)`) writer operating
    directly on a caller-supplied mutable byte slice.
  - `GptDiskWriter`: ergonomic builder producing complete `Vec<u8>` disk images (Protective or
    custom MBR + Primary GPT + Primary Entry Array + Backup Entry Array + Backup GPT with all
    IEEE CRC-32 checksums calculated automatically) — byte-for-byte compatible with `sgdisk` and
    upstream `gpt_disk_types` / `gpt_disk_io`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation reads & writes:** `GptDiskView`, `GptPartitionIter`,
  `MasterBootRecordView`, `Guid`, `crc32_slicing4`, and `SliceGptWriter` all perform **0 heap
  allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests and across the full
  275.09 KiB 12-disk benchmark stream in the Blood BIR VM.
- **Overflow-safe & fuzz-hardened:** Checked `u64` arithmetic, strict bounds validation, and
  `std.Tape` property & fuzz tests guarantee zero traps on arbitrary or corrupted disk images.

## Installation

Add `gpt_mbr` to your `package.blood`:

```blood
Package {
    name: "my_disk_tool"
    src: "."
    deps: [
        Dep { name: "gpt_mbr", git: "https://github.com/Blood-Libs/gpt-mbr", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc GPT & Protective MBR Inspection

```blood
// Strict verification (Protective MBR + Primary & Backup GPT + CRC-32 + non-overlap + unique GUIDs)
let view: gpt_mbr.GptDiskView = gpt_mbr.GptDiskView.parse_strict(disk_bytes, gpt_mbr.BlockSize.bs_512())?
let _ = (view.mbr.is_protective_mbr(), view.has_valid_backup(), view.header.disk_guid.to_str())

// Stream all active partitions with 0 heap allocations
let it: gpt_mbr.GptPartitionIter = view.partitions()
let name_buf: [u8; 144] = [0u8; 144]
loop {
    let .Some(part) = it.next() else { break }
    let nlen: u64 = part.name_utf8_into(mut name_buf)?
    let _ = (part.index, part.starting_lba, part.ending_lba, part.attributes.raw(), nlen)
}

// Or parse with automatic Primary -> Backup fallback & 512 B / 4096 B auto-detection
let recovered: gpt_mbr.GptDiskView = gpt_mbr.GptDiskView.parse_auto(disk_bytes)?
let _ = recovered.is_backup_fallback()
```

### Writing a Canonical GPT + Protective MBR Disk Image

```blood
let disk_guid: gpt_mbr.Guid = gpt_mbr.Guid.parse("57a7feb6-8cd5-4922-b7bd-c78b0914e870")?
let cfg: gpt_mbr.GptDiskConfig = gpt_mbr.GptDiskConfig.new(gpt_mbr.BlockSize.bs_512(), 8192u64, disk_guid)

let w: gpt_mbr.GptDiskWriter = gpt_mbr.GptDiskWriter.new(cfg)?
let _ = w.add_partition(
    gpt_mbr.EFI_SYSTEM,
    gpt_mbr.Guid.parse("37c75ffd-8932-467a-9c56-8cf1f0456b12")?,
    2048u64,
    4096u64,
    gpt_mbr.GptAttributes.empty().with_required_partition(true),
    "EFI System",
)?
let disk_image: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `GptError`, UEFI constants, `BlockSize`, `LbaRange`, checked `u64` math, compile-time slicing-by-4 IEEE CRC-32 (`CRC32_SLICING4`), and zero-alloc UTF-16LE <-> UTF-8 codecs |
| `guid.blood` | Mixed-endian UEFI `Guid`, zero-alloc RFC 4122 parser/formatter, v4 constructor, and 22 well-known Partition Type GUID constants + lookup |
| `mbr.blood` | `DiskGeometry`, `Chs`, `MbrPartitionRecord`, `MbrKind`, `MasterBootRecordView`, `MasterBootRecord`, Protective/Hybrid detection, and zero-alloc `write_mbr_into` / `write_mbr_block_into` |
| `gpt.blood` | `GptAttributes`, `GptHeader`, `GptPartitionEntry`, zero-copy `GptPartitionEntryView`, `GptPartitionIter`, and `GptDiskView` (512 B & 4096 B, Primary + Backup cross-validation, fallback, structural checks) |
| `writer.blood` | `GptDiskConfig`, zero-allocation `SliceGptWriter`, and owned `GptDiskWriter` emitting canonical Protective MBR + Primary/Backup GPT images |
| `gpt_mbr_tests.blood` | 23 unit, upstream `sgdisk` golden CRC-32, round-trip, fallback, UTF-16LE, and corruption/error tests |
| `property_tests.blood` | 7 tests: 4 `@budget(max_heap_allocs: 0)` proofs, 2 `std.Tape` property round-trip suites, and 1 zero-trap fuzz suite |

## Feature Parity vs Upstream (`google/gpt-disk-rs`)

| Feature | Status | Notes |
|---|---|---|
| UEFI Mixed-Endian `Guid` (`uguid 2.2.1`) | Full | Wire layout, RFC 4122 parse/format, v4 constructor, version/variant |
| Well-Known Partition Type GUIDs | Beyond upstream | 22 standard GUIDs (upstream `gpt_disk_types 0.16.1` defines 6) + name lookup |
| Legacy, Protective & Hybrid MBR + CHS/LBA | Beyond upstream | Full `is_protective_mbr()`, `is_hybrid_mbr()`, `Chs.to_lba`, `validate_geometry`, `validate_partitions` |
| Primary + Backup GPT Header & Array (`512 B` & `4096 B`) | Beyond upstream | Extended `header_size > 92`, automatic Primary -> Backup fallback, Primary <-> Backup cross-validation, `parse_auto` |
| IEEE CRC-32 Header & Partition Array Verification | Full | Verified bit-identical to `sgdisk` & `gpt_disk_types` (`0xa4877843`, `0xdbeb4c13`, `0x9206adff`) |
| UTF-16LE Partition Labels | Beyond upstream | Supports full UTF-16LE surrogate pairs (emoji) + strict & lossy decoders (upstream is BMP UCS-2 only) |
| Structural Partition Validation | Beyond upstream | Zero-alloc usable-range, pairwise overlap, and `unique_guid` uniqueness verification |
| Zero-Alloc & Owned Canonical Disk Writers | Full | `SliceGptWriter` (`@budget(max_heap_allocs: 0)`) + `GptDiskWriter` |
| OS File `std::fs::File` `BlockIo` Adapter | Out of scope (by design) | Pure `caps: []` zero-I/O codec over `[u8]` slices; callers pass disk buffers or memory-mapped slices |

## Known Limitations

- **In-memory slice model:** `GptDiskView` and `SliceGptWriter` operate directly on `[u8]`
  buffers to remain `caps: []`, `0 unsafe`, and freestanding `wasm32-unknown-unknown` compatible.
  For multi-terabyte block devices where only LBA 0, LBA 1, the partition arrays, and the last LBA
  are read, callers can use `MasterBootRecordView.parse`, `GptHeader.parse_block`,
  `calculate_header_block_crc32`, and `GptPartitionEntry.parse` directly on individual sector buffers.
- **Extended BIOS Boot Record (EBR) chaining:** Extended MBR partition types (`0x05`, `0x0F`) are
  recognized via `is_extended()`, while recursive EBR linked-list walking is not performed.
- **Maximum entry count safety cap:** `MAX_PARTITION_ENTRIES` is capped at `65,536` entries
  (8 MiB array at 128 B/entry) to prevent quadratic validation DoS on hostile inputs.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bytemuck` 1.4 + `gpt_disk_io` 0.17.0 + `gpt_disk_types` 0.16.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`13543188827677579610`), ABBA interleaving, and `5×` liveness gates. Full harness and all 206 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 205-gpt-mbr Benchmark Workload (UEFI v2.10 GPT & Protective/Legacy MBR)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.016 ms/call | 0.190 ms/call | **Blood 11.83× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1884 KiB | 2200 KiB | -14% |
| **Native ELF binary** (stripped release) | 160.6 KiB | 306.7 KiB | -48% |
| **Release build time** (cold) | 1.9s | 5.7s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.073 ms/call | 0.225 ms/call | **Blood 3.08× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 16.4 KiB / **9.8 KiB** | 26.9 KiB / 11.6 KiB | -15% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.9 KiB / **9.0 KiB** | 23.1 KiB / 11.7 KiB | -23% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (0.70s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 11.83× faster natively** (`0.016 ms` vs `0.190 ms`) and **Blood is 3.08× faster in WASM32** (-23% `Oz` gz), with `0 unsafe`, `caps: []`, -48% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the Apache License, Version 2.0 (`LICENSE`). See `NOTICE.md` for upstream
attributions.
