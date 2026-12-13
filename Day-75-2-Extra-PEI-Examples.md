# Day 75 Extra: PEI examples

## Diagram

```text
   function entry, after PEI

     push rbp
     mov  rbp, rsp
     sub  rsp, 32          ; frame for spills and locals
     ...
     use [rbp-8]           ; a spill slot
     ...
     mov  rsp, rbp
     pop  rbp
     ret

   the sub/add of rsp and the saves of
   callee-saved registers are inserted here,
   not by the allocator itself
```

Prologue/epilogue insertion builds the stack frame. The allocator assigned spill slots as abstract frame indices. PEI turns those indices into concrete offsets, saves callee-saved registers the function clobbers, and emits the instructions that adjust the stack pointer. A function with no spills and no calls can end up with no prologue at all.

## Example 1: Obvious frame

```c
int f(int n) {
  volatile int a[8];
  a[0] = n;
  return a[0] + a[7];
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
llc f.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=prologepilog -o /dev/null
```

**Expected:** Prolog adjusts SP; volatile array via frame offsets; epilog restores.

## Example 2: Tiny leaf / red zone possibility

```llvm
define i32 @leaf(i32 %x) {
  %y = add i32 %x, 1
  ret i32 %y
}
```

```bash
llc leaf.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often no `subq %rsp`—no frame needed. (Red zone discussion applies when there *are* locals but still leaf.)

## Example 3: Locals without call (red zone candidate)

```llvm
define i32 @leaf_local(i32 %x) {
  %p = alloca i32
  store i32 %x, ptr %p
  %v = load i32, ptr %p
  ret i32 %v
}
```

```bash
llc leaf_local.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** May access `[rsp-4]` style without adjusting rsp (red zone), depending on PEI decisions—or a small adjust. Read which your tree chose.

## Example 4: Stop after PEI MIR

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o -
```

**Expected:** No `%stack.` operands left; concrete `$rbp`/`$rsp` memory operands; prolog MIs present.

## Example 5 (counterexample): Pre-RA MIR still has abstract FIs

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

**Expected:** `%stack.*` still there. **Counterexample** to “frame offsets exist immediately after ISel.”

## Example 6: Windows triple contrast

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -o linux.s
llc f.ll -mtriple=x86_64-pc-windows-msvc -o win.s
diff -u linux.s win.s | head -n 60
```

**Expected:** Different prolog/epilog shapes / CSR conventions; no SysV red-zone assumptions on Windows.

## Example 7: Frame pointer forced

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -frame-pointer=all -o -
```

**Expected:** RBP save/setup even when omission might otherwise apply—useful to stabilize addressing when reading offsets.

## Example 8: Many CSRs pressure

```c
void g(int*,int*,int*,int*,int*,int*);
void lots(void) {
  int a=1,b=2,c=3,d=4,e=5,f=6;
  g(&a,&b,&c,&d,&e,&f);
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes lots.c -o lots.ll
llc lots.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Richer CSR save/restore around the call; larger frame than a leaf add.

## Example 9: Debug-pass structure for PEI

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'prolog|shrink|pei'
```

**Expected:** PEI (and possibly ShrinkWrap) named in the pipeline—anchors TargetPassConfig study.

## Example 10: Stop-before vs stop-after PEI

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=prologepilog -simplify-mir -o pre.mir
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o post.mir
rg '%stack' pre.mir post.mir || true
```

**Expected:** `%stack` present pre, gone post (pass name may need adjustment per `-debug-pass=Structure`).

## Example 11: CFI directives visible

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg '\\.cfi_' | head
```

**Expected:** `.cfi_startproc` / `.cfi_def_cfa` / offset directives paired with prolog adjustments.

## Example 12: Volatile local forces stack traffic

```llvm
define i32 @vol_local(i32 %x) {
  %p = alloca i32
  store volatile i32 %x, ptr %p
  %v = load volatile i32, ptr %p
  ret i32 %v
}
```

```bash
llc vol_local.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Real stack store/load surviving opts; frame or red-zone slot visible—good PEI teaching case with opaque pointers.

<!-- expanded -->
