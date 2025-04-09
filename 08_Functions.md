## 1. Overview of Functions
- **Definition**: Self-contained code blocks that perform specific tasks.
- **Naming**: Functions are named to reflect their purpose; the name is used to call them.
- **Syntax Flexibility**: Swift supports simple C-style functions (no parameter names) to complex Objective-C-style methods (with parameter names and labels).
- **Function Type**: Every function has a type based on its parameter types and return type, usable like any other Swift type (e.g., passing functions as parameters or returning them).
- **Nesting**: Functions can be defined inside other functions for encapsulation.

---

## 2. Defining and Calling Functions
- **Syntax**: Defined with the `func` keyword, followed by the function name, parameters in parentheses, and an optional return type after `->`.
- **Parameters**: Named, typed inputs (e.g., `person: String`) that the function accepts.
- **Return Type**: Specifies the type of value returned (e.g., `-> String`); optional if no value is returned.
- **Calling**: Use the function name with arguments matching the parameter order (e.g., `greet(person: "Anna")`).
- **Example**:
  ```swift
  func greet(person: String) -> String {
      let greeting = "Hello, " + person + "!"
      return greeting
  }
  print(greet(person: "Anna")) // Prints "Hello, Anna!"
  ```
- **Shorthand**: Combine logic and return in one line (e.g., `return "Hello again, " + person + "!"`).

---

## 3. Functions Without Parameters
- **No Inputs**: Functions can omit parameters but still require `()` in definition and call.
- **Example**:
  ```swift
  func sayHelloWorld() -> String {
      return "hello, world"
  }
  print(sayHelloWorld()) // Prints "hello, world"
  ```

---

## 4. Functions With Multiple Parameters
- **Multiple Inputs**: Define multiple parameters separated by commas within `()`.
- **Example**:
  ```swift
  func greet(person: String, alreadyGreeted: Bool) -> String {
      if alreadyGreeted {
          return greetAgain(person: person)
      } else {
          return greet(person: person)
      }
  }
  print(greet(person: "Tim", alreadyGreeted: true)) // Prints "Hello again, Tim!"
  ```
- **Distinct Functions**: Functions with the same base name (e.g., `greet`) can differ by parameter count/types.

---

## 5. Functions Without Return Values
- **No Return Type**: Omit `->` and return type if nothing is returned explicitly.
- **Implicit Return**: Functions without a return type return `Void` (an empty tuple `()`).
- **Example**:
  ```swift
  func greet(person: String) {
      print("Hello, \(person)!")
  }
  greet(person: "Dave") // Prints "Hello, Dave!"
  ```
- **Ignoring Returns**: Use `_` to ignore a function’s return value if it has one.
- **Example**:
  ```swift
  func printAndCount(string: String) -> Int {
      print(string)
      return string.count
  }
  func printWithoutCounting(string: String) {
      let _ = printAndCount(string: string)
  }
  printWithoutCounting(string: "hello, world") // Prints "hello, world" (ignores count)
  ```
- **Rule**: Functions with a defined return type must always return a value, or a compile-time error occurs.

---

## 6. Functions with Multiple Return Values
- **Tuples**: Use a tuple type (e.g., `(min: Int, max: Int)`) to return multiple values.
- **Named Returns**: Tuple members can be named in the return type for easy access.
- **Example**:
  ```swift
  func minMax(array: [Int]) -> (min: Int, max: Int) {
      var currentMin = array[0]
      var currentMax = array[0]
      for value in array[1..<array.count] {
          if value < currentMin {
              currentMin = value
          } else if value > currentMax {
              currentMax = value
          }
      }
      return (currentMin, currentMax)
  }
  let bounds = minMax(array: [8, -6, 2, 109, 3, 71])
  print("min is \(bounds.min) and max is \(bounds.max)") // Prints "min is -6 and max is 109"
  ```
- **Access**: Use dot syntax (e.g., `bounds.min`) to access named tuple values.

# Advanced Swift Functions 

## 1. Optional Tuple Return Types
- **Purpose**: Use when a function’s tuple return value might be entirely absent (e.g., `nil`).
- **Syntax**: Add `?` after the tuple type, e.g., `(Int, Int)?` (entire tuple is optional, not individual elements).
- **Difference**: `(Int, Int)?` (optional tuple) ≠ `(Int?, Int?)` (tuple with optional elements).
- **Example**: Handle empty array in `minMax`:
  ```swift
  func minMax(array: [Int]) -> (min: Int, max: Int)? {
      if array.isEmpty { return nil }
      var currentMin = array[0]
      var currentMax = array[0]
      for value in array[1..<array.count] {
          if value < currentMin { currentMin = value }
          else if value > currentMax { currentMax = value }
      }
      return (currentMin, currentMax)
  }
  ```
- **Usage**: Use optional binding to safely unwrap:
  ```swift
  if let bounds = minMax(array: [8, -6, 2]) {
      print("min is \(bounds.min), max is \(bounds.max)") // "min is -6, max is 2"
  }
  ```

---

## 2. Functions with Implicit Return
- **Definition**: If the function body is a single expression, the `return` keyword can be omitted.
- **Behavior**: The expression’s value is implicitly returned.
- **Example**:
  ```swift
  func greeting(for person: String) -> String {
      "Hello, " + person + "!"
  }
  print(greeting(for: "Dave")) // "Hello, Dave!"
  ```
- **Comparison**: Same as explicit return:
  ```swift
  func anotherGreeting(for person: String) -> String {
      return "Hello, " + person + "!"
  }
  ```
- **Limitation**: Expression must return a value (e.g., `print()` can’t be implicit, but `fatalError()` can).

---

## 3. Function Argument Labels and Parameter Names
- **Basics**: Each parameter has an argument label (used in calls) and a parameter name (used in body).
- **Default**: Parameter name doubles as argument label if not specified.
- **Example**:
  ```swift
  func someFunction(firstParameterName: Int, secondParameterName: Int) {
      print(firstParameterName + secondParameterName)
  }
  someFunction(firstParameterName: 1, secondParameterName: 2)
  ```
- **Custom Labels**: Specify before parameter name, e.g., `argumentLabel parameterName`:
  ```swift
  func greet(person: String, from hometown: String) -> String {
      return "Hello \(person)! Glad you could visit from \(hometown)."
  }
  print(greet(person: "Bill", from: "Cupertino"))
  ```
- **Omit Labels**: Use `_` to skip label in call:
  ```swift
  func someFunction(_ first: Int, secondParameterName: Int) {
      print(first + secondParameterName)
  }
  someFunction(1, secondParameterName: 2)
  ```

---

## 4. Default Parameter Values
- **Purpose**: Assign default values to parameters to make them optional in calls.
- **Syntax**: `parameterName: Type = defaultValue`.
- **Example**:
  ```swift
  func someFunction(parameterWithoutDefault: Int, parameterWithDefault: Int = 12) {
      print(parameterWithoutDefault + parameterWithDefault)
  }
  someFunction(parameterWithoutDefault: 3) // Uses 12 for default
  someFunction(parameterWithoutDefault: 3, parameterWithDefault: 6)
  ```
- **Order**: Place parameters without defaults first for clarity.

---

## 5. Variadic Parameters
- **Definition**: Accept zero or more values of a type, denoted by `Type...`.
- **Usage**: Values become an array inside the function.
- **Example**:
  ```swift
  func arithmeticMean(_ numbers: Double...) -> Double {
      var total: Double = 0
      for number in numbers { total += number }
      return total / Double(numbers.count)
  }
  print(arithmeticMean(1, 2, 3, 4, 5)) // 3.0
  ```
- **Rules**: Multiple variadic parameters allowed; subsequent parameters need labels.

---

## 6. In-Out Parameters
- **Purpose**: Modify a parameter’s value and persist changes outside the function.
- **Syntax**: Use `inout` before parameter type, pass with `&`.
- **Example**:
  ```swift
  func swapTwoInts(_ a: inout Int, _ b: inout Int) {
      let temporaryA = a
      a = b
      b = temporaryA
  }
  var someInt = 3
  var anotherInt = 107
  swapTwoInts(&someInt, &anotherInt)
  print("someInt is \(someInt), anotherInt is \(anotherInt)") // "107, 3"
  ```
- **Restrictions**: Must use variables (not constants/literals); no default values or variadic marking.

---

## 7. Function Types
- **Definition**: A function’s type is its parameter types and return type, e.g., `(Int, Int) -> Int`.
- **Examples**:
  - `(Int, Int) -> Int`: Two `Int` parameters, returns `Int`.
  - `() -> Void`: No parameters, no return.
- **Usage as Variables**:
  ```swift
  func addTwoInts(_ a: Int, _ b: Int) -> Int { return a + b }
  var mathFunction: (Int, Int) -> Int = addTwoInts
  print(mathFunction(2, 3)) // 5
  ```
- **As Parameters**:
  ```swift
  func printMathResult(_ mathFunction: (Int, Int) -> Int, _ a: Int, _ b: Int) {
      print("Result: \(mathFunction(a, b))")
  }
  printMathResult(addTwoInts, 3, 5) // "Result: 8"
  ```
- **As Return Types**:
  ```swift
  func chooseStepFunction(backward: Bool) -> (Int) -> Int {
      return backward ? { $0 - 1 } : { $0 + 1 }
  }
  let move = chooseStepFunction(backward: true)
  print(move(3)) // 2
  ```

---

## 8. Nested Functions
- **Definition**: Functions defined inside other functions, hidden from external scope by default.
- **Purpose**: Encapsulate logic; can be returned for external use.
- **Example**:
  ```swift
  func chooseStepFunction(backward: Bool) -> (Int) -> Int {
      func stepForward(input: Int) -> Int { return input + 1 }
      func stepBackward(input: Int) -> Int { return input - 1 }
      return backward ? stepBackward : stepForward
  }
  let move = chooseStepFunction(backward: false)
  print(move(-4)) // -3
  ```
