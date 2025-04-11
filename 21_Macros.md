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

<html>
<body>
<h2>🛠 How to Create a Custom Macro</h2>
<h3>📁 Project Structure (after <code inline="">swift package init --type=macro</code>)</h3>
<pre><code>MyMacroPackage/
├── Sources/
│   ├── MyMacroMacros/       ← Macro logic here
│   └── MyMacroPlugin/       ← Macro registration here
└── Tests/
    └── MyMacroTests/        ← Unit tests for macro
</code></pre>
<hr>
<h3>1️⃣ Define Your Macro</h3>
<pre><code class="language-swift">// Sources/MyMacroMacros/LogMacro.swift

import SwiftSyntax
import SwiftSyntaxBuilder
import SwiftSyntaxMacros

public struct LogMacro: ExpressionMacro {
    public static func expansion(
        of node: MacroExpansionExprSyntax,
        in context: some MacroExpansionContext
    ) throws -&gt; ExprSyntax {
        let arg = node.argumentList.first?.expression.description ?? "\"\""
        return "print(\"📍 [\\(#file):\\(#line) \\(#function)] - \\(\(arg))\")"
    }
}
</code></pre>
<hr>
<h3>2️⃣ Register Macro</h3>
<pre><code class="language-swift">// Sources/MyMacroPlugin/MyMacroPlugin.swift

import SwiftCompilerPlugin
import SwiftSyntaxMacros
import MyMacroMacros

@main
struct MyMacroPlugin: CompilerPlugin {
    let providingMacros: [Macro.Type] = [
        LogMacro.self
    ]
}
</code></pre>
<hr>
<h3>3️⃣ Declare Macro for Use</h3>
<p>In the target/app where you want to use it:</p>
<pre><code class="language-swift">@freestanding(expression)
macro log(_ message: String) = #externalMacro(module: "MyMacroMacros", type: "LogMacro")
</code></pre>
<hr>
<h3>4️⃣ Use the Macro</h3>
<pre><code class="language-swift">func greet() {
    #log("Welcome to macros!")
}
</code></pre>
<hr>
<h2>✅ Example Output</h2>
<p>Calling <code inline="">greet()</code> would print:</p>
<pre><code>📍 [main.swift:12 greet()] - Welcome to macros!
</code></pre>
</body>
</html>
Great! Let’s walk through creating a **custom attached macro** in Swift using a **step-by-step guide** with a real example.

---

## 📌 What is an Attached Macro?

An **attached macro** is applied to a Swift declaration (e.g., a struct or class) and can generate:
- New members → `@attached(member)`
- Peer declarations → `@attached(peer)`
- Protocol conformances → `@attached(conformance)`
- Accessors → `@attached(accessor)`

---

## 🎯 Example: `@AutoInit` Macro

We'll create a macro called `@AutoInit` that **automatically adds an initializer** to a struct with properties.

---

## 🧠 Step-by-Step Setup

---

### 🛠 Step 1: Create a macro package

```bash
swift package init --type=macro
```

---

### 📁 Project Structure (after init)

```
MyMacro/
├── Package.swift
├── Sources/
│   ├── MyMacroMacros/
│   │   └── AutoInitMacro.swift  ← our custom macro logic
│   └── MyMacroPlugin/
│       └── MyMacroPlugin.swift  ← plugin registration
└── Tests/
    └── MyMacroTests/
```

---

### ✏️ Step 2: Define the Macro Logic (`AutoInitMacro.swift`)

```swift
import SwiftSyntax
import SwiftSyntaxBuilder
import SwiftSyntaxMacros

public struct AutoInitMacro: MemberMacro {
    public static func expansion(
        of node: AttributeSyntax,
        providingMembersOf declaration: some DeclGroupSyntax,
        in context: some MacroExpansionContext
    ) throws -> [DeclSyntax] {
        guard let structDecl = declaration.as(StructDeclSyntax.self) else {
            return []
        }

        let properties = structDecl.memberBlock.members
            .compactMap { $0.decl.as(VariableDeclSyntax.self) }
            .filter { $0.bindings.first?.accessor == nil }

        let params = properties.compactMap { prop in
            guard let name = prop.bindings.first?.pattern.as(IdentifierPatternSyntax.self)?.identifier.text,
                  let type = prop.bindings.first?.typeAnnotation?.type.description else { return nil }
            return "\(name): \(type)"
        }.joined(separator: ", ")

        let assignments = properties.compactMap { prop in
            guard let name = prop.bindings.first?.pattern.as(IdentifierPatternSyntax.self)?.identifier.text else { return nil }
            return "self.\(name) = \(name)"
        }.joined(separator: "\n    ")

        let initDecl = """
        init(\(params)) {
            \(assignments)
        }
        """

        return [DeclSyntax(stringLiteral: initDecl)]
    }
}
```

---

### 🧩 Step 3: Register the Macro (`MyMacroPlugin.swift`)

```swift
import SwiftCompilerPlugin
import SwiftSyntaxMacros
import MyMacroMacros

@main
struct MyMacroPlugin: CompilerPlugin {
    let providingMacros: [Macro.Type] = [
        AutoInitMacro.self
    ]
}
```

---

### 📦 Step 4: Update `Package.swift`

Make sure it includes:

```swift
.target(
    name: "MyMacroMacros",
    dependencies: [
        .product(name: "SwiftSyntaxMacros", package: "swift-syntax"),
        .product(name: "SwiftSyntaxBuilder", package: "swift-syntax"),
    ]
),
.target(
    name: "MyMacroPlugin",
    dependencies: [
        "MyMacroMacros",
        .product(name: "SwiftCompilerPlugin", package: "swift-syntax")
    ]
)
```

Also add `swift-syntax` as a dependency in `dependencies`.

---

### 💬 Step 5: Declare the macro for use in another module

In your app or test project:

```swift
@attached(member)
macro AutoInit() = #externalMacro(module: "MyMacroMacros", type: "AutoInitMacro")
```

---

### ✅ Step 6: Use the macro

```swift
@AutoInit
struct Person {
    var name: String
    var age: Int
}
```

This will expand into:

```swift
struct Person {
    var name: String
    var age: Int

    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
}
```