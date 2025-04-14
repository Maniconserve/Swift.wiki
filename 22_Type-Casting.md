Type casting in Swift checks an instance's type or treats it as a different class in its hierarchy using `is` and `as` operators.

## 1. Class Hierarchy
Define a base class and subclasses for type casting.

```swift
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
```

## 2. Checking Type
Use `is` to check an instance's type.

```swift
var movieCount = 0
var songCount = 0

for item in library {
    if item is Movie {
        movieCount += 1
    } else if item is Song {
        songCount += 1
    }
}

print("Library: \(movieCount) movies, \(songCount) songs")
// Prints: Library: 1 movies, 1 songs
```

## 3. Downcasting
Use `as?` (conditional) or `as!` (forced) to cast to a subclass.

```swift
for item in library {
    if let movie = item as? Movie {
        print("Movie: \(movie.name), dir. \(movie.director)")
    } else if let song = item as? Song {
        print("Song: \(song.name), by \(song.artist)")
    }
}
// Prints:
// Movie: Star Wars, dir. George Lucas
// Song: Imagine, by John Lennon
```

## 4. Any and AnyObject
`Any` represents any type; `AnyObject` represents class types.

```swift
var things: [Any] = [42, "Swift", Movie(name: "Inception", director: "Nolan")]

for thing in things {
    switch thing {
    case let someInt as Int:
        print("Int: \(someInt)")
    case let someString as String:
        print("String: \(someString)")
    case let movie as Movie:
        print("Movie: \(movie.name)")
    default:
        print("Other")
    }
}
// Prints:
// Int: 42
// String: Swift
// Movie: Inception
```

## 5. Notes
- Use `as?` for safe casting; `as!` may crash.
- Casting doesn't modify the instance.
- Prefer specific types over `Any` for clarity.