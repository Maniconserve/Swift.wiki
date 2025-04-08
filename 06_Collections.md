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
# Swift Collections: Sets

A **set** in Swift is an unordered collection of unique values of the same type. Use sets when order doesn’t matter or to ensure no duplicates.

## Overview
- **Sets**: Unordered, distinct values.
- **Type Safety**: Specifies element type (e.g., `Set<Int>`).
- **Bridging**: `Set` bridges to `NSSet` in Foundation.
- **Hashable Requirement**: Elements must conform to `Hashable` (e.g., `String`, `Int`, `Double`, `Bool`, enum cases without associated values).

## Set Syntax
- **Type**: `Set<Element>` (no shorthand like arrays’ `[Element]`).

## Creating Sets
### Empty Set
- **Initializer**: `var set = Set<Type>()`.
- **Empty Literal**: `set = []` (if type is known).
```swift
var letters = Set<Character>()
print("Count: \(letters.count)")  // 0
letters.insert("a")  // {"a"}
letters = []  // Empty again
```

### Array Literal
- Explicitly declare `Set` type:
```swift
var favoriteGenres: Set = ["Rock", "Classical", "Hip hop"]  // Set<String>
```
- Type inference requires `Set<Type>` annotation with literals.

## Accessing and Modifying Sets
### Properties
- **Count**: `favoriteGenres.count` → number of items.
- **isEmpty**: `favoriteGenres.isEmpty` → `true` if empty.
```swift
print("Count: \(favoriteGenres.count)")  // 3
print("Empty? \(favoriteGenres.isEmpty)")  // false
```

### Adding Items
- **Insert**: `insert(_:)`:
```swift
favoriteGenres.insert("Jazz")  // Adds "Jazz"
```

### Removing Items
- **Remove**: `remove(_:)` → returns removed item or `nil`:
```swift
if let removed = favoriteGenres.remove("Rock") {
    print("Removed: \(removed)")  // Removed: Rock
}
```
- **Remove All**: `removeAll()`:
```swift
favoriteGenres.removeAll()  // Empties set
```

### Checking Membership
- **Contains**: `contains(_:)`:
```swift
print(favoriteGenres.contains("Funk"))  // false
```

## Iterating Over Sets
- **Basic Loop**: Unordered:
```swift
for genre in favoriteGenres {
    print(genre)  // e.g., Jazz, Hip hop, Classical
}
```
- **Sorted**: Use `sorted()` for ordered output:
```swift
for genre in favoriteGenres.sorted() {
    print(genre)  // Classical, Hip hop, Jazz
}
```

## Set Operations
### Fundamental Operations
- **Union**: `union(_:)` → all values:
```swift
let odds: Set = [1, 3, 5, 7, 9]
let evens: Set = [0, 2, 4, 6, 8]
print(odds.union(evens).sorted())  // [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
- **Intersection**: `intersection(_:)` → common values:
```swift
print(odds.intersection(evens).sorted())  // []
```
- **Subtracting**: `subtracting(_:)` → values not in other set:
```swift
print(odds.subtracting([3, 5, 7]).sorted())  // [1, 9]
```
- **Symmetric Difference**: `symmetricDifference(_:)` → values in either, not both:
```swift
print(odds.symmetricDifference([2, 3, 5, 7]).sorted())  // [1, 2, 9]
```

### Membership and Equality
- **Equality**: `==` → same values:
```swift
let set1: Set = [1, 2]
let set2: Set = [2, 1]
print(set1 == set2)  // true
```
- **Subset**: `isSubset(of:)`:
```swift
let house = Set(["🐶", "🐱"])
let farm = Set(["🐮", "🐔", "🐑", "🐶", "🐱"])
print(house.isSubset(of: farm))  // true
```
- **Superset**: `isSuperset(of:)`:

The isStrictSubset(of:) method in Swift checks if a set is a strict subset of another set.
A set A is a strict subset of set B if:
* All elements of A are contained in B (i.e., A is a subset of B).
* A is not equal to B (i.e., B must have at least one element that A doesn’t have).

The isStrictSuperset(of:) method checks if a set is a strict superset of another set.
A set A is a strict superset of set B if:
* All elements of B are contained in A (i.e., A is a superset of B).
* A is not equal to B (i.e., A must have at least one element that B doesn’t have).

```swift
print(farm.isSuperset(of: house))  // true
```
- **Strict Subset/Superset**: `isStrictSubset(of:)`, `isStrictSuperset(of:)` → not equal:
```swift
print(house.isStrictSubset(of: farm))  // true
```
- **Disjoint**: `isDisjoint(with:)` → no common values:
```swift
let city = Set(["🐦", "🐭"])
print(farm.isDisjoint(with: city))  // true
```

## Notes
- **Hashable**: Custom types need `Hashable` conformance (implement `hash(into:)`).
- **Order**: Unordered by default; use `sorted()` for order.
- **Performance**: Efficient for uniqueness and set operations.

# Swift Collections: Dictionaries

A **dictionary** in Swift is an unordered collection of key-value pairs, where each key is unique and maps to a value. Use dictionaries for lookups by identifier.

## Overview
- **Dictionaries**: Unordered key-value associations.
- **Type Safety**: Keys and values have specific types (e.g., `[String: String]`).
- **Bridging**: `Dictionary` bridges to `NSDictionary` in Foundation.
- **Hashable Keys**: Keys must conform to `Hashable` (e.g., `String`, `Int`).

## Dictionary Syntax
- **Full Type**: `Dictionary<Key, Value>` (e.g., `Dictionary<String, String>`).
- **Shorthand**: `[Key: Value]` (e.g., `[String: String]`), preferred.

## Creating Dictionaries
### Empty Dictionary
- **Initializer**: `var dict: [Key: Value] = [:]`.
- **Empty Literal**: `dict = [:]` (if type is known).
```swift
var namesOfIntegers: [Int: String] = [:]
print("Count: \(namesOfIntegers.count)")  // 0
namesOfIntegers[16] = "sixteen"  // [16: "sixteen"]
namesOfIntegers = [:]  // Empty again
```

### Dictionary Literal
- Syntax: `[key1: value1, key2: value2]`.
```swift
var airports: [String: String] = ["YYZ": "Toronto Pearson", "DUB": "Dublin"]
// Type inferred as [String: String]
```

## Accessing and Modifying Dictionaries
### Properties
- **Count**: `airports.count` → number of pairs.
- **isEmpty**: `airports.isEmpty` → `true` if empty.
```swift
print("Count: \(airports.count)")  // 2
print("Empty? \(airports.isEmpty)")  // false
```

### Adding/Updating
- **Subscript**: Adds or updates:
```swift
airports["LHR"] = "London"  // Adds
airports["LHR"] = "London Heathrow"  // Updates
```
- **Update Value**: `updateValue(_:forKey:)` → returns old value or `nil`:
```swift
if let old = airports.updateValue("Dublin Airport", forKey: "DUB") {
    print("Old: \(old)")  // Old: Dublin
}
```

### Accessing Values
- **Subscript**: Returns optional:
```swift
if let name = airports["DUB"] {
    print("Airport: \(name)")  // Airport: Dublin Airport
}
```

### Removing Items
- **Subscript**: Set to `nil`:
```swift
airports["APL"] = "Apple International"
airports["APL"] = nil  // Removed
```
- **Remove Value**: `removeValue(forKey:)` → returns removed value or `nil`:
```swift
if let removed = airports.removeValue(forKey: "DUB") {
    print("Removed: \(removed)")  // Removed: Dublin Airport
}
```

## Iterating Over Dictionaries
- **Key-Value Pairs**: 
```swift
for (code, name) in airports {
    print("\(code): \(name)")  // e.g., LHR: London Heathrow
}
```
- **Keys**: 
```swift
for code in airports.keys {
    print("Code: \(code)")  // e.g., LHR
}
```
- **Values**: 
```swift
for name in airports.values {
    print("Name: \(name)")  // e.g., London Heathrow
}
```
- **Sorted**: Use `sorted()` on `keys` or `values`:
```swift
for code in airports.keys.sorted() {
    print(code)  // e.g., LHR, YYZ
}
```
- **Array Conversion**: 
```swift
let codes = [String](airports.keys)  // ["LHR", "YYZ"]
let names = [String](airports.values)  // ["London Heathrow", "Toronto Pearson"]
```

## Notes
- **Hashable Keys**: Custom key types need `Hashable` conformance.
- **Order**: Unordered; use `sorted()` for specific ordering.
- **Optionals**: Subscript returns `Value?` to handle missing keys.