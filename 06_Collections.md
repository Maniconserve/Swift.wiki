Swift provides three main collection types: **arrays** (ordered), **sets** (unordered, unique), and **dictionaries** (unordered key-value pairs). This page focuses on arrays.

## Overview
- **Arrays**: Ordered collections of values of the same type. Duplicates are allowed.
- **Type Safety**: Arrays specify their element type (e.g., `[Int]`), preventing incorrect insertions.
- **Generic**: Implemented as generic collections (see [Generics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics)).
- **Bridging**: `Array` bridges to `NSArray` in Foundation.

## Mutability
- **Mutable**: Use `var` to allow changes (e.g., add, remove, modify items).
- **Immutable**: Use `let` for fixed size and content.
- **Best Practice**: Prefer immutable collections unless changes are needed for better code clarity and performance.

## Array Syntax
- **Full Type**: `Array<Element>` (e.g., `Array<Int>`).
- **Shorthand**: `[Element]` (e.g., `[Int]`), preferred.

## Creating Arrays
### Empty Array
- **Literal**: `var nums: [Int] = []`.
- **Initializer**: `var nums = [Int]()`.
- Reset: `nums = []` (keeps type).
```swift
var someInts: [Int] = []
print("Count: \(someInts.count)")  // 0
someInts.append(3)  // [3]
someInts = []       // []
```

### Default Value
- Use `Array(repeating:count:)`:
```swift
var threeDoubles = Array(repeating: 0.0, count: 3)  // [0.0, 0.0, 0.0]
```

### Adding Arrays
- Combine with `+`:
```swift
var moreDoubles = Array(repeating: 2.5, count: 3)  // [2.5, 2.5, 2.5]
var sixDoubles = threeDoubles + moreDoubles  // [0.0, 0.0, 0.0, 2.5, 2.5, 2.5]
```

### Array Literal
- Shorthand list: `[value1, value2, ...]`.
- Type inferred if uniform:
```swift
var shoppingList = ["Eggs", "Milk"]  // [String]
```

## Accessing and Modifying Arrays
### Properties
- **Count**: `shoppingList.count` → number of items.
- **isEmpty**: `shoppingList.isEmpty` → `true` if empty.
```swift
print("Items: \(shoppingList.count)")  // 2
print("Empty? \(shoppingList.isEmpty)")  // false
```

### Adding Items
- **Append**: `append(_:)`:
```swift
shoppingList.append("Flour")  // ["Eggs", "Milk", "Flour"]
```
- **Addition Assignment**: `+=`:
```swift
shoppingList += ["Butter"]  // ["Eggs", "Milk", "Flour", "Butter"]
shoppingList += ["Cheese", "Jam"]  // Adds multiple
```

### Accessing Items
- **Subscript**: Zero-based indexing:
```swift
let first = shoppingList[0]  // "Eggs"
```

### Modifying Items
- **Replace Single**: 
```swift
shoppingList[0] = "Six eggs"  // ["Six eggs", "Milk", ...]
```
- **Replace Range**: 
```swift
shoppingList[4...6] = ["Bananas", "Apples"]  // Replaces 3 items with 2
```
- **Insert**: `insert(_:at:)`:
```swift
shoppingList.insert("Syrup", at: 0)  // ["Syrup", "Six eggs", ...]
```
- **Remove**: `remove(at:)` or `removeLast()`:
```swift
let removed = shoppingList.remove(at: 0)  // "Syrup" removed
let last = shoppingList.removeLast()      // "Apples" removed
```

### Notes
- **Bounds**: Indices must be valid (0 to `count - 1`), or a runtime error occurs.
- **Gaps**: Removed items shift elements; no gaps remain.

## Iterating Over Arrays
- **Basic Loop**: 
```swift
for item in shoppingList {
    print(item)  // Prints each item
}
```
- **With Indices**: Use `enumerated()`:
```swift
for (index, value) in shoppingList.enumerated() {
    print("Item \(index + 1): \(value)")
}
// Item 1: Six eggs, Item 2: Milk, ...
```
