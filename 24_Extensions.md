## 1. Introduction to Extensions

Extensions enhance classes, structures, enumerations, or protocols **without modifying their original source**, supporting *retroactive modeling*.

- **Capabilities**: Add computed properties, methods, initializers, subscripts, nested types, and protocol conformance.  
- **Limitations**: Cannot add stored properties, override existing functionality, or add designated initializers/deinitializers to classes.  
- **Scope**: New functionality is available to all instances, even those created before the extension.

```swift
extension String {
    var isLong: Bool { return count > 5 }
}
```

---

## 2. Computed Properties

Extensions can add computed **instance or type properties**, but not stored properties or property observers.

- **Read-Only**: Often implemented without `get` for brevity.
- **Usage**: Enable unit conversions or derived values using dot syntax.

```swift
extension Double {
    var cm: Double { return self / 100.0 }
    var m: Double { return self }
}

let length = 250.0.cm
print("250 cm is \(length) meters")
// Prints: 250 cm is 2.5 meters
```

---

## 3. Initializers

Extensions can add **convenience initializers** to classes or value types.

- **Value Types**: Can call default/memberwise initializers.
- **Modules**: Initializers for types from other modules must call an existing initializer before using `self`.

```swift
struct Point {
    var x = 0.0, y = 0.0
}

extension Point {
    init(value: Double) {
        self.init(x: value, y: value)
    }
}

let point = Point(value: 3.0)
print("Point: (\(point.x), \(point.y))")
// Prints: Point: (3.0, 3.0)
```

---

## 4. Methods

Extensions can add **instance and type methods**, including `mutating` methods for value types.

- **Mutating Methods**: Must be marked `mutating` for structs/enums.
- **Flexibility**: Add utility functions or repetitive tasks.

```swift
extension Int {
    func repeatPrint() {
        for _ in 0..<self {
            print("Hi!")
        }
    }
}

2.repeatPrint()
// Prints:
// Hi!
// Hi!
```

---

## 5. Mutating Instance Methods

Mutating methods in extensions allow value types to modify their properties or `self`.

```swift
extension Int {
    mutating func triple() {
        self *= 3
    }
}

var number = 5
number.triple()
print("Tripled: \(number)")
// Prints: Tripled: 15
```

---

## 6. Subscripts

Extensions can add **subscripts** to access parts of a type using index notation.

```swift
extension Int {
    subscript(digit: Int) -> Int {
        let str = String(self)
        let index = str.index(str.endIndex, offsetBy: -(digit + 1))
        return index < str.startIndex ? 0 : Int(String(str[index])) ?? 0
    }
}

let num = 1234
print("Second digit: \(num[1])")
// Prints: Second digit: 3
```

---

## 7. Nested Types

Extensions can define new nested enums, structs, or classes within an existing type.

```swift
extension Int {
    enum Sign {
        case positive, negative, zero
    }

    var sign: Sign {
        if self > 0 { return .positive }
        if self < 0 { return .negative }
        return .zero
    }
}

let value = -7
print("Sign of \(value): \(value.sign)")
// Prints: Sign of -7: negative
```

---

## 8. Protocol Conformance

Extensions can make a type **conform to protocols**, implementing required methods or properties.

```swift
protocol Printable {
    func printValue()
}

extension Int: Printable {
    func printValue() {
        print("Value: \(self)")
    }
}

let int = 42
int.printValue()
// Prints: Value: 42
```
---