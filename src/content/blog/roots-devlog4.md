---
title: "Roots Devlog 4: First working engine version (0.1.0)"
description: "Roost a fully rust based inference engine"
pubDate: "2026-12-13"
tags: ["Rust", "Cuda"]
draft: true
---

The project is being developed at: [root github](https://github.com/italoaa/roots)

## Summary
So my last post covered the RoPE kernel and since then there have been lots of changes. I have implemented: `gemm`, `prefill_flash_attention`, `decode_flash_attention`, `kv_caching`, `argmax`, and more kernels. In this post I will only go through the `gemm` and `flash_attentionl` kernels, with a bit of detail on the KV caching.

The last commit I pushed a new version of the readme where I recorded the first `tok/s` measurement.

## Gemm
- used the `mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32` instruction to use the tensor cores
- The level of parallelism was lowered from the block level in kernels like rms norm, to the warp level.
  This meant that even though we had a block of threads work was distributed among warps.
- Each block was assinged an output tile of size (BM, BN) and iterated over the K dimmension at a rate of BK
- in each iteration it allocated the shared memory buffers of A and B.
- The variables are set to:
  BM = 128
  BN = 128
  BK = 32
  Then each block has 512 threads giving 16 warps, each warp was responsible for an output tile of:
  WM = 32
  WN = 32
- Now the actual instruction uses `m16n8k16` which means that for each tile to produce the full 32,32 output tile
  we had to do this instruction 2 times in the m dimmension (32/16) then 4 times in the n dimmension (32/8) and 2 times in the k dimmension (32/16). That is a total of 16 instruction calls to generate the full 32 by 32 warp output tile.
- The hardest part of this kernel was understanding the shapes the instruction expected and produced. For me this was by far the hardest part to understand as it seemed quite arbitrary.
