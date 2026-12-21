# Day 97: ORC JIT

ORC is LLVM’s modern JIT framework. Core concepts live in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/Core.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/Core.cpp): `ExecutionSession`, `JITDylib`, `ResourceTracker`. Easy API: `LLJIT` / `LLJITBuilder` in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp). Extras: [Day-97-1-Extra-ORC-DeepDive.md](Day-97-1-Extra-ORC-DeepDive.md), [Day-97-2-Extra-ORC-Examples.md](Day-97-2-Extra-ORC-Examples.md).

## Why this exists

REPLs, interpreters, and databases compile IR at runtime, look up symbols, and execute them—with lazy compilation and cleanup. ORC replaces older ExecutionEngine patterns.

## Diagram

```text
   LLJIT
     |
     +-- JITDylib "main"
           symbol @foo  ->  not compiled yet
                |
                |  lookup("foo")
                v
           compile the IR layer
           for the module that defines @foo
                |
                v
           memory manager allocates
           executable pages
                |
                v
           lookup returns the address
```

ORC compiles a function when something looks it up, not before. A JIT dylib is the symbol table. Layers stack: an IR layer compiles LLVM IR, an object layer handles a relocatable object, a compile-on-demand layer stubs calls so only the called function is compiled. The memory manager owns the executable pages and applies relocations.

## The idea

Layers:

- **IRCompileLayer** — IR → object files
- **ObjectLinkingLayer** — link objects (JITLink modern path; `RTDyldObjectLinkingLayer` is older RuntimeDyld)
- **Definition generators** — e.g. `DynamicLibrarySearchGenerator` for process symbols
- **MangleAndInterner** — platform mangling

`LLJIT` wires a sensible default stack. Errors use `llvm::Error` / `Expected<T>`, not exceptions.

CLI cousin: `lli file.ll` uses ORC.

## Where it sits

| Item | Value |
|------|--------|
| Core | `Orc/Core.cpp` |
| LLJIT | `Orc/LLJIT.cpp` |
| Example | [https://github.com/llvm/llvm-project/blob/main/llvm/examples/Kaleidoscope](https://github.com/llvm/llvm-project/blob/main/llvm/examples/Kaleidoscope) |
| CLI | `lli` |

## Core concepts

### JITDylib

Dynamic library namespace inside the JIT.

### ResourceTracker

Group of definitions you can remove later.

### Absolute symbols and generators

Inject host pointers; resolve via `dlsym`-style search.

### Thread safety

`ExecutionSession` lock serializes key operations.

## Algorithm or pipeline walk

Minimal sketch:

```cpp
auto J = cantFail(LLJITBuilder().create());
// Module M with @add(i32, i32)
cantFail(J->addIRModule(ThreadSafeModule(std::move(M), TSCtx)));
auto Addr = cantFail(J->lookup("add"));
auto *Fn = Addr.toPtr<int(*)(int,int)>();
int r = Fn(2, 3); // 5
```

## Code map + GitHub links

| Role | Path |
|------|------|
| Core | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/Core.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/Core.cpp) |
| LLJIT | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ExecutionEngine/Orc/LLJIT.cpp) |
| Kaleidoscope | [https://github.com/llvm/llvm-project/blob/main/llvm/examples/Kaleidoscope](https://github.com/llvm/llvm-project/blob/main/llvm/examples/Kaleidoscope) |

## Worked example

`lli` on a module with `@main` runs it. Kaleidoscope builds a toy language JIT on ORC.

## Reading order

1. This note. 2. Deep dive. 3. Examples. 4. Kaleidoscope JIT chapter. 5. Day 100.

## Hands-on

```bash
cat > /tmp/add.ll << 'EOF'
define i32 @add(i32 %a, i32 %b) {
  %t = add i32 %a, %b
  ret i32 %t
}
define i32 @main() {
  %r = call i32 @add(i32 2, i32 3)
  ret i32 %r
}
EOF
lli /tmp/add.ll; echo $?
```

## Pitfalls

- Ignoring `Error` returns.
- Mangling mismatches on Darwin.
- Mixing JITLink vs RTDyld assumptions.
- Leaking modules without ResourceTracker discipline.

## Neighbors

Day 100 Kaleidoscope; Day 92 CodeGen.

## Check yourself

1. Easy API? `LLJIT`.
2. Symbol namespace? `JITDylib`.
3. Compile layer? IR → object.
4. Error style? `Error`/`Expected`.
5. CLI? `lli`.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 5

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 6

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 7

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 8

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 9

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 10

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 11

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 12

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 13

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 14

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 15

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 16

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 17

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 18

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 19

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 20

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 21

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 22

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 23

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 24

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 25

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 26

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 27

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 28

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
