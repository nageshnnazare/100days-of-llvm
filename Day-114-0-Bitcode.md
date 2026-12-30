# Day 114: Bitcode

Extras: [deep dive](Day-114-1-Extra-Bitcode-DeepDive.md) · [examples](Day-114-2-Extra-Bitcode-Examples.md)

## Why

LLVM IR is useful as text, but text is bulky and expensive to parse.
Bitcode is the compact serialization used for many IR-producing and IR-consuming workflows.
It lets a compiler, a build cache, or an LTO pipeline move a module without reparsing assembly syntax.
The format is a bitstream containing nested blocks and integer records.
It is an encoding of LLVM IR, not a promise that every future LLVM release reads every old file.
Compatibility is best-effort within a practical version window, so producers and consumers should normally be kept compatible.
The format also carries information that is awkward to express as a flat textual listing, such as abbreviation definitions and summary data.

The important mental model is “serialized module,” not “native object file.”
Bitcode still contains target-independent or target-aware LLVM IR depending on what produced it.
It does not by itself perform linking, register allocation, or final instruction encoding.

## Diagram

```text
+-------------+       +------------------+       +-------------+
| module.ll   | ----> | llvm-as          | ----> | module.bc   |
| textual IR  |       | BitcodeWriter    |       | bitstream   |
+-------------+       +------------------+       +-------------+
       ^                       |                       |
       |                       v                       v
+-------------+       +------------------+       +----------------------+
| llvm-dis    | <---- | BitcodeReader   | <---- | module block          |
| textual IR  |       | records -> IR   |       | + ThinLTO summary     |
+-------------+       +------------------+       +----------------------+
                                  ^
                                  |
                         +----------------+
                         | llvm-bcanalyzer|
                         | blocks/records |
                         +----------------+
```

The writer turns a module into a bitstream, while the reader reconstructs a module from that stream.
`llvm-dis` uses the reader and prints the reconstructed IR; it does not merely decode text bytes.
The module block contains ordinary IR records, and a separate summary block can be present for ThinLTO.
`llvm-bcanalyzer` examines the container structure and record vocabulary without being a normal IR pretty-printer.
The arrows are logical data flow, not a claim that all tools use exactly one process boundary.

## The idea

LLVM bitcode uses a bitstream container with a small header and nested blocks.
The familiar magic prefix is `BC`, represented by the bit pattern that identifies LLVM bitcode.
Inside the stream, a block has an ID, a sequence of records, and possibly child blocks.
Records are compact integer tuples whose interpretation depends on the current block.
Abbreviations assign shorter encodings to recurring record shapes.
The reader enters blocks, reads abbreviation definitions, dispatches records, and builds LLVM objects.
The writer makes corresponding choices while walking modules, globals, functions, metadata, and attributes.

This design separates the mechanics of a compact stream from the semantic schema of LLVM IR.
Changing a record or adding a block is therefore a format evolution issue as well as a reader/writer issue.
Malformed input must be rejected rather than allowed to create an invalid module.
The bitcode reader also has to account for version differences and feature flags.

## Where in the pipeline

Front ends commonly create textual or in-memory LLVM IR.
`llvm-as` serializes textual IR into bitcode using the writer.
Clang can emit a bitcode object directly, and LTO pipelines commonly receive bitcode inside object-like inputs.
An optimizer such as `opt` can read bitcode, transform the module, and write another bitcode stream.
`llvm-dis` reads bitcode when a human wants to inspect its IR.
The linker and LTO libraries may use bitcode readers without invoking the command-line tools.
Native code generation happens later, after a consumer has obtained an IR module.

ThinLTO adds a planning artifact to this pipeline.
The ThinLTO summary is serialized in a dedicated summary block rather than being ordinary instructions.
The index can be read during a thin link and used to plan imports before parallel backends compile modules.
That summary does not turn bitcode into a native object, and it is not interchangeable with the whole module.

## Core concepts

**Bitstream.** A bit-oriented container provides code widths, block scopes, records, and abbreviations.

**Magic.** The `BC` signature lets a consumer recognize the format before interpreting records.

**Block.** A block groups records with a semantic ID and can contain nested blocks.

**Record.** A record is an opcode-like ID plus integer fields; a block gives those fields meaning.

**Abbreviation.** An abbreviation describes a compact encoding for a recurring record pattern.

**Module block.** It carries the serialized module-level and function-level IR information.

**Summary block.** It carries index information used by ThinLTO; it is a distinct part of the bitcode stream.

**Reader and writer.** `BitcodeReader` validates and reconstructs; `BitcodeWriter` assigns records and emits.

**Versioning.** LLVM releases evolve the schema. “Bitcode” is not a stable cross-decade ABI.

## Algorithm or walk

1. The producer creates or receives an LLVM `Module`.
2. The writer emits the bitcode signature and stream header.
3. It opens the module block and writes module flags, types, globals, aliases, metadata, and functions.
4. Repeated shapes can use abbreviation definitions so later records consume fewer bits.
5. Function bodies are written as blocks whose records refer to values and types through stream-local IDs.
6. If a summary is requested, the writer emits the separate summary information needed by the ThinLTO index.
7. A reader checks the signature and stream structure before accepting records.
8. It enters each block, interprets record IDs in that block’s schema, and resolves forward references as required.
9. It materializes types, constants, functions, metadata, and attributes into an LLVM module.
10. The resulting module is validated or handed to the next consumer.

The exact record order and internal abbreviations are implementation details.
The stable debugging approach is to inspect the stream with `llvm-bcanalyzer` and compare reconstructed IR with `llvm-dis`.
A failed read can indicate truncation, a mismatched producer, a corrupt record, or an unsupported feature.

## Code map

The primary writer implementation is
[BitcodeWriter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp).
It contains the machinery that walks IR objects and emits blocks and records.
The primary reader implementation is
[BitcodeReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Reader/BitcodeReader.cpp).
It contains block parsing, record interpretation, compatibility handling, and module reconstruction.
The public bitcode interfaces are adjacent to these implementations in the LLVM Bitcode library.
The command-line tools `llvm-as`, `llvm-dis`, and `llvm-bcanalyzer` are useful entry points for experiments.
Search by block names and record IDs when following a path from a tool into the library.
Do not rely on source line numbers: names and surrounding responsibilities are more durable.

## Worked example

Start with a tiny function written with an opaque pointer:

```llvm
define i32 @add1(ptr %p) {
entry:
  %x = load i32, ptr %p, align 4
  %y = add i32 %x, 1
  ret i32 %y
}
```

`llvm-as` encodes the module, its function type, the opaque pointer operand, the load, the add, and the return.
The stream records identify types and values by compact references rather than repeating textual spellings.
`llvm-dis` reads the records and prints an equivalent textual module.
The printed module can use a different harmless ordering or formatting while preserving the same IR semantics.
`llvm-bcanalyzer` can show the blocks and record statistics without pretending that each integer is self-describing.

The opaque `ptr` is important here.
The pointer type itself does not encode the pointee type; the load’s result type is explicitly `i32`.
Bitcode must serialize that modern IR type model rather than silently converting it to typed pointers.

## Hands-on

Create `load.ll` with the example above, then assemble and disassemble it:

```bash
llvm-as load.ll -o load.bc
llvm-dis load.bc -o load.roundtrip.ll
llvm-bcanalyzer load.bc
```

Compare `load.ll` and `load.roundtrip.ll` as IR, not as byte-for-byte text.
The analyzer output should identify a module and function-related structure.
To obtain input from C with the requested recipe, use:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes load.c -o load.ll
llvm-as load.ll -o load.bc
```

Use matching LLVM tool versions for a clean experiment.
If a command rejects the file, inspect the first diagnostic before assuming the bitstream is corrupt.

## Pitfalls

Do not call bitcode a stable ABI across many years; compatibility is best-effort within a window.
Do not treat `.bc` as a native executable or an ELF/Mach-O object.
Do not infer record meaning without knowing the containing block and the LLVM revision.
Do not hand-edit bitcode; regenerate it from IR or source.
Do not confuse ThinLTO summary records with the complete function bodies.
Do not use typed-pointer syntax in new examples when opaque pointers are the requested IR model.
Do not compare disassembly formatting as though it were a canonical serialization.
Do not ignore target triples and data layouts when judging whether two reconstructed modules are operationally equivalent.

## Neighbors

The LLVM IR language reference explains the semantic objects that bitcode serializes.
The Bitcode library is the serialization layer between IR objects and a compact stream.
LTO consumes bitcode and may additionally consume a ThinLTO summary.
Object writers serialize machine-code-level artifacts, which are a different format family.
`llvm-bcanalyzer` is the structural inspection neighbor; `llvm-dis` is the semantic text view.
The verifier is a useful next step when debugging a module reconstructed from an unusual producer.
Version-control and build-cache systems should record the producer/consumer LLVM versions alongside cached bitcode.

## Check yourself (with answers)

1. Is bitcode a stable ABI across all LLVM releases?

   **Answer:** No. It has compatibility mechanisms, but compatibility is best-effort within a practical window.

2. What does the `BC` magic identify?

   **Answer:** An LLVM bitcode stream, before its blocks and records are interpreted.

3. What is the role of an abbreviation?

   **Answer:** It gives a compact encoding for recurring record layouts.

4. Is the ThinLTO summary the same thing as the complete module?

   **Answer:** No. It is separate summary/index information used for ThinLTO planning.

5. Which tool is primarily a structural bitstream inspector?

   **Answer:** `llvm-bcanalyzer`; `llvm-dis` instead reconstructs and prints IR.

6. In `load i32, ptr %p`, where is the loaded value type stated?

   **Answer:** It is the explicit `i32` result/type operand; `ptr` is opaque.

7. What happens after a reader reconstructs a module?

   **Answer:** A verifier, optimizer, LTO component, or code generator can consume it.

8. Why should a cache record LLVM versions with bitcode?

   **Answer:** The bitcode schema evolves, so producer and consumer compatibility cannot be assumed indefinitely.
