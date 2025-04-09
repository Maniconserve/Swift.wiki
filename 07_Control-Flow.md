# Swift Control Flow Wiki

## Introduction to Control Flow
- Swift provides various control flow tools to manage the execution of code.
- Includes loops (`for-in`, `while`), conditionals (`if`, `switch`), and control transfer statements (`break`, `continue`, etc.).
- Used to perform tasks repeatedly or conditionally based on logic.

## For-In Loops
- Iterates over a sequence (e.g., arrays, ranges, strings).
- Syntax: `for item in sequence { /* code */ }`.
- **Key Points**:
  - Works with any iterable sequence.
  - Use `_` if the loop variable isn’t needed: `for _ in 1...5 { /* code */ }`.
  - Example: `for number in 1...3 { print(number) }` prints 1, 2, 3.

## While Loops
- Executes code as long as a condition is true.
- Two forms:
  1. **`while`**: Evaluates condition before each iteration.
     - Syntax: `while condition { /* code */ }`.
  2. **`repeat-while`**: Runs at least once, evaluates condition after.
     - Syntax: `repeat { /* code */ } while condition`.
- **Key Points**:
  - `while` may never run if the condition is false initially.
  - `repeat-while` guarantees at least one execution (similar to `do-while` in other languages).

## Conditional Statements
### If
- Executes code if a condition is true.
- Syntax: `if condition { /* code */ } else { /* other code */ }`.
- **Key Points**:
  - Supports multiple `else if` branches.
  - Conditions must be Boolean expressions (no implicit conversion from numbers).
  - Example: `if temperature > 0 { print("Above freezing") }`.

### Switch
- Matches a value against multiple patterns and executes corresponding code.
- Syntax: `switch value { case pattern: /* code */ default: /* code */ }`.
- **Key Points**:
  - Exhaustive: must cover all possible cases or include `default`.
  - No implicit fallthrough (unlike C-style switches).
  - Supports complex patterns:
    - **Value Binding**: `case let x:` binds the value to a variable.
    - **Where Clause**: `case let x where x > 0:` adds a condition.
    - **Intervals**: `case 1...10:` matches ranges.
    - **Tuples**: `case (0, 0):` matches specific tuple values.
  - Example:
    ```swift
    let point = (1, 1)
    switch point {
    case (0, 0): print("Origin")
    case (_, 0): print("X-axis")
    default: print("Somewhere else")
    }
    ```

## Control Transfer Statements
- Alters the flow of execution in loops or switches.
- Includes: `continue`, `break`, `fallthrough`, `return`, and labeled statements.
- **Key Points**:
  1. **`continue`**:
     - Skips the rest of the current loop iteration and starts the next one.
     - Example: `for i in 1...5 { if i == 3 { continue } print(i) }` skips 3.
  2. **`break`**:
     - Exits the loop or switch entirely.
     - Example: `for i in 1...5 { if i == 3 { break } print(i) }` stops at 2.
  3. **`fallthrough`**:
     - Forces a switch case to fall through to the next case (optional, unlike C).
     - Example:
       ```swift
       switch 1 {
       case 1: print("One")
       fallthrough
       case 2: print("Two")
       default: print("Other")
       }
       ```
       Outputs "One" and "Two".
  4. **`return`**:
     - Exits a function and optionally returns a value.
     - Example: `func test() { return }`.
  5. **Labeled Statements**:
     - Adds a label to a loop or switch for targeted control transfer.
     - Syntax: `label: while condition { /* code */ }`.
     - Useful with nested loops: `break label` or `continue label`.
