Compiler correctness and performance · LLVM · MLIR · AI compilers

<p align="center">
  <img src="assets/cat-greeting.svg" alt="Hey 👋 What's up? A little pixel cat peeks out and waves." width="420">
</p>

## Projects

| Project | What it contains |
|---|---|
| [TileLang to RISC-V](https://github.com/z1shuu/tilelang-riscv) | One research repository: Numba CUDA Python to TileLang and restricted PrimFunc to RVV C. [Converter](https://github.com/z1shuu/tilelang-riscv/tree/main/components/numba2tilelang) / [RVV component](https://github.com/z1shuu/tilelang-riscv/tree/main/components/tilelang2rvv) |
| [Helper AI Mentor](https://github.com/z1shuu/helper-ai-mentor) | Local AI learning assistant with cited RAG and controlled tool execution. |

The former numba2tilelang and tilelang2rvv repositories remain as historical
entry points; current development is grouped under tilelang-riscv.

## Upstream Contributions

Selected merged pull requests:

- **MLIR · ValueBounds** — Space out constant-bound queries during traversal to reduce repeated analysis work. [#247915](https://github.com/llvm/llvm-project/pull/247915)
- **MLIR · Bufferization** — Include `scf.index_switch` in `scf.yield` aliasing. [#236644](https://github.com/llvm/llvm-project/pull/236644)
- **LLVM · SelectionDAG** — Canonicalize `i1` high-part multiplication to zero. [#236643](https://github.com/llvm/llvm-project/pull/236643)
- **TileLang · ROCm** — Detect the architecture of the current device during automatic target selection. [#3594](https://github.com/tile-ai/tilelang/pull/3594)

[All pull requests](https://github.com/search?q=author%3Az1shuu+is%3Apr&type=pullrequests)

Forks such as `llvm-project`, `triton`, `tilelang`, `numba`, `numba-cuda` and `tikv`
are upstream contribution workspaces, separate from the projects above. Open PRs
and their source branches remain in their existing repositories.
