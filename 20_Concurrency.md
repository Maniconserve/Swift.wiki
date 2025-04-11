## Introduction to Concurrency
- **Definition**: Concurrency in Swift combines asynchronous code (suspendable, resumable tasks) and parallel code (multiple tasks running simultaneously).
- **Asynchronous Code**: Executes one task at a time but can pause to allow other operations (e.g., UI updates) while waiting for long-running tasks (e.g., network requests).
- **Parallel Code**: Runs multiple tasks simultaneously, leveraging multi-core processors.
- **Benefits**:
  - Improved responsiveness for short-term tasks while handling long-running operations.
  - Compile-time checks (e.g., actors for safe state access).
- **Challenges**:
  - Increased complexity; concurrency doesn’t guarantee faster or correct code.
  - Debugging can be harder with concurrent code.
- **Thread Model**: Built on threads but abstracted; Swift manages thread allocation, and async functions can yield threads without direct thread interaction.
- **Comparison to Closures**:
  - Traditional closure-based concurrency (e.g., completion handlers) leads to nested, hard-to-read code.
  - Swift’s concurrency model is more readable and structured.

---

## Defining and Calling Asynchronous Functions
- **Async Functions**: Marked with `async`, allowing suspension during execution.
  - Syntax: `func name() async -> Type` or `func name() async throws -> Type`.
- **Await Keyword**: Marks potential suspension points when calling async functions, similar to `try` for throwing functions.
- **Rules**:
  - Only async contexts (async functions, `@main`, or tasks) can call async functions.
  - Suspension is explicit (via `await`), not preemptive.
- **Example**:
  ```swift
  func fetchMessage() async -> String {
      try! await Task.sleep(for: .seconds(1)) // Simulate delay
      return "Hello, World!"
  }

  @main
  struct App {
      static func main() async {
          let message = await fetchMessage()
          print(message) // Prints: Hello, World!
      }
  }
  ```
  - `fetchMessage` simulates a network call, suspending for 1 second.
  - `await` marks the suspension point, allowing other tasks to run.

---

## Asynchronous Sequences
- **Definition**: Async sequences allow iteration over elements that arrive over time, using `for try await`.
- **AsyncSequence Protocol**: Conformance enables types for async iteration, similar to `Sequence` for regular loops.
- **Use Case**: Process streaming data (e.g., file lines, network chunks) one element at a time.
- **Example**:
  ```swift
  struct MessageStream: AsyncSequence {
      typealias Element = String
      struct AsyncIterator: AsyncIteratorProtocol {
          var count = 3
          mutating func next() async -> String? {
              guard count > 0 else { return nil }
              try! await Task.sleep(for: .seconds(1))
              count -= 1
              return "Message \(count)"
          }
      }
      func makeAsyncIterator() -> AsyncIterator { AsyncIterator() }
  }

  @main
  struct App {
      static func main() async throws {
          for try await message in MessageStream() {
              print(message) // Prints: Message 2, Message 1, Message 0
          }
      }
  }
  ```
  - `MessageStream` yields messages asynchronously, simulating a stream.
  - `for try await` suspends at each iteration, waiting for the next element.

---

## Calling Asynchronous Functions in Parallel
- **Sequential Calls**: Using `await` runs async calls one at a time, waiting for each to complete.
- **Parallel Calls**: Using `async let` starts async tasks concurrently, awaiting results later.
- **Key Points**:
  - Use `await` for sequential tasks where results are needed immediately.
  - Use `async let` for parallel tasks where results can be collected later.
  - Both allow other code to run during suspension.
- **Example**:
  ```swift
  func fetchNumber(_ id: Int) async -> Int {
      try! await Task.sleep(for: .seconds(1))
      return id
  }

  @main
  struct App {
      static func main() async {
          async let num1 = fetchNumber(1)
          async let num2 = fetchNumber(2)
          let numbers = await [num1, num2]
          print(numbers) // Prints: [1, 2]
      }
  }
  ```
  - `fetchNumber` simulates fetching numbers in parallel.
  - `async let` starts both fetches concurrently; `await` collects results.

---

## Tasks and Task Groups
- **Tasks**: Units of async work; all async code runs within tasks.
- **Task Groups**: Collections of child tasks with a parent, enabling structured concurrency.
- **Structured Concurrency Benefits**:
  - Ensures waiting for child tasks.
  - Propagates priority and cancellation.
  - Inherits task-local values.
- **Example**:
  ```swift
  func fetchNumber(_ id: Int) async -> Int {
      try! await Task.sleep(for: .seconds(1))
      return id
  }

  @main
  struct App {
      static func main() async {
          let numbers = await withTaskGroup(of: Int.self) { group in
              for id in 1...3 {
                  group.addTask { await fetchNumber(id) }
              }
              var results: [Int] = []
              for await result in group {
                  results.append(result)
              }
              return results
          }
          print(numbers) // Prints: [1, 2, 3] (order not guaranteed)
      }
  }
  ```
  - `withTaskGroup` creates tasks to fetch numbers concurrently.
  - Results are collected in any order as tasks complete.

---

## Task Cancellation
- **Cooperative Cancellation**: Tasks check for cancellation and decide how to respond (e.g., throw `CancellationError`, return `nil`, or partial results).
- **Methods**:
  - `Task.checkCancellation()`: Throws if cancelled.
  - `Task.isCancelled`: Checks cancellation state for custom handling.
  - `addTaskUnlessCancelled`: Prevents starting tasks if cancelled.
- **Example**:
  ```swift
  func fetchNumber(_ id: Int) async -> Int? {
      guard !Task.isCancelled else { return nil }
      try! await Task.sleep(for: .seconds(1))
      return id
  }

  @main
  struct App {
      static func main() async {
          let numbers = await withTaskGroup(of: Int?.self) { group in
              for id in 1...3 {
                  guard group.addTaskUnlessCancelled { await fetchNumber(id) } else { break }
              }
              var results: [Int] = []
              for await result in group {
                  if let num = result { results.append(num) }
              }
              return results
          }
          print(numbers) // Prints: [1, 2, 3] or fewer if cancelled
      }
  }
  ```
  - Tasks check `isCancelled` and return `nil` if cancelled.
  - `addTaskUnlessCancelled` stops adding tasks after cancellation.

---

## Unstructured Concurrency
- **Definition**: Tasks without a parent (unlike task groups), offering flexibility but requiring manual management.
- **Creation**:
  - `Task { ... }`: Runs on current actor.
  - `Task.detached { ... }`: Runs independently.
- **Use Case**: When tasks don’t fit structured hierarchy (e.g., background work).
- **Example**:
  ```swift
  func processData(_ value: Int) async -> Int {
      try! await Task.sleep(for: .seconds(1))
      return value * 2
  }

  @main
  struct App {
      static func main() async {
          let handle = Task {
              await processData(5)
          }
          let result = await handle.value
          print(result) // Prints: 10
      }
  }
  ```
  - `Task` runs `processData` independently; `await handle.value` waits for result.

---

## Actors
- **Definition**: Reference types ensuring only one task accesses mutable state at a time, preventing data races.
- **Syntax**: Defined with `actor` keyword; properties/methods accessed with `await` outside the actor.
- **Benefits**:
  - Safe shared state access.
  - Protects temporary invalid states by limiting concurrent access.
- **Example**:
  ```swift
  actor Counter {
      var value = 0
      func increment() -> Int {
          value += 1
          return value
      }
  }

  @main
  struct App {
      static func main() async {
          let counter = Counter()
          async let first = counter.increment()
          async let second = counter.increment()
          let results = await [first, second]
          print(results) // Prints: [1, 2] (order guaranteed by actor)
      }
  }
  ```
  - `Counter` ensures sequential access to `value`.
  - External calls use `await`; internal methods don’t.

---

## Sendable Types
- **Definition**: Types safe to share across concurrency domains (tasks/actors).
- **Sendable Protocol**: Marks types as shareable; no code requirements but enforces safety.
- **Sendable Types**:
  - Value types with sendable properties (e.g., structs, enums).
  - Immutable types.
  - Types with serialized access (e.g., actors).
- **Non-Sendable**: Mutable classes without synchronization.
- **Example**:
  ```swift
  struct Message: Sendable {
      let text: String
  }

  actor Messenger {
      var messages: [Message] = []
      func add(_ message: Message) {
          messages.append(message)
      }
  }

  @main
  struct App {
      static func main() async {
          let messenger = Messenger()
          let message = Message(text: "Hi!")
          await messenger.add(message)
          print(await messenger.messages) // Prints: [Message(text: "Hi!")]
      }
  }
  ```
  - `Message` is sendable (immutable struct).
  - Safely shared with `Messenger` actor.