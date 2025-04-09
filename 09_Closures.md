## 1. Overview of Closures
- **Definition**: Self-contained blocks of functionality that can be passed around and used in code.
- **Similarity**: Comparable to closures, anonymous functions, lambdas, or blocks in other languages.
- **Capturing**: Can capture and store references to constants/variables from their surrounding context (known as "closing over").
- **Memory Management**: Swift handles memory management for captured values automatically.
- **Forms**:
  - **Global Functions**: Named closures that don’t capture values.
  - **Nested Functions**: Named closures that can capture values from their enclosing function.
  - **Closure Expressions**: Unnamed closures with lightweight syntax that can capture values from context.

---

## 2. Closure Expressions
- **Purpose**: Provide a concise, inline way to write closures without full function declarations.
- **Optimizations**:
  - Infer parameter and return types from context.
  - Implicit returns for single-expression closures.
  - Shorthand argument names (e.g., `$0`, `$1`).
  - Trailing closure syntax (not detailed in this section but noted as an optimization).
- **Use Case**: Ideal for passing closures as arguments to functions/methods.

---

## 3. The Sorted Method
- **Description**: Swift’s `sorted(by:)` method sorts an array based on a provided closure, returning a new sorted array (original unchanged).
- **Closure Requirement**: Takes two arguments of the array’s type and returns a `Bool` (true if first value should come before second).
- **Example**: Sorting strings reverse alphabetically:
  ```swift
  let names = ["Chris", "Alex", "Ewa", "Barry", "Daniella"]
  func backward(_ s1: String, _ s2: String) -> Bool {
      return s1 > s2
  }
  let reversedNames = names.sorted(by: backward)
  // ["Ewa", "Daniella", "Chris", "Barry", "Alex"]
  ```

---

## 4. Closure Expression Syntax
- **General Form**:
  ```swift
  { (parameters) -> returnType in
      statements
  }
  ```
- **Details**:
  - Parameters can be in-out, no defaults allowed, variadic parameters need names, tuples can be used.
  - `in` keyword separates parameters/return type from body.
- **Example**:
  ```swift
  let reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in
      return s1 > s2
  })
  ```
- **Single-Line Option**: Body can be written on one line:
  ```swift
  let reversedNames = names.sorted(by: { (s1: String, s2: String) -> Bool in return s1 > s2 })
  ```

---

## 5. Inferring Type From Context
- **Mechanism**: Swift infers parameter and return types when a closure is passed as an argument, based on the expected type.
- **Simplification**: Omit `->` and parameter type annotations:
  ```swift
  let reversedNames = names.sorted(by: { s1, s2 in return s1 > s2 })
  ```
- **When to Specify**: Explicit types can be added for clarity or to avoid ambiguity.

---

## 6. Implicit Returns from Single-Expression Closures
- **Rule**: Single-expression closures can omit `return` if the expression’s result matches the expected return type.
- **Example**:
  ```swift
  let reversedNames = names.sorted(by: { s1, s2 in s1 > s2 })
  ```
- **Clarity**: Works because `s1 > s2` returns a `Bool`, matching `sorted(by:)`’s requirement.

---

## 7. Shorthand Argument Names
- **Feature**: Swift provides `$0`, `$1`, etc., as shorthand for closure arguments, inferred from context.
- **Simplification**: Omit argument list and `in` keyword:
  ```swift
  let reversedNames = names.sorted(by: { $0 > $1 })
  ```
- **Rules**: 
  - Highest `$n` determines number of arguments (e.g., `$1` implies 2 arguments).
  - Types inferred from expected function type.

---

## 8. Operator Methods
- **Concept**: Use operators (e.g., `>`) directly as closures if they match the required type.
- **Example**:
  ```swift
  let reversedNames = names.sorted(by: >)
  ```
- **How It Works**: Swift’s `String` defines `>` as `(String, String) -> Bool`, matching `sorted(by:)`’s needs.
- **Shortest Form**: Most concise way to write the closure.
