# Day 116 Extra: LLD and LTO handoff examples

Related notes: [main LLD note](Day-116-0-LLD.md) · [deep dive](Day-116-1-Extra-LLD-DeepDive.md)

## Diagram

```text
BEFORE: separate compilation                 AFTER: ThinLTO link

+--------+   +--------+                     +--------+   +--------+
| a.c    |   | b.c    |                     | a.o IR |   | b.o IR |
+---+----+   +---+----+                     +----+---+   +----+---+
    |            |                                \       /
    v            v                                 v     v
+-------+    +-------+                      +------------------+
| a.o   |    | b.o   |                      | LLD resolutions  |
| IR    |    | IR    |                      +--------+---------+
+---+---+    +---+---+                               |
    +------------+                                    v
                    +------------------+      +------+------+
                    | native final     | <----| Thin index  |
                    | link only        |      +------+------+
                    +------------------+             |
                                                     v
                                             +-------+--------+
                                             | parallel LLVM  |
                                             | backend jobs   |
                                             +-------+--------+
                                                     |
                                                     v
                                             +-------+--------+
                                             | final native   |
                                             | executable     |
                                             +----------------+
```

Before LTO, each source file can become a native object independently.
With ThinLTO, the object-like inputs retain IR and LLD supplies link resolutions to the index and backends.
The final output still comes from a native link after backend compilation.
The lower path is not a new IR pass inside LLD; it is a handoff to LLVM’s LTO library.

## Example 1: Build and link ThinLTO inputs

Create `a.c`:

```c
extern int helper(int);
int entry(int x) { return helper(x) + 1; }
```

Create `b.c`:

```c
int helper(int x) { return x * 2; }
int main(void) { return entry(3); }
```

Build with:

```bash
clang -flto=thin -O2 -c a.c -o a.o
clang -flto=thin -O2 -c b.c -o b.o
clang -flto=thin -O2 -fuse-ld=lld a.o b.o -o app
```

**Expected result:** The compile steps create LTO-capable object-like inputs and the link invokes the configured LLD/LTO path.
**Why:** ThinLTO keeps module summaries and lets the link plan cross-module imports before backend compilation.
The linker still resolves `helper`, `entry`, and runtime symbols according to target rules.
**Counterexample:** Compiling without `-flto` creates ordinary native objects, so the link has no LLVM IR to optimize.

## Example 2: Set ThinLTO jobs and cache

```bash
rm -rf .thinlto-cache
clang -flto=thin -O2 -fuse-ld=lld a.c b.c \
  -Wl,--thinlto-jobs=2 \
  -Wl,--thinlto-cache-dir=.thinlto-cache \
  -o app
ls .thinlto-cache
```

**Expected result:** The link uses at most the requested backend parallelism subject to toolchain policy and may populate the cache.
**Why:** Job count controls backend scheduling, while the cache stores reusable ThinLTO results when supported.
Cache contents and names are implementation details.
**Counterexample:** A cache directory alone does not prove a cache hit; the first build is normally cold and configuration changes can invalidate entries.

## Example 3: Compare a native-only link

```bash
clang -O2 -c a.c -o a-native.o
clang -O2 -c b.c -o b-native.o
clang -O2 -fuse-ld=lld a-native.o b-native.o -o app-native
```

**Expected result:** LLD performs a normal native link and does not read LLVM IR from these inputs.
**Why:** The objects already contain target code; ordinary linking resolves symbols and lays out sections without an LLVM backend.
This is the control experiment for a ThinLTO build.
**Counterexample:** “Built by Clang” does not imply “contains bitcode”; inspect the compile options and object contents.

## Example 4: Use the requested IR recipe before LTO

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes a.c -o a.ll
llvm-as a.ll -o a.bc
llvm-dis a.bc -o a.roundtrip.ll
```

**Expected result:** The front end emits readable IR, bitcode serializes it, and disassembly reconstructs equivalent IR.
**Why:** This isolates the bitcode boundary before a link and gives a way to inspect opaque pointer operations as `ptr`.
It does not by itself run ThinLTO or perform a final link.
**Counterexample:** A successful `llvm-as` command is not evidence that an ELF link will resolve every external symbol.

## Example 5: Exercise full LTO

```bash
clang -flto -O2 -c a.c -o a-full.o
clang -flto -O2 -c b.c -o b-full.o
clang -flto -O2 -fuse-ld=lld a-full.o b-full.o -o app-full
```

**Expected result:** The link can use a broader combined LTO view, subject to driver, target, and linker support.
**Why:** Full LTO differs from ThinLTO in planning granularity and can expose more module context to one optimization unit.
It still needs symbol resolutions and ends in native code generation.
**Counterexample:** Full LTO is not simply ThinLTO with `--thinlto-jobs=1`; their planning and memory behavior differ.

## Example 6: Tune LTO optimization level

```bash
clang -flto=thin -O2 -fuse-ld=lld a.c b.c \
  -Wl,--lto-O,1 -o app-lto1
clang -flto=thin -O2 -fuse-ld=lld a.c b.c \
  -Wl,--lto-O,3 -o app-lto3
```

**Expected result:** Both links can succeed while using different LTO optimization levels, if the installed LLD accepts the option spelling.
**Why:** The link-time optimization level is separate from the source compilation level in the command line.
Code size and performance can change, but exact differences are target- and version-dependent.
**Counterexample:** Do not assume every compiler driver forwards `-Wl,--lto-O,1` identically; inspect help and diagnostics for the installed tools.

## Example 7: Show a resolution failure

Create `missing.c`:

```c
extern int absent(int);
int call_absent(void) { return absent(7); }
```

```bash
clang -flto=thin -c missing.c -o missing.o
ld.lld missing.o -o missing-app
```

**Expected result:** The link reports an unresolved `absent` definition or another required runtime/startup symbol.
**Why:** LTO does not invent a definition; resolution still obeys linker semantics after the IR handoff.
The exact diagnostics depend on whether the driver or raw `ld.lld` command supplies startup objects.
**Counterexample:** A successful bitcode read cannot be used as evidence that symbol resolution succeeded.

## Example 8: Observe a cold and warm cache

```bash
rm -rf .thinlto-cache
clang -flto=thin -O2 -fuse-ld=lld a.c b.c \
  -Wl,--thinlto-cache-dir=.thinlto-cache -o first
clang -flto=thin -O2 -fuse-ld=lld a.c b.c \
  -Wl,--thinlto-cache-dir=.thinlto-cache -o second
```

**Expected result:** The second build may reuse backend results and run faster, although link and environment effects vary.
**Why:** ThinLTO caching avoids repeating compatible backend compilation.
A cache hit is conditional on matching inputs, resolutions, target, options, and cache policy.
**Counterexample:** A faster second command does not prove every backend was cached; measure with appropriate tracing if that distinction matters.

## Example 9: Confirm that IR uses opaque pointers

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes a.c -o a.ll
rg 'load .*ptr|store .*ptr|define .*ptr' a.ll
```

**Expected result:** Current LLVM IR commonly shows `ptr` operands for memory operations when the source requires them.
**Why:** Opaque pointers put the accessed type on instructions such as `load i32, ptr %p`, not in a typed pointer spelling.
This is the IR representation passed through bitcode and LTO.
**Counterexample:** No matching line can simply mean this small source did not generate the queried operation; it is not proof that LTO uses typed pointers.

## Example 10: Keep implementation evidence separate

```bash
ld.lld --help | rg 'lto|thinlto'
clang -### -flto=thin -fuse-ld=lld a.c b.c -o app 2>&1
```

**Expected result:** Help exposes supported option names, and the driver trace shows how it constructs the link command.
**Why:** Driver forwarding and linker support are version- and platform-dependent, so command inspection is stronger than assuming a generic recipe.
Use the trace to verify that LLD is actually selected.
**Counterexample:** Seeing `-flto` in a compile command does not prove the final link used LLD; the driver may select another linker.
