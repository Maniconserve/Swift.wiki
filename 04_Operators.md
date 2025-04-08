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