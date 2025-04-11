## Introduction to Macros
- **Definition**: Macros transform Swift source code during compilation, adding new code to avoid manual repetition.
- **Process**: Swift expands macros before regular compilation, inserting generated code.
- **Additive Nature**: Macros only add code, never delete or modify existing code.
- **Validation**: 
  - Input and output are checked for valid Swift syntax and types.
  - Errors in macro expansion trigger compilation errors.
- **Benefits**: Simplifies reasoning about code and identifying issues (e.g., misuse or bugs).
- **Types**: Two kinds—freestanding and attached macros.

---

## Freestanding Macros
- **Definition**: Standalone macros not tied to a declaration, invoked with `#`.
- **Syntax**: `#macroName(arguments)`.
- **Purpose**: Can produce a value or perform compile-time actions (e.g., warnings).
- **Example**:
  ```swift
  func greet() {
      print("Running \(#function)") // Expands to "Running greet()"
      #warning("Check this later")  // Generates a compile-time warning
  }
  ```
  - `#function`: Returns the current function name (`greet()`).
  - `#warning`: Issues a custom warning during compilation.

---

## Attached Macros
- **Definition**: Macros attached to a declaration with `@`, modifying it by adding code.
- **Syntax**: `@macroName(arguments)` before a declaration.
- **Purpose**: Adds members (e.g., methods) or conformances to the declaration.
- **Example**:
  ```swift
  @OptionSet<Int>
  struct Colors {
      private enum Options: Int {
          case red
          case blue
      }
  }
  ```
  - Expands to:
    ```swift
    struct Colors {
        private enum Options: Int {
            case red
            case blue
        }
        typealias RawValue = Int
        var rawValue: RawValue
        init(rawValue: RawValue) { self.rawValue = rawValue }
        static let red = Colors(rawValue: 1 << 0)
        static let blue = Colors(rawValue: 1 << 1)
    }
    extension Colors: OptionSet {}
    ```
  - `@OptionSet`: Generates `OptionSet` conformance and static properties from enum cases.

---

## Macro Declarations
- **Definition**: Macros have separate declarations and implementations.
- **Syntax**: `macro` keyword with name, parameters, and roles.
- **Roles**: Define where macros apply and what they generate (e.g., `@freestanding`, `@attached`).
- **Example**:
  ```swift
  @freestanding(expression)
  public macro stringify<T>(_ value: T) -> (T, String) = 
      #externalMacro(module: "MyMacros", type: "StringifyMacro")
  ```
  - Declares `#stringify`, which returns a tuple of the input value and its string representation.
  - `#externalMacro` links to the implementation in `MyMacros` module.
- **Naming**:
  - Freestanding: Lower camel case (e.g., `#stringify`).
  - Attached: Upper camel case (e.g., `@OptionSet`).
- **Visibility**: Always `public` since macros are used across modules.

---

## Macro Expansion
- **Process**: 
  1. Compiler builds an Abstract Syntax Tree (AST) from source code.
  2. Sends macro-related AST parts to the macro implementation.
  3. Replaces macro calls with expanded code.
  4. Continues compilation with the updated AST.
- **Validation**: Ensures input and output are valid Swift syntax and types.
- **Example**:
  ```swift
  let code = #fourCharacterCode("ABCD")
  ```
  - Expands to: `let code = 1145258561 as UInt32`.
  - `#fourCharacterCode` converts a 4-character string to a `UInt32` based on ASCII values.
- **Order**: Outer macros expand before inner ones if nested.

---

## Implementing a Macro
- **Components**:
  - **Implementation**: A type (e.g., struct) that generates the expanded code using SwiftSyntax.
  - **Declaration**: A library exposing the macro as API.
- **Setup**:
  - Use Swift Package Manager: `swift package init --type macro`.
  - Add dependencies: `SwiftSyntaxMacros`, `SwiftCompilerPlugin`.
- **Example**:
  ```swift
  import SwiftSyntax
  import SwiftSyntaxMacros

  public struct StringifyMacro: ExpressionMacro {
      public static func expansion(
          of node: some FreestandingMacroExpansionSyntax,
          in context: some MacroExpansionContext
      ) -> ExprSyntax {
          guard let arg = node.argumentList.first?.expression else {
              fatalError("Missing argument")
          }
          return "(\(arg), \(literal: String(describing: arg)))"
      }
  }

  // In MyMacros.swift
  import SwiftCompilerPlugin

  @main
  struct MyMacros: CompilerPlugin {
      var providingMacros: [Macro.Type] = [StringifyMacro.self]
  }
  ```
  - Usage: `#stringify(42)` expands to `(42, "42")`.
  - **How It Works**: Takes an argument, returns a tuple with the value and its string form.
- **Sandbox**: Runs in a restricted environment (no file/network access) for safety.

---

## Developing and Debugging Macros
- **Testing**: Macros are testable since they transform ASTs deterministically.
- **Tools**: Use `SwiftSyntax` to create input ASTs and check output descriptions.
- **Example**:
  ```swift
  import SwiftSyntax
  import SwiftSyntaxMacros

  let source: SourceFileSyntax = """
      let x = #stringify(42)
  """
  let context = BasicMacroExpansionContext(sourceFiles: [source: .init(moduleName: "Test", fullFilePath: "test.swift")])
  let expanded = source.expand(macros: ["stringify": StringifyMacro.self], in: context)
  let expected = """
      let x = (42, "42")
  """
  assert(expanded.description == expected)
  ```
  - Tests that `#stringify(42)` expands correctly to `(42, "42")`.
- **Debugging**: Check expansion errors as compilation errors; use AST descriptions for verification.

---

### Notes
- **Requirements**: Swift 5.9+ for macro support.
- **Use Cases**: Automate boilerplate (e.g., `@OptionSet`), generate values (e.g., `#stringify`), or issue warnings (e.g., `#warning`).
- **Safety**: Strict validation and sandboxing ensure predictable behavior.