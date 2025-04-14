# Nested Types in Swift

Nested types are supporting types (enumerations, structures, protocols) defined **within the braces of a parent type**. They help organize related types and enhance code clarity and modularity.

---

## 1. Introduction to Nested Types

- **Definition**: Nested types are enums, structs, or protocols declared inside another type (like a struct or class).
- **Purpose**: To support the parent type’s functionality.
- **Types Allowed**: `enum`, `struct`, and `protocol`.
- **Nesting Levels**: Can be nested to any depth.
- **Benefit**: Keeps related code together, improving readability and encapsulation.

### Example
```swift
struct Card {
    enum Suit {
        case hearts
    }
}
```

---

## 2. Nested Types in Action

Nested types are ideal for modeling components of complex types.

- **Scope**: Visible only within their parent by default.
- **Access**: Use **dot notation** to access from outside.
- **Initialization**: Can be used directly within properties or logic of the parent.

### BlackjackCard Example
```swift
struct BlackjackCard {
    // Nested Suit enum
    enum Suit: String {
        case spades = "♠"
        case hearts = "♡"
        case diamonds = "♢"
        case clubs = "♣"
    }

    // Nested Rank enum with nested Values struct
    enum Rank: Int {
        case ace = 1, two, three, four, five
        case jack, queen, king

        struct Values {
            let first: Int
            let second: Int?
        }

        var values: Values {
            switch self {
            case .ace:
                return Values(first: 1, second: 11)
            case .jack, .queen, .king:
                return Values(first: 10, second: nil)
            default:
                return Values(first: rawValue, second: nil)
            }
        }
    }

    // Properties
    let rank: Rank
    let suit: Suit

    // Computed property
    var description: String {
        var output = "Suit: \(suit.rawValue), Value: \(rank.values.first)"
        if let second = rank.values.second {
            output += " or \(second)"
        }
        return output
    }
}
```

---

## 3. Using Nested Types

Nested types integrate seamlessly with their parent type.

- **Memberwise Initializer**: Structures with nested types automatically get initializers.
- **Type Inference**: Enum cases can be used directly when context is clear (e.g., `.ace`).
- **Computed Properties**: Can dynamically use logic from nested types.

### Example
```swift
let aceOfSpades = BlackjackCard(rank: .ace, suit: .spades)
print(aceOfSpades.description)
// Output: Suit: ♠, Value: 1 or 11
```

---

## 4. Referring to Nested Types

To refer to a nested type **outside** the parent:

- **Syntax**: `ParentType.NestedType`
- **Inside the parent**: Use short names
- **Outside the parent**: Use full qualification
- **Raw Values**: Nested enums with raw values offer meaningful external access

### Example
```swift
let heartSymbol = BlackjackCard.Suit.hearts.rawValue
print(heartSymbol)
// Output: ♡
```

---

## 5. Key Points

-  **Organization**: Group related types to reduce global namespace clutter.
-  **Encapsulation**: Keeps supporting logic tightly coupled with the parent.
-  **Flexibility**: Can be nested as deeply as necessary.
-  **Access Control**: Inherits access level from the parent unless explicitly changed.

---