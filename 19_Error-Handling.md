## Introduction to Error Handling
- **Definition**: Error handling is the process of responding to and recovering from errors in a program.
- **Swift Support**: Swift provides robust support for throwing, catching, propagating, and manipulating errors at runtime.
- **Use Cases**:
  - Handle operations that may fail (e.g., reading a file that doesn’t exist or lacks permissions).
  - Communicate specific failure reasons to allow appropriate responses.
- **Optionals vs. Errors**: Optionals indicate absence of a value, but errors provide context about why an operation failed.
- **Interoperability**: Swift error handling works with Cocoa/Objective-C’s `NSError` patterns.

---

## Representing and Throwing Errors
- **Error Protocol**: Errors in Swift conform to the `Error` protocol, which is empty but marks a type as usable for error handling.
- **Enumerations for Errors**: Enums are ideal for modeling related error conditions with associated values for additional context.
  - Example:
    ```swift
    enum VendingMachineError: Error {
        case invalidSelection
        case insufficientFunds(coinsNeeded: Int)
        case outOfStock
    }
    ```
- **Throwing Errors**: Use the `throw` statement to signal an error, halting normal execution.
  - Example:
    ```swift
    throw VendingMachineError.insufficientFunds(coinsNeeded: 5)
    ```

---

## Handling Errors
- **Responsibility**: Code calling a throwing function must handle errors by correcting, retrying, or informing the user.
- **Four Approaches**:
  1. Propagate the error to the caller.
  2. Handle with a `do-catch` statement.
  3. Convert to an optional value using `try?`.
  4. Assert no error will occur with `try!`.
- **Try Keyword**: Use `try`, `try?`, or `try!` to call throwing functions, marking potential error points.
- **Performance**: Swift’s error handling avoids stack unwinding, making `throw` as efficient as `return`.

---

## Propagating Errors Using Throwing Functions
- **Throws Keyword**: Add `throws` to a function’s declaration to indicate it can throw errors.
  - Example:
    ```swift
    func canThrowErrors() throws -> String
    ```
- **Propagation**: Errors thrown in a throwing function are passed to the caller.
- **Non-Throwing Functions**: Errors in non-throwing functions must be handled internally.
- **Example (Vending Machine)**:
  ```swift
  class VendingMachine {
      func vend(itemNamed name: String) throws {
          guard let item = inventory[name] else { throw VendingMachineError.invalidSelection }
          guard item.count > 0 else { throw VendingMachineError.outOfStock }
          guard item.price <= coinsDeposited else { throw VendingMachineError.insufficientFunds(coinsNeeded: item.price - coinsDeposited) }
          coinsDeposited -= item.price
          var newItem = item
          newItem.count -= 1
          inventory[name] = newItem
          print("Dispensing \(name)")
      }
  }
  ```
- **Throwing Initializers**:
  ```swift
  struct PurchasedSnack {
      let name: String
      init(name: String, vendingMachine: VendingMachine) throws {
          try vendingMachine.vend(itemNamed: name)
          self.name = name
      }
  }
  ```

---

## Handling Errors Using Do-Catch
- **Do-Catch Statement**: Executes code that might throw errors and matches errors to `catch` clauses.
  - Syntax:
    ```swift
    do {
        try expression
        statements
    } catch pattern1 {
        statements
    } catch pattern2 where condition {
        statements
    } catch {
        statements
    }
    ```
- **Pattern Matching**: `catch` clauses can specify patterns to handle specific errors or use a default `catch` for any error.
- **Example**:
  ```swift
  do {
      try buyFavoriteSnack(person: "Alice", vendingMachine: vendingMachine)
      print("Success! Yum.")
  } catch VendingMachineError.invalidSelection {
      print("Invalid Selection.")
  } catch VendingMachineError.outOfStock {
      print("Out of Stock.")
  } catch VendingMachineError.insufficientFunds(let coinsNeeded) {
      print("Insufficient funds. Please insert an additional \(coinsNeeded) coins.")
  } catch {
      print("Unexpected error: \(error).")
  }
  ```
- **Propagation**: Unhandled errors propagate to the surrounding scope, which must handle them or risk a runtime error.
- **Multiple Errors in One Catch**:
  ```swift
  do {
      try vendingMachine.vend(itemNamed: item)
  } catch VendingMachineError.invalidSelection, VendingMachineError.insufficientFunds, VendingMachineError.outOfStock {
      print("Invalid selection, out of stock, or not enough money.")
  }
  ```

---

## Converting Errors to Optional Values
- **Try?**: Converts errors to `nil`, returning an optional value.
  - Example:
    ```swift
    let x = try? someThrowingFunction() // x is Int? (nil if error)
    ```
- **Behavior**: If no error, returns the function’s value wrapped as an optional; if an error, returns `nil`.
- **Use Case**: Simplifies code when all errors can be treated the same (e.g., returning `nil`).
  - Example:
    ```swift
    func fetchData() -> Data? {
        if let data = try? fetchDataFromDisk() { return data }
        if let data = try? fetchDataFromServer() { return data }
        return nil
    }
    ```

---

## Disabling Error Propagation
- **Try!**: Asserts no error will occur, disabling propagation.
  - Example:
    ```swift
    let photo = try! loadImage(atPath: "./Resources/John Appleseed.jpg")
    ```
- **Risk**: If an error is thrown, a runtime error occurs.
- **Use Case**: When you’re certain no error will be thrown (e.g., loading a bundled resource).

---

## Specifying the Error Type (Typed Throws)
- **Typed Throws**: Specify the exact error type a function throws using `throws(ErrorType)`.
  - Example:
    ```swift
    enum StatisticsError: Error {
        case noRatings
        case invalidRating(Int)
    }
    func summarize(_ ratings: [Int]) throws(StatisticsError) {
        guard !ratings.isEmpty else { throw .noRatings }
        for rating in ratings {
            guard rating > 0 && rating <= 3 else { throw .invalidRating(rating) }
        }
    }
    ```
- **Benefits**:
  - Avoids heap allocation (useful for embedded systems).
  - Ensures exhaustive error handling within a library.
  - Simplifies error propagation in generic code.
- **Inference**: Swift infers typed throws if a function/do-block throws a single error type.
- **Never Throws**: Use `throws(Never)` for functions that cannot throw.
  - Example:
    ```swift
    func nonThrowingFunction() throws(Never) { }
    ```
- **Do-Catch with Typed Throws**:
  ```swift
  do throws(StatisticsError) {
      try summarize(ratings)
  } catch {
      switch error {
      case .noRatings: print("No ratings available")
      case .invalidRating(let rating): print("Invalid rating: \(rating)")
      }
  }
  ```

---

## Specifying Cleanup Actions
- **Defer Statement**: Executes code just before leaving the current scope, regardless of how it exits (error, return, etc.).
  - Syntax:
    ```swift
    defer {
        statements
    }
    ```
- **Rules**:
  - Deferred code cannot contain control transfer statements (`break`, `return`, or `throw`).
  - Executes in reverse order of declaration (last `defer` runs first).
- **Use Case**: Ensures cleanup (e.g., closing files, freeing memory).
  - Example:
    ```swift
    func processFile(filename: String) throws {
        if exists(filename) {
            let file = open(filename)
            defer { close(file) }
            while let line = try file.readline() {
                // Work with file
            }
        }
    }
    ```