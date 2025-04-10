## Overview
- A **deinitializer** is called immediately before a class instance is deallocated.
- Written using the `deinit` keyword (similar to `init` for initializers).
- Available only for **class types**.

---

## How Deinitialization Works
- **Swift’s Memory Management**: Instances are automatically deallocated when no longer needed, managed via **Automatic Reference Counting (ARC)**.
- **Purpose**: Typically, no manual cleanup is required, but deinitializers are useful for custom resource management (e.g., closing a file).
- **Rules**:
  - Only **one deinitializer** per class is allowed.
  - Takes **no parameters** and is written without parentheses:  
    ```swift
    deinit {
        // Cleanup code
    }
    ```
  - Called **automatically** before deallocation; cannot be invoked manually.
  - **Inheritance**: Superclass deinitializers are inherited and automatically called at the end of a subclass’s deinitializer (even if the subclass doesn’t define one).
  - **Access**: Can access and use all instance properties during deinitialization.

---

## Deinitializers in Action
### Example: Bank and Player Classes
This example demonstrates deinitializers with a simple game involving a `Bank` and `Player`.

#### Bank Class
- **Purpose**: Manages a currency with a max of **10,000 coins**.
- **Implementation**: Uses static properties and methods.
- **Key Features**:
  - `coinsInBank`: Tracks available coins (starts at 10,000).
  - `distribute(coins:)`: Distributes requested coins (or fewer if insufficient), reducing `coinsInBank`.
  - `receive(coins:)`: Adds coins back to `coinsInBank`.
- **Code**:
  ```swift
  class Bank {
      static var coinsInBank = 10_000
      static func distribute(coins numberOfCoinsRequested: Int) -> Int {
          let numberOfCoinsToVend = min(numberOfCoinsRequested, coinsInBank)
          coinsInBank -= numberOfCoinsToVend
          return numberOfCoinsToVend
      }
      static func receive(coins: Int) {
          coinsInBank += coins
      }
  }
  ```

#### Player Class
- **Purpose**: Represents a player with coins in their purse.
- **Key Features**:
  - `coinsInPurse`: Tracks the player’s coins.
  - `init(coins:)`: Requests coins from `Bank` during initialization.
  - `win(coins:)`: Adds coins from `Bank` to the player’s purse.
  - `deinit`: Returns all coins to `Bank` when the player instance is deallocated.
- **Code**:
  ```swift
  class Player {
      var coinsInPurse: Int
      init(coins: Int) {
          coinsInPurse = Bank.distribute(coins: coins)
      }
      func win(coins: Int) {
          coinsInPurse += Bank.distribute(coins: coins)
      }
      deinit {
          Bank.receive(coins: coinsInPurse)
      }
  }
  ```

#### Example Usage
- **Setup**:
  ```swift
  var playerOne: Player? = Player(coins: 100)
  print("A new player has joined the game with \(playerOne!.coinsInPurse) coins")
  // Output: "A new player has joined the game with 100 coins"
  print("There are now \(Bank.coinsInBank) coins left in the bank")
  // Output: "There are now 9900 coins left in the bank"
  ```
- **Winning Coins**:
  ```swift
  playerOne!.win(coins: 2_000)
  print("PlayerOne won 2000 coins & now has \(playerOne!.coinsInPurse) coins")
  // Output: "PlayerOne won 2000 coins & now has 2100 coins"
  print("The bank now only has \(Bank.coinsInBank) coins left")
  // Output: "The bank now only has 7900 coins left"
  ```
- **Deallocation**:
  ```swift
  playerOne = nil
  print("PlayerOne has left the game")
  // Output: "PlayerOne has left the game"
  print("The bank now has \(Bank.coinsInBank) coins")
  // Output: "The bank now has 10000 coins"
  ```
- **Explanation**: When `playerOne` is set to `nil`, its reference is broken, triggering deallocation. The `deinit` method returns the player’s 2,100 coins to the bank, restoring `coinsInBank` to 10,000.