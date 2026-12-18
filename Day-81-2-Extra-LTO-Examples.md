# Day 81 Extra: Full LTO — Examples

Generate ordinary IR for study with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

LTO itself needs `-flto` at compile **and** link. Concepts: [Day-81-0-LTO.md](Day-81-0-LTO.md).

---

## Diagram

```text
   a.c -> a.o (bitcode)        b.c -> b.o (bitcode)
              \                    /
               \                  /
                v                v
                 +--------------+
                 | linker + LTO |
                 +--------------+
                        |
            merge all IR into one Module
                        |
            ordinary -O2/-O3 pipeline
            (inliner can see across the
             old file boundary)
                        |
                        v
                    one native object
                        |
                        v
                    final link
```

Full LTO concatenates the IR of every translation unit and runs the normal optimization pipeline on that one module. The inliner, IPSCCP, and GlobalDCE then see across what used to be separate files. The cost is memory and time: one process holds the whole program. ThinLTO exists to get most of that win without the merge.

## Example 1: Static helper inlined across TUs only with `-flto`

### Input

```c
/* a.c */
static int mul3(int x) { return x * 3; }
int pipe(int x) { return mul3(x); }

/* b.c */
int pipe(int);
int sink(int x) { return pipe(x) + 1; }
```

### Commands

```bash
# No LTO
clang -O2 -c a.c b.c
clang -O2 a.o b.o -o no_lto
nm no_lto | grep -E 'pipe|sink|mul3' || true

# Full LTO
clang -flto=full -O2 -c a.c b.c
clang -flto=full -O2 a.o b.o -o with_lto
```

To inspect IR mid-LTO, prefer `llvm-lto2` with save-temps from an LLVM test pattern, or lld `--save-temps` when available:

```bash
clang -flto=full -O2 -c a.c -o a.o
clang -flto=full -O2 -c b.c -o b.o
clang -flto=full -O2 -Wl,--save-temps a.o b.o -o with_lto
# Look for *.0.0.preopt.bc / *.0.2.internalize.bc style temps (names vary by lld version)
llvm-dis <temps> -o - | grep -n mul3
```

### Expected result

- Without LTO: `sink` calls `pipe`; `mul3` is not visible in `b.o`; no inlining of `mul3` into `sink`.
- With full LTO: after merge + internalization, `mul3`/`pipe` can be inlined into `sink`, often collapsing toward `x*3+1` subject to inliner thresholds.

### Why it fires

LTO merges IR so the static `mul3` and `sink` share one module; internalization removes ABI barriers for non-exported symbols; the regular inliner runs.

### Counterexample

```c
/* a.c — exported, may be overridden / interposed */
__attribute__((visibility("default")))
int mul3(int x) { return x * 3; }
```

If the symbol must remain interposable or externally overrideable, the optimizer cannot freely internalize/inline as if it were `static`. LTO still helps other symbols, but this one stays constrained.

---

## Example 2: Confirm bitcode at `-flto -c`

### Input

```c
/* t.c */
int add(int a, int b) { return a + b; }
```

### Commands

```bash
clang -flto=full -O2 -c t.c -o t.o
file t.o
llvm-bcanalyzer -dump t.o 2>/dev/null | head
# On some platforms the .o is a wrapped bitcode; llvm-dis may need extraction
```

### Expected result

`file` reports LLVM bitcode or an object wrapping bitcode (Mach-O with bitcode section, ELF with LLVMBC, etc., depending on OS). It is not a fully codegend native-only object in the usual non-LTO sense.

### Why it fires

`-flto=full -c` stops at bitcode emission for the LTO pipeline.

### Counterexample

```bash
clang -O2 -c t.c -o t_native.o
file t_native.o
```

Native object only—no LTO bitcode for the linker to optimize.

---

## Example 3: Dead static eliminated across files

### Input

```c
/* unused.c */
static int dead_helper(int x) { return x ^ 0x55; }
int live(int x) { return x + 1; }

/* main.c */
int live(int);
int main(void) { return live(0); }
```

### Commands

```bash
clang -flto=full -O2 -c unused.c main.c
clang -flto=full -O2 unused.o main.o -o prog
nm prog | grep dead_helper || echo "dead_helper gone (expected)"
```

### Expected result

`dead_helper` does not appear in the final binary; `live` may be inlined into `main`.

### Why it fires

After merge, the static is unreferenced; GlobalDCE / internalization remove it. Without LTO, `dead_helper` might still vanish within `unused.o`, but the point is the combined module sees the whole call graph.

### Counterexample

Take the address of `dead_helper` and store it in an exported global array used from another non-LTO object—resolution must keep it alive.

---

## Example 4: `llvm-lto2` smoke (tool existence)

### Input

Use any two bitcode files:

```bash
clang -flto=full -O2 -c a.c -o a.o
clang -flto=full -O2 -c b.c -o b.o
llvm-lto2 run -o combined.o a.o b.o \
  -r a.o,pipe,plx \
  -r a.o,mul3,l \
  -r b.o,sink,plx \
  -r b.o,pipe,l
# Exact -r resolution syntax must match symbol names; copy from llvm/test/LTO/
```

### Expected result

Either a successful combined object, or a clear resolution error. The learning goal is the `-r` resolution model: prevailing (`p`), live (`l`), exported (`x`), etc. (letter meanings are documented in `llvm-lto2` help / tests—confirm against your version’s `--help`).

### Why it fires

`llvm-lto2` is the unit-test driver for the LTO API.

### Counterexample

Omitting resolutions for defined symbols causes `llvm-lto2` to reject the run—resolutions are mandatory for the modern LTO API.

---

## Quick checklist

| Check | Command idea |
|-------|----------------|
| LTO at compile | `clang -flto=full -O2 -c` + `file` |
| LTO at link | same `-flto` on the final `clang` link line |
| Cross-TU static inline | Example 1 |
| Tooling | `llvm-lto2`, lld `--save-temps` |
