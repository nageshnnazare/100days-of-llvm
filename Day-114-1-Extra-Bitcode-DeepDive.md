# Day 114 Extra: Bitcode deep dive

Related notes: [main Bitcode note](Day-114-0-Bitcode.md) · [examples](Day-114-2-Extra-Bitcode-Examples.md)

## Why this deserves a deeper look

Bitcode looks opaque when opened in a hex editor because meaning is distributed across block context.
The same record number cannot be understood without the current block and the reader’s schema.
Understanding that context makes `llvm-bcanalyzer` output much less mysterious.
It also explains why a reader can be compatible with an older stream while refusing a newer feature.
The writer and reader are a pair of evolving schema implementations, not generic protobuf endpoints.

## Diagram

```text
                         +----------------------+
                         | LLVM Module objects  |
                         | types, values, MD    |
                         +----------+-----------+
                                    |
             write                  v                  read
+----------------+       +----------------------+       +----------------+
| BitcodeWriter  | ----> | bitstream cursor     | ----> | BitcodeReader  |
| block policy   |       | BC | abbrevs | IDs   |       | block dispatch |
+----------------+       | nested block stack   |       +--------+-------+
                         +----------+-----------+                |
                                    |                            v
                         +----------v-----------+       +----------------+
                         | module block         |       | reconstructed   |
                         | function blocks      |       | Module          |
                         | summary block        |       +----------------+
                         +----------------------+
```

The writer maps in-memory objects to a cursor that maintains block and abbreviation state.
The reader reverses that mapping while maintaining a stack of nested block contexts.
Value IDs are stream-local references and are not source-level names or persistent object addresses.
The summary block shares the container but has a distinct purpose and interpretation.
This layered view is different from the main pipeline diagram because it emphasizes parser state.

## Bitstream mechanics

A bitstream writes fields at a chosen bit width rather than requiring every field to occupy a byte.
Blocks can change the code width used to read entries and can align at boundaries.
An unabbreviated record has an encoding that identifies its record code and operands.
An abbreviation can mix fixed-width fields, variable-width integers, arrays, and blobs.
The writer chooses abbreviations when their definition costs less than repeatedly spelling records.
The reader must reject malformed widths, invalid block exits, and impossible record shapes.

Block IDs provide a namespace for the record vocabulary.
Entering a block pushes parsing state; exiting it restores the parent state.
Nested blocks let the stream group a function body or a metadata region inside a module.
The physical bit layout is an implementation detail, but nesting is a semantic aid for the parser.

## Module reconstruction

The reader normally needs type information before it can construct many constants and instructions.
It may read a declaration or a forward reference before the defining body is fully available.
Placeholders and deferred resolution allow the reader to handle legal forward references.
Once the referenced entity is known, the reader replaces or resolves the temporary representation.
This is why a record dump alone is not equivalent to a usable `Module`.

Instruction records encode enough information to recreate operands, flags, metadata attachments, and ordering.
Basic-block and value numbering is local to the stream’s module/function representation.
Names are optional presentation data and should not be confused with the identity used by records.
The reader also has to preserve attributes and module flags whose semantics affect later passes.

## Abbreviations in practice

An abbreviation is useful when a record shape repeats many times.
For example, a record can encode an opcode followed by several integer operands using a fixed layout.
The definition itself consumes space, so a one-off record may remain unabbreviated.
The writer can use different choices in different revisions without changing the reconstructed IR.
Therefore byte-for-byte comparison is a poor test for semantic equivalence.

Abbreviations also make hand-decoding fragile.
A tool that understands only the container but not the current abbreviation table can report structure without decoding all meaning.
`llvm-bcanalyzer` is valuable precisely because it knows enough of the bitstream conventions to summarize those decisions.

## Compatibility boundary

The reader contains compatibility code for changes such as added records, altered encodings, and legacy forms.
That code is not an eternal guarantee that every historical `.bc` file remains readable.
A producer can also emit target-specific or feature-specific information that an older consumer does not know.
Build systems should pin or coordinate LLVM tool versions when exchanging bitcode.
Long-lived archival data should include a strategy for re-encoding or preserving the producer environment.

A successful read is not proof that the module is appropriate for the current target.
The target triple, data layout, CPU features, and module flags still affect downstream interpretation.
Run the verifier and inspect target metadata when debugging a cross-version or cross-target transfer.

## ThinLTO summary boundary

ThinLTO needs a compact view of definitions, calls, linkage, and import/export facts.
Writing that view as a summary block avoids loading every full function body during the thin link.
The index planner reads summaries, decides imports, and schedules backend work.
Backends later read full modules and apply the decisions.
The summary is thus a planning representation inside the bitcode container, not a replacement for IR.

This distinction matters when diagnosing a file that contains a summary.
An analyzer may report summary structures even though a normal disassembler still needs the module block.
A summary-only artifact and a full module have different consumers and operational purposes.

## Reading the implementation

Start in
[BitcodeWriter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp)
by identifying the public module-writing entry points and the helpers that emit blocks.
Follow the functions that serialize types, constants, metadata, and function bodies.
Then inspect
[BitcodeReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Reader/BitcodeReader.cpp)
for the matching block readers and record dispatch.
Search for block and record enum names to connect writer calls to reader cases.
Use function and class names rather than unstable source positions when taking notes.

The implementation also has compatibility paths that are easier to understand after the normal path.
First trace a tiny module with one opaque pointer load.
Then add metadata, attributes, a global, and a second function to see more record families.
Finally inspect a ThinLTO-produced file when the build supports it.

## Diagnostic strategy

1. Check whether the file begins with the expected bitcode magic.
2. Run `llvm-bcanalyzer` to separate container corruption from semantic reconstruction.
3. Run `llvm-dis` to test whether a normal reader can rebuild textual IR.
4. Run `opt -passes=verify` on the reconstructed module.
5. Compare target triple, data layout, and module flags with the consumer’s expectations.
6. Recreate the file with matching producer and consumer versions.

A failure at step two suggests truncation or a container problem.
A failure at step three suggests unsupported or malformed records, or an input that is not a full module.
A verifier failure after successful disassembly is a separate issue: the serialized objects may be readable but semantically invalid.
Keep those diagnoses distinct.

## Small thought experiment

Suppose two files disassemble to the same function and one file is twice as large.
That does not automatically indicate a different optimization result.
The larger file may use fewer abbreviations, retain more names, or contain a summary and extra metadata.
Conversely, equal sizes do not prove equal IR.
Semantic comparison should use reconstructed IR, module flags, and relevant metadata.

Suppose an old reader reports an unknown block.
The correct response is not to reinterpret its records as a known block by guesswork.
The block may carry new semantics whose omission would silently miscompile later passes.
Rejecting or using a compatible fallback is safer than pretending the schema is stable.

## Takeaways

Bitcode is a nested, abbreviated bitstream that serializes LLVM IR objects.
Block context and stream-local IDs are central to decoding.
The reader reconstructs a module; it does not merely expose bytes.
The ThinLTO summary is a separate planning block in the same broad container family.
`BC` identifies the format, but it does not make the format an all-time ABI.
When debugging, pair structural analysis with disassembly and verification.
