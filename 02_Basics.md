# Swift Basics for Beginners

This wiki covers the fundamental concepts of Swift, including data types, constants, variables, and more.

## Data Types
Swift provides several built-in data types:
- **Int**: Whole numbers (e.g., 42, -23)
- **Double**: 64-bit floating-point numbers (e.g., 3.14159)
- **Bool**: Boolean values (`true` or `false`)
- **String**: Text (e.g., "Hello")

Swift also supports advanced types:
- **Tuples**: Group multiple values (e.g., `(404, "Not Found")`)
- **Optionals**: Handle the absence of a value (e.g., `String?`)

**Example:**
```swift
let age: Int = 25
let pi: Double = 3.14159
let isActive: Bool = true
let name: String = "Alice"
let status: (Int, String) = (200, "OK")
let optionalNumber: Int? = nil
```

## Constants and Variables
- **Constants** (`let`): Values that don’t change.
- **Variables** (`var`): Values that can change.

**Example:**
```swift
let maxAttempts = 10  // Constant
var currentAttempt = 0  // Variable
currentAttempt = 1    // Allowed
// maxAttempts = 11   // Error: Cannot change a constant
```

## Declaring Constants and Variables
Use `let` for constants and `var` for variables. You can declare them with or without an initial value (if assigned later).

**Example:**
```swift
let maxLogins = 5
var loginCount = 0

var environment = "development"
let loginLimit: Int
if environment == "development" {
    loginLimit = 100
} else {
    loginLimit = 10
}
```

## Type Annotations
Specify a type using a colon (`:`) after the name. Swift often infers types, but annotations clarify intent.

**Example:**
```swift
var message: String = "Hello"
var red, green, blue: Double  // Multiple variables of the same type
red = 0.5
```

## Naming Rules
Names can include Unicode characters but not whitespace, math symbols, or start with a number.

**Example:**
```swift
let π = 3.14159
let 你好 = "Hello"
var friendlyWelcome = "Hello!"
friendlyWelcome = "Bonjour!"
```

## Printing Values
Use `print()` to output values. String interpolation (`\()`) embeds variables in strings.

**Example:**
```swift
let greeting = "Hi!"
print(greeting)  // Prints "Hi!"
print("The greeting is \(greeting)")  // Prints "The greeting is Hi!"
```

## Comments
- Single-line: `//`
- Multi-line: `/* ... */` (supports nesting)

**Example:**
```swift
// Single-line comment
/* Multi-line
   comment */
/* Outer comment
   /* Nested comment */
   End of outer */
```

## Integers
Swift offers signed (`Int`) and unsigned (`UInt`) integers in 8, 16, 32, and 64-bit sizes. Use `Int` for general purposes.

**Example:**
```swift
let minUInt8 = UInt8.min  // 0
let maxUInt8 = UInt8.max  // 255
let number: Int = 42
```

## Floating-Point Numbers
- **Double**: 64-bit, higher precision
- **Float**: 32-bit, lower precision

**Example:**
```swift
let doublePi: Double = 3.14159
let floatPi: Float = 3.14
```

## Type Inference
Swift infers types from initial values, reducing the need for explicit annotations.

**Example:**
```swift
let meaningOfLife = 42      // Inferred as Int
let pi = 3.14159            // Inferred as Double
let combined = 3 + 0.14159  // Inferred as Double
```

## Numeric Literals
Integers can be decimal, binary (`0b`), octal (`0o`), or hexadecimal (`0x`). Floats support exponents.

**Example:**
```swift
let decimal = 17
let binary = 0b10001      // 17
let octal = 0o21          // 17
let hex = 0x11            // 17
let float = 1.25e2        // 125.0
let hexFloat = 0xF.4p0    // 15.25
let readable = 1_000_000  // 1000000
```

## Numeric Type Conversion
Convert types explicitly to avoid errors.

**Example:**
```swift
let twoThousand: UInt16 = 2_000
let one: UInt8 = 1
let result = twoThousand + UInt16(one)  // Converts one to UInt16

let three = 3
let piPart = 0.14159
let pi = Double(three) + piPart  // 3.14159
let intPi = Int(pi)              // 3
print(3+0.91) //Literals(which are not constants and variables) doesn't need explicit conversion
```

## Type Aliases
Use `typealias` to create alternative names for types.

**Example:**
```swift
typealias AudioSample = UInt16
let maxAudio = AudioSample.max  // 65535
```

## Booleans
`Bool` represents `true` or `false`, used in conditionals.

**Example:**
```swift
let isValid = true
if isValid {
    print("Valid!")  // Prints "Valid!"
} else {
    print("Invalid!")
}
```