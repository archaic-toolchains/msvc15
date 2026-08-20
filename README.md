# Microsoft Visual C++ 1.5 (MSVC v1.5 / 16-bit)

Visual C++ 1.5 (1993) — the 16-bit compiler for Windows 3.x (MFC 2.5 era).
Full product tree extracted from the original Microsoft media.

- Product: Microsoft Visual C++ 1.5 (1993)
- Driver: CL.EXE — Phar Lap TNT DOS extender (PE32), 16-bit codegen
- `BIN/CL.EXE` sha256: `e228f976c4d0c1d668e4259195ad4feca73ab87b99f26fb168f7e3fbd5992627`

## Source & provenance

- Original media: Microsoft Visual C++ 1.5 (RAR SFX of the install media),
  preserved on archive.org: https://archive.org/details/en_vc152
  (title "Microsoft Visual C++ v1.5", 70,985,920-byte `en_vc152.exe`).
- Extracted with 7-Zip (`7z x en_vc152.exe`); the `MSVC15` install tree is
  committed as-is.

## Usage (Windows 3.1 or DOSBox)

```bat
set INCLUDE=C:\MSVC15\INCLUDE
set LIB=C:\MSVC15\LIB
BIN\CL.EXE /c /Foout.obj src.c
```
