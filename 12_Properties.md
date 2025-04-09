## Overview of Properties
- Properties associate values with a class, structure, or enumeration.
- **Stored Properties**: Store constant (`let`) or variable (`var`) values as part of an instance. Available only in classes and structures.
- **Computed Properties**: Calculate values dynamically (via getter/setter) rather than storing them. Available in classes, structures, and enumerations.
- **Type Properties**: Associated with the type itself, not an instance.
- **Property Observers**: Monitor changes in a property’s value for custom actions (applicable to stored properties and inherited properties).
- **Property Wrappers**: Reuse code in getters and setters for multiple properties.

---

## Stored Properties
- **Definition**: Constants (`let`) or variables (`var`) stored in an instance of a class or structure.
- **Default Values**: Can be set during definition or initialization (even for constants).
- **Example**: 
  ```swift
  struct FixedLengthRange {
      var firstValue: Int  // Variable stored property
      let length: Int     // Constant stored property
  }
  var range = FixedLengthRange(firstValue: 0, length: 3)
  range.firstValue = 6  // Modifiable
  ```

### Stored Properties in Constant Instances
- **Value Types (Structures)**: If a structure instance is a constant (`let`), its properties (even `var`) cannot be modified.
  ```swift
  let range = FixedLengthRange(firstValue: 0, length: 4)
  range.firstValue = 6  // Error: Immutable due to `let`
  ```
- **Reference Types (Classes)**: Variable properties of a constant class instance remain modifiable.

### Lazy Stored Properties
- **Definition**: Initial value computed only on first access, marked with `lazy var`.
- **Restrictions**: Must be `var` (not `let`) as value may be set post-initialization.
- **Use Cases**: 
  - Dependent on external factors unknown during initialization.
  - Expensive setup delayed until needed.
- **Example**:
  ```swift
  class DataManager {
      lazy var importer = DataImporter()
      var data: [String] = []
  }
  let manager = DataManager()
  print(manager.importer.filename)  // Lazy initialization triggered
  ```
- **Note**: No guarantee of single initialization in multi-threaded access.

### Stored Properties vs. Instance Variables
- Swift unifies properties; no separate instance variables (unlike Objective-C).
- All property details (name, type, memory management) are defined in one place.

---

## Computed Properties
- **Definition**: Provide a getter (required) and optional setter to compute values indirectly.
- **Example**:
  ```swift
  struct Rect {
      var origin = Point()
      var size = Size()
      var center: Point {
          get { Point(x: origin.x + size.width / 2, y: origin.y + size.height / 2) }
          set(newCenter) {
              origin.x = newCenter.x - size.width / 2
              origin.y = newCenter.y - size.height / 2
          }
      }
  }
  ```

### Shorthand Setter Declaration
- **Syntax**: Omit `newCenter` name; defaults to `newValue`.
  ```swift
  set {
      origin.x = newValue.x - size.width / 2
      origin.y = newValue.y - size.height / 2
  }
  ```

### Shorthand Getter Declaration
- **Syntax**: Single-expression getters implicitly return the result.
  ```swift
  get { Point(x: origin.x + size.width / 2, y: origin.y + size.height / 2) }
  ```

### Read-Only Computed Properties
- **Definition**: Getter-only, no setter; declared with `var` (not `let`).
- **Example**:
  ```swift
  struct Cuboid {
      var width = 0.0, height = 0.0, depth = 0.0
      var volume: Double { width * height * depth }
  }
  let cuboid = Cuboid(width: 4.0, height: 5.0, depth: 2.0)
  print(cuboid.volume)  // 40.0
  ```
## Property Observers
- **Definition**: Monitor and respond to changes in a property’s value, triggered every time the value is set (even if unchanged).
- **Applicable To**:
  - Stored properties (defined or inherited).
  - Inherited computed properties (via overriding).
- **Observers**:
  - `willSet`: Called before the value is stored; accepts new value (defaults to `newValue`).
  - `didSet`: Called after the value is stored; accepts old value (defaults to `oldValue`).
- **Example**:
  ```swift
  class StepCounter {
      var totalSteps: Int = 0 {
          willSet(newTotalSteps) { print("About to set totalSteps to \(newTotalSteps)") }
          didSet { if totalSteps > oldValue { print("Added \(totalSteps - oldValue) steps") } }
      }
  }
  let counter = StepCounter()
  counter.totalSteps = 200  // Prints: "About to set totalSteps to 200" then "Added 200 steps"
  ```
- **Notes**:
  - Observers are called in subclass initializers post-superclass initialization, not during superclass property setup.
  - Assigning a new value in `didSet` replaces the just-set value without retriggering observers.
  - Observers are always called for in-out parameters due to copy-in/copy-out behavior.

---

## Property Wrappers
- **Definition**: Encapsulate property management logic (e.g., validation, storage) reusable across properties.
- **Syntax**: Define a structure/class/enum with a `wrappedValue` property, marked with `@propertyWrapper`.
- **Example**:
  ```swift
  @propertyWrapper
  struct TwelveOrLess {
      private var number = 0
      var wrappedValue: Int {
          get { number }
          set { number = min(newValue, 12) }
      }
  }
  struct SmallRectangle {
      @TwelveOrLess var height: Int
      @TwelveOrLess var width: Int
  }
  var rect = SmallRectangle()
  rect.height = 24  // Sets to 12
  ```

### Setting Initial Values
- **Default**: Wrapper provides initial value (e.g., `0` in `TwelveOrLess`).
- **Custom Initialization**: Add initializers to the wrapper:
  ```swift
  @propertyWrapper
  struct SmallNumber {
      private var number: Int
      private var maximum: Int
      var wrappedValue: Int {
          get { number }
          set { number = min(newValue, maximum) }
      }
      init() { number = 0; maximum = 12 }
      init(wrappedValue: Int) { number = min(wrappedValue, 12); maximum = 12 }
      init(wrappedValue: Int, maximum: Int) { number = min(wrappedValue, maximum); self.maximum = maximum }
  }
  struct NarrowRectangle {
      @SmallNumber(wrappedValue: 2, maximum: 5) var height: Int
  }
  ```

### Projected Values
- **Definition**: Expose additional functionality via `$`-prefixed property (e.g., `$height`).
- **Example**:
  ```swift
  @propertyWrapper
  struct SmallNumber {
      private var number: Int
      private(set) var projectedValue: Bool
      var wrappedValue: Int {
          get { number }
          set { number = newValue > 12 ? 12 : newValue; projectedValue = newValue > 12 }
      }
      init() { number = 0; projectedValue = false }
  }
  struct SomeStructure {
      @SmallNumber var someNumber: Int
  }
  var s = SomeStructure()
  s.someNumber = 55  // $someNumber becomes true
  ```
- **Usage**: Access within type omits `self.` (e.g., `$height` in methods).

---

## Global and Local Variables
- **Definition**:
  - **Global**: Defined outside functions/methods/types; can be stored or computed.
  - **Local**: Defined within functions/methods/closures; can be stored or computed.
- **Computed Variables**: Defined like computed properties; calculate values dynamically.
- **Observers**: Can be added to stored variables (global or local).
- **Property Wrappers**: Applicable to local stored variables only (not global or computed).
- **Example**:
  ```swift
  func someFunction() {
      @SmallNumber var myNumber: Int = 0
      myNumber = 24  // Caps at 12
  }
  ```
- **Notes**:
  - Global constants/variables are lazily computed (no `lazy` modifier needed).
  - Local constants/variables are never lazy.

---

## Type Properties
- **Definition**: Belong to the type itself, not instances; shared across all instances.
- **Types**:
  - **Stored**: Variables (`static var`) or constants (`static let`); require default values; lazily initialized on first access.
  - **Computed**: Always variables (`static var` or `class var`); defined like instance computed properties.
- **Syntax**:
  ```swift
  struct SomeStructure {
      static var storedTypeProperty = "Some value."
      static var computedTypeProperty: Int { return 1 }
  }
  class SomeClass {
      class var overrideableComputedTypeProperty: Int { return 107 }
  }
  ```
- **Access**: Use dot syntax on the type (e.g., `SomeStructure.storedTypeProperty`).
- **Example**:
  ```swift
  struct AudioChannel {
      static let thresholdLevel = 10
      static var maxInputLevelForAllChannels = 0
      var currentLevel: Int = 0 {
          didSet {
              if currentLevel > thresholdLevel { currentLevel = thresholdLevel }
              if currentLevel > AudioChannel.maxInputLevelForAllChannels {
                  AudioChannel.maxInputLevelForAllChannels = currentLevel
              }
          }
      }
  }
  var left = AudioChannel()
  left.currentLevel = 11  // Caps at 10,updates maxInputLevelForAllChannels
  ```
- **Notes**:
  - Stored type properties are thread-safe and initialized once.
  - `class` keyword allows subclass overriding for computed properties.