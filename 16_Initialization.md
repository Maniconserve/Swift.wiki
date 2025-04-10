## Overview
- **Definition**: Process of preparing an instance of a class, structure, or enumeration for use by setting initial values for stored properties and performing setup.
- **Initializers**: Special methods (using `init`) to create instances; don’t return values, unlike Objective-C.
- **Deinitializers**: Classes can define cleanup before deallocation (see Deinitialization).

---

## Setting Initial Values for Stored Properties
- **Requirement**: Classes and structures must initialize all stored properties before use; no indeterminate states allowed.
- **Methods**:
  - Set values in an initializer.
  - Assign default values in property definitions.
- **Note**: Default values or initializer assignments bypass property observers.
- **Example (Initializer)**:
  ```swift
  struct Fahrenheit {
      var temperature: Double
      init() {
          temperature = 32.0
      }
  }
  var f = Fahrenheit()  // temperature is 32.0
  ```
- **Example (Default Value)**:
  ```swift
  struct Fahrenheit {
      var temperature = 32.0
  }
  ```

---

## Customizing Initialization
- **Initialization Parameters**: Define custom initializers with parameters to tailor setup.
  - **Example**:
    ```swift
    struct Celsius {
        var temperatureInCelsius: Double
        init(fromFahrenheit fahrenheit: Double) {
            temperatureInCelsius = (fahrenheit - 32.0) / 1.8
        }
        init(fromKelvin kelvin: Double) {
            temperatureInCelsius = kelvin - 273.15
        }
    }
    let boiling = Celsius(fromFahrenheit: 212.0)  // 100.0
    ```
- **Argument Labels**: Required unless overridden with `_`; identify which initializer to call.
  - **Example**:
    ```swift
    struct Color {
        let red, green, blue: Double
        init(red: Double, green: Double, blue: Double) {
            self.red = red; self.green = green; self.blue = blue
        }
        init(white: Double) {
            red = white; green = white; blue = white
        }
    }
    let magenta = Color(red: 1.0, green: 0.0, blue: 1.0)
    ```
  - **No Label Example**:
    ```swift
    struct Celsius {
        var temperatureInCelsius: Double
        init(_ celsius: Double) {
            temperatureInCelsius = celsius
        }
    }
    let bodyTemp = Celsius(37.0)  // 37.0
    ```
- **Optional Properties**: Use `Type?` for properties that can be `nil`; auto-initialized to `nil`.
  - **Example**:
    ```swift
    class SurveyQuestion {
        var text: String
        var response: String?
        init(text: String) { self.text = text }
    }
    let q = SurveyQuestion(text: "Do you like cheese?")
    ```
- **Constant Properties**: Can be set during initialization, unmodifiable afterward.
  - **Example**:
    ```swift
    class SurveyQuestion {
        let text: String
        var response: String?
        init(text: String) { self.text = text }
    }
    ```

---

## Default and Memberwise Initializers
- **Default Initializers**: Provided for classes/structs with default values for all properties and no custom initializers.
  - **Example**:
    ```swift
    class ShoppingListItem {
        var name: String? = nil
        var quantity = 1
        var purchased = false
    }
    var item = ShoppingListItem()  // name: nil, quantity: 1, purchased: false
    ```
- **Memberwise Initializers**: Structures get these automatically if no custom initializers are defined.
  - **Example**:
    ```swift
    struct Size {
        var width = 0.0, height = 0.0
    }
    let twoByTwo = Size(width: 2.0, height: 2.0)
    let zeroByTwo = Size(height: 2.0)  // width: 0.0
    ```

---

## Initializer Delegation for Value Types
- **Definition**: Initializers call other initializers within the same type to avoid code duplication.
- **Syntax**: Use `self.init` in value types (structs/enums).
- **Rules**: Only callable within initializers; custom initializers disable default/memberwise unless in an extension.
- **Example**:
  ```swift
  struct Rect {
      var origin = Point()
      var size = Size()
      init() {}
      init(origin: Point, size: Size) {
          self.origin = origin; self.size = size
      }
      init(center: Point, size: Size) {
          let originX = center.x - (size.width / 2)
          let originY = center.y - (size.height / 2)
          self.init(origin: Point(x: originX, y: originY), size: size)
      }
  }
  let centerRect = Rect(center: Point(x: 4.0, y: 4.0), size: Size(width: 3.0, height: 3.0))
  ```

---

## Class Inheritance and Initialization
- **Designated Initializers**: Primary initializers; fully initialize properties and delegate up to superclass.
- **Convenience Initializers**: Secondary; delegate to another initializer in the same class, ultimately to a designated one.
- **Syntax**:
  - Designated: `init(...)`
  - Convenience: `convenience init(...)`
- **Delegation Rules**:
  1. Designated must call superclass designated initializer.
  2. Convenience must call another initializer in the same class.
  3. Convenience must ultimately reach a designated initializer.
- **Two-Phase Initialization**:
  - **Phase 1**: Assign initial values to all properties up the chain.
  - **Phase 2**: Customize properties/methods down the chain.
  - **Safety Checks**:
    1. Designated initializes own properties before delegating up.
    2. Designated delegates up before modifying inherited properties.
    3. Convenience delegates before modifying any properties.
    4. No property/method access until Phase 1 completes.
- **Initializer Inheritance**: Not automatic; inherited if:
  1. Subclass has no designated initializers (inherits all superclass designated).
  2. Subclass implements all superclass designated initializers (inherits convenience).
- **Overriding**: Use `override` for designated initializers; not needed for convenience matches.
  - **Example**:
    ```swift
    class Vehicle {
        var numberOfWheels = 0
    }
    class Bicycle: Vehicle {
        override init() {
            super.init()
            numberOfWheels = 2
        }
    }
    ```

---

## Failable Initializers
- **Definition**: Initializers that can fail (return `nil`) if conditions aren’t met; marked with `init?`.
- **Syntax**: `init?(...)`; returns optional type.
- **Example (Struct)**:
  ```swift
  struct Animal {
      let species: String
      init?(species: String) {
          if species.isEmpty { return nil }
          self.species = species
      }
  }
  let giraffe = Animal(species: "Giraffe")  // Animal?
  ```
- **Enums**: Can use failable initializers to match cases.
  - **Example**:
    ```swift
    enum TemperatureUnit {
        case kelvin, celsius, fahrenheit
        init?(symbol: Character) {
            switch symbol {
            case "K": self = .kelvin
            case "C": self = .celsius
            case "F": self = .fahrenheit
            default: return nil
            }
        }
    }
    ```
- **Raw Values**: Enums with raw values get `init?(rawValue:)` automatically.
- **Propagation**: Failable initializers can delegate to other failable/nonfailable initializers.
  - **Example**:
    ```swift
    class Product {
        let name: String
        init?(name: String) {
            if name.isEmpty { return nil }
            self.name = name
        }
    }
    class CartItem: Product {
        let quantity: Int
        init?(name: String, quantity: Int) {
            if quantity < 1 { return nil }
            self.quantity = quantity
            super.init(name: name)
        }
    }
    ```
- **Overriding**: Can override failable with nonfailable (not vice versa).
  - **Example**:
    ```swift
    class Document {
        var name: String?
        init() {}
        init?(name: String) {
            if name.isEmpty { return nil }
            self.name = name
        }
    }
    class UntitledDocument: Document {
        override init() {
            super.init(name: "[Untitled]")!
        }
    }
    ```

---

## Setting Default Property Values with Closures
- **Definition**: Use closures/functions for complex default property values, executed at initialization.
- **Syntax**: `let property = { ... }()`
- **Rules**: Can’t access other properties or `self` within closure.
- **Example**:
  ```swift
  struct Chessboard {
      let boardColors: [Bool] = {
          var temporaryBoard: [Bool] = []
          var isBlack = false
          for i in 1...8 {
              for j in 1...8 {
                  temporaryBoard.append(isBlack)
                  isBlack = !isBlack
              }
              isBlack = !isBlack
          }
          return temporaryBoard
      }()
      func squareIsBlackAt(row: Int, column: Int) -> Bool {
          return boardColors[(row * 8) + column]
      }
  }
  let board = Chessboard()
  ```

---

### Key Takeaways
- **Initialization**: Ensures instances are ready with initialized properties.
- **Flexibility**: Custom initializers, optional properties, and delegation enhance setup.
- **Classes**: Use designated/convenience initializers with two-phase process and inheritance rules.
- **Failable**: Handle failure cases with `init?`.
- **Closures**: Provide dynamic default values.