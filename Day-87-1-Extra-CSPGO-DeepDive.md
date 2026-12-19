# Day 87 Extra: CSPGO / CSSPGO — Deep Dive

Pair with [Day-87-0-CSPGO.md](Day-87-0-CSPGO.md) and examples.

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

## Instrumentation CS-PGO

Grep clang for `fcs-profile` and follow plumbing into BackendUtil / PGO passes. Separate mentally from ordinary `-fprofile-generate`. The late instrumentation round exists because pre-inline counters cannot see caller-specialized clones.

## `SampleContextTracker`

[https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleContextTracker.cpp) stores context-keyed samples and answers queries as the sample-profile pass inlines and remaps. Flat profiles leave it idle.

## Profile shape

Nested callsite records encode stacks. `llvm-profgen` + LBR build them. No LBR → shallow context.

## Debugging matrix

| Issue | Check |
|-------|-------|
| CS flags ignored | clang driver version |
| “CSSPGO” but flat | profile lacks nests |
| Tracker unused | options / profile version |

## Reading plan

1. Grep `fcs-profile` in clang. 2. Grep `SampleContextTracker` in llvm. 3. Run one related lit test. 4. Write a 5-line comparison table.

## Lab

Fleet without instrumented bins → CSSPGO. Controlled microbench → instr CS-PGO is plausible. Say which and why out loud.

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

### Study checkpoint 28

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 29

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 30

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 31

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 32

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.

### Study checkpoint 33

Open one linked source path from this note on llvm-project main and skim a symbol. Run one Hands-on/Examples command and record a keyword you observed in the output.
