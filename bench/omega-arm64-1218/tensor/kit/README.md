# Replay a quantized tensor workload

Can a compiler speed up an integer inference kernel while preserving every output word? This experiment runs identical tensor plans through native AArch64 builds of Fire, Metal and seeded Omega. It tests the computation and the cost of moving the answers. No checkpoint, tokenizer, GPU or model quality score is involved.

## Contract

For a shape with M rows, N columns, reduction depth K and E weight banks, stdin is a regular file of exactly M + M×K + E×N×K bytes. Read M routing bytes, then M row-major vectors of K unsigned bytes, then E banks of N contiguous K-byte vectors. Row i selects routing[i] modulo E. Return the sum of the K unsigned products of row i and column vector j in that bank. Return zero above the diagonal for shape 1. Stdout is precisely M×N unsigned 32-bit little-endian words in row order. No framing, padding or status text. Stop on short input. The timed programs assume the exact regular file length and immutable data.

| ID | Kernel | M | N | K | E |
|---|---|---:|---:|---:|---:|
| 0 | Prefill projection | 64 | 512 | 1024 | 1 |
| 1 | Causal attention scores | 512 | 512 | 128 | 1 |
| 2 | Routed expert projection | 128 | 256 | 1024 | 8 |
| 3 | Batched vocabulary logits | 8 | 4096 | 1024 | 1 |
| 4 | One-token vocabulary projection | 1 | 4096 | 1024 | 1 |

These are synthetic unsigned accumulations. They omit dequantization, bias, softmax and expert selection. The routing bytes are input data. The independent reference uses outer products and a row of partial sums. It also checks the closed-form results for the zero, maximum and last-coordinate impulse controls.

## Build on AArch64 Linux

Pin omega-mv f5a2f96e8c092fcc1264fe2714d3c7c5c8810a6c and the omc hash in the archive. The measured Fire source is justrach/firelang 4cfa3d226ccb5cf6ba1b34fddf81450036ef68da. Metal is ParkerrDev/metal-lang 786c378204ba4b2de024fab3128dd528783c7207. Use each project's own compiler build. The Metal compiler ran through qemu-x86_64 during compilation only. All timed processes were native. Run the commands in an empty scratch directory. Set SRC to this directory, SEED to the pinned omc.om path, FIRE and METAL to their built checkouts, and OMC to the qualified compiler.

```
cat "$SRC/shape.decl" "$SRC/emit.decl" "$SRC/plan.om" "$SRC/emit.om" > emit.om
cat "$SRC/shape.decl" "$SRC/oracle.decl" "$SRC/plan.om" "$SRC/oracle.om" > oracle.om
"$OMC" < emit.om > emit
"$OMC" < oracle.om > oracle
"$OMC" < "$SRC/replay.om" > replay
"$OMC" < "$SRC/results.om" > results
patch -o dot.om "$SEED" < "$SRC/dot.patch"
"$OMC" < dot.om > omc-dot
chmod +x emit oracle replay results omc-dot
./omc-dot < "$SRC/check.om" > check
chmod +x check
./check
./check short
```

Expect PASS followed by a deliberate exit 103 on the negative command. The experimental overlay is independent of the CLI patches. It requires the AArch64 dot-product feature (asimddp on Linux). It declares udot8 for a pair of checked byte slices with equal nonzero lengths divisible by 64 and no larger than 65536. It has no runtime ISA dispatch. Only run those builds on supported CPUs. A stock compiler rejects the extra primitive. Keep the stock compiler intact.

Use five working directories named 0 through 4. Here is the complete build for shape 0. Substitute the shape ID in the directory and first argument for the other shapes. The second argument selects the backend, and the last sets the scalar unroll factor.

```
mkdir 0
cd 0
../emit 0 0 1 > a.fire
../emit 0 1 1 > b.kn
../emit 0 2 1 > c.om
../emit 0 3 1 > d.om
../emit 0 0 4 > e.fire
../emit 0 1 4 > f.kn
../emit 0 2 4 > g.om
"$FIRE/.fire-build/firec" --system < a.fire > a.o
FIRE_PROFILE=release sh "$FIRE/bootstrap/link.sh" program a.o a
"$FIRE/.fire-build/firec" --system < e.fire > e.o
FIRE_PROFILE=release sh "$FIRE/bootstrap/link.sh" program e.o e
qemu-x86_64 "$METAL/metal-cross" build b.kn --io --opt --target aarch64 --no-solver -o b
qemu-x86_64 "$METAL/metal-cross" build f.kn --io --opt --target aarch64 --no-solver -o f
"$OMC" < c.om > c
../omc-dot < d.om > d
"$OMC" < g.om > g
chmod +x a b c d e f g
../oracle 0 0 0 > i0
../oracle 0 0 1 > r0
./d < i0 > answer
cmp answer r0
cd ..
```

For every shape generate i0 through i5 and r0 through r5 with the corresponding second argument. The third argument selects input (0) or answer (1). Patterns 0 through 2 use independent deterministic xorshift initial states. Patterns 3 through 5 are the three controls. The data archive includes the exact files and hashes.

## Replay and score

```
taskset -c 6 ./replay smoke > check.tsv
taskset -c 6 ./replay > trials.tsv
./results < trials.tsv > medians.tsv
./results grid < trials.tsv > pairs.tsv
./results dot versus best peer < trials.tsv > speed.tsv
```

Roles 0–6 are a–g in order. Run two complete sessions and retain both. A smoke run has just the six preflight blocks. A full session has those same six blocks and 42 measured blocks. Each block visits all five shapes in a cyclic order and all seven processes for each shape. Over the measured blocks each role occupies each position equally often for each random input. The cyclic sequence is reversed every seven blocks. The timer includes fork, exec, input, computation, pipe capture and process exit. The parent opens the input and creates the pipe before the clock starts. It checks status and compares every output byte with the expected file. A failed process, length mismatch or byte mismatch stops the session. Check runner exit status before scoring. The reducer also rejects incomplete or reordered samples.

Times are median wall ns. The speed table uses the smaller of each peer's two medians divided by Omega's dot-product median. Scalar and four-term results are separate rows in the pair table. The dot-product build is a hardware-specific optimization available to Omega in this experiment. Peer results show our generated translations. Other implementations may exploit the ISA differently. To test another implementation, replace the appropriate binary in a fresh copy, preserve the input and output contract, pin the build, rerun the complete schedule and disclose the changes. Do not reuse the parent manifest for a changed executable.

## Verification boundary

Author induction.evp and arithmetic.evp from omega-evidentia/specs/native in order, then author tile.evp against the arithmetic slab. Independently verify the .omev2 bytes using evidentia_kernel_v2 --verify-v2 with --no-axioms. Tile.step combines four partial sums with four new contributions. Tile.stride accounts for one more block of 64 products. Their natural-number equalities justify reassociation under the checked bound. They do not verify machine code, byte decoding, the compiler, a model or a timing rank. check.om tests unsigned maxima, misaligned slices and invalid lengths and spans. The empirical oracle checks the generated programs separately. Replacing the final stride witness with 63 must fail independent replay.
