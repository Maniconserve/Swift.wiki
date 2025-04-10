## Overview
- **Definition**: Subscripts provide a shortcut for accessing elements of a collection, list, or sequence in a type (classes, structures, enumerations) using square brackets (e.g., `array[index]`, `dictionary[key]`).
- **Purpose**: Enable setting and retrieving values by index without separate methods.
- **Flexibility**: Support multiple overloads, multiple parameters, and read-write or read-only access.

---

## Subscript Syntax
- **Declaration**: Use the `subscript` keyword, specifying input parameters and a return type, similar to instance methods or computed properties.
- **Read-Write Subscripts**:
  - Include `get` and `set` blocks for retrieving and setting values.
  - `set` uses `newValue` by default (can be customized).
  ```swift
  subscript(index: Int) -> Int {
      get { /* Return value */ }
      set(newValue) { /* Set value */ }
  }
  ```
- **Read-Only Subscripts**:
  - Omit `set` and `get` keyword for simpler syntax.
  ```swift
  subscript(index: Int) -> Int {
      /* Return value */
  }
  ```
- **Example (Read-Only)**:
  ```swift
  struct TimesTable {
      let multiplier: Int
      subscript(index: Int) -> Int {
          return multiplier * index
      }
  }
  let threeTimesTable = TimesTable(multiplier: 3)
  print(threeTimesTable[6])  // 18 (3 * 6)
  ```
  - Creates a times table for a given multiplier; subscript returns the product.

---

## Subscript Usage
- **Context**: Subscripts are shortcuts for accessing elements in collections, lists, or sequences, tailored to the type’s needs.
- **Example (Dictionary)**:
  ```swift
  var numberOfLegs = ["spider": 8, "ant": 6, "cat": 4]
  numberOfLegs["bird"] = 2  // Adds key "bird" with value 2
  ```
  - Sets/retrieves values using keys in square brackets.
- **Optional Values**: Dictionary subscripts often return optionals (e.g., `Int?`) to handle missing keys or allow deletion via `nil`.
- **Custom Types**: Implement subscripts to suit specific functionality (e.g., matrix indexing, custom collections).

---

## Subscript Options
- **Multiple Parameters**: Subscripts can take any number of parameters of any type.
- **Variadic/Default Parameters**: Support variadic parameters and default values, like functions, but not `inout` parameters.
- **Overloading**: Define multiple subscripts; Swift selects the appropriate one based on parameter types.
- **Example (Multi-Parameter Subscript)**:
  ```swift
  struct Matrix {
      let rows: Int, columns: Int
      var grid: [Double]
      init(rows: Int, columns: Int) {
          self.rows = rows
          self.columns = columns
          grid = Array(repeating: 0.0, count: rows * columns)
      }
      func indexIsValid(row: Int, column: Int) -> Bool {
          return row >= 0 && row < rows && column >= 0 && column < columns
      }
      subscript(row: Int, column: Int) -> Double {
          get {
              assert(indexIsValid(row: row, column: column), "Index out of range")
              return grid[(row * columns) + column]
          }
          set {
              assert(indexIsValid(row: row, column: column), "Index out of range")
              grid[(row * columns) + column] = newValue
          }
      }
  }
  var matrix = Matrix(rows: 2, columns: 2)
  matrix[0, 1] = 1.5
  matrix[1, 0] = 3.2
  print(matrix[0, 1])  // 1.5
  ```
  - Represents a 2D matrix with a subscript taking `row` and `column` indices.
  - Validates indices and maps 2D coordinates to a 1D array index.

---

## Type Subscripts
- **Definition**: Subscripts called on the type itself, not an instance, using `static` (or `class` for overrideable class subscripts).
- **Purpose**: Provide type-level access to data or computed values.
- **Example**:
  ```swift
  enum Planet: Int {
      case mercury = 1, venus, earth, mars, jupiter, saturn, uranus, neptune
      static subscript(n: Int) -> Planet {
          return Planet(rawValue: n)!
      }
  }
  let mars = Planet[4]
  print(mars)  // mars
  ```
  - Defines a type subscript to retrieve a `Planet` case by its raw value (1-based index).
  - Called on the type: `Planet[4]` returns `.mars`.

---

### Key Takeaways
- Subscripts simplify element access with flexible, type-safe syntax.
- Support read-write or read-only, single or multiple parameters, and overloading.
- Type subscripts enable type-level querying, distinct from instance subscripts.
- Assertions or validation ensure safe access (e.g., in `Matrix`).
