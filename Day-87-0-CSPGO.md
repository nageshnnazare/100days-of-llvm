# Day 87: Context-Sensitive PGO (two mechanisms)

Context matters: the same function inlined into a hot caller and a cold caller should not share one averaged profile. LLVM has **two different** context-sensitive mechanisms—do not conflate them. Extras: [Day-87-1-Extra-CSPGO-DeepDive.md](Day-87-1-Extra-CSPGO-DeepDive.md), [Day-87-2-Extra-CSPGO-Examples.md](Day-87-2-Extra-CSPGO-Examples.md).

## Why this exists

Ordinary PGO (Days 84–86) is largely **context-insensitive** at the function level: one entry-count vector for `@foo` merges all callers. If `@foo` is hot from `@server_path` but cold from `@init_path`, the average lies to both. After inlining, clones need the **caller’s** context.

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

## The idea — keep these separate

### 1) Instrumentation CS-PGO

A second instrumentation/use round after inlining:

- `-fcs-profile-generate` / `-fcs-profile-use`
- Implemented via [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp)

### 2) CSSPGO (context-sensitive sample PGO)

Sample profiles with calling context, usually with pseudo-probes:

- `SampleContextTracker` in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp)
- Same callee can have different samples per callsite context

Typical CSSPGO pipeline:

```bash
clang -O2 -fpseudo-probe-for-profiling -gline-tables-only app.c -o app
perf record -b -o perf.data ./app
llvm-profgen --help   # then convert perf.data → app.prof with context options your version documents
clang -O2 -fprofile-sample-use=app.prof app.c -o app2
```

## Where it sits (tools and pass names)

| Mechanism | Flags / tools | Key code |
|-----------|---------------|----------|
| Instr CS-PGO | `-fcs-profile-generate`, `-fcs-profile-use` | `PGOInstrumentation.cpp` |
| CSSPGO | probes + `-fprofile-sample-use` + `llvm-profgen` + `perf` | `SampleProfile.cpp`, `SampleContextTracker.cpp` |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

## Core concepts

### Why averaging hurts

Hot caller H and cold caller C both call `helper`. Insensitive profiles make `helper` look medium; both inlined clones inherit the lie. Context-sensitive counts keep H hot and C cold.

### Context strings (CSSPGO)

The tracker maps caller-stack identity → samples. Probes stabilize identities across opts.

### Instrumentation CS counters

Still InstrProf-shaped; distinguished by CS generate/use flags and post-inline counter placement—not sample profiles.

## Algorithm or pipeline walk

**Instr CS-PGO:** generate (CS) → train → merge → `-fcs-profile-use`.

**CSSPGO:** probe build → `perf -b` → `llvm-profgen` → `-fprofile-sample-use`.

## Code map + GitHub links

| Role | Path |
|------|------|
| Instr CS-PGO | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp) |
| Sample apply | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) |
| Context tracker | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp) |

## Worked example

Nested samples `hot:helper` ≫ `cold:helper` steer guided inlining/annotation differently than a flat total on `helper`.

## Reading order

1. This note. 2. Day-87-1. 3. Day-87-2. 4. `SampleContextTracker.h`. 5. Day 86 probes.

## Hands-on

```bash
clang -fcs-profile-generate -### -c empty.c 2>&1 | head
# Prefer llvm/test for CSSPGO demos if perf is unavailable
```

## Pitfalls

- Mixing the two mechanisms’ vocabulary or file formats.
- CSSPGO without LBR/probes.
- CS instrumentation trained on the wrong post-inline shape.

## Neighbors

Days 84–86; Day 88 BOLT; ThinLTO hotness.

## Check yourself

1. Two mechanisms? Instr CS-PGO vs CSSPGO.
2. Instr flags? `-fcs-profile-generate` / `-fcs-profile-use`.
3. Tracker? `SampleContextTracker`.
4. Why context? Avoid hot/cold averaging.
5. CSSPGO collect? `perf` + `llvm-profgen` + probes.

## Glossary

| Term | Meaning |
|------|---------|
| CS-PGO | Usually instrumentation context-sensitive PGO |
| CSSPGO | Context-sensitive sample PGO |
| Context string | Caller-stack key |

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

### Study checkpoint 8

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 9

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 10

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 11

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 12

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 13

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 14

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 15

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 16

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 17

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 18

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 19

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 20

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 21

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 22

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 23

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 24

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 25

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 26

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 27

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.
