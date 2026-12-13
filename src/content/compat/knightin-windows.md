---
title: "Knightin'+"
titleId: "PPSA07290"
status: "in-game"
testedVersion: "KytyPS5-2026-12-04-d3e3251-4-g3d78ecec5"
testedDate: "2026-12-10"
os: "windows"
hardware: "Intel 13th Gen Core i7-13700K / NVIDIA GeForce RTX 4070 Ti, driver 621.01 / 31.7 GB RAM / 11.7 GB VRAM"
screenshots: ["https://github.com/user-attachments/assets/ca31a161-04e1-4a17-88de-40feb1079d6e","https://github.com/user-attachments/assets/b781b068-4af1-4a36-b428-42d0c2cb32f1","https://github.com/user-attachments/assets/a5640d72-724b-4c45-8a7c-4456c964c63b"]
---

The game works very well. Some times the game crash at the start (before the creation of a new game).

Crash error:
```
saveImplicitTransaction 1 from tid 1099615391776
saveImplicitTransaction 1 from tid 1099616770080
getSaveTransactionEntry while not in SaveBeginTransaction
getSaveTransactionEntry while not in SaveBeginTransaction
SaveBeginTransaction from tid 1099615391776
saveImplicitTransaction 0 from tid 1099615391776
--- Guest fault context ---
thread: AudioOutThread
rax=0000000000000100 rbx=00000007ef7e77b0 rcx=00005802d5ec6ef4 rdx=0000000000000000
rsi=00000000006b7968 rdi=0000000000000001 rbp=00000007ef7e7fe0 rsp=00000007ef7e6f20
r8 =00000007ef7e6bf8 r9 =0000000000000000 r10=0000000000000000 r11=0000000000000246
r12=000000090058f790 r13=0000000000000001 r14=0000000000000001 r15=00000007ef7e6f20
stack:
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000000000000000 0000000000000000 0000000000000000
  0000000000000000 0000800000008000 bdaf1ba9bd47eb2e bdb23f37bd4733a6
  bdb791dcbd4265ec bdb533f6bd36b430 bdafdedabd29bfe4 bdae92f8bd1c5958
  bdaa9bcabd181f0c bd9b0f71bd1ff418 bd84e648bd1f4f28 bd5c900cbcd38414
  bd77f968bcb0f340 bdc9fd5ebd5b8443 bdf4b8cebd96c35c bd8c1b36bcab8cf6
--- Build ---
Source build 3d78ece
--- Error ---
Unhandled host exception: type=1 code=3221225477 pc=0x0000000900358599 access=3 address=0x0000000900358599
 in D:\Progetti\KytyPS5\src\loader\runtimeLinker.cpp:702
```

## Steps to reproduce

1. Open KytyPS5.
2. Boot the game.
3.

## Expected behavior

No crash.

> Source: [KytyPS5 issue #2736](https://github.com/KytyPS5/KytyPS5/issues/2736)
