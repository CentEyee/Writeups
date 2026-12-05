## Incident

Two NAND chips were acquired twice after a sensor incident. The application journal and flash reads contain several plausible recordings.

## Objective

Trace **TAMPER_SENSOR_TRIPPED** to its committed snapshot and recover the exact MP4 bytes. Establish which candidate is authoritative from the supplied evidence.

## Submit

Submit flag{lowercase SHA-256 of the exact recovered MP4 bytes}. This is a downloadable challenge and does not require an instance.

# ENTROPY V2 — Snapshot Provenance Writeup

## Overview

The goal is to recover the exact MP4 recording committed for the `TAMPER_SENSOR_TRIPPED` transaction from a dual-chip NAND flash acquisition containing multiple competing UBIFS snapshots, simulated physical geometry, OOB metadata, aborted writes, and multi-pass read errors.

**Flag:**
```text
flag{5c944c04629929c80875bdb079d0b7c449fc2be31689dcfeeaefe070700acf83}
```

---

## 1. Evidence & Journal Triage

Extracting `ENTROPY_Player_v2.zip` produces 11 files in [ENTROPY_V2](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2):

- [README.txt](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/README.txt) & [acquisition.log](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/acquisition.log): Explain that two chips (`CE0`/`CE1`) with striped PEBs were each read twice (`read1` and `read2`), and both passes are needed for BCH correction.
- [device_datasheet.txt](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/device_datasheet.txt): Documents flash geometry, OOB layout, BCH parameters, EEPROM format, and UBI/UBIFS volume parameters.
- [controller_eeprom.bin](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/controller_eeprom.bin): 512-byte controller config (`ENTC` magic, CRC-32 `0x68e902b5` valid).
- [application_transactions.sqlite](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/application_transactions.sqlite): Application journal containing four committed transactions:

| `txid` | `checkpoint_id` | `event_code` | `recording_path` | `action` |
|---|---|---|---|---|
| 1 | `f50435ed4fdaae0b` | `ROUTINE_CAPTURE` | `/mnt/capture/cam0_capture.mp4` | `snapshot_persisted` |
| 2 | `b26b03919e78ade3` | `ROUTINE_CAPTURE` | `/mnt/capture/cam0_capture.mp4` | `snapshot_persisted` |
| **3** | **`59d65982ab8b5a84`** | **`TAMPER_SENSOR_TRIPPED`** | **`/mnt/capture/cam0_capture.mp4`** | **`snapshot_persisted`** |
| 4 | `final-purge` | `RETENTION_PURGE` | `/mnt/capture/cam0_capture.mp4` | `file_deleted` |

Thus, the target recording resides in the UBIFS snapshot whose `/var/lib/recorder/checkpoint.json` matches `59d65982ab8b5a84`.

---

## 2. Why the Vendor Utility Fails

Inspecting [recovery_utility.py](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/recovery_utility.py) reveals five deliberate flaws:

1. **Single-pass read (`read1` only):** When `bch.decode(...) < 0`, it silently falls back to raw uncorrected data instead of using `read2`.
2. **Incomplete bad-block check:** Only checks page 0's Bad Block Marker (BBM) rather than pages 0 & 1.
3. **Ignores OOB controller metadata:** Does not check `page_status` (`0xA5FF` = aborted partial write), `CRC-16/CCITT-FALSE`, `global_peb`, or `page_idx`.
4. **Ignores UBI header and data CRCs:** Does not verify EC `hdr_crc`, VID `hdr_crc`, or `copy_flag == 1` `data_crc`.
5. **Naive LEB deduplication:** Picks the highest `sqnum` per `(vol_id, lnum)`, which overwrites earlier snapshots with the final `RETENTION_PURGE` snapshot (where `cam0_capture.mp4` is deleted) as well as higher-`sqnum` corrupted/aborted PEBs.

---

## 3. Physical Geometry & Dual-Read BCH Correction

From [controller_eeprom.bin](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/controller_eeprom.bin) and [device_datasheet.txt](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/evidence/ENTROPY_V2/device_datasheet.txt):

- **Geometry:** 2 chips, 256 PEBs/chip (512 global PEBs), 64 pages/PEB, 2048B data + 64B OOB per page (2112B physical page, 135,168B raw PEB).
- **Interleaving (`PEB_ALTERNATING_STRIPE_1`):** `ce0_slot = 1`, `ce1_slot = 0` — even global PEBs come from `nand_chip1`, odd global PEBs from `nand_chip0`, at `local_peb = global_peb // 2`.
- **BCH specification:** Linux software BCH with $m = 13$, $t = 8$, primitive polynomial `0x201b`, 512B step size (4 steps/page), 13B parity/step at OOB offsets `10..61`, MSB-first bit ordering (`swap_bits=False`), and inverted parity using `ecc_mask = ef512e09ed939ac29779e524b5`.

We implemented the exact BCH encoder/decoder (Berlekamp-Massey + Chien search over $\mathrm{GF}(2^{13})$) in [bch_helper.c](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/bch_helper.c) and verified it against all three reference vectors in `device_datasheet.txt` (`0xFF * 512`, `0x00 * 512`, and `bytes(i & 0xff, 512)`).

Running BCH decoding across all 512 PEBs for both `read1` and `read2`:
- **8 factory bad blocks (`BBM = 0x0000`):** PEBs `46, 52, 91, 159, 357, 406, 420, 441`.
- **Good blocks:** 16 steps failed BCH ($>8$ bit errors) in `read1` alone (all 16 decoded cleanly in `read2`), and 16 steps failed in `read2` alone (all 16 decoded cleanly in `read1`). Zero steps failed in both passes, and whenever both passes decoded, they agreed bit-for-bit.

---

## 4. Filtering Invalid PEBs & Grouping Competing Snapshots

Validating OOB metadata (`CRC-16/CCITT-FALSE` over OOB `[0x02..0x07]`, `page_status`) and UBI headers (`UBI#` EC CRC-32, `UBI!` VID CRC-32, and `data_crc` when `copy_flag == 1`) identifies 5 invalid/decoy UBI PEBs:

- **3 aborted partial writes (`page_status = 0xA5FF`, `dcrc_ok = False`):**
  - PEB `10` (`lnum=14, sq=40136`, partial page `59`)
  - PEB `35` (`lnum=17, sq=40141`, partial page `57`)
  - PEB `108` (`lnum=12, sq=40135`, partial page `58`)
- **2 corrupted VID headers (`vid_crc` mismatch):**
  - PEB `33` (`lnum=18, sq=40200`)
  - PEB `273` (`lnum=15, sq=40198`)

The remaining **72 valid UBI PEBs** partition cleanly by `sqnum // 10000` into four independent, contiguous UBI volumes (each with 2 layout PEBs `vol_id = 0x7fffefff` plus contiguous `vol_id = 0` LEBs):

| Snapshot Group | `sqnum` Range | `vol_id=0` LEBs | `/var/lib/recorder/checkpoint.json` | `/mnt/capture/cam0_capture.mp4` |
|---|---|---|---|---|
| `10000` | `10000..10015` | `0..13` (14 LEBs) | `f50435ed4fdaae0b` (ordinal 1) | Present (154,337 B) |
| `20000` | `20000..20015` | `0..13` (14 LEBs) | `b26b03919e78ade3` (ordinal 2) | Present (154,337 B) |
| **`30000`** | **`30000..30015`** | **`0..13` (14 LEBs)** | **`59d65982ab8b5a84` (ordinal 3)** | **Present (154,337 B)** |
| `40000` | `40000..40023` | `0..21` (22 LEBs) | `final-purge` (ordinal 4) | Deleted |

All three recovered MP4s share the exact same `moov` metadata (`title=CAM-02 Session 002`, `comment=device=CAM-02;session=002;event=TAMPER_SENSOR_TRIPPED;ts=2026-11-28T14:33:10Z`) and size (`154337` bytes), making checkpoint correlation essential.

---

## 5. UBIFS Extraction & Sparse Block Handling

Stripping the 4096-byte UBI header region (`data_offset = 4096`) from each PEB in group `30000` produces [rootfs_snap_3.ubifs](file:///home/centeye/.gemini/antigravity/brain/8acf8da0-e01f-464d-9e1e-15d30b0918fa/scratch/snaps/rootfs_snap_3.ubifs) (14 LEBs × 126,976 B).

Parsing the UBIFS B+ tree from the valid master node (`UBIFS_MST_NODE` in LEB 1/2, `root=(13, 1280, 168)`) and verifying every node's CRC-32 (`magic = 0x06101831`, raw deflate `zlib` decompression with `wbits=-15`):
- `/var/lib/recorder/checkpoint.json` (`inum=68`, `size=61`):
  ```json
  {"checkpoint_id": "59d65982ab8b5a84", "snapshot_ordinal": 3}
  ```
- `/mnt/capture/cam0_capture.mp4` (`inum=71`, `size=154337`):
  - At 4096 bytes per UBIFS data block, 154,337 bytes span 38 blocks (`0..37`).
  - Only blocks `0..36` appear as `UBIFS_DATA_NODE` entries. Block `37` (`151552..154336`) falls inside the trailing `free` box (`offset=149554, size=4783`) and consists entirely of `0x00` bytes, so `mkfs.ubifs` omitted it as a **sparse hole**.
  - Zero-filling the omitted block up to `inode.size` (`154337` bytes) reconstructs the exact MP4 box layout:
    - `ftyp` @ `0` (32 B)
    - `moov` @ `32` (2,773 B)
    - `free` @ `2805` (8 B)
    - `mdat` @ `2813` (146,741 B)
    - `free` @ `149554` (4,783 B)
    - Total: $32 + 2773 + 8 + 146741 + 4783 = 154337$ bytes.

---


```text
flag{5c944c04629929c80875bdb079d0b7c449fc2be31689dcfeeaefe070700acf83}
```