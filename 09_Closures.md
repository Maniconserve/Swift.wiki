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

Below is a GitHub Wiki-style markdown representation of the key topics and points about Swift trailing closures, capturing values, reference types, escaping closures, and autoclosures from the provided text. Each section is organized as a topic with concise bullet points summarizing the important details.

---

# Swift Closures Advanced 

## 1. Trailing Closures
- **Definition**: A closure written after a function call’s parentheses when it’s the final argument.
- **Syntax**: Omit the argument label for the first trailing closure; place it after `()`:
  ```swift
  func someFunctionThatTakesAClosure(closure: () -> Void) {
      closure()
  }
  someFunctionThatTakesAClosure { print("Hello") } // Trailing closure
  ```
- **No Parentheses**: If the closure is the only argument, omit `()` entirely:
  ```swift
  let reversedNames = names.sorted { $0 > $1 }
  ```
- **Use Case**: Ideal for long closures (e.g., `map(_:)`):
  ```swift
  let strings = numbers.map { (number) -> String in
      var number = number
      var output = ""
      repeat {
          output = digitNames[number % 10]! + output
          number /= 10
      } while number > 0
      return output
  }
  // strings = ["OneSix", "FiveEight", "FiveOneZero"]
  ```
- **Multiple Closures**: First trailing closure has no label; subsequent ones need labels:
  ```swift
  loadPicture(from: someServer) { picture in
      someView.currentPicture = picture
  } onFailure: {
      print("Couldn't download the next picture.")
  }
  ```

---

## 2. Capturing Values
- **Mechanism**: Closures capture constants/variables from their surrounding context by reference.
- **Example**: Nested function capturing values:
  ```swift
  func makeIncrementer(forIncrement amount: Int) -> () -> Int {
      var runningTotal = 0
      func incrementer() -> Int {
          runningTotal += amount
          return runningTotal
      }
      return incrementer
  }
  let incrementByTen = makeIncrementer(forIncrement: 10)
  print(incrementByTen()) // 10
  print(incrementByTen()) // 20
  ```
- **Persistence**: Captured values persist beyond the outer function’s scope.
- **Optimization**: Swift may capture copies if values aren’t mutated.
- **Independent Instances**: Each closure has its own captured references:
  ```swift
  let incrementBySeven = makeIncrementer(forIncrement: 7)
  print(incrementBySeven()) // 7
  print(incrementByTen())   // 30
  ```

---

## 3. Closures Are Reference Types
- **Behavior**: Assigning a closure to a variable/constant sets a reference to it, not a copy.
- **Example**: Multiple references to the same closure share state:
  ```swift
  let alsoIncrementByTen = incrementByTen
  print(alsoIncrementByTen()) // 40
  print(incrementByTen())     // 50
  ```
- **Implication**: The closure’s internal state (e.g., `runningTotal`) is shared across references.

---

## 4. Escaping Closures
- **Definition**: A closure that outlives the function it’s passed to (e.g., called after the function returns).
- **Syntax**: Mark with `@escaping`:
  ```swift
  var completionHandlers: [() -> Void] = []
  func someFunctionWithEscapingClosure(completionHandler: @escaping () -> Void) {
      completionHandlers.append(completionHandler)
  }
  ```
- **Use Case**: Common in asynchronous operations (e.g., completion handlers).
- **Self Capture**:
  - **Classes**: Explicit `self` or capture list `[self]` required to avoid reference cycles:
    ```swift
    class SomeClass {
        var x = 10
        func doSomething() {
            someFunctionWithEscapingClosure { self.x = 100 }
            someFunctionWithNonescapingClosure { x = 200 }
        }
    }
    ```
  - **Structs/Enums**: Can’t capture mutable `self` in escaping closures due to value semantics:
    ```swift
    struct SomeStruct {
        var x = 10
        mutating func doSomething() {
            someFunctionWithEscapingClosure { x = 100 } // Error
        }
    }
    ```

---

## 5. Autoclosures
- **Definition**: Automatically wraps an expression into a closure with no arguments.
- **Syntax**: Use `@autoclosure`:
  ```swift
  func serve(customer customerProvider: @autoclosure () -> String) {
      print("Now serving \(customerProvider())!")
  }
  serve(customer: customersInLine.remove(at: 0)) // "Now serving Ewa!"
  ```
- **Benefit**: Delays evaluation until the closure is called:
  ```swift
  let customerProvider = { customersInLine.remove(at: 0) }
  print(customersInLine.count) // 5
  print(customerProvider())    // "Chris"
  ```
- **Escaping Autoclosures**: Combine `@autoclosure` and `@escaping`:
  ```swift
  var customerProviders: [() -> String] = []
  func collectCustomerProviders(_ customerProvider: @autoclosure @escaping () -> String) {
      customerProviders.append(customerProvider)
  }
  collectCustomerProviders(customersInLine.remove(at: 0))
  print(customerProviders[0]()) // "Barry"
  ```
