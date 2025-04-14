1. Introduction to Type Casting
Type casting allows checking an instance's type or treating it as a different class or subclass within its class hierarchy. Swift uses is and as operators for type casting.

Purpose: Verify instance types or access subclass-specific properties.
Operators: is (type checking), as? (conditional casting), as! (forced casting).
Use Case: Commonly used with class hierarchies or protocol conformance.

Example:
class Animal {
    var name: String
    init(name: String) { self.name = name }
}

class Dog: Animal {
    var breed: String
    init(name: String, breed: String) {
        self.breed = breed
        super.init(name: name)
    }
}

2. Defining a Class Hierarchy
Type casting works with class hierarchies where a base class is extended by subclasses. Each subclass adds unique properties or methods.

Base Class: Defines common properties (e.g., name in MediaItem).
Subclasses: Extend base class with specific attributes (e.g., director in Movie, artist in Song).
Array Storage: Arrays can store mixed subclass instances, inferred as the base class type.

Example:
class MediaItem {
    var name: String
    init(name: String) { self.name = name }
}

class Movie: MediaItem {
    var director: String
    init(name: String, director: String) {
        self.director = director
        super.init(name: name)
    }
}

class Song: MediaItem {
    var artist: String
    init(name: String, artist: String) {
        self.artist = artist
        super.init(name: name)
    }
}

let library: [MediaItem] = [
    Movie(name: "Star Wars", director: "George Lucas"),
    Song(name: "Imagine", artist: "John Lennon")
]

3. Checking Type
Use the is operator to check if an instance belongs to a specific subclass. Returns true if the instance matches the type, false otherwise.

Usage: Commonly used in loops to count or filter instances.
Result: Boolean indicating type match.

Example:
var movieCount = 0
var songCount = 0

for item in library {
    if item is Movie {
        movieCount += 1
    } else if item is Song {
        songCount += 1
    }
}

print("Library has \(movieCount) movies and \(songCount) songs")
// Prints: Library has 1 movies and 1 songs

4. Downcasting
Downcasting converts a base class instance to a subclass type using as? (conditional) or as! (forced).

Conditional Downcast (as?): Returns an optional; nil if casting fails.
Forced Downcast (as!): Assumes success; crashes if casting fails.
Best Practice: Use as? with optional binding for safety.

Example:
for item in library {
    if let movie = item as? Movie {
        print("Movie: \(movie.name), directed by \(movie.director)")
    } else if let song = item as? Song {
        print("Song: \(song.name), by \(song.artist)")
    }
}
// Prints:
// Movie: Star Wars, directed by George Lucas
// Song: Imagine, by John Lennon

5. Type Casting for Any and AnyObject
Swift provides Any (any type, including structs, enums) and AnyObject (any class type) for nonspecific types.

Any: Represents any type, including functions and optionals.
AnyObject: Limited to class instances.
Usage: Use sparingly; prefer specific types for clarity.
Type Checking: Use switch with is and as to identify types.

Example:
var things: [Any] = []
things.append(42)
things.append("Swift")
things.append(Movie(name: "Inception", director: "Christopher Nolan"))

for thing in things {
    switch thing {
    case let someInt as Int:
        print("An integer: \(someInt)")
    case let someString as String:
        print("A string: \(someString)")
    case let movie as Movie:
        print("A movie: \(movie.name)")
    default:
        print("Unknown type")
    }
}
// Prints:
// An integer: 42
// A string: Swift
// A movie: Inception

6. Handling Optionals with Any
Optionals require explicit casting to Any to avoid warnings when stored in an Any array.

Warning: Swift warns if an optional is used where Any is expected.
Solution: Use as Any to cast optionals explicitly.

Example:
let optionalValue: Int? = 7
things.append(optionalValue as Any) // No warning
