# Mini-LSM-TREE

A persistent key-value storage engine in C++17 built from scratch around a Log-Structured Merge-Tree (LSM-Tree) architecture, inspired by LevelDB and RocksDB.

## Goals
- Sequential-write storage path with a binary Write-Ahead Log (WAL) and crash recovery
- Custom in-memory Skip List MemTable
- Immutable sorted SSTables with sparse indexing and custom Bloom Filters
- K-way merge compaction using a custom Min Heap and sequence-numbered tombstones
- Explicit durability invariants and unit/crash-recovery tests

## Development Roadmap
- [x] Stage 0: Repository setup & architecture design
- [ ] Stage 1: Skip List & MemTable
- [ ] Stage 2: Database API & Write-Ahead Log (WAL)
- [ ] Stage 3: SSTable persistence & Manifest
- [ ] Stage 4: Bloom Filter & Sparse Index
- [ ] Stage 5: Compaction & Min Heap
- [ ] Stage 6: Crash-recovery testing & checksums
- [ ] Stage 7: Benchmarks & extensions

## Toolchain
- C++17 (`g++` via MSYS2 / MinGW on Windows)
