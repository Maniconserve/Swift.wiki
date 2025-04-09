## Overview
- **Purpose**: Structures and classes are flexible constructs that serve as building blocks for your code, defining properties and methods.
- **Single File**: Swift defines both interface and implementation in one file, auto-exposing the external interface.
- **Terminology**: Instances of both are called "instances" due to their functional similarity in Swift.

---

## Comparing Structures and Classes
- **Shared Features**:
  - Define properties to store values.
  - Define methods for functionality.
  - Define subscripts for value access.
  - Define initializers for setup.
  - Support extensions for added functionality.
  - Conform to protocols for standard behavior.
- **Class-Only Features**:
  - Inheritance from other classes.
  - Type casting for runtime type checking.
  - Deinitializers to free resources.
  - Reference counting for multiple references.
- **Guideline**: Prefer structures for simplicity; use classes when inheritance or reference semantics are needed.

---

## Definition Syntax
- **Keywords**: Use `struct` for structures, `class` for classes, with definitions inside `{}`.
- **Naming**: Types use `UpperCamelCase`; properties/methods use `lowerCamelCase`.
- **Example**:
  ```swift
  struct Resolution {
      var width = 0
      var height = 0
  }
  class VideoMode {
      var resolution = Resolution()
      var interlaced = false
      var frameRate = 0.0
      var name: String?
  }
  ```

---

## Structure and Class Instances
- **Creation**: Use type name with `()` for default initialization (e.g., `Resolution()`, `VideoMode()`).
- **Purpose**: Definitions are blueprints; instances are specific uses with initialized values.

---

## Accessing Properties
- **Dot Syntax**: Access with `.` (e.g., `someVideoMode.resolution.width`).
- **Example**:
  ```swift
  let someVideoMode = VideoMode()
  someVideoMode.resolution.width = 1280
  print(someVideoMode.resolution.width)  // 1280
  ```

---

## Memberwise Initializers for Structure Types
- **Feature**: Structures automatically get a memberwise initializer to set property values by name.
- **Example**:
  ```swift
  let vga = Resolution(width: 640, height: 480)
  ```
- **Note**: Classes do not get a default memberwise initializer; custom initializers are needed (see Initialization).

---

## Structures and Enumerations Are Value Types
- **Definition**: Value types are copied when assigned or passed to functions.
- **Examples**: Swift’s basic types (`Int`, `Double`, `Bool`, `String`, `Array`, `Dictionary`) are value types implemented as structures.
- **Behavior**: Structures and enumerations (and their properties) are always copied.
- **Optimization**: Standard library collections (e.g., arrays) share memory until modified, then copy (copy-on-write).
- **Example**:
  ```swift
  let hd = Resolution(width: 1920, height: 1080)
  var cinema = hd
  cinema.width = 2048
  print(cinema.width)  // 2048
  print(hd.width)     // 1920
  ```
  - `cinema` is a copy of `hd`; modifying `cinema` doesn’t affect `hd`.
- **Enumeration Example**:
  ```swift
  enum CompassPoint {
      case north, south, east, west
      mutating func turnNorth() { self = .north }
  }
  var current = CompassPoint.west
  let remembered = current
  current.turnNorth()
  print(current)     // north
  print(remembered)  // west
  ```

---

## Classes Are Reference Types
- **Definition**: Reference types use a single shared instance when assigned or passed; they are not copied.
- **Example**:
  ```swift
  let tenEighty = VideoMode()
  tenEighty.resolution = Resolution(width: 1920, height: 1080)
  tenEighty.frameRate = 25.0
  let alsoTenEighty = tenEighty
  alsoTenEighty.frameRate = 30.0
  print(tenEighty.frameRate)  // 30.0
  ```
  - `tenEighty` and `alsoTenEighty` reference the same instance; changes affect both.
- **Complexity**: Reference types can be harder to reason about due to shared state across references.
- **Constants**: Constant references (e.g., `let tenEighty`) allow property changes because the reference itself doesn’t change.

---

## Identity Operators
- **Purpose**: Check if two class references point to the same instance.
- **Operators**:
  - `===` (identical to): True if references are the same instance.
  - `!==` (not identical to): True if references are different instances.
- **Example**:
  ```swift
  if tenEighty === alsoTenEighty {
      print("Same VideoMode instance")
  }  // Prints "Same VideoMode instance"
  ```
- **Distinction**: `===` checks identity; `==` checks value equality (customizable via Equivalence Operators).

---

## Pointers
- **Comparison**: Swift references resemble C/C++ pointers but don’t point directly to memory addresses or require `*`.
- **Behavior**: Defined like regular constants/variables; no explicit dereferencing.
- **Manual Management**: Use Swift’s pointer/buffer types for direct memory interaction (see Manual Memory Management).
