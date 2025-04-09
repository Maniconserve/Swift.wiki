## Overview
- **Definition**: Enumerations (`enum`) define a common type for a group of related values, enabling type-safe usage in code.
- **Flexibility**: Unlike C, Swift enums don’t require integer raw values and support diverse types (strings, characters, integers, floats) or associated values.
- **First-Class Types**: Enums in Swift are full-fledged types with features like computed properties, methods, initializers, extensions, and protocol conformance.

---

## Enumeration Syntax
- **Keyword**: Use `enum` followed by the enumeration name and its definition within `{}`.
- **Example**:
  ```swift
  enum CompassPoint {
      case north
      case south
      case east
      case west
  }
  ```
- **Cases**: Defined with the `case` keyword; multiple cases can be listed on one line, separated by commas (e.g., `case mercury, venus, earth`).
- **Naming**: Use singular, capitalized names (e.g., `CompassPoint`, not `CompassPoints`).

---

## Key Features
- **No Default Integers**: Unlike C, cases (e.g., `north`, `south`) don’t implicitly map to `0`, `1`, etc.; they are distinct values of the enum type.
- **Type Inference**: After initialization (e.g., `var direction = CompassPoint.west`), use dot syntax (e.g., `direction = .east`) for brevity.
- **Associated Values**: Cases can store values of any type (e.g., strings, numbers), similar to unions in other languages.
- **Advanced Capabilities**: Support for properties, methods, initializers, extensions, and protocol conformance (see Swift docs: Properties, Methods, Initialization, Extensions, Protocols).

---

## Matching with Switch Statements
- **Syntax**: Use `switch` to match enum values exhaustively.
- **Example**:
  ```swift
  let direction = CompassPoint.south
  switch direction {
  case .north: print("Lots of planets have a north")
  case .south: print("Watch out for penguins")
  case .east: print("Where the sun rises")
  case .west: print("Where the skies are blue")
  }
  // Output: "Watch out for penguins"
  ```
- **Exhaustiveness**: All cases must be covered, or a `default` case is required to avoid compilation errors.
- **Default Case Example**:
  ```swift
  let planet = Planet.earth
  switch planet {
  case .earth: print("Mostly harmless")
  default: print("Not a safe place for humans")
  }
  // Output: "Mostly harmless"
  ```

---

## Iterating Over Cases
- **Protocol**: Add `: CaseIterable` to enable iteration over all cases via the `allCases` property.
- **Example**:
  ```swift
  enum Beverage: CaseIterable {
      case coffee, tea, juice
  }
  let count = Beverage.allCases.count  // 3
  for beverage in Beverage.allCases {
      print(beverage)
  }
  // Output: coffee, tea, juice
  ```
- **Use Case**: Useful for generating collections of all enum cases dynamically.

Below is a GitHub Wiki-style summary of the key topics and points about Swift enumerations, focusing on associated values, raw values, implicitly assigned raw values, initialization from raw values, and recursive enumerations. Each section is concise and structured for quick reference.

---

## Associated Values
- **Purpose**: Store additional data of any type alongside enum cases, varying with each use.
- **Comparison**: Unlike raw values, associated values are set dynamically when creating instances.
- **Example**: Barcode tracking system.
  ```swift
  enum Barcode {
      case upc(Int, Int, Int, Int)  // Tuple for UPC (number system, manufacturer, product, check)
      case qrCode(String)           // String for QR code
  }
  ```
- **Usage**:
  ```swift
  var productBarcode = Barcode.upc(8, 85909, 51226, 3)
  productBarcode = .qrCode("ABCDEFGHIJKLMNOP")
  ```
- **Switch Matching**:
  - Extract associated values with `let` or `var`.
  - Shorthand: Place `let`/`var` before the case name.
  ```swift
  switch productBarcode {
  case .upc(let numberSystem, let manufacturer, let product, let check):
      print("UPC: \(numberSystem), \(manufacturer), \(product), \(check)")
  case let .qrCode(productCode):
      print("QR code: \(productCode)")
  }
  ```

---

## Raw Values
- **Purpose**: Prepopulate enum cases with default values of a single type (e.g., `Int`, `String`, `Character`).
- **Comparison**: Fixed at definition, unlike associated values which vary per instance.
- **Example**: ASCII control characters.
  ```swift
  enum ASCIIControlCharacter: Character {
      case tab = "\t"
      case lineFeed = "\n"
      case carriageReturn = "\r"
  }
  ```
- **Note**: Raw values must be unique within the enum.

---

## Implicitly Assigned Raw Values
- **Behavior**: Swift auto-assigns raw values if not explicitly set.
- **Integers**: Increment by 1 from the previous case (default starts at 0 if unspecified).
  ```swift
  enum Planet: Int {
      case mercury = 1, venus, earth, mars, jupiter, saturn, uranus, neptune
      // venus = 2, earth = 3, etc.
  }
  ```
- **Strings**: Use the case name as the raw value.
  ```swift
  enum CompassPoint: String {
      case north, south, east, west
      // north = "north", south = "south", etc.
  }
  ```
- **Access**: Use `rawValue` property.
  ```swift
  let earthOrder = Planet.earth.rawValue  // 3
  let westDir = CompassPoint.west.rawValue  // "west"
  ```

---

## Initializing from a Raw Value
- **Feature**: Enums with raw values get a failable initializer `init?(rawValue:)`.
- **Return Type**: Optional (e.g., `Planet?`), as not all raw values match a case.
- **Example**:
  ```swift
  let possiblePlanet = Planet(rawValue: 7)  // Planet.uranus
  ```
- **Optional Binding**:
  ```swift
  if let planet = Planet(rawValue: 11) {
      print("Planet found: \(planet)")
  } else {
      print("No planet at position 11")
  }
  ```

---

## Recursive Enumerations
- **Purpose**: Allow an enum case to have another instance of the same enum as an associated value.
- **Syntax**: Use `indirect` before a case or the entire enum for recursion.
- **Example**: Arithmetic expressions.
  ```swift
  indirect enum ArithmeticExpression {
      case number(Int)
      case addition(ArithmeticExpression, ArithmeticExpression)
      case multiplication(ArithmeticExpression, ArithmeticExpression)
  }
  ```
- **Usage**: Nested expressions like `(5 + 4) * 2`.
  ```swift
  let five = ArithmeticExpression.number(5)
  let four = ArithmeticExpression.number(4)
  let sum = ArithmeticExpression.addition(five, four)
  let product = ArithmeticExpression.multiplication(sum, .number(2))
  ```
- **Evaluation**: Use recursive functions.
  ```swift
  func evaluate(_ expression: ArithmeticExpression) -> Int {
      switch expression {
      case .number(let value): return value
      case .addition(let left, let right): return evaluate(left) + evaluate(right)
      case .multiplication(let left, let right): return evaluate(left) * evaluate(right)
      }
  }
  print(evaluate(product))  // 18
  ```