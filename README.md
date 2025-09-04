# Swift Basics Guide

A comprehensive guide covering the fundamentals of Swift programming language for iOS, macOS, watchOS, and tvOS development.

## Table of Contents

- [Introduction](#introduction)
- [Variables and Constants](#variables-and-constants)
- [Data Types](#data-types)
- [Control Flow](#control-flow)
- [Functions](#functions)
- [Classes and Structures](#classes-and-structures)
- [Optionals](#optionals)
- [Collections](#collections)
- [Enumerations](#enumerations)
- [Protocols](#protocols)
- [Extensions](#extensions)
- [Error Handling](#error-handling)
- [Memory Management](#memory-management)
- [Best Practices](#best-practices)

## Introduction

Swift is a powerful and intuitive programming language developed by Apple for iOS, macOS, watchOS, and tvOS development. It's designed to be safe, fast, and expressive.

### Key Features
- **Type Safety**: Swift's type system helps catch errors at compile time
- **Memory Management**: Automatic Reference Counting (ARC) manages memory automatically
- **Modern Syntax**: Clean, readable syntax with modern programming concepts
- **Performance**: Compiled language with performance comparable to C++

## Variables and Constants

### Variables (`var`)
Variables can be changed after they're declared.

```swift
var name = "John"
var age = 25
var isStudent = true

// You can change the value
name = "Jane"
age = 26
```

### Constants (`let`)
Constants cannot be changed after they're declared.

```swift
let pi = 3.14159
let companyName = "Apple Inc."

// This would cause an error:
// pi = 3.14 // Error: Cannot assign to value: 'pi' is a 'let' constant
```

## Data Types

Swift has several built-in data types:

### Basic Types
```swift
// Integers
let integerNumber: Int = 42
let unsignedInt: UInt = 100

// Floating Point Numbers
let floatNumber: Float = 3.14
let doubleNumber: Double = 3.14159265359

// Boolean
let isTrue: Bool = true
let isFalse: Bool = false

// String
let greeting: String = "Hello, World!"
let character: Character = "A"
```

### Type Inference
Swift can automatically infer the type:

```swift
let number = 42        // Swift infers this as Int
let pi = 3.14159       // Swift infers this as Double
let message = "Hello"   // Swift infers this as String
```

## Control Flow

### If Statements
```swift
let temperature = 25

if temperature > 30 {
    print("It's hot!")
} else if temperature > 20 {
    print("It's warm")
} else {
    print("It's cool")
}
```

### Switch Statements
```swift
let grade = "A"

switch grade {
case "A":
    print("Excellent!")
case "B":
    print("Good!")
case "C":
    print("Average")
case "D":
    print("Below Average")
case "F":
    print("Failed")
default:
    print("Invalid Grade")
}
```

### Loops
```swift
// For-in loop
for i in 1...5 {
    print("Number: \(i)")
}

// While loop
var count = 0
while count < 5 {
    print("Count: \(count)")
    count += 1
}

// Repeat-while loop
var counter = 0
repeat {
    print("Counter: \(counter)")
    counter += 1
} while counter < 3
```

## Functions

### Basic Function
```swift
func greet(name: String) -> String {
    return "Hello, \(name)!"
}

let message = greet(name: "Alice")
print(message) // Output: Hello, Alice!
```

### Function with Multiple Parameters
```swift
func add(a: Int, b: Int) -> Int {
    return a + b
}

let sum = add(a: 5, b: 3) // sum = 8
```

### Function with Default Parameters
```swift
func greet(name: String, greeting: String = "Hello") -> String {
    return "\(greeting), \(name)!"
}

let message1 = greet(name: "Bob") // Uses default "Hello"
let message2 = greet(name: "Bob", greeting: "Hi") // Uses custom greeting
```

### Function with External Parameter Names
```swift
func calculateArea(length: Int, width: Int) -> Int {
    return length * width
}

let area = calculateArea(length: 10, width: 5) // area = 50
```

## Classes and Structures

### Class
```swift
class Person {
    var name: String
    var age: Int
    
    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
    
    func introduce() -> String {
        return "Hi, I'm \(name) and I'm \(age) years old."
    }
}

let person = Person(name: "John", age: 30)
print(person.introduce())
```

### Structure
```swift
struct Point {
    var x: Double
    var y: Double
    
    func distance(from other: Point) -> Double {
        let deltaX = x - other.x
        let deltaY = y - other.y
        return sqrt(deltaX * deltaX + deltaY * deltaY)
    }
}

let point1 = Point(x: 0, y: 0)
let point2 = Point(x: 3, y: 4)
let distance = point1.distance(from: point2) // distance = 5.0
```

### Key Differences
- **Classes**: Reference types, support inheritance, can be deinitialized
- **Structures**: Value types, don't support inheritance, copied when assigned

## Optionals

Optionals represent values that might be missing:

```swift
var optionalString: String? = "Hello"
var optionalNumber: Int? = nil

// Optional binding
if let actualString = optionalString {
    print("String has value: \(actualString)")
} else {
    print("String is nil")
}

// Optional chaining
let length = optionalString?.count // length is Int?

// Nil coalescing
let actualLength = optionalString?.count ?? 0 // actualLength is Int
```

### Force Unwrapping (Use with Caution)
```swift
let forcedString = optionalString! // Crashes if nil
```

## Collections

### Arrays
```swift
var numbers = [1, 2, 3, 4, 5]
numbers.append(6)
numbers.insert(0, at: 0)

for number in numbers {
    print(number)
}

// Array with type annotation
var names: [String] = ["Alice", "Bob", "Charlie"]
```

### Dictionaries
```swift
var ages = ["Alice": 25, "Bob": 30, "Charlie": 35]
ages["David"] = 28

for (name, age) in ages {
    print("\(name) is \(age) years old")
}

// Dictionary with type annotation
var scores: [String: Int] = ["Math": 95, "Science": 87]
```

### Sets
```swift
var colors: Set<String> = ["red", "green", "blue"]
colors.insert("yellow")

if colors.contains("red") {
    print("Red is in the set")
}
```

## Enumerations

```swift
enum CompassDirection {
    case north
    case south
    case east
    case west
}

let direction = CompassDirection.north

// Switch with enum
switch direction {
case .north:
    print("Going north")
case .south:
    print("Going south")
case .east:
    print("Going east")
case .west:
    print("Going west")
}

// Enum with associated values
enum Result {
    case success(String)
    case failure(Error)
}

let result = Result.success("Data loaded successfully")
```

## Protocols

Protocols define a blueprint of methods and properties:

```swift
protocol Drawable {
    func draw()
    var area: Double { get }
}

class Circle: Drawable {
    var radius: Double
    
    init(radius: Double) {
        self.radius = radius
    }
    
    func draw() {
        print("Drawing a circle")
    }
    
    var area: Double {
        return Double.pi * radius * radius
    }
}

let circle = Circle(radius: 5.0)
circle.draw()
print("Area: \(circle.area)")
```

## Extensions

Extensions add functionality to existing types:

```swift
extension String {
    func isEmail() -> Bool {
        return self.contains("@") && self.contains(".")
    }
    
    var wordCount: Int {
        return self.components(separatedBy: " ").count
    }
}

let email = "user@example.com"
print(email.isEmail()) // true
print("Hello world".wordCount) // 2
```

## Error Handling

```swift
enum NetworkError: Error {
    case noConnection
    case serverError
    case invalidData
}

func fetchData() throws -> String {
    // Simulate network call
    let hasConnection = true
    let serverWorking = false
    
    if !hasConnection {
        throw NetworkError.noConnection
    }
    
    if !serverWorking {
        throw NetworkError.serverError
    }
    
    return "Data fetched successfully"
}

// Using do-catch
do {
    let data = try fetchData()
    print(data)
} catch NetworkError.noConnection {
    print("No internet connection")
} catch NetworkError.serverError {
    print("Server is down")
} catch {
    print("An error occurred: \(error)")
}
```

## Memory Management

Swift uses Automatic Reference Counting (ARC):

```swift
class Person {
    let name: String
    weak var friend: Person? // Weak reference to avoid retain cycles
    
    init(name: String) {
        self.name = name
    }
    
    deinit {
        print("\(name) is being deinitialized")
    }
}

var person1: Person? = Person(name: "Alice")
var person2: Person? = Person(name: "Bob")

person1?.friend = person2
person2?.friend = person1

person1 = nil // Alice is deinitialized
person2 = nil // Bob is deinitialized
```

## Best Practices

### 1. Use Constants by Default
```swift
// Good
let maximumAttempts = 3
let apiURL = "https://api.example.com"

// Only use var when you need to change the value
var currentAttempt = 0
```

### 2. Use Type Inference
```swift
// Good
let name = "John"
let age = 25

// Avoid explicit types when not needed
let name: String = "John" // Unnecessary
```

### 3. Use Guard Statements
```swift
func processUser(_ user: User?) {
    guard let user = user else {
        print("No user provided")
        return
    }
    
    // user is now safely unwrapped
    print("Processing user: \(user.name)")
}
```

### 4. Use Optionals Safely
```swift
// Good
if let value = optionalValue {
    // Use value safely
}

// Avoid force unwrapping unless absolutely necessary
let value = optionalValue! // Dangerous
```

### 5. Follow Naming Conventions
```swift
// Good
let userName = "john_doe"
let isUserLoggedIn = true
func calculateTotalPrice() -> Double { }

// Avoid
let username = "john_doe" // Should be userName
let userloggedin = true   // Should be isUserLoggedIn
```

## Resources

- [Apple's Swift Documentation](https://docs.swift.org/swift-book/)
- [Swift Playgrounds](https://developer.apple.com/swift-playgrounds/)
- [WWDC Swift Videos](https://developer.apple.com/videos/)
- [Swift.org](https://swift.org/)

## Contributing

Feel free to contribute to this guide by:
- Adding more examples
- Fixing typos
- Suggesting improvements
- Adding new topics

## License

This project is open source and available under the [MIT License](LICENSE).

---

Happy coding in Swift! 🚀