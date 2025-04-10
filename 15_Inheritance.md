## Overview
- **Definition**: A class can inherit methods, properties, and other characteristics from another class (superclass), becoming a subclass.
- **Purpose**: Enables code reuse and customization; differentiates classes from other Swift types (e.g., structs, enums).
- **Key Features**: Subclasses can override inherited members, access superclass implementations with `super`, and add property observers.

---

## Defining a Base Class
- **Base Class**: A class that doesn’t inherit from another class.
- **Note**: Swift has no universal base class; unspecified superclasses make a class a base class.
- **Example**:
  ```swift
  class Vehicle {
      var currentSpeed = 0.0
      var description: String {
          return "traveling at \(currentSpeed) miles per hour"
      }
      func makeNoise() {
          // Do nothing by default
      }
  }
  let someVehicle = Vehicle()
  print("Vehicle: \(someVehicle.description)")  // Vehicle: traveling at 0.0 miles per hour
  ```
  - Defines a `Vehicle` with a stored property (`currentSpeed`), computed property (`description`), and method (`makeNoise`).

---

## Subclassing
- **Definition**: Creating a new class based on an existing class, inheriting its characteristics.
- **Syntax**: `class Subclass: Superclass { ... }`.
- **Example (Single-Level)**:
  ```swift
  class Bicycle: Vehicle {
      var hasBasket = false
  }
  let bicycle = Bicycle()
  bicycle.hasBasket = true
  bicycle.currentSpeed = 15.0
  print("Bicycle: \(bicycle.description)")  // Bicycle: traveling at 15.0 miles per hour
  ```
  - `Bicycle` inherits from `Vehicle`, adds `hasBasket`, and uses inherited properties/methods.
- **Example (Multi-Level)**:
  ```swift
  class Tandem: Bicycle {
      var currentNumberOfPassengers = 0
  }
  let tandem = Tandem()
  tandem.hasBasket = true
  tandem.currentNumberOfPassengers = 2
  tandem.currentSpeed = 22.0
  print("Tandem: \(tandem.description)")  // Tandem: traveling at 22.0 miles per hour
  ```
  - `Tandem` inherits from `Bicycle` (and thus `Vehicle`), adding `currentNumberOfPassengers`.

---

## Overriding
- **Definition**: A subclass provides its own implementation of an inherited method, property, or subscript.
- **Requirement**: Use the `override` keyword to indicate intent and ensure a matching superclass definition exists.
- **Accessing Superclass**: Use `super` to call superclass implementations (e.g., `super.someMethod()`, `super.someProperty`).

### Overriding Methods
- **Purpose**: Customize inherited method behavior.
- **Example**:
  ```swift
  class Train: Vehicle {
      override func makeNoise() {
          print("Choo Choo")
      }
  }
  let train = Train()
  train.makeNoise()  // Prints: Choo Choo
  ```
  - `Train` overrides `makeNoise()` to provide a specific sound.

### Overriding Properties
- **Purpose**: Customize getters/setters or add observers to inherited properties.
- **Rules**:
  - Can override stored or computed properties with custom getter/setter.
  - Can make a read-only property read-write, but not vice versa.
  - Must specify name and type for compiler validation.

- **Example (Getter/Setter)**:
  ```swift
  class Car: Vehicle {
      var gear = 1
      override var description: String {
          return super.description + " in gear \(gear)"
      }
  }
  let car = Car()
  car.currentSpeed = 25.0
  car.gear = 3
  print("Car: \(car.description)")  // Car: traveling at 25.0 miles per hour in gear 3
  ```
  - `Car` overrides `description` to include `gear`, using `super.description`.

- **Example (Property Observers)**:
  ```swift
  class AutomaticCar: Car {
      override var currentSpeed: Double {
          didSet {
              gear = Int(currentSpeed / 10.0) + 1
          }
      }
  }
  let automatic = AutomaticCar()
  automatic.currentSpeed = 35.0
  print("AutomaticCar: \(automatic.description)")  // AutomaticCar: traveling at 35.0 miles per hour in gear 4
  ```
  - `AutomaticCar` adds a `didSet` observer to `currentSpeed`, adjusting `gear` automatically.
  - **Note**: Can’t add observers to constant or read-only properties; setter and observer can’t coexist.

---

## Preventing Overrides
- **Definition**: Mark methods, properties, or subscripts as `final` to prevent subclass overriding.
- **Syntax**: `final func`, `final var`, `final subscript`, or `final class` (prevents subclassing entirely).
- **Purpose**: Ensures behavior remains unchanged in subclasses; violations cause compile-time errors.
- **Example**: 
  ```swift
  final class FinalVehicle {
      final var speed = 0.0
      final func makeNoise() { print("Vroom") }
  }
  // Attempting to subclass FinalVehicle or override its members will fail
  ```

---

### Key Takeaways
- **Base Classes**: Foundation for inheritance, no superclass by default in Swift.
- **Subclassing**: Builds hierarchies, inheriting and extending functionality.
- **Overriding**: Customizes inherited members with `override`; uses `super` for superclass access.
- **Preventing Overrides**: `final` locks methods, properties, or entire classes from modification.
