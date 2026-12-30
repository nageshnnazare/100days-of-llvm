# Day 114 Extra: Bitcode examples

Related notes: [main Bitcode note](Day-114-0-Bitcode.md) · [deep dive](Day-114-1-Extra-Bitcode-DeepDive.md)

## Diagram

```text
+----------------+     assemble      +----------------+     disassemble    +----------------+
| source .ll     | ----------------> | serialized .bc | ----------------> | roundtrip .ll  |
| opaque ptr     |                   | BC + blocks   |                   | reconstructed  |
+----------------+                   +-------+--------+                   +--------+-------+
                                             |                                     |
                                             v                                     v
                                    +------------------+                   +------------------+
                                    | bcanalyzer view  |                   | verifier / opt   |
                                    | structure only   |                   | semantic checks  |
                                    +------------------+                   +------------------+
```

The “before” side is textual IR and the “after” side is reconstructed textual IR.
The bitcode file between them is a serialization boundary, not an optimization boundary.
`llvm-bcanalyzer` observes the structure, while `llvm-dis` reconstructs IR.
The verifier checks the result after decoding rather than proving the byte stream is useful by itself.

## Example 1: Assemble and round-trip an opaque pointer

Create `load.ll`:

```llvm
define i32 @load_one(ptr %p) {
entry:
  %x = load i32, ptr %p, align 4
  %y = add i32 %x, 1
  ret i32 %y
}
```

Run:

```bash
llvm-as load.ll -o load.bc
llvm-dis load.bc -o load.roundtrip.ll
opt -passes=verify load.roundtrip.ll -o /dev/null
```

**Expected result:** Assembly succeeds, disassembly produces equivalent IR, and verification exits successfully.
**Why:** The writer serializes the module and the reader rebuilds its type, value, and instruction objects.
The pointer is opaque; `i32` is the explicit load result type.
**Counterexample:** Replacing `ptr %p` with an invented typed-pointer form can fail on a modern opaque-pointer configuration.

## Example 2: Inspect blocks and records

Use the bitcode from Example 1:

```bash
llvm-bcanalyzer load.bc
llvm-bcanalyzer -dump load.bc
```

**Expected result:** The analyzer reports a bitstream with LLVM blocks and records, and the dump exposes structural details.
**Why:** Analyzer output is useful for seeing module/function nesting and record frequency without treating the file as text.
Record numbers require block context; an integer in the dump is not a self-describing instruction.
**Counterexample:** `cat load.bc` is not a meaningful way to inspect IR because the bytes are not textual assembly.

## Example 3: Use the requested IR recipe

Create `source.c`:

```c
int load_one(const int *p) {
  return *p + 1;
}
```

Generate IR exactly at the front-end boundary:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes source.c -o source.ll
llvm-as source.ll -o source.bc
llvm-dis source.bc -o source.roundtrip.ll
```

**Expected result:** Clang emits textual LLVM IR, `llvm-as` creates bitcode, and `llvm-dis` prints a readable round trip.
**Why:** The recipe isolates front-end IR generation before ordinary optimization passes, making serialization easier to study.
The emitted IR may contain target-specific attributes and names that differ from this hand-written example.
**Counterexample:** `clang -O2 -c source.c` normally produces a native object, not a `.bc` stream for `llvm-dis`.

## Example 4: Compare semantic output, not bytes

```bash
llvm-as load.ll -o load-a.bc
llvm-dis load-a.bc -o load-a.ll
llvm-as load-a.ll -o load-b.bc
cmp load-a.bc load-b.bc || true
diff -u load-a.ll load.roundtrip.ll
```

**Expected result:** The textual IR is equivalent, while byte identity is an implementation detail and may or may not hold.
**Why:** Abbreviation choices, names, metadata ordering, and writer revisions can change serialization without changing semantics.
Use the verifier and IR comparison for a meaningful test.
**Counterexample:** Treating `cmp` success as the only correctness criterion makes harmless writer changes look like semantic regressions.

## Example 5: A malformed or truncated stream

Make a copy and truncate it outside the source of truth:

```bash
cp load.bc broken.bc
python3 -c 'p="broken.bc"; b=open(p,"rb").read(); open(p,"wb").write(b[:-8])'
llvm-bcanalyzer broken.bc
llvm-dis broken.bc -o /dev/null
```

**Expected result:** At least one tool reports an unexpected end, invalid block, or another parse diagnostic.
**Why:** Nested blocks and records require complete bitstream state; truncation cannot be repaired by guessing.
The exact diagnostic depends on where the cut intersects the stream.
**Counterexample:** A file beginning with `BC` is not necessarily a valid complete module; magic only identifies the format family.

## Example 6: Show that bitcode is not native code

```bash
file load.bc
llvm-dis load.bc -o -
llc load.bc -filetype=obj -o load.o
file load.o
```

**Expected result:** The first file is identified as LLVM bitcode, while `llc` produces a target object after code generation.
**Why:** Bitcode stores LLVM IR and is consumed by a code generator before native instructions exist.
`load.o` is a separate object-file format and has target-specific sections and relocations.
**Counterexample:** Passing `load.o` to `llvm-dis` is the wrong direction; an object is not a full LLVM IR bitcode module.

## Example 7: Verify target metadata

```bash
llvm-dis load.bc -o - | rg 'target triple|target datalayout|define'
```

**Expected result:** Any target triple, data layout, and function definitions present in the module are printed.
**Why:** The reader restores module metadata that downstream code generation may depend on.
An empty or generic target setting is still information and should not be silently replaced.
**Counterexample:** Assuming that a bitcode file is target-neutral just because its instructions are LLVM IR can produce a bad cross-target build.

## Example 8: Summary is not a function body

When a build creates ThinLTO inputs, inspect an input with:

```bash
llvm-bcanalyzer thinlto-input.bc
llvm-dis thinlto-input.bc -o thinlto-input.ll
```

**Expected result:** A full input can expose both ordinary module structure and summary-related structure; disassembly still concerns IR.
**Why:** ThinLTO summaries are separate index information used to plan imports and backend work.
The exact analyzer labels depend on LLVM version and how the input was produced.
**Counterexample:** A summary record is not evidence that the full function body has been replaced by a summary.

## Example 9: A version mismatch experiment

Use one toolchain to write and another, if installed, to read:

```bash
llvm-as --version
llvm-dis --version
llvm-as load.ll -o versioned.bc
llvm-dis versioned.bc -o -
```

**Expected result:** Matching tools normally succeed; an older or otherwise incompatible reader may reject a newer feature or emit a compatibility diagnostic.
**Why:** The bitcode schema evolves and compatibility is best-effort within a window.
Record both tool versions when reporting a failure.
**Counterexample:** Do not conclude that all old files are unreadable merely because one feature is unsupported; compatibility paths may handle many older forms.

## Example 10: Keep opaque pointers explicit

```llvm
define i64 @read64(ptr %p) {
entry:
  %v = load i64, ptr %p, align 8
  ret i64 %v
}
```

```bash
llvm-as read64.ll -o read64.bc
llvm-dis read64.bc -o -
```

**Expected result:** The module assembles with an opaque pointer and an explicit `i64` load type.
**Why:** Opaque pointers make the memory operation’s accessed type explicit at the instruction rather than in the pointer type.
This is the form to preserve when studying serialization on current LLVM.
**Counterexample:** `ptr` does not mean the reader can infer every access type without looking at each instruction.
