# Earlier ARM64 comparisons

These runs preceded the change of focus to [Omega's tensor workloads](README.md). They remain separate so readers can inspect every outcome. Scores count lower median elapsed time as a win from Omega's perspective. Ties have equal medians. The Index combines two session medians. There was no significance cutoff. All measurements used shared hosts. The [previous archive](../omega-arm64-data) includes earlier implementations, failures and the original baseline.

| Suite and build | Against | Wins | Ties | Losses | All cases |
|---|---|---:|---:|---:|---|
| M2 CLI, previous executable repeated | Fire | 12 | 0 | 9 | [21 cases](mac/results.tsv) |
| Metal CLI, 60 rounds | Metal | 24 | 0 | 0 | [Elapsed ms](cli/confirm60/results.tsv) |
| Same 60 rounds, CPU time | Metal | 23 | 0 | 1 | [CPU ms](cli/confirm60/cpu.tsv) |
| Same 60 rounds, peak memory | Metal | 2 | 9 | 13 | [RSS KiB](cli/confirm60/rss.tsv) |
| Index, revised original loops, CPU 19 | Fire | 96 | 0 | 0 | [Time ns](index/confirm/fire.tsv) |
| Same Index run | Metal | 96 | 0 | 0 | [Time ns](index/confirm/metal.tsv) |
| Compact Index, CPU 9 | Fire | 95 | 0 | 1 | [Time ns](index/cells/fire.tsv) |
| Same compact Index | Metal | 96 | 0 | 0 | [Time ns](index/cells/metal.tsv) |
| Linux fields, CPU 19 | Fire | 5 | 0 | 0 | [Time ns](fields/fire.tsv) |
| Same fields run | Metal | 5 | 0 | 0 | [Time ns](fields/metal.tsv) |

**Coverage.** Fire's M2 suite has no Metal result. The measured Metal target was Linux ELF. Five operations have a separate equivalent Linux field comparison. Sixteen have no three-way comparison here. Fire was unrun on the 24 Metal jobs. Every implementation ran all 96 Index tasks. Missing comparisons carry no win or loss. Published Intel numbers and cross-machine ratios are excluded.

## Fire commands

[Fire 4cfa3d2](https://github.com/justrach/firelang/tree/4cfa3d226ccb5cf6ba1b34fddf81450036ef68da) and the previous Omega kit ran on Apple M2, macOS 26.6.2. The Mac had [8.44% idle CPU before](mac/before) and [6.11% after](mac/after). Use this run for correctness and variability. It cannot establish an uncontended ranking. The earlier 13–8 result became 12–9 here. Later Darwin directory-listing, JSON and output changes received smoke checks only. No 21-case score is assigned to them.

The core harness verified complete normalized output against independent references. The [14 core commands](mac/core.json) retain three warmups in the protocol and six measured orders. [Seven scale workloads](mac/scale.log) used two warmups and six rotating rounds. Kit 0 is Fire. Kit 1 is Omega. The two local kit path lines and host filesystem identifiers are omitted. [Linux field trials](fields/trials.tsv) use test ID, round, role and wall ns. Roles 0, 1 and 2 are Fire, Metal and Omega. IDs 0–4 represent the 200k sum, first-field projection, third-field sum, 100 MB sum and 1 GB pipe sum. They include the first two warmups. Full reference outputs were checked. Fire used the Linux errno symbol adaptation described in the previous archive.

## Metal command line

[Original recipes and answer records](https://github.com/ParkerrDev/metal-lang/blob/01bd4902ff8982d2f8c758c2f9fffe61312505b6/bench/cli-recheck.json) · [Joint oracle](https://github.com/ParkerrDev/metal-lang/blob/786c378204ba4b2de024fab3128dd528783c7207/evaluation/cli/joint.py). The AArch64 Linux runs used the original fixtures and flags, the same sandbox for both programs, complete ordered output or the prescribed path multiset check, and CPUs 7 and 19. The block files show execution order and [elapsed ms, CPU ms, peak KiB] for each role. SlopLang denotes Metal in the original harness. The first two blocks are warmups. See [binary hashes](cli/confirm60/hashes), [commands](cli/confirm60/jobs.json), [before](cli/confirm60/idle-before) and [after](cli/confirm60/idle-after).

The 60-round build used relative directory traversal, split workers, byte-pair filters, compacted output and a separate pure seeded decoder for compressed input. These specialized kernels assume trusted immutable inputs, bounded lines and paths, fixed schemas and the recorded flags. Their source has unresolved strict Inspector findings for eager indexing and declaration order. The experimental compiler is unqualified. The independent full decompression check covered 40 frames and 12,934,670 bytes, SHA-256 69363559bf16f8297d3904f54c85dd794011a60c5e523ea64796532738dcd1e6. Matching lines had SHA-256 5b6487ff287efa45e303c8c4aa7ab7e81d83041791350734adb197aff75cb33b. The decoder skips frame checksum validation. The ordered external reference provides the check for these data.

Even with 24 faster wall medians, Omega lost six paired launches on compressed search and four on apparent size. Compressed search also used more CPU time. [Paired intervals](cli/confirm60/paired.tsv) are in ms and assume independent differences. The shared host and iterative tuning limit interpretation.

| Earlier or sensitivity run | Timed rounds | Wins / ties / losses |
|---|---:|---|
| [Initial revision](cli/flow7/results.tsv) | 6 | 13 / 0 / 11 |
| [Byte-pair filter](cli/pair/results.tsv) | 6 | 18 / 0 / 6 |
| [Traversal subset](cli/at/results.tsv) | 6 | 9 / 0 / 0 |
| [Compressed subset, batch](cli/batch/results.tsv) | 6 | 0 / 0 / 1 |
| [Compressed subset, decoder](cli/zlite/results.tsv) | 6 | 0 / 0 / 1 |
| [Worker affinity](cli/pin/results.tsv) | 6 | 23 / 0 / 1 |
| [Compaction](cli/drop/results.tsv) | 6 | 24 / 0 / 0 |
| [Same binaries, longer run](cli/confirm60/results.tsv) | 60 | 24 / 0 / 0 |
| [Smaller streaming windows](cli/stream/results.tsv) | 6 | 24 / 0 / 0 |

The last build recorded [two smaller memory medians and 22 ties](cli/stream/rss.tsv), but CPU 19 had [zero idle time at the end](cli/stream/idle-after). That build did not receive a 60-round confirmation.

## Language Index

[Matched definition at 786c3782](https://github.com/ParkerrDev/metal-lang/blob/786c378204ba4b2de024fab3128dd528783c7207/evaluation/matched/design.md). This is a local comparison. Each session used one warmup and four timed blocks per task with 160 arguments per process and reversed measured orders. The upstream oracle checked fresh cases and every timed batch. Each directory contains checks.json, trials.jsonl, a run log and per-case tables. The trial fields are session, task, block (-1 warmup), contestant, wall ns, CPU microseconds, peak KiB, minor faults, major faults, involuntary switches and output hash. The final six rows in index.tsv show wins, ties and losses against Fire, Metal and the faster or smaller peer for elapsed time and then peak RSS.

| Collection | Omega vs Fire | Omega vs Metal | Notes |
|---|---:|---:|---|
| [Guard variant](index/guard/index.tsv) | 95–1 | 96–0 | Fire won pairs |
| [Revised bias](index/imm/index.tsv) | 96–0 | 96–0 | [Original direct build](index/imm/parent-index.tsv) lost pairs and partition in the same schedule |
| [Three-way repeat](index/confirm/index.tsv) | 96–0 | 96–0 | Same revised binary, CPU 19 |
| [Compact source](index/cells/index.tsv) | 95–1 | 96–0 | On CPU 9 Fire won pairs against both the compact and [revised parent](index/cells/parent-index.tsv) |

The revised bias casts the subscript before adding eight guard slots. It preserves the loops. In the CPU 19 repeat, pairs took 358295.75 ns against Fire's 371199.75 ns. Partition took 884484.50 ns against 947633.25 ns. The CPU 9 result shows sensitivity to the machine and schedule. Peak RSS was below Fire and tied Metal on all 96 tasks in the revised repeat. Do not infer that every deployment will win. The previous archive retains the separate arithmetic and loop-unrolling variants.

| Full suite | Binary bytes | Source bytes | o200k | cl100k | p50k |
|---|---:|---:|---:|---:|---:|
| Fire | 67496 | 58166 | 26094 | 25775 | 28014 |
| Metal | 46848 | 27741 | 11630 | 11553 | 13465 |
| Omega revised | 31636 | 33900 | 13066 | 13080 | 12872 |
| Omega compact | 34376 | 26400 | 10474 | 10488 | 10523 |

Counts include the driver. Omega token counts used ttok with the three listed encodings. [Revised](index/imm/tokens.log) · [Compact](index/cells/tokens.log) · [Peer counts](../omega-arm64-data/index/peer-tokens.json). The [historical slab](history/reduction.omev2) and [new traversal slab](history/traversal.omev2) replayed with zero declared axioms. They cover natural-number identities only. Individual executable hashes and host snapshots remain alongside the corresponding results.
