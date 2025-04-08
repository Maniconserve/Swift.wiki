# Swift Strings and Characters

A complete guide to working with strings and characters in Swift.

## Overview
- **String**: A sequence of characters (e.g., `"hello"`). Type: `String` (a value-type struct).
- **Character**: A single extended grapheme cluster (e.g., `"é"`, `"👨‍🚀"`). Type: `Character`.
- Swift strings are Unicode-compliant, bridging to `NSString` when needed.

## String Literals
- **Single-line**: Enclosed in double quotes: `"hello"`.
- **Multiline**: Use triple quotes (`"""`), indentation aligns with closing quotes:
  ```swift
  let poem = """
      Roses are red
      Violets are blue
      """
  ```
- **Special Characters**:
  - Escapes: `\n` (newline), `\t` (tab), `\"` (quote), `\\` (backslash).
  - Unicode: `\u{n}` (e.g., `\u{1F600}` for 😀).

## Initializing Strings
- **Empty String**: `let empty = ""` or `let empty = String()`.
- **Check Emptiness**: `empty.isEmpty` → `true`.

## String Mutability
- **Mutable**: `var str = "hello"; str += " world"` → `"hello world"`.
- **Immutable**: `let str = "hello"` (cannot modify).

## Working with Characters
- **Iterate**: Access via `characters` view:
  ```swift
  for char in "Dog!🐶" {
      print(char)
  }
  // Output: D, o, g, !, 🐶
  ```
- **As Character**: `let char: Character = "!"`.

## String Interpolation
- Embed values with `\()`:
  ```swift
  let age = 25
  print("I am \(age) years old")  // Output: I am 25 years old
  ```

## Unicode Support
- **Encodings**: Strings support UTF-8, UTF-16, UTF-32, and Unicode scalars.
- **Extended Grapheme Clusters**: A `Character` may combine scalars (e.g., `"é"` = `e` + combining acute accent).
- **Views**:
  - `utf8`: UTF-8 code units (`"café".utf8.count`).
  - `utf16`: UTF-16 code units.
  - `unicodeScalars`: Unicode scalar values (e.g., `U+1F436` for 🐶).
  ```swift
  let dog = "🐶"
  for scalar in dog.unicodeScalars {
      print(scalar.value)  // Output: 128054 (U+1F436)
  }
  ```

## Counting Elements
- **Character Count**: `count` reflects grapheme clusters:
  ```swift
  "café".count  // 4 (not 5, despite UTF-8 bytes)
  ```
- Differs from byte count (`utf8.count`) or scalar count (`unicodeScalars.count`).

## Accessing Strings
- **Indices**: Use `String.Index` (not integers) due to variable character sizes:
  ```swift
  let str = "Swift"
  let first = str[str.startIndex]              // S
  let second = str[str.index(after: str.startIndex)]  // w
  ```
- **Offsets**: `str.index(str.startIndex, offsetBy: 2)` → index of `"i"`.
- **End**: `str.endIndex` (position after the last character).

## Modifying Strings
- **Insert**: 
  ```swift
  var str = "hello"
  str.insert("!", at: str.endIndex)  // hello!
  ```
- **Remove**: 
  ```swift
  str.remove(at: str.index(before: str.endIndex))  // hello
  ```
- **Replace**: 
  ```swift
  str.replaceSubrange(str.startIndex..<str.index(str.startIndex, offsetBy: 2), with: "Hi")  // Hillo
  ```

## Substrings
- **Range Access**: 
  ```swift
  let greeting = "Hello, world"
  let sub = greeting[..<greeting.index(of: ",")!]  // Hello
  ```
- Convert to `String`: `String(sub)` (substrings share memory until converted).

## Comparing Strings
- **Equality**: `==` and `!=` (case-sensitive, Unicode-normalized):
  ```swift
  "café" == "café"  // true (normalized equality)
  ```
- **Prefix/Suffix**: 
  ```swift
  "Hello".hasPrefix("He")  // true
  "Swift".hasSuffix("ft")  // true
  ```

## String Representations
- **Debugging**: `String(reflecting: value)` for detailed output.
- **Custom**: Adopt `CustomStringConvertible`:
  ```swift
  struct Point: CustomStringConvertible {
      let x, y: Int
      var description: String { "(\(x), \(y))" }
  }
  let p = Point(x: 3, y: 4)
  print(p)  // Output: (3, 4)
  ```
