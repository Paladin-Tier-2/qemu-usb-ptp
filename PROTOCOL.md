# PTP transport protocol v1

All multibyte integers are little-endian.

## PTPC: Device to frontend

12 bytes, transmitted upon connection.

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 4 | Magic: PTPC |
| 4 | 1 | Version: 1 |
| 5 | 1 | Reserved: 0 |
| 6 | 2 | Width (mm) |
| 8 | 2 | Height (mm) |
| 10 | 2 | Coordinate units per mm |

## PTP1: Frontend to device

36 bytes per frame.

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 4 | Magic: PTP1 |
| 4 | 1 | Version: 1 |
| 5 | 1 | Contact count (0–5) |
| 6 | 1 | Buttons: 0 |
| 7 | 1 | Flags: bit 0 indicates valid host scan time |
| 8 | 2 | Host scan time (100 microsecond units) |
| 10 | 25 | Five contact slots |
| 35 | 1 | Reserved: 0 |

## Contact slot

Each contact occupies five bytes.

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 1 | Confidence (bit 0), tip (bit 1), ID (bits 2–5) |
| 1 | 2 | X coordinate |
| 3 | 2 | Y coordinate |

Contact IDs must be unique within each frame.
Coordinates must remain within the advertised geometry.
Unused contact slots and reserved bits must be zero.

The device converts accepted frames into 30-byte HID input reports
and timestamps them on delivery to the guest.
