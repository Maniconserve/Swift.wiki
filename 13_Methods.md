## Overview
- **Definition**: Methods are functions associated with a specific type (classes, structures, or enumerations).
- **Instance Methods**: Belong to instances of a type and operate on that instance's data.
- **Type Methods**: Associated with the type itself (similar to class methods in Objective-C).
- **Swift vs. C/Objective-C**: Unlike C and Objective-C, Swift allows structures and enumerations (not just classes) to define methods.

---

## Instance Methods
- **Purpose**: Provide functionality to access/modify instance properties or support the instance’s purpose.
- **Syntax**: Written within the type’s braces, using standard function syntax.
- **Access**: Implicitly access other instance methods and properties of the same type; can only be called on an instance.
- **Example**:
  ```swift
  class Counter {
      var count = 0
      func increment() {
          count += 1
      }
      func increment(by amount: Int) {
          count += amount
      }
      func reset() {
          count = 0
      }
  }
  let counter = Counter()
  counter.increment()        // count = 1
  counter.increment(by: 5)   // count = 6
  counter.reset()            // count = 0
  ```
- **Calling**: Use dot syntax (e.g., `counter.increment()`).
- **Parameters**: Can have argument labels and parameter names, like regular functions.

---

## The `self` Property
- **Definition**: An implicit property in every instance, referring to the instance itself.
- **Usage**: Used to disambiguate between instance properties and method parameters with the same name.
- **Default Behavior**: Swift assumes property/method references are to the current instance unless specified otherwise (e.g., `count` means `self.count`).
- **Example**:
  ```swift
  struct Point {
      var x = 0.0, y = 0.0
      func isToTheRightOf(x: Double) -> Bool {
          return self.x > x  // self.x refers to property, x to parameter
      }
  }
  let point = Point(x: 4.0, y: 5.0)
  point.isToTheRightOf(x: 1.0)  // Returns true
  ```

---

## Modifying Value Types from Within Instance Methods
- **Value Types**: Structures and enumerations are value types; their properties can’t be modified by default in instance methods.
- **Mutating Methods**: Use the `mutating` keyword to allow modification of properties within a method.
- **Behavior**: Changes persist in the original instance; can also replace `self` with a new instance.
- **Example**:
  ```swift
  struct Point {
      var x = 0.0, y = 0.0
      mutating func moveBy(x deltaX: Double, y deltaY: Double) {
          x += deltaX
          y += deltaY
      }
  }
  var point = Point(x: 1.0, y: 1.0)
  point.moveBy(x: 2.0, y: 3.0)  // point is now (3.0, 4.0)
  ```
- **Limitation**: Mutating methods cannot be called on constants (e.g., `let fixedPoint`).
  ```swift
  let fixedPoint = Point(x: 3.0, y: 3.0)
  fixedPoint.moveBy(x: 2.0, y: 3.0)  // Error: Cannot modify constant
  ```
---

## Assigning to `self` Within a Mutating Method
- **Purpose**: Mutating methods can replace the implicit `self` with a new instance of the same type.
- **Behavior**: The new instance completely replaces the original when the method ends.
- **Example with Structures**:
  ```swift
  struct Point {
      var x = 0.0, y = 0.0
      mutating func moveBy(x deltaX: Double, y deltaY: Double) {
          self = Point(x: x + deltaX, y: y + deltaY)  // Assigns new instance to self
      }
  }
  var point = Point(x: 1.0, y: 1.0)
  point.moveBy(x: 2.0, y: 3.0)  // point becomes (3.0, 4.0)
  ```
- **Example with Enumerations**:
  ```swift
  enum TriStateSwitch {
      case off, low, high
      mutating func next() {
          switch self {
          case .off:
              self = .low    // Reassigns self to a different case
          case .low:
              self = .high
          case .high:
              self = .off
          }
      }
  }
  var ovenLight = TriStateSwitch.low
  ovenLight.next()  // ovenLight becomes .high
  ovenLight.next()  // ovenLight becomes .off
  ```
- **Key Point**: This allows mutating methods to redefine the instance entirely, not just modify properties.

---

## Type Methods
- **Definition**: Methods called on the type itself, not an instance (aka static or class methods).
- **Syntax**: Use `static` keyword for structures/enumerations or `class` keyword for classes (allows subclass overriding).
- **Scope**: In Swift, type methods can be defined for classes, structures, and enumerations (unlike Objective-C, where only classes support them).
- **Calling**: Use dot syntax on the type name (e.g., `SomeClass.someTypeMethod()`).
- **Example**:
  ```swift
  class SomeClass {
      class func someTypeMethod() {
          print("Called on the type, not an instance")
      }
  }
  SomeClass.someTypeMethod()  // Prints message
  ```
- **Self in Type Methods**: `self` refers to the type itself, not an instance; used to disambiguate type properties/parameters.
- **Unqualified References**: Within type methods, other type methods and properties can be accessed without a type prefix.

---

## Example: `LevelTracker` Structure
- **Purpose**: Tracks game levels with type and instance methods.
- **Code**:
  ```swift
  struct LevelTracker {
      static var highestUnlockedLevel = 1  // Type property
      var currentLevel = 1                 // Instance property

      // Type method to unlock a level
      static func unlock(_ level: Int) {
          if level > highestUnlockedLevel { highestUnlockedLevel = level }
      }

      // Type method to check if a level is unlocked
      static func isUnlocked(_ level: Int) -> Bool {
          return level <= highestUnlockedLevel
      }

      // Instance method to advance to a level if unlocked
      @discardableResult
      mutating func advance(to level: Int) -> Bool {
          if LevelTracker.isUnlocked(level) {
              currentLevel = level
              return true
          } else {
              return false
          }
      }
  }
  ```
- **Key Features**:
  - `highestUnlockedLevel`: Type property tracking the highest unlocked level across all instances.
  - `unlock(_:)`: Type method to update `highestUnlockedLevel`.
  - `isUnlocked(_:)`: Type method to check level status.
  - `advance(to:)`: Mutating instance method to update `currentLevel`, marked `@discardableResult` (return value can be ignored).

---

## Example: `Player` Class with `LevelTracker`
- **Purpose**: Uses `LevelTracker` to manage a player’s progress.
- **Code**:
  ```swift
  class Player {
      var tracker = LevelTracker()
      let playerName: String

      func complete(level: Int) {
          LevelTracker.unlock(level + 1)      // Unlocks next level
          tracker.advance(to: level + 1)      // Advances player to next level
      }

      init(name: String) {
          playerName = name
      }
  }
  ```
- **Usage**:
  ```swift
  var player = Player(name: "Argyrios")
  player.complete(level: 1)
  print("Highest unlocked level: \(LevelTracker.highestUnlockedLevel)")  // 2

  player = Player(name: "Beto")
  if player.tracker.advance(to: 6) {
      print("Player is now on level 6")
  } else {
      print("Level 6 hasn't yet been unlocked")  // Prints this
  }
  ```
- **Key Points**:
  - `complete(level:)`: Combines type and instance method calls to update game state.
  - Demonstrates interaction between instance (`tracker`) and type-level (`unlock(_:)`) logic.