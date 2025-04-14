## 1. Introduction to Protocols

Protocols define a blueprint of **methods**, **properties**, and other **requirements** that conforming types must implement.

- **Purpose:** Ensure types provide specific functionality.  
- **Conformance:** Types adopt protocols to implement requirements.  
- **Flexibility:** Protocols can be extended to add functionality.

```swift
protocol Named {
    var name: String { get }
}
```

---

## 2. Protocol Syntax

Protocols are defined like classes/structs and adopted using `:`.

- **Adoption:** After type name, separate multiple protocols with commas.  
- **Classes:** Superclass comes first, then protocols.  
- **Naming:** Capitalized (e.g., `Named`, `Equatable`).

```swift
struct Person: Named {
    var name: String
}
let person = Person(name: "Alice")
print(person.name) // Alice
```

---

## 3. Property Requirements

Protocols can require **instance** or **type properties**.

- `{ get }`: Read-only  
- `{ get set }`: Read/write  
- Use `static` for type properties

```swift
protocol Describable {
    var description: String { get }
}
struct Item: Describable {
    var description: String
}
```

---

## 4. Method Requirements

Protocols can define methods without implementations.

- Use `static` for type methods  
- Variadic parameters allowed  
- No default parameter values

```swift
protocol SoundMaker {
    func makeSound()
}
struct Dog: SoundMaker {
    func makeSound() { print("Woof!") }
}
```

---

## 5. Mutating Method Requirements

Use `mutating` to allow value types (structs/enums) to modify themselves.

```swift
protocol Switchable {
    mutating func toggle()
}
enum Light: Switchable {
    case on, off
    mutating func toggle() {
        self = self == .on ? .off : .on
    }
}
```

---

## 6. Initializer Requirements

Protocols can require specific initializers.

- Use `required` in classes  
- Supports failable initializers

```swift
protocol Creatable {
    init(value: Int)
}
class Product: Creatable {
    var id: Int
    required init(value: Int) { self.id = value }
}
```

---

## 7. Protocols as Types

Protocols can be used as types for flexibility and abstraction.

```swift
let items: [Describable] = [Item(description: "Pen"), Box(description: "Box")]
print(items[0].description) // Pen
```

---

## 8. Delegation

A design pattern to pass responsibilities to a delegate.

```swift
protocol GameDelegate: AnyObject {
    func gameStarted()
}
class Game {
    weak var delegate: GameDelegate?
    func start() { delegate?.gameStarted() }
}
```

---

## 9. Protocol Conformance via Extensions

Add protocol conformance to existing types, even if source is unavailable.

```swift
struct Car { var model: String }
extension Car: Describable {
    var description: String { "Car: \(model)" }
}
```

---

## 10. Conditional Conformance

Conform only when a condition is met using `where`.

```swift
extension Array: Describable where Element == String {
    var description: String { joined(separator: ", ") }
}
```

---

## 11. Synthesized Implementations

Swift auto-synthesizes `Equatable`, `Hashable`, and `Comparable` for simple types.

```swift
struct Point: Equatable {
    var x, y: Int
}
```

---

## 12. Protocol Inheritance

A protocol can inherit from one or more other protocols.

```swift
protocol Detailed: Describable {
    var details: String { get }
}
```

---

## 13. Class-Only Protocols

Use `AnyObject` to restrict adoption to classes.

```swift
protocol ClassOnly: AnyObject {
    func act()
}
```

---

## 14. Protocol Composition

Combine multiple protocols using `&`.

```swift
func greet(user: Named & Aged) {
    print("Hi, \(user.name), age \(user.age)!")
}
```

---

## 15. Checking for Protocol Conformance

Use `is`, `as?`, or `as!` for runtime conformance checking.

```swift
for obj in objects {
    if let describable = obj as? Describable {
        print(describable.description)
    }
}
```

---

## 16. Optional Protocol Requirements

Use `@objc optional` for optional requirements (classes only).

```swift
@objc protocol OptionalFeature {
    @objc optional func extra() -> String
}
```

---

## 17. Protocol Extensions

Add **default implementations** or new methods to protocols.

```swift
extension Describable {
    func shout() { print(description.uppercased()) }
}
```