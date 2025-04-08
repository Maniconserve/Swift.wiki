Below is a concise and clear version of the content about **Tuples** and **Optionals** formatted for a Git wiki. Each section includes a brief explanation and a practical example.

---

# Swift Tuples and Optionals

This wiki explains Swift's **Tuples** for grouping values and **Optionals** for handling absent values.

## Tuples
Tuples group multiple values into a single compound value. The values can be of any type and don’t need to match.

- Useful for simple, related data (e.g., function return values).
- Not ideal for complex data structures (use classes or structs instead).

### Creating Tuples
**Example:**
```swift
let http404Error = (404, "Not Found")  // Type: (Int, String)
```

### Decomposing Tuples
Extract values into variables or constants using pattern matching or ignore parts with `_`.

**Example:**
```swift
let (statusCode, statusMessage) = http404Error
print("Code: \(statusCode)")      // Prints "Code: 404"
print("Message: \(statusMessage)") // Prints "Message: Not Found"

let (justCode, _) = http404Error
print("Code: \(justCode)")        // Prints "Code: 404"
```

### Accessing by Index
Use zero-based indices (e.g., `.0`, `.1`) to access elements.

**Example:**
```swift
print("Code: \(http404Error.0)")    // Prints "Code: 404"
print("Message: \(http404Error.1)")  // Prints "Message: Not Found"
```

### Named Tuples
Name elements when defining the tuple for clearer access.

**Example:**
```swift
let http200Status = (statusCode: 200, description: "OK")
print("Code: \(http200Status.statusCode)")      // Prints "Code: 200"
print("Message: \(http200Status.description)")   // Prints "Message: OK"
```

---

## Optionals
Optionals handle cases where a value might be absent. They are either a value of a specified type or `nil`.

- Defined with a `?` after the type (e.g., `Int?`).
- Used when a value might not exist (e.g., conversion failures).

### Creating Optionals
**Example:**
```swift
let possibleNumber = "123"
let convertedNumber = Int(possibleNumber)  // Type: Int?
```

### Setting to `nil`
`nil` represents the absence of a value. Only optionals can be `nil`.

**Example:**
```swift
var serverCode: Int? = 404
serverCode = nil  // Now has no value

var surveyAnswer: String?  // Automatically nil
```

### Checking for `nil`
Use `==` or `!=` to test if an optional has a value.

**Example:**
```swift
if convertedNumber != nil {
    print("Has a value!")  // Prints "Has a value!"
}
```

### Optional Binding
Use `if let` or `if var` to unwrap an optional and access its value safely.

**Example:**
```swift
if let actualNumber = Int(possibleNumber) {
    print("Value is \(actualNumber)")  // Prints "Value is 123"
} else {
    print("No value")
}
```

#### Same Name Unwrapping
Reuse the variable name for brevity.

**Example:**
```swift
let myNumber = Int(possibleNumber)  // Optional Int
if let myNumber {                   // Non-optional Int inside
    print("Number: \(myNumber)")    // Prints "Number: 123"
}
```

#### Multiple Bindings
Chain bindings with commas.

**Example:**
```swift
if let first = Int("4"), let second = Int("42"), first < second {
    print("\(first) < \(second)")  // Prints "4 < 42"
}
```

### Nil-Coalescing Operator (`??`)
Provide a default value if the optional is `nil`.

**Example:**
```swift
let name: String? = nil
let greeting = "Hello, " + (name ?? "friend") + "!"
print(greeting)  // Prints "Hello, friend!"
```

### Force Unwrapping (`!`)
Unwrap an optional forcefully, crashing if `nil`.

**Example:**
```swift
let number = Int(possibleNumber)!
print("Number: \(number)")  // Prints "Number: 123"

// let badNumber = Int("hello")!  // Crashes: nil value
```