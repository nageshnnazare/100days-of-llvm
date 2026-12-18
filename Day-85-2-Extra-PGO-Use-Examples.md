# Day 85 Extra: PGO Use — Examples

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Main: [Day-85-0-PGO-Use.md](Day-85-0-PGO-Use.md).

---

## Diagram

```text
   profdata                      IR after use

   @foo entry count: 10000       define void @foo() !prof !{!"function_entry_count", i64 10000}
   edge then/else: 99 / 1
                                 br i1 %c, label %then, label %else
                                 !prof !{!"branch_weights", i32 99, i32 1}

   the inliner reads the entry
   count. Block placement reads
   the weights. A hot call in a
   cold function stays cold.
```

Profile use attaches entry counts and branch weights to the IR. Passes do not read the profdata file themselves; they read the metadata the frontend or an IR pass attached. Those weights bias inlining, block placement, and unrolling. A mismatch between the training binary and this IR (different inlining, different CFG) makes the counts attach to the wrong edges, which is why CS-PGO and pseudo-probes exist.

## Example 1: Metadata appears with `-fprofile-use`

### Input

Use `pgo.c` + `pgo.profdata` from Day 84 examples (train with an argument so `hot` wins).

### Commands

```bash
clang -O2 -fprofile-use=pgo.profdata -S -emit-llvm pgo.c -o pgo.use.ll
grep -n 'function_entry_count\|branch_weights\|hot\|cold' pgo.use.ll | head -40
```

### Expected result

`hot` has a larger entry count than `cold`; branch weights in `main` favor the trained side.

### Why it fires

Use pass matched hashes and applied counts.

### Counterexample

```bash
clang -O2 -S -emit-llvm pgo.c -o pgo.nop.ll
grep function_entry_count pgo.nop.ll || echo "none"
```

No profile → no entry counts from PGO use.

---

## Example 2: `-Rpass=inline` differs

### Commands

```bash
clang -O2 -Rpass=inline pgo.c -c -o /dev/null 2> no.rm
clang -O2 -fprofile-use=pgo.profdata -Rpass=inline pgo.c -c -o /dev/null 2> yes.rm
diff -u no.rm yes.rm | head -60
```

### Expected result

Some inlining decisions differ (not always on tiny programs—use a slightly larger callee if needed).

### Why it fires

Hotness-adjusted thresholds.

### Counterexample

Identical empty profiles / unmatched hashes → remarks look like no-PGO.

---

## Example 3: Mismatch after CFG edit

### Input

Profile `f` with an if/else; then add a third branch before use.

### Commands

```bash
clang -O2 -fprofile-use=old.profdata -mllvm -pgo-warn-mismatch -c edited.c 2> warn.txt
cat warn.txt
```

### Expected result

Warning that profile data could not be applied to the edited function; no reliable weights on it.

### Why it fires

Hash mismatch.

### Counterexample

Rebuild generate+merge after the edit—match restored.

---

## Example 4: `llvm-profdata show` guides expectations

### Commands

```bash
llvm-profdata show --topn=10 --counts pgo.profdata
```

### Expected result

Ranking of functions by count consistent with the training workload.

### Why it fires

Indexed profile stores the measurements the use pass will apply.

### Counterexample

Showing a profile trained on a different binary/name mangling → zero overlap with your app’s symbols.

---

## Example 5: Cold path size pressure (observational)

### Input

A function with a rare error path that aborts vs a tiny hot return.

### Commands

```bash
clang -O2 -fprofile-use=pgo.profdata -S -emit-llvm app.c -o app.ll
# Inspect whether cold blocks sink / outlines appear under your target options
```

### Expected result

Hot path straightened; cold path less aggressively optimized for speed.

### Why it fires

PSI + placement/size heuristics.

### Counterexample

Forcing training to always take the “error” path flips what the optimizer considers hot.

---

## Example 6: ProfileSummary awareness

### Commands

```bash
llvm-profdata show pgo.profdata | head -20
```

### Expected result

Summary totals / function list.

### Why it fires

Indexed profile carries the data PSI will use.

### Counterexample

Empty profdata → nothing to show.
