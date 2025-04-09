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
