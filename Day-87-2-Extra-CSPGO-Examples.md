# Day 87 Extra: CSPGO — Examples

Main: [Day-87-0-CSPGO.md](Day-87-0-CSPGO.md).

---

## Diagram

```text
   instrumentation CS-PGO                context-sensitive sample PGO

   profile key is a call path:           profile key is also a path,
   main->foo->bar  vs  foo->bar          recovered from samples plus
                                         pseudo-probes

   the same function bar can have
   two counts:

     hot when called from main
     cold when called from a logger

   inlining decisions use the count
   for this call site, not a single
   function total
```

Context-sensitive PGO keeps a separate profile for a function under different callers. Instrumentation CS-PGO (`-fcs-profile-generate`) records the call path in the counters. CSSPGO recovers the path from samples with `SampleContextTracker` and pseudo-probes. They are two mechanisms that produce the same kind of decision. A flat profile would inline `bar` the same way at every call site.

## Example 1: CS generate smoke

### Commands

```bash
clang -fcs-profile-generate -O2 app.c -o app_cs
```

### Expected result

Instrumented binary builds.

### Why it fires

CS instrumentation driver path.

### Counterexample

`-fprofile-generate` is ordinary IR PGO, not the CS late pipeline.

---

## Example 2: Wrong family pairing

### Commands

```bash
clang -fprofile-sample-use=cs.profdata -O2 -c app.c
```

### Expected result

Failure or useless apply.

### Why it fires

Sample ≠ InstrProf CS data.

### Counterexample

`-fcs-profile-use=cs.profdata`.

---

## Example 3: Nested sample profile via upstream Inputs

### Commands

```bash
head -40 llvm/test/Transforms/SampleProfile/Inputs/*nested* 2>/dev/null | head
opt -passes='sample-profile' -sample-profile-file=INPUT -S foo.ll -o out.ll
```

### Expected result

Context-aware FileCheck in matching tests.

### Why it fires

Nested samples + sample-profile.

### Counterexample

Flatten nests → lose context-specific decisions.

---

## Example 4: Probe substrate for CSSPGO

### Commands

```bash
clang -O2 -fpseudo-probe-for-profiling app.c -o app
```

### Expected result

Probe-enabled binary for later `llvm-profgen` matching.

### Why it fires

`-fpseudo-probe-for-profiling`.

### Counterexample

Sampling a non-probe build while expecting probe IDs.

---

## Example 5: Vocabulary check

### Commands

```bash
# In your notes, label one pipeline "instr CS-PGO" and one "CSSPGO" — never "CSPGO" alone
true
```

### Expected result

Clear labels.

### Why it fires

Prevents conflation.

### Counterexample

One slide saying CSPGO with a `perf` screenshot and `-fcs-profile-generate` in the footer.

### Study checkpoint 1

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 2

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 3

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 4

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 5

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 6

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 7

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.
