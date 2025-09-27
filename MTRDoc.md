# MTR Format (.mtr)

## Introduction

Each MTR file contains material parameters (as integers and floats) and include Look-Up Tables (LUTs) that could represent advanced material properties.  

## File Structure Overview

MTR files consist of:
1. **Main Header** - File identification and section offsets
2. **Compressed MTR Data** - Core material parameters
3. **LUT Sections** - Up to 3 compressed look-up tables with float arrays

**Note**: All compressed data use **L5 compression**.

## Main Header

| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | String | Magic `MTRC00\x00\x00` (8 bytes) |
| `0x08` | uShort | Offset to compressed MTR data |
| `0x0A` | uShort | First LUT section offset |
| `0x0C` | uShort | Padding/Reserved |
| `0x0E` | uShort | Padding/Reserved |
| `0x10` | uShort | Second LUT section offset |
| `0x12` | uShort | Third LUT section offset |
| `0x14` | uInt | Padding/Reserved |

**Total header size**: `0x18` (24 bytes)

## MTR Data Section

Located at the offset specified in the main header. This section is **L5 compressed**.

### Decompressed MTR Data Layout

| Offset | Type | Count | Description |
|--------|------|-------|-------------|
| `0x00` - `0x7F` | uInt | 32 | integer parameters |
| `0x80` - `0xE3` | float | 25 | float parameters |
| `0xE4` - `0xE7` | uInt | 1 | Unknown CRC32 |

**Total decompressed size**: `0xE8` (232 bytes)

### Material Parameters

- **Integer Parameters** (32 values): some values seem to control the effect of light on the material
- **Float Parameters** (25 values): the first three floats in the list are the R, G, and B channels.  
They can have a value of 0 or 1:
  - if 0, the channel is disabled on the material
  - if 1, the channel is enabled.
- **CRC32**: Unknown Hash

## LUT Sections

Each LUT section has its own header followed by compressed float data.

### LUT Header

| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | String | Magic `LUTC00\x00\x00` (8 bytes) |
| `0x08` | uShort | Padding/Reserved |
| `0x0A` | uShort | Offset to compressed LUT data (usually `0x10`) |
| `0x0C` | uInt | Padding/Reserved |

**LUT header size**: `0x10` (16 bytes)

### LUT Data

The compressed data contains a variable-length array of **float values**.

We don't yet know what LUT actually does, but we assume it's a Look-Up Table.