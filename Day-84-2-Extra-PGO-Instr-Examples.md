# Day 84 Extra: PGO Instrumentation — Examples

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Main: [Day-84-0-PGO-Instrumentation.md](Day-84-0-PGO-Instrumentation.md).

---

## Diagram

```text
   compile -fprofile-generate

   br i1 %c, label %t, label %e
        |
        v
   counter in a global array
   incremented on the edge

   run the instrumented binary
   on representative inputs
        |
        v
   default.profraw  ->  llvm-profdata merge
        |
        v
   default.profdata
```

Instrumentation PGO inserts a counter on control-flow edges and in function entries. A training run increments those counters. `llvm-profdata merge` turns the raw file into a profile the compiler can read. The counters measure the training run, not production, so a training input that never takes a cold error path will teach the compiler that the path does not exist.

## Example 1: End-to-end IR PGO generate + merge

### Input

```c
int hot(int x) { return x + 1; }
int cold(int x) { return x - 1; }
int main(int argc, char **argv) {
  int s = 0;
  for (int i = 0; i < 100000; ++i)
    s += (argc > 1) ? hot(s) : cold(s);
  return s;
}
```

### Commands

```bash
clang -fprofile-generate -O2 pgo.c -o pgo
LLVM_PROFILE_FILE=pgo.profraw ./pgo
llvm-profdata merge -output=pgo.profdata pgo.profraw
llvm-profdata show pgo.profdata | head -30
```

### Expected result

`pgo.profraw` created; merged `pgo.profdata` shows functions with non-zero counts. With no args, `cold` dominates; with an arg, `hot` dominates.

### Why it fires

IR instrumentation + runtime dump + merge.

### Counterexample

```bash
clang -fprofile-instr-generate -O2 pgo.c -o pgo_fe
# ... produce fe.profdata ...
clang -fprofile-use=fe.profdata -O2 pgo.c -o nope   # wrong family pairing
```

Do not feed frontend profdata to IR `-fprofile-use`.

---

## Example 2: See `llvm.instrprof` in IR

### Input

```c
int f(int x) {
  if (x > 0) return x;
  return -x;
}
```

### Commands

```bash
clang -fprofile-generate -O1 -S -emit-llvm f.c -o f.prof.ll
grep instrprof f.prof.ll | head
```

### Expected result

Calls/intrinsics related to `instrprof` appear in the IR (exact form depends on lowering stage).

### Why it fires

Generate pipeline runs the instrumentation pass.

### Counterexample

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
grep instrprof f.ll || echo "none (expected)"
```

Disabling LLVM passes skips IR PGO insertion even if you forget that generate needs the pass to run—use a normal `-fprofile-generate` emit for this experiment.

---

## Example 3: `LLVM_PROFILE_FILE` pattern for parallel runs

### Commands

```bash
clang -fprofile-generate -O2 pgo.c -o pgo
LLVM_PROFILE_FILE='raw/pgo-%p.profraw' mkdir -p raw && ./pgo & ./pgo & wait
llvm-profdata merge -output=merged.profdata raw/*.profraw
```

### Expected result

Multiple raw files (distinct PIDs); merge combines counters.

### Why it fires

Filename pattern avoids clobbering.

### Counterexample

Two processes writing the same `default.profraw` without merging support—lost or corrupted profiles.

---

## Example 4: Frontend instrumentation is a different tool

### Commands

```bash
clang -fprofile-instr-generate -fcoverage-mapping -O0 cov.c -o cov
LLVM_PROFILE_FILE=cov.profraw ./cov
llvm-profdata merge -output=cov.profdata cov.profraw
llvm-cov show ./cov -instr-profile=cov.profdata | head
```

### Expected result

Coverage display works with the instr-generate + coverage-mapping pair.

### Why it fires

Frontend instrumentation + coverage mapping are designed together.

### Counterexample

Expecting `llvm-cov` to work off a pure `-fprofile-generate` IR PGO profile the same way—coverage mapping needs the frontend coverage pipeline.

---

## Example 5: `llvm_profile_set_filename`

### Input

```c
int llvm_profile_set_filename(const char *);
int main(void) {
  llvm_profile_set_filename("custom.profraw");
  return 0;
}
```

### Commands

```bash
clang -fprofile-generate -O2 name.c -o name
./name
ls custom.profraw
```

### Expected result

Profile written to `custom.profraw` instead of default.

### Why it fires

Runtime API overrides the output path.

### Counterexample

Calling the API *after* the profile has already been finalized at exit handlers in weird orders—set the name early.
