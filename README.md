# tatu

An LSM storage engine that survives a power cut at any byte :)

## What?

`tatu` is a dependency-free LSM-tree key-value engine in Rust, shipped as an
embeddable crate and a single static binary (`tatu inspect`, `tatu compact`,
`tatu verify`). It has a checksummed write-ahead log with group commit,
memtables, block-compressed SSTables with bloom filters, leveled compaction,
column families, atomic write batches and MVCC snapshots.

Its on-disk SST format is RocksDB's: `tatu` reads and writes RocksDB SST files,
with its own LZ4 and Snappy codecs written from scratch.

## Why?

Embedded storage engines are either huge C++ codebases with long dependency
trees, or small ones that nobody has seriously crash-tested. `tatu` is small,
owns every byte it writes, and ships with evidence that it doesn't lose data.

## Hardcore feature

Exhaustive crash verification on a real disk. Every workload runs on Linux's
`dm-log-writes` target, which records each block write and flush. A replayer
rebuilds the disk at every flush point, plus randomized torn writes between
them, reopens `tatu`, runs recovery, and checks the result against a reference
model. This is the same technique xfstests uses for filesystems. A deterministic
virtual disk runs the same checks in the fast CI loop.

## Verifiable

- RocksDB's `sst_dump --command=verify` accepts every SST file `tatu` writes,
  and `tatu` reads SST files written by RocksDB with identical results, key for
  key.
- Across at least 20,000 replayed crash points (point writes, range deletes,
  flush and compaction in progress), no write acknowledged with `sync=true` is
  lost and no unacknowledged write becomes visible.
- 10 million random operations end in the same state as an in-memory reference
  model (differential fuzzing, seeds committed).
- On `db_bench`-style `fillrandom` and `readrandom`, `tatu` stays within 2x of
  RocksDB on the same machine and dataset; the benchmark lives in the repo.

## Scope

About 5 weeks: WAL, memtable and snapshots; SST format and codecs; compaction
and manifest; crash replayer, fuzzing and benchmarks.
