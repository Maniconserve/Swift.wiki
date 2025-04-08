## Basic Usage

You can use print() to show anything—numbers, text, or variables. Here’s a simple example:

```
let name = "Manideep"
print(name)
```
* Output: Manideep (and then it moves to a new line automatically).
* Why a new line? Because print() adds a line break (like pressing "Enter") by default.

## The Parameters: separator and terminator

The print() function has two optional settings—separator and terminator—that control how things are printed. They come with default values, so you don’t always need to mention them.

**Separator:**

* This is what goes between multiple items when you print them together.
* Default value: A single space (" ").
* Example:
```
print("Hello", "Manideep")
```
* Output: Hello Manideep (space between "Hello" and "Manideep" because of the default separator).

Change it:
```
print("Hello", "Manideep", separator: ", ")
```
* Output: **Hello, Manideep** (now a comma and space separate them).

**Terminator:**

* This is what gets added at the end of what you print.
* Default value: A newline ("\n", like hitting "Enter").
* Example:
```
print("Line 1")
print("Line 2")
```
* Output:
```
Line 1
Line 2
```
* Each print() starts on a new line because of the default terminator.

Change it
```
print("Same line", terminator: "")
print(" still here")
```
* Output: **Same line still here** (no line break, so the next print continues on the same line).

# Note
```
let name = "Manideep"

// 1. Using + (concatenation)
print("Hello, " + name)
// Output: Hello, Manideep

// 2. Using , (comma, separate arguments)
print("Hello", name)
// Output: Hello Manideep  (note the space)

// 3. Using \() (string interpolation)
print("Hello, \(name)")
// Output: Hello, Manideep
```
* +: Sticks strings together, no extra space.
* ,: Adds a space between items by default.
* \(): Puts the value right where you want it, no fuss.