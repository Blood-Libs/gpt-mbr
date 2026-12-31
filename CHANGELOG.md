# Changelog

All notable changes to `gpt_mbr` (`Blood-Libs/gpt-mbr`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Block Geometry, IEEE CRC-32 & UTF-16LE Codecs (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `GptError` covering GUID parsing, MBR signatures,
    GPT header fields, header & array CRC-32 mismatches, Primary/Backup divergence, partition
    overlaps, duplicate `unique_guid`s, UTF-16LE/UTF-8 names, and writer constraints.
  - `BlockSize` (`bs_512`, `bs_4096`, arbitrary `>= 512`), `LbaRange` with overflow-safe block
    and byte math, and little-endian readers/writers.
  - Pure-Blood compile-time slicing-by-4 IEEE CRC-32 (`crc32_slicing4`, `crc32_slicing4_update`,
    4 KiB lookup table) plus target-aware `crc32_ieee` (slicing-by-4 on `wasm32`, hardware-accelerated
    `std.hash.crc32_from` on native targets).
  - Zero-allocation NUL-terminated UTF-16LE <-> UTF-8 codecs (`utf16le_nul_to_utf8_into`,
    `utf16le_nul_to_utf8_lossy_into`, `utf8_to_utf16le_into`) supporting BMP and surrogate pairs.
- **UEFI Mixed-Endian GUID & Partition Types (`guid.blood`):**
  - `@derive(Copy, Eq, Show)` 16-byte `Guid` with `from_bytes`, `from_slice`, `from_fields`,
    `from_random_bytes` (RFC 4122 v4), `parse`, `parse_bytes`, `format_into`, `to_ascii_lower`,
    `to_str`, `version`, and `variant`.
  - All 22 well-known Partition Type GUID constants (`UNUSED`, `EFI_SYSTEM`, `LEGACY_MBR`,
    `BIOS_BOOT`, `MICROSOFT_RESERVED`, `MICROSOFT_BASIC_DATA`, `MICROSOFT_LDM_METADATA`,
    `MICROSOFT_LDM_DATA`, `WINDOWS_RECOVERY`, `LINUX_FILESYSTEM`, `LINUX_SWAP`, `LINUX_LVM`,
    `LINUX_RAID`, `LINUX_HOME`, `LINUX_ROOT_X86_64`, `LINUX_ROOT_ARM64`, `APPLE_HFS_PLUS`,
    `APPLE_APFS`, `FREEBSD_UFS`, `FREEBSD_ZFS`, `CHROMEOS_KERNEL`, `CHROMEOS_ROOTFS`) plus
    `known_partition_type_name`.
- **Legacy, Protective & Hybrid MBR Codec (`mbr.blood`):**
  - `DiskGeometry`, `Chs` (`from_lba`, `to_lba`, saturation), `MbrPartitionRecord`, `MbrKind`,
    zero-allocation `MasterBootRecordView` (`is_protective_mbr`, `is_hybrid_mbr`,
    `validate_partitions`), owned `MasterBootRecord` (`protective`), and zero-allocation
    `write_mbr_into` / `write_mbr_block_into`.
- **UEFI GPT Header, Partition Array & Zero-Alloc Disk View (`gpt.blood`):**
  - `GptAttributes`, `GptHeader` (92B+ header CRC-32 verification), `GptPartitionEntry`,
    zero-copy `GptPartitionEntryView`, `GptPartitionIter`, and `GptDiskView` (`parse`,
    `parse_strict`, `parse_auto`, `parse_with`) with 512 B & 4096 B sector support,
    Primary <-> Backup cross-validation, automatic Primary -> Backup fallback, and zero-alloc
    usable-range / non-overlap / `unique_guid` validation.
- **Canonical GPT + Protective MBR Writers (`writer.blood`):**
  - `GptDiskConfig`, 100% zero-allocation `SliceGptWriter` (`@budget(max_heap_allocs: 0)`),
    and owned `GptDiskWriter` emitting complete Protective MBR + Primary GPT + Primary Entry
    Array + Backup Entry Array + Backup GPT images with automatic IEEE CRC-32 calculation.
- **Verification Suite (`gpt_mbr_tests.blood`, `property_tests.blood`):**
  - 30 tests covering CRC-32 parity, mixed-endian GUIDs, all 22 Partition Type GUIDs, CHS/LBA,
    Legacy/Protective/Hybrid MBR, upstream `sgdisk` golden CRC-32 parity (`0xa4877843`,
    `0xdbeb4c13`, `0x9206adff`), 512 B & 4096 B round-trips, extended `header_size` & 256 B
    entries, corruption & Primary->Backup fallback, overlap & duplicate GUID detection, UTF-16LE
    ASCII/accents/CJK/emoji surrogates, 4 `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    property tests, and zero-trap fuzzing.
