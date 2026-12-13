---
title: "ChromaGun 2: Dye Hard"
titleId: "PPSA27013"
status: "in-game"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-11"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
screenshots: ["https://github.com/user-attachments/assets/e0650c0f-27fa-4e68-95d7-4b0c6f1403ff","https://github.com/user-attachments/assets/ddf0e2ae-0314-4f6c-87bc-be0d6a2c8142","https://github.com/user-attachments/assets/9dbe0ac7-a56c-4256-a5ca-aec2bc695ee0","https://github.com/user-attachments/assets/21a6577e-609a-4ded-bc8d-c0a4726ad367","https://github.com/user-attachments/assets/9fb1074f-2bfb-439f-9f15-516b61922c8c"]
---

I tried 2 run.

At first the game crash whit this error:
```
--- Guest fault context ---
thread: MainThread
rax=0000000000000000 rbx=00000015c014bc10 rcx=000001006258f220 rdx=0000000000010780
rsi=0000000000000000 rdi=0000001340017310 rbp=00000007efdf2580 rsp=00000007efdf2570
r8 =7ffffffffffffffc r9 =0000000000000000 r10=00007ffac7500000 r11=fffffffff6df076d
r12=0000000000000002 r13=00000015c014bc10 r14=0000000003f4c222 r15=00000015c014bc10
code (pc-48 .. pc+48, fault at byte 48):
 79 f9 05 0f 0b cc cc cc cc 55 48 89 e5 53 50 48
 89 fb e8 f2 cf df ff 48 85 c0 74 0d e8 e8 cf df
 ff 48 89 c7 e8 60 24 e0 ff 48 8b 05 41 ed b4 07
 48 89 18 48 83 c4 08 5b 5d c3 cc cc cc cc cc cc
 cc cc cc cc cc cc cc cc cc 8b 4f 08 b0 01 f7 c1
 10 00 0c 00 74 01 c3 8b 4f 0c 48 8d 15 70 18 b6
stack:
  0000000000000000 0000000000000003 00000007efdf25f0 000000090033970e
  4024000000000000 40508d73069d530d 40530d73099e645a 0000000000000000
  3f60624dd2f1a9fc 0000000000000000 0100000000000000 0000000907efb030
  0000000907e29780 0000000000000001 fffffffffffffff8 0000000000000001
  00000007efdf2660 000000090033b8be 4238000000000000 41e4594894400000
  0000000907ee7180 3e05798ee2308c3a 4238a2ca44a20000 4238000000000000
  0000000907ee7180 0000000907ee7180 0000000907ee0901 0000000000000000
  0000000000000000 0000000907e29780 00000007efdf26a0 000000090033ac59
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000900399a07 access=2 address=0x0000000000000000
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```


at second the game runs:
But a black glitch appears in this box, which follows the player's view
<img width="1267" height="712" alt="image" src="https://github.com/user-attachments/assets/e0650c0f-27fa-4e68-95d7-4b0c6f1403ff" />

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash, no black glitch.

> Source: [KytyPS5 issue #2756](https://github.com/KytyPS5/KytyPS5/issues/2756)
