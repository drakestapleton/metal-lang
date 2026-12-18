# Fire, Metal and seeded Omega on ARM64

17 December 2026 · Independent CPU benchmark notes by Drake Stapleton with OpenAI Codex. This is a comparison of particular builds and workloads. Neither upstream project endorsed these measurements.

## Reading the results

The first two numeric columns of each pair table are the competitor and Omega. Lower elapsed time wins. The labels are from Omega's perspective. Ties mean identical medians. Small differences can reflect scheduling noise. No confidence threshold or adjustment for multiple comparisons was applied. Each timed pair used the same host, input and output contract. The reference checks run outside the timed code. No published Intel figures enter the comparisons.

| Workload | Omega wins | Ties | Losses | Evidence |
|---|---:|---:|---:|---|
| Fire on M2, heavily loaded | 13 | 0 | 8 | [All 21 rows in ms](mac/results.tsv) |
| Metal CLI on two CPUs, first build | 10 | 0 | 14 | [All 24 rows in ms](cli/metal/results.tsv) |
| Metal CLI on two CPUs, revised build | 12 | 0 | 12 | [All 24 rows in ms](cli/finalpair/results.tsv) |
| Metal CLI on one CPU, revised build | 18 | 0 | 6 | [All 24 rows in ms](cli/solo/results.tsv) |
| Field operations on Linux vs Fire | 5 | 0 | 0 | [Five rows in ns](fields/fire.tsv) |
| Field operations on Linux vs Metal | 5 | 0 | 0 | [Five rows in ns](fields/metal.tsv) |
| Index, translated loops vs Fire | 94 | 0 | 2 | [All 96 rows in ns](index/index2/fire.tsv) |
| Index, translated loops vs Metal | 96 | 0 | 0 | [All 96 rows in ns](index/index2/metal.tsv) |
| Index, tuned loops vs both | 96 | 0 | 0 | [First run](index/index4/index.tsv) and [repeat](index/confirm/index.tsv) |

The field comparisons overlap Fire cases. A second run of a workload is not an additional workload. The experimental tuned loops change control flow and fall outside the strict matched specification. No leaderboard placement is claimed.

## Fire on macOS

[Fire 4cfa3d2](https://github.com/justrach/firelang/tree/4cfa3d226ccb5cf6ba1b34fddf81450036ef68da) ran on Apple M2 with macOS 26.6.2. The host started with 0.73% idle CPU and a one-minute load average near 28. **This run is suitable for checking output and inspecting raw variability. It cannot establish uncontended speed.** See [before](mac/mac-before) and [after](mac/mac-after). There was no CPU affinity or exclusive reservation.

The adapted tools_blood oracle kept Fire and the independent reference, supplied Omega in the second slot with Fire arguments and verified the full normalized output digest. The b-prefixed binary hashes identify Omega. [Core data](mac/core.json) includes all 14 commands, expected digests, order, versions and samples. There were three warmups and six measured orders. For the seven scale tests, scale_tools ran with --stream-largest, two warmups and six rotating rounds. The added sample print in [scale.log](mac/scale.log) shows the Fire array first. The timer includes process launch, capture and the pipe producer. Path lists are sorted for comparison where specified, size output normalizes its first separator, and other stdout must match exactly.

Metal's measured executable format was Linux ELF. No Metal binary ran on this Mac. Sixteen of these cases lack a three-way result due to Darwin dependencies and differing command semantics. Fire was not run on the separate 24 Metal jobs.

## Linux implementation and controls

The Linux runs used a shared DGX Spark CPU, AArch64 Linux 7.0.0-1019-nvidia. No GPU work was measured. CPU affinity constrained the processes but did not reserve a core. Host load varied. The before and after snapshots record CPU pressure and cgroup statistics where collected. Launches were retained even when interrupted by scheduling. Timing captures the whole process. The Metal compiler was cross-hosted during the build. Measured outputs were native AArch64 executables.

[Metal CLI archive 01bd4902](https://github.com/ParkerrDev/metal-lang/blob/01bd4902ff8982d2f8c758c2f9fffe61312505b6/bench/cli-recheck.json) supplies the five utility sources, flags, commands and answer records. The original archive's revision field also appears in [expected.json](cli/expected.json). Source hashes identify lgrep, lfind, ldu, lfields and ljson. The [runner checkout](https://github.com/ParkerrDev/metal-lang/tree/786c378204ba4b2de024fab3128dd528783c7207/evaluation) supplied the reference checks. The joint.sample oracle checked full stdout with the required ordering, path multiset, total bytes or record checks. See [fixture hashes](build/inputs.sha256).

The directories [metal](cli/metal), [solo](cli/solo) and [finalpair](cli/finalpair) each hold eight blocks, alternating order by job and block. The first two were warmups. Six timed rounds per case are fewer than the published 60. Each line gives block, task, language and [wall ms, CPU ms, peak KiB]. SlopLang is the historical identifier for Metal. The two-CPU runs used logical CPUs 7 and 19. The sensitivity run pinned both implementations to CPU 19, retaining Metal's original options. Omega used a single worker there. A connection timeout between blocks 2 and 3 of the first two-CPU run occurred before launch. No timed sample was dropped. Each compressed comparison here used the pure Synapse decoder with a seeded line filter.

Omega's CLI kernels specialize the trusted formats. They assume bounded paths, known delimiters, fixed JSON structure and immutable files. They do not implement the full command languages. The optimized field path checks repeated groups byte for byte and projects the first field into an output buffer once per verified group. Data with less repetition may give different results.

[Shared field trials](fields/trials.tsv) use stdin, native Fire fawk with an errno symbol adaptation, Metal lfields and Omega on CPU 19. IDs 0 to 4 mean 200k sum, 1M first field, 1M third-field sum, 100 MB sum and 1 GB pipe sum. Columns are case, round, language ID and wall ns. IDs 0, 1 and 2 identify Fire, Metal and Omega. Two warmups preceded six rotating rounds. All stdout bytes were compared with the reference after timing. The 1 GB timer includes the producer.

## Language Index

Each collection used [Metal's matched design](https://github.com/ParkerrDev/metal-lang/blob/786c378204ba4b2de024fab3128dd528783c7207/evaluation/matched/design.md) with a local field of Fire, Metal and two Omega builds. The upstream correctness oracle supplied fresh cases. Its scheduled runner generated 160 arguments per process, with two sessions of one warmup and four timed blocks per task. The randomized schedule reversed each measured order in the next block. Each implementation ran on CPU 19 with the same inputs. The ranking compares the mean of the two session medians. The fourth implementation, Grouped, is the old grouped Omega dispatcher. It was timed alongside the other three in every collection.

| Collection | Omega implementation | Wins vs faster peer | Losses |
|---|---|---:|---|
| [index1](index/index1/index.tsv) | Restored flat dispatch | 88 | 8 |
| [index2](index/index2/index.tsv) | Direct guarded reads, original loops | 94 | 2 |
| [index3](index/index3/index.tsv) | Arithmetic substitutions in pairs and partition | 94 | 2 |
| [index4](index/index4/index.tsv) | Additional loop unrolling | 96 | 0 |
| [confirm](index/confirm/index.tsv) | Unchanged tuned executable | 96 | 0 |

The flat and grouped builds both won 88 of 96 in the first collection. The earlier decline from 79 to 70 did not reproduce under the paired design. The direct reads remove helper calls while retaining guard space for eager evaluation. Fire still won pairs and partition. The last two collections use explicit unrolling, a byte comparison via unsigned subtraction, and a bounded modular reduction. These are separate experiments from the control-flow-preserving translation.

Each trials.jsonl row contains session, task, block (-1 is warmup), contestant, elapsed ns, CPU microseconds, peak KiB, minor faults, major faults, involuntary switches and output SHA-256. Each checks.json records fresh inputs and answer hashes. The index.tsv header gives units. Its final six triples count wins, ties and losses against Fire, Metal and the better peer for time and then peak RSS. grouped-index.tsv uses the same format for the previous dispatcher. The matching builds all used one binary for the full suite. Omega's observed peak RSS was lower than Fire and tied Metal on all 96 tasks in the direct-read and tuned collections.

| Complete suite | Executable bytes | Source bytes | o200k | cl100k | p50k |
|---|---:|---:|---:|---:|---:|
| Fire | 67496 | 58166 | 26094 | 25775 | 28014 |
| Metal | 46848 | 27741 | 11630 | 11553 | 13465 |
| Omega direct | 35396 | 33291 | 12863 | 12877 | 12669 |
| Omega tuned | 35872 | 33788 | 13063 | 13077 | 12847 |

Token counts include driver code. [Published peer counts](index/peer-tokens.json) match the input source digests. Omega counts use ttok for the corresponding three encodings. The source-length comparison describes this particular translation.

## Provenance and limits

[Build metadata](build) includes source and executable digests. The Omega experiment used commit 060dddaa64638a3272523ae594b1801213bfd007 locally. The pinned Linux compiler built the Index. Experimental seeded compiler extensions emitted NEON and Darwin operations for CLI kernels. The stock compiler cannot compile all of them. This is a data archive and supports independent rescoring. It is not a complete rebuild kit or an official release.

[Earlier measurements](earlier) retain the original comparisons, including the slower builds. Earlier raw and raw-neon blocks invoked system zstd for compressed only. The earlier pure score replaces that row using raw-z. Earlier tokens.tsv lists kernel counts for Fire, Metal and the older Omega in encoding order, excluding the shared driver. Earlier logs that only printed medians cannot provide individual samples. No prior observation was pooled into the new scores.
