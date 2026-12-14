# USB Communication Report — RNR ECO MOTION 2.0 (USB HID motion card)

**English** · [Türkçe](README.tr.md)

> **Unofficial.** This document is not affiliated with the card manufacturer. It was prepared by observing the card’s USB traffic with **Device Monitoring Studio** while running it with **Mach3**, for interoperability purposes.

> **Statement of sources.** Everything in this report comes from observing the card’s USB traffic and interpreting the results of tests run with Mach3. No confidential information, documents, source code or software files belonging to the company that makes the card were used or are shared here.

> **Research purpose.** The purpose of this work is to understand the card’s USB HID communication and use the findings to develop independent CNC control software that can interoperate with the hardware. The analysis is intended to support compatibility and software development, not to reproduce or redistribute the manufacturer’s software.

![RNR ECO MOTION 2.0 CNC controller board](images/card.jpg)

## 1. Device identification (USB descriptors)

| Field                        | Value                                                |
| ---------------------------- | ---------------------------------------------------- |
| USB                          | 2.0, Full Speed                                      |
| VID / PID                    | `0xA720` / `0xF803`                                  |
| Manufacturer                 | RobotAndRobot.com                                    |
| Product                      | RNR ECO MOTION 2.0                                   |
| Product version              | 3.0                                                  |
| Serial number                | `816FAD79CE5`                                        |
| Device class                 | 0x00 (defined at interface level)                    |
| Interface                    | 1 interface, HID (class 3), 2 endpoints; bcdHID 1.10 |
| Control pipe max size        | 64 B                                                 |
| Power                        | MaxPower 100 mA (0x32)                               |
| HID report descriptor length | 56 B                                                 |
| Usage Page                   | `0xFF00` (Vendor Specific)                           |

The same serial number was observed on every card examined.

### HID report structure

| Report | Direction          | Size        | Length on the wire |
| ------ | ------------------ | ----------- | ------------------ |
| 1      | Card → PC (Input)  | 24 × 16 bit | 1 + 48 = 49 bytes  |
| 2      | PC → Card (Output) | 4 × 16 bit  | 1 + 8 = 9 bytes    |
| 3      | PC → Card (Output) | 13 × 16 bit | 1 + 26 = 27 bytes  |

The logical range is a signed 16-bit value (−32768…32767); the analysis tool displays the lower bound unsigned.

## 2. How to read this

![legend](svg/en/legend.svg)

- Numbers in the boxes are **decimal byte values (0–255)**. Boxes with letters are variable bytes (0–255).
- The small number above a box is the **byte index** (0 = report ID).
- Multi-byte fields are **little-endian** signed int32 (low byte first).
- **B** header flag: normally 0, 64 (0x40) while Mach3 is in limit-override mode.
- **SS** is a 16-bit packet sequence; it increments by 1 per packet and is 0 in the RESET packet.
- The unused tail of a packet is zero-padded up to the output report length the device reports.

## 3. Card → PC · Report 1 (input, 1 + 48 bytes)

### Input report (Report 1)

Sent continuously by the card. Position and probe fields are int32 little-endian. Box indices include the report ID (0 = ID). Byte 41 = output states (4 bits), byte 42 = input states (4 bits).

![r1](svg/en/r1.svg)

The table below shows 0–15 examples of the 4-bit output and input values (🟥/🟦 = bit 1, ⬜ = bit 0):

| Value | Binary | Byte 41 · outputs (bit3…bit0) | Byte 42 · inputs (bit3…bit0) |
| ----- | ------ | ----------------------------- | ---------------------------- |
| 0     | 0000   | ⬜⬜⬜⬜                          | ⬜⬜⬜⬜                         |
| 1     | 0001   | ⬜⬜⬜🟥                          | ⬜⬜⬜🟦                         |
| 2     | 0010   | ⬜⬜🟥⬜                          | ⬜⬜🟦⬜                         |
| 3     | 0011   | ⬜⬜🟥🟥                          | ⬜⬜🟦🟦                         |
| 4     | 0100   | ⬜🟥⬜⬜                          | ⬜🟦⬜⬜                         |
| 5     | 0101   | ⬜🟥⬜🟥                          | ⬜🟦⬜🟦                         |
| 6     | 0110   | ⬜🟥🟥⬜                          | ⬜🟦🟦⬜                         |
| 7     | 0111   | ⬜🟥🟥🟥                          | ⬜🟦🟦🟦                         |
| 8     | 1000   | 🟥⬜⬜⬜                          | 🟦⬜⬜⬜                         |
| 9     | 1001   | 🟥⬜⬜🟥                          | 🟦⬜⬜🟦                         |
| 10    | 1010   | 🟥⬜🟥⬜                          | 🟦⬜🟦⬜                         |
| 11    | 1011   | 🟥⬜🟥🟥                          | 🟦⬜🟦🟦                         |
| 12    | 1100   | 🟥🟥⬜⬜                          | 🟦🟦⬜⬜                         |
| 13    | 1101   | 🟥🟥⬜🟥                          | 🟦🟦⬜🟦                         |
| 14    | 1110   | 🟥🟥🟥⬜                          | 🟦🟦🟦⬜                         |
| 15    | 1111   | 🟥🟥🟥🟥                          | 🟦🟦🟦🟦                         |

Reading it in Pascal (Delphi-compatible; the 49-byte Report 1 from `ReadFile`, `buf[0]` = 1):

```pascal
function Int32At(i: Integer): LongInt;   // little-endian
begin
  Result := LongInt(DWORD(buf[i]) or (DWORD(buf[i+1]) shl 8) or
            (DWORD(buf[i+2]) shl 16) or (DWORD(buf[i+3]) shl 24));
end;

X := Int32At(9);  Y := Int32At(17);  Z := Int32At(25);  A := Int32At(33);
Outputs := buf[41] and $0F;   // 4 bits
Inputs  := buf[42] and $0F;   // 4 bits
```

## 4. PC → Card · Report 2 (9 bytes, commands)

The code snippets below use these helpers (Pascal, Delphi-compatible):

```pascal
function HidWrite(h: THandle; buf: Pointer; n: DWORD; written: PDWORD; ov: Pointer): BOOL;
  stdcall; external 'kernel32.dll' name 'WriteFile';

var
  H: THandle;        // HID device opened with CreateFile
  OutLen: Integer;   // output report length (27)
  Seq: Word;         // packet sequence

procedure Send(const p: array of Byte);          // rest is zero-padded
var buf: array[0..63] of Byte; n: DWORD;
begin
  FillChar(buf, SizeOf(buf), 0);
  Move(p[0], buf[0], Length(p));
  HidWrite(H, @buf[0], OutLen, @n, nil);
end;

procedure PutL(var p: array of Byte; at: Integer; v: LongInt);   // int32 little-endian
begin
  p[at] := Byte(v and $FF);              p[at + 1] := Byte((v shr 8) and $FF);
  p[at + 2] := Byte((v shr 16) and $FF); p[at + 3] := Byte((v shr 24) and $FF);
end;

function NextSeq: Word;
begin
  Inc(Seq); Result := Seq;
end;

procedure Cmd2(cmd, k: Byte; s: Word);           // Report 2: 2 cmd B SS SS K 0 0 0 (B = 0)
var p: array[0..8] of Byte;
begin
  FillChar(p, SizeOf(p), 0);
  p[0] := 2; p[1] := cmd;
  p[3] := Byte(s and $FF); p[4] := Byte(s shr 8);
  p[5] := k;
  Send(p);
end;
```

### Command 7 · CONNECT_A (RESET)

Start of connection. Sequence is always 0; the counter restarts here.

![r2_07](svg/en/r2_07.svg)

Sending:

```pascal
Seq := 0;  Cmd2(7, 0, 0);            // sequence is always 0
```

### Command 2 · CONNECT_B

Sent right after RESET.

![r2_02](svg/en/r2_02.svg)

Sending:

```pascal
Cmd2(2, 0, NextSeq);
```

### Command 3 · IDLE

Sent every 20 ms as keep-alive. K = output pin bits (low 4 bits, 0–15).

![r2_03](svg/en/r2_03.svg)

Sending:

```pascal
Cmd2(3, OutBits, NextSeq);        // OutBits = output bits 0..15
```

### Command 6 · DONE

End of G-code and end of jog. Repeated every 100 ms until the card lamp reads 1 (max 10 tries).

![r2_06](svg/en/r2_06.svg)

Sending:

```pascal
Cmd2(6, OutBits, NextSeq);
```

### Command 10 · RUN (G-code / jog start)

Sent once before motion slices.

![r2_10](svg/en/r2_10.svg)

Sending:

```pascal
Cmd2(10, 0, NextSeq);
```

### Command 10 · RUN (pull-off)

During pull-off after homing: E = axis (0=X, 1=Y, 2=Z, 3=A).

![r2_10b](svg/en/r2_10b.svg)

Sending:

```pascal
Cmd2(10, Axis, NextSeq);      // Axis: 0=X 1=Y 2=Z 3=A
```

### Command 13 · HOME

Card moves until its home input trips. E = axis, S = slave flag (0 or 3).

![r2_13](svg/en/r2_13.svg)

Sending:

```pascal
var p: array[0..8] of Byte; s: Word;
...
FillChar(p, SizeOf(p), 0);
p[0] := 2;  p[1] := 13;
s := NextSeq;  p[3] := Byte(s and $FF);  p[4] := Byte(s shr 8);
p[5] := Axis;                   // E
p[6] := Slave;                  // S: 0 or 3
Send(p);
```

### Command 12 · PROBE

Probe move starts; the card stops on its probe input.

![r2_12](svg/en/r2_12.svg)

Sending:

```pascal
Cmd2(12, 0, NextSeq);
```

### Command 14 · SPINDLE

P = 16-bit value (default 5 → 5, 0). Last two bytes are constant.

![r2_14](svg/en/r2_14.svg)

Sending:

```pascal
var p: array[0..8] of Byte; s: Word;
...
FillChar(p, SizeOf(p), 0);
p[0] := 2;  p[1] := 14;
s := NextSeq;  p[3] := Byte(s and $FF);  p[4] := Byte(s shr 8);
p[5] := 5;  p[6] := 0;         // P = 5
p[7] := 26; p[8] := 65;         // constant
Send(p);
```

### Command 1 · DISCONNECT

Sent on disconnect, followed by command 14.

![r2_01](svg/en/r2_01.svg)

Sending:

```pascal
Cmd2(1, 0, NextSeq);
```

### Command 8 · G-CODE END (legacy)

Legacy end command; the newer flow uses 10 … 6.

![r2_08](svg/en/r2_08.svg)

Sending:

```pascal
Cmd2(8, 0, NextSeq);
```

## 5. PC → Card · Report 3 (27 bytes, motion / coordinates / setup)

The same helpers (`Send`, `PutL`, `NextSeq`) are used.

### Command 9 · COORDINATES

Writes axis positions. Each axis is a signed 32-bit value, low byte first (little-endian).

![r3_09](svg/en/r3_09.svg)

Sending:

```pascal
var q: array[0..26] of Byte; s: Word;
...
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 9;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 5, X);  PutL(q, 9, Y);  PutL(q, 13, Z);  PutL(q, 17, A);
q[21] := 15;
Send(q);
```

### Command 4 · G-CODE MOTION SLICE

5 ms slice. Per-axis step count for this slice (signed, ±500 cap). Trace no = Mach3 trajectory record ID.

![r3_04](svg/en/r3_04.svg)

Sending:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 4;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 5, TraceNo);            // trace no
PutL(q, 9, X);  PutL(q, 13, Y);  PutL(q, 17, Z);  PutL(q, 21, A);   // steps in this slice
q[25] := OutBits;
Send(q);
```

### Command 5 · JOG SLICE

Jog, homing and probe slices. Trace no is always 0.

![r3_05](svg/en/r3_05.svg)

Sending:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 5;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
PutL(q, 9, X);  PutL(q, 13, Y);  PutL(q, 17, Z);  PutL(q, 21, A);   // trace no = 0
q[25] := OutBits;
Send(q);
```

### Command 15 · PIN SETUP

Built from Mach3 Ports & Pins. 2 bytes per axis (limit pins; active-low bits + home pin). Bytes 16 and 17 are constant.

![r3_15](svg/en/r3_15.svg)

Sending:

```pascal
FillChar(q, SizeOf(q), 0);
q[0] := 3;  q[1] := 15;
s := NextSeq;  q[3] := Byte(s and $FF);  q[4] := Byte(s shr 8);
// q[5..13]: filled from the Mach3 pin settings
q[14] := 32;  q[16] := 99;  q[17] := 5;
Send(q);
```

## 6. Example: coordinate packet (X = 1000, Y = −1000, Z = 0, A = 0, sequence = 2)

1000 = 0x000003E8 → 232, 3, 0, 0 · −1000 = 0xFFFFFC18 → 24, 252, 255, 255

![example](svg/en/example.svg)

## 7. Constants

| Field                            | Value                            | Meaning                                                                             |
| -------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------- |
| Report 2 commands                | 1, 2, 3, 6, 7, 8, 10, 12, 13, 14 | Disconnect, Connect B, Idle, Done, Connect A, G-code end, Run, Probe, Home, Spindle |
| Report 3 commands                | 4, 5, 9, 15                      | G-code slice, Jog slice, Coordinates, Pin setup                                     |
| Lamp (Report 1, byte 1)          | 0 / 1 / 6 / 255                  | Reset (blinks 1 Hz) / Ready (steady) / Moving (4 Hz) / Unknown                      |
| Flag (Report 1, byte 2)          | 16 / 32                          | 0x10 E-stop / 0x20 limit                                                            |
| Output bits K (Report 2)         | 0–15                             | Low 4 bits; same format as Report 1 byte 41                                         |
| Output state (Report 1, byte 41) | 0–15                             | 4 bits, one bit per output (0 = 0000 … 15 = 1111)                                   |
| Input state (Report 1, byte 42)  | 0–15                             | 4 bits, one bit per input (0 = 0000 … 15 = 1111)                                    |
| Slice                            | 5 ms                             | Max ±500 steps per axis (100 kHz × 5 ms)                                            |

## 8. Packet flows

R2 = Report 2, R3 = Report 3; the number is the command.

- **Connect (leaving Mach3 Reset)**: `R2:7 → R2:2 → R3:9 → R3:15 → R2:3`
- **Disconnect**: `R2:1 → R2:14`
- **Idle (every 20 ms)**: `R2:3`
- **G-code motion**: `R2:10 → R3:4 ×N (5 ms) → R2:6 (≤10×, 100 ms) → R2:3`
- **Jog**: `R2:10 → R3:5 ×N → R2:6 → R2:3`
- **Homing**: `R3:15 (limits sharing the home pin removed) → R2:13 → R3:5 ×N → R3:9 → R2:10 (pull-off) → R3:5 ×N → R2:13 (slow) → R3:5 ×N → R2:10 → R3:5 ×N → R3:9 → R3:15`
- **Probe (G31)**: `R2:12 → R3:5 ×N → [Report 1: P positions] → R2:6 → R2:3`

## 9. Unverified fields

The meaning of the bytes marked `?` in Report 1 (indices 5–8, 43, 46–48) is unknown. The mapping of the output and input bits (bit0…bit3) to physical pin numbers should be verified on the card. In Report 3 command 15, the bit-level meaning of the G, Misc and Flags bytes is derived from Mach3 pin settings and has not been independently verified.

## 10. Disclaimer and license

The information is provided as is, without any warranty of accuracy. Incorrect packets can cause physical damage on a CNC machine; use is entirely at your own risk. Product and company names belong to their respective owners and are mentioned only to indicate interoperability.

**License.** © 2026 Fikret Palas. This document (text, tables and diagrams) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may share and adapt it, including commercially, as long as you credit the author and indicate any changes. The Pascal code examples in this document may also be used under the [MIT License](https://opensource.org/license/mit).
