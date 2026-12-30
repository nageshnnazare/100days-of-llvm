# Day 118 Extra: MemorySanitizer examples

Main note: [Day-118-0-MSan.md](Day-118-0-MSan.md). Deep dive: [Day-118-1-Extra-MSan-DeepDive.md](Day-118-1-Extra-MSan-DeepDive.md).

These examples require a toolchain with MemorySanitizer support.  Exact report
wording and stack frames vary by compiler-rt revision and platform.

## Diagram

```text
 before initialization                 after initialization
 +-----------+   +----------+         +-----------+   +----------+
 | int x     |-->| poison   |         | int x = 0 |-->| clean    |
 +-----------+   +----------+         +-----------+   +----------+
       | branch              report          | branch          no report
       +----------------------->            +----------------->
```

The left program branches on an uninitialized object and reaches an MSan
diagnostic.  The right program writes the object first, so its shadow becomes
clean.  The application bytes may look identical in a debugger even when their
shadow states differ.  The report concerns definedness, not whether the address
is mapped.  Origin mode adds a history to the poisoned path.

## Example 1: Uninitialized branch

### Input

```c
int main(void) {
  int x;
  return x ? 0 : 1;
}
```

### Commands

```bash
clang -fsanitize=memory -g -O1 branch.c -o branch
./branch
```

### Expected result

MSan should report a use of uninitialized value at or near the branch.

### Why

The load of `x` is poisoned and the branch condition requires a defined value.

### Counterexample

Changing the declaration to `int x = 0;` makes the value initialized and should
remove this report.

## Example 2: Uninitialized array element

### Input

```c
int sum(void) {
  int a[4] = {1, 2, 3};
  return a[3];
}
int main(void) { return sum(); }
```

### Commands

```bash
clang -fsanitize=memory -g -O1 array.c -o array
./array
```

### Expected result

The omitted initializer leaves `a[3]` indeterminate, so consuming it can yield
an MSan report.

### Why

The shadow for the explicitly initialized elements is clean, while the
uninitialized element remains poisoned.

### Counterexample

Initializing all four elements, for example `{1, 2, 3, 0}`, removes the
specific source of poison.

## Example 3: Origin tracking

### Input

```c
int make(void) {
  int x;
  return x;
}
int main(void) {
  int y = make();
  return y + 1;
}
```

### Commands

```bash
clang -fsanitize=memory -fsanitize-memory-track-origins=2 -g -O1 origin.c -o origin
./origin
```

### Expected result

The report should include an origin stack or origin description in addition to
the use stack, depending on runtime support.

### Why

The uninitialized value is returned and copied before it is consumed.

### Counterexample

Returning a defined value, such as `return 0;`, gives the returned shadow a
clean state and removes this origin.

## Example 4: Library boundary

### Input

```c
#include <string.h>
int main(void) {
  char src[4] = {'a', 'b', 'c', 'd'};
  char dst[4];
  memcpy(dst, src, sizeof src);
  return dst[0] != 'a';
}
```

### Commands

```bash
clang -fsanitize=memory -g -O1 boundary.c -o boundary
./boundary
```

### Expected result

With a compatible MSan interceptor, `memcpy` propagates clean shadow and this
program should not report an uninitialized use.

### Why

The source bytes are initialized and a correctly modeled copy transfers their
shadow state to the destination.

### Counterexample

Calling a custom uninstrumented function that fills `dst` can leave its shadow
poisoned even when the machine bytes were written, producing a boundary issue.

## Example 5: Uninstrumented dependency

### Input

```c
extern int external_value(void);
int main(void) {
  int x = external_value();
  return x + 1;
}
```

### Commands

```bash
clang -fsanitize=memory -g -O1 -c main.c -o main.o
clang -fsanitize=memory main.o external.o -o mixed
./mixed
```

### Expected result

Behavior is not a valid MSan guarantee when `external.o` is uninstrumented.
The program may report, fail at the ABI boundary, or lose useful shadow state.

### Why

The ordinary return value does not carry the MSan metadata expected by the
instrumented caller.

### Counterexample

Compile the dependency with compatible MSan instrumentation and link the
complete instrumented program.

## Example 6: Compare with DFSan

### Input

```c
int main(void) {
  int x = 4;
  return x + 1;
}
```

### Commands

```bash
clang -fsanitize=dataflow -g -O1 labels.c -o labels
```

### Expected result

DFSan does not turn this into an MSan definedness test; it uses labels and
DFSan-specific interfaces.

### Why

DFSan tracks application-defined data labels, not initialization poison.

### Counterexample

Compiling with `-fsanitize=memory` selects MSan's distinct shadow and runtime
instead.

## Reading the output

Use `-g` for source-oriented stacks.

Use origin tracking only when its extra cost is worthwhile.

Treat the first report as a use site and follow the origin backward.

If a report points into a library call, verify whether that library is
instrumented or intercepted.

Do not “fix” a report by broadly suppressing the whole binary.

## Check yourself

1. What is the difference between a clean byte and an addressable byte?

   Answer: addressability says the address can be accessed; clean shadow says
   the value's bits have been initialized.

2. Why can `memcpy` be safe under MSan?

   Answer: a compatible interceptor or instrumentation copies the source
   shadow to the destination.

3. Why is a mixed build risky?

   Answer: uninstrumented code does not reliably exchange shadow and origin
   metadata with instrumented code.

4. What does origin mode provide?

   Answer: history that helps locate where poison was created or propagated.

