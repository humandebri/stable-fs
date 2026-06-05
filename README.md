# stable-fs

[![Tests](https://github.com/wasm-forge/stable-fs/actions/workflows/ci.yml/badge.svg)](https://github.com/wasm-forge/stable-fs/actions/workflows/ci.yml)
[![Coverage](https://codecov.io/gh/wasm-forge/stable-fs/branch/main/graph/badge.svg)](https://codecov.io/gh/wasm-forge/stable-fs/branch/main/)

A WASI-compatible filesystem for Internet Computer canisters, backed by stable memory so data survives upgrades.


## Features

- **Stable across upgrades** — files and directories are stored in IC stable memory, no data loss on canister upgrade
- **WASI interface** — implements the standard WASI filesystem API for drop-in use with Wasm modules
- **Memory mounting** — mount an IC stable memory region directly as a file, with configurable size policies
- **Incremental reclaim** — compact freed V2 chunks with a caller-supplied budget and shrink stable memory when supported

## Storage backends

| Backend | Description |
|---|---|
| `StableStorage` | Persists in IC stable memory — use this in production canisters |
| `TransientStorage` | In-memory only — useful for unit tests |

## Limitations

- Symbolic links are not supported
- `allocate()` does not reserve space ahead of time

## Reclaiming deleted file storage

`remove_file()`, `remove_dir()`, and `remove_recursive()` keep their existing behavior. To reclaim storage after deletes, call `reclaim()` explicitly or use the delete helpers that run reclaim immediately:

```rust
use stable_fs::fs::ReclaimBudget;

let outcome = fs.remove_file_and_reclaim(
    fs.root_fd(),
    "old.dat",
    ReclaimBudget::single_chunk(),
)?;
```

- `freed_tail_chunks > 0` means freed chunks at the logical tail were returned to the allocator.
- `moved_chunks > 0` means live V2 chunks were compacted into lower free slots.
- `reclaimed_pages > 0` means physical stable-memory shrink succeeded.
- `done == false` means more compaction work remains; call `reclaim()` again from a timer, heartbeat, or later update.

Physical shrink requires the `memory-shrink` feature and an `ic-stable-structures` version exposing `Memory::shrink`. Without it, stable-fs still compacts logical chunk allocation and reuses freed tail space, but `reclaimed_pages` remains zero.
