# Swift Operators

This wiki covers Swift’s operator types and the assignment operator.

## Operator Types
Operators manipulate values (operands) and are classified by the number of targets they affect:

- **Unary**: Act on one target.
  - *Prefix*: Before the target (e.g., `!b`).
  - *Postfix*: After the target (e.g., `c!`).
- **Binary**: Act on two targets, placed between them (infix, e.g., `2 + 3`).
- **Ternary**: Act on three targets. Swift has one: the ternary conditional (`a ? b : c`).

**Examples:**
```swift
let a = -5      // Unary prefix: negates 5
let b = true
let c = !b      // Unary prefix: false
let d: Int? = 10
let e = d!      // Unary postfix: unwraps 10
let sum = 1 + 2 // Binary infix: 3
let ternary = (b ? 1 : 0)  // Ternary: 0
```

## Assignment Operator
The assignment operator (`=`) sets or updates a variable’s value with another value.

- Assigns the right side to the left side.
- Can decompose tuples into multiple variables.
- Unlike C, it doesn’t return a value, preventing confusion with `==`.

### Basic Assignment
**Example:**
```swift
let b = 10
var a = 5
a = b  // a is now 10
```

### Tuple Assignment
**Example:**
```swift
let (x, y) = (1, 2)  // x is 1, y is 2
```

### No Return Value
**Example:**
```swift
// if x = y {  // Error: = doesn’t return a value
//     print("Invalid")
// }
if x == y {  // Use == for comparison
    print("Valid")
}
```

## Arithmetic Operators
Swift supports four standard arithmetic operators for all number types:

- **Addition (+)**: Adds numbers or concatenates strings.
- **Subtraction (-)**: Subtracts numbers.
- **Multiplication (*)**: Multiplies numbers.
- **Division (/)**: Divides numbers.

Unlike C/Objective-C, Swift prevents overflow by default. Use overflow operators (e.g., `&+`) to opt in.

## Remainder Operator
The remainder operator (`%`) calculates how many multiples of `b` fit into `a` and returns the leftover value.

- Known as modulo in other languages, but Swift’s behavior with negative numbers makes it a remainder operation.
- Formula: `a = (b x multiplier) + remainder`.
- Ignores the sign of `b` for negative `b`.

It seems like you might be asking for a "quick wiki" or concise explanation related to the comparison operators and ternary conditional operator in Swift, perhaps in a Git-friendly format (like Markdown for a GitHub wiki). If I’ve misunderstood, feel free to clarify! Below is a concise, Markdown-formatted summary suitable for a Git wiki page based on the information you provided:

## Comparison Operators

Swift provides the following comparison operators, each returning a `Bool` value (`true` or `false`):

- **Equal to**: `a == b`
- **Not equal to**: `a != b`
- **Greater than**: `a > b`
- **Less than**: `a < b`
- **Greater than or equal to**: `a >= b`
- **Less than or equal to**: `a <= b`

### Examples
```swift
1 == 1   // true
2 != 1   // true
2 > 1    // true
1 < 2    // true
1 >= 1   // true
2 <= 1   // false
```

### Usage in Conditional Statements
Comparison operators are commonly used in `if` statements:
```swift
let name = "world"
if name == "world" {
    print("hello, world")
} else {
    print("I'm sorry \(name), but I don't recognize you")
}
// Output: "hello, world"
```

### Tuple Comparison
Tuples are compared left-to-right, value-by-value, if the types match and the operator applies:
```swift
(1, "zebra") < (2, "apple")   // true (1 < 2)
(3, "apple") < (3, "bird")    // true ("apple" < "bird")
(4, "dog") == (4, "dog")      // true
```
- Works for tuples with `<`, `>`, `<=`, `>=`, `==`, `!=` if all elements support the operator.
- Limitation: `<` doesn’t work with `Bool` (e.g., `("blue", false) < ("purple", true)` errors).
- Standard library supports tuples up to 6 elements; beyond that, implement custom operators.

### Note
- To compare tuples, they must have the same number of elements and the same data types.
- For equality operators (== and !=), all elements must be compared.
- For other operators (e.g., <, >, <=, >=), comparison stops at the first differing element in each tuple.

### Identity Operators
- `===`: Tests if two references point to the same object.
- `!==`: Tests if two references point to different objects.

---

## Ternary Conditional Operator

The ternary operator (`question ? answer1 : answer2`) is a concise alternative to an `if-else` statement.

### Syntax
- If `question` is `true`, evaluates and returns `answer1`.
- If `question` is `false`, evaluates and returns `answer2`.

### Example
```swift
let contentHeight = 40
let hasHeader = true
let rowHeight = contentHeight + (hasHeader ? 50 : 20)
// rowHeight = 90
```

### Equivalent `if-else`
```swift
let contentHeight = 40
let hasHeader = true
let rowHeight: Int
if hasHeader {
    rowHeight = contentHeight + 50
} else {
    rowHeight = contentHeight + 20
}
// rowHeight = 90
```

### Notes
- Provides concise code but can reduce readability if overused.
- Avoid nesting multiple ternary operators in one statement.

# Swift Range Operators

Range operators in Swift provide shortcuts to express a sequence of values.

## Closed Range Operator (`a...b`)
- **Definition**: Includes all values from `a` to `b` (inclusive).
- **Requirement**: `a` must not be greater than `b`.
- **Use Case**: Iterating over a complete range, e.g., in `for-in` loops.
- **Example**:
  ```swift
  for index in 1...5 {
      print("\(index) times 5 is \(index * 5)")
  }
  // Output: 1 times 5 is 5, ..., 5 times 5 is 25
  ```

## Half-Open Range Operator (`a..<b`)
- **Definition**: Includes values from `a` up to, but not including, `b`.
- **Requirement**: `a` must not be greater than `b`. If `a == b`, the range is empty.
- **Use Case**: Working with zero-based indices, like arrays.
- **Example**:
  ```swift
  let names = ["Anna", "Alex", "Brian", "Jack"]
  for i in 0..<names.count {
      print("Person \(i + 1) is \(names[i])")
  }
  // Output: Person 1 is Anna, ..., Person 4 is Jack
  ```

## One-Sided Ranges
- **Definition**: Extends indefinitely in one direction from a specified value.
- **Forms**:
  - `a...`: From `a` to infinity.
  - `...a`: From negative infinity to `a` (inclusive).
  - `..<a`: From negative infinity up to, but not including, `a`.
- **Use Cases**: Array slicing, infinite ranges with conditions.
- **Examples**:
  ```swift
  let names = ["Anna", "Alex", "Brian", "Jack"]
  for name in names[2...] {  // From index 2 to end
      print(name)
  }
  // Output: Brian, Jack

  for name in names[...2] {  // From start to index 2
      print(name)
  }
  // Output: Anna, Alex, Brian

  for name in names[..<2] {  // From start up to (not including) index 2
      print(name)

Below is a concise, Markdown-formatted summary of Swift's logical operators (`!`, `&&`, `||`), suitable for a GitHub wiki page. It distills the key points from your input into a clear and structured format.

---

# Swift Logical Operators

Logical operators manipulate Boolean values (`true` and `false`). Swift supports three standard operators:

- **Logical NOT (`!`)**
- **Logical AND (`&&`)**
- **Logical OR (`||`)**

## Logical NOT Operator (`!a`)
- **Definition**: Inverts a Boolean value (`true` → `false`, `false` → `true`).
- **Syntax**: Prefix operator, no space before the operand.
- **Example**:
  ```swift
  let allowedEntry = false
  if !allowedEntry {
      print("ACCESS DENIED")
  }
  // Output: ACCESS DENIED ("not allowedEntry" is true)
  ```
- **Tip**: Use clear variable names to avoid confusion.

## Logical AND Operator (`a && b`)
- **Definition**: Returns `true` only if both operands are `true`.
- **Short-Circuit**: If the left operand is `false`, the right isn’t evaluated.
- **Example**:
  ```swift
  let enteredDoorCode = true
  let passedRetinaScan = false
  if enteredDoorCode && passedRetinaScan {
      print("Welcome!")
  } else {
      print("ACCESS DENIED")
  }
  // Output: ACCESS DENIED (false because passedRetinaScan is false)
  ```

## Logical OR Operator (`a || b`)
- **Definition**: Returns `true` if at least one operand is `true`.
- **Short-Circuit**: If the left operand is `true`, the right isn’t evaluated.
- **Example**:
  ```swift
  let hasDoorKey = false
  let knowsOverridePassword = true
  if hasDoorKey || knowsOverridePassword {
      print("Welcome!")
  } else {
      print("ACCESS DENIED")
  }
  // Output: Welcome! (true because knowsOverridePassword is true)
  ```

## Combining Logical Operators
- **Syntax**: Chain `&&` and `||` for compound expressions.
- **Associativity**: Left-associative (evaluates leftmost subexpression first).
- **Example**:
  ```swift
  if enteredDoorCode && passedRetinaScan || hasDoorKey || knowsOverridePassword {
      print("Welcome!")
  } else {
      print("ACCESS DENIED")
  }
  // Output: Welcome! (true because knowsOverridePassword is true)
  ```
- **Interpretation**: `(enteredDoorCode && passedRetinaScan)` OR `hasDoorKey` OR `knowsOverridePassword`.

## Explicit Parentheses
- **Purpose**: Enhances readability in complex expressions.
- **Example**:
  ```swift
  if (enteredDoorCode && passedRetinaScan) || hasDoorKey || knowsOverridePassword {
      print("Welcome!")
  } else {
      print("ACCESS DENIED")
  }
  // Output: Welcome!
  ```
- **Benefit**: Clarifies `(enteredDoorCode && passedRetinaScan)` as a distinct condition.

## Notes
- **Short-Circuit Evaluation**: Optimizes by skipping unnecessary checks.
- **Readability**: Favor parentheses over brevity for clarity.
