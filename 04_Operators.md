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