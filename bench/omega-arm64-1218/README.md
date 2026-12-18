# Five quantized projections on AArch64

18 December 2026 UTC · Independent CPU experiment by Drake Stapleton with OpenAI Codex. The implementations and measurement harness were generated or written by Codex under Drake's direction. These results have no upstream endorsement.

**The experimental Omega dot-product build was fastest on all five shapes in two sessions.** Fire won four of five against stock scalar Omega and all five against four-term Omega. Both portable Omega builds beat the corresponding Metal builds on all five. This isolates an advantage from explicit ARM dot-product instructions on these particular kernels. No conclusions about general language performance, real model throughput or GPU speed follow.

## Try a competing implementation

Pick a row and download its archive. Each contains six regular input files i0–i5 and six complete expected outputs r0–r5. Extract them in an empty directory. Feed one input file to a native program on stdin and compare stdout byte for byte with its matching answer. The generated peer sources are in the adjacent program directory. All inputs are synthetic. [Contract, compiler pins and commands](tensor/kit/README.md) · [Generated programs](tensor/programs) · [Checksums](SHA256SUMS)

| Kernel | Input and answer files | Programs | Fire ms | Metal ms | Omega dot ms | Fire time / dot | Metal time / dot |
|---|---|---|---:|---:|---:|---:|---:|
| Prefill projection | [Files](tensor/programs/0/fixtures.tar.gz) | [0](tensor/programs/0) | 10.259 | 127.118 | 0.906 | 11.328 | 140.363 |
| Causal attention scores | [Files](tensor/programs/1/fixtures.tar.gz) | [1](tensor/programs/1) | 5.695 | 64.924 | 1.745 | 3.263 | 37.199 |
| Routed expert projection | [Files](tensor/programs/2/fixtures.tar.gz) | [2](tensor/programs/2) | 10.909 | 128.765 | 1.487 | 7.334 | 86.573 |
| Batched logits | [Files](tensor/programs/3/fixtures.tar.gz) | [3](tensor/programs/3) | 11.567 | 131.819 | 2.254 | 5.132 | 58.486 |
| One-token projection | [Files](tensor/programs/4/fixtures.tar.gz) | [4](tensor/programs/4) | 2.850 | 17.860 | 1.515 | 1.881 | 11.787 |

The table reports the **second complete session** and the smaller median of each peer's scalar and four-term builds. Ratios use unrounded ns. Both runs and every implementation are available below. A useful submission includes the exact compiler revision, source and flags, full output hashes, hardware and order, raw trials and unsuccessful cases. Native SIMD implementations are welcome. These peer translations were generated for this experiment. Neither maintainer selected or optimized them.

| Session | All medians | Matched and optimized results | All raw launches | CPU snapshots | Speed ratios |
|---|---|---|---|---|---|
| First | [ns](tensor/first/medians.tsv) | [Pairs](tensor/first/pairs.tsv) | [Trials](tensor/first/trials.tsv) | [Before](tensor/first/before) · [After](tensor/first/after) | [Table](tensor/first/speed.tsv) |
| Repeat | [ns](tensor/repeat/medians.tsv) | [Pairs](tensor/repeat/pairs.tsv) | [Trials](tensor/repeat/trials.tsv) | [Before](tensor/repeat/before) · [After](tensor/repeat/after) | [Table](tensor/repeat/speed.tsv) |

## What the timer and checks cover

* CPU 6 on a shared DGX Spark running AArch64 Linux. One allowed CPU, one child at a time, normal system scheduling, no exclusive reservation. CPU 6 had 75.68% idle before the first run and 10.93% after it. The repeat went from 63.85% to 80.47%. The [platform](tensor/platform) and [compiler digests](tensor/build.sha256) identify these builds. The x86-64 Metal cross compiler ran through emulation only during compilation. Fire links dynamically. The other binaries are static.
* The same seeded Omega generator specialized each tensor plan for seven builds. Roles 0, 1, 2 are scalar Fire, Metal and Omega. Role 3 is Omega with an experimental checked AArch64 UDOT primitive. Roles 4, 5, 6 unroll four scalar terms in Fire, Metal and Omega. The peer builds do not use an equivalent intrinsic. Inspect source and executable byte counts in each program directory's sizes file. Dynamic library bytes are excluded. No tensor peak-memory measurement was made.
* Each session includes three control patterns, three random warmups and 42 timed blocks per shape. Each random pattern occurs in every position for each build with both order directions. The parent opens a regular input file before timing. The measured interval includes process creation, input reads, computation, pipe capture and process exit. Every successful run required an exact length and byte comparison with an independently implemented outer-product oracle after timing. No samples were dropped. [Separate preflight](tensor/check.tsv) and [source](tensor/kit/replay.om).
* Wins compare the medians. Each session's pair table also records individual block wins, ties and losses. The dot build beat the faster Fire and Metal variants in all 42 measured blocks on each shape in each session. The first result for stock Omega against Fire on one-token projection is much closer. See both pair tables. Paired intervals use the peer time minus Omega in ns. They are descriptive given shared-host scheduling, repeated inputs and selection between variants. The interval columns use two-sided binomial ranks and a five-case family adjustment. [Fire](tensor/repeat/fire-intervals.tsv) · [Metal](tensor/repeat/metal-intervals.tsv).
* Preflight development caught a trapping conversion in the Omega byte writer and a Metal write-statement mismatch. Both were fixed before the seven-way tests. A same-size wrong reference caused exit 66. Short input returned 2. Truncated and reordered logs returned 3 and 4. No control failure was counted as a win.
* These are unsigned byte contractions with 32-bit accumulators on synthetic activations and weights. A causal mask and per-row bank selection exercise two model access patterns. There is no checkpoint or quality measurement. The rules allow alternatives that honor the same full-output contract.

## Verification and limitations

The [experimental patch](tensor/kit/dot.patch) targets the pinned seeded compiler and requires FEAT_DotProd. It is separate from the installed toolchain. The assembled emitter, reference, timer, scorer and stock Omega workers compiled with the [pinned](PIN) Linux compiler. The stock compiler rejects udot8. The compiler source exceeded the MCP size cap. The comment-stripped source compiled through MCP to the same SHA-256 as the full source compiled directly on Linux. The Mac compiler rebuilt itself to identical second and third stages before signing. The Mac and Linux compilers emitted matching ELF files. Strict Inspector scans passed for the tensor applications. The full experimental compiler inherited strict scanner findings and has no release qualification.

The [Evidentia source](tensor/proof/tile.evp) checks addition of four partial sums and the 64-term stride over natural numbers. The [certificate](tensor/proof/tile.omev2) independently replayed on [Mac](tensor/proof/kernel.log) and [Linux](tensor/proof/linux.log) with zero declared axioms. An incorrect stride was rejected with code 76. These results cover arithmetic identities only. They leave byte decoding, code generation, instruction behavior and speed to testing. [Mac controls](tensor/controls/mac-controls) · [Linux controls](tensor/controls/linux-controls) · [Omega Immortal pins](lineage.pin) · [Verification](lineage.log) · [Changed digest](lineage-negative.log).

The Omega source is staged for review at commit c42f76a0d0d2d73cd3cd2498c47100f98a79fbc2. No compiler was installed and no official ranking changed.

## Earlier benchmarks

[All CLI, field and Language Index reruns](SUITES.md) include the earlier losses and the boundaries of supported comparisons. The prior archive remains under [omega-arm64-data](../omega-arm64-data) on this branch. Results from distinct machines, workloads and variants are never added together.
