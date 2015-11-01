# Scope referencing rule

The rule of variable scope in TreeSwift is a bit different from Apple's.

It's same in that all scopes are created as a block scope, but the referencing rule in TreeSwift is more restricted and clear.

First of all, all references can point at all declarations in its parent scope.
The order of declaration is set in the structure of scopes.
To realize this feature, TreeSwift inserts some implicit scopes automatically.

## Two scope types

Variable scope in TreeSwift can classify into two types.

### Procedural scope

Block scopes created for main file, flows and functions are classified as a procedural scope.

In this scope, all declarations generates new invisible procedural scope.

```swift
do {
    // Procedural scope of 'do {' began
        // Procedural scope of 'let a = 0' began
    let a = 0
            // Procedural scope of 'class A {' began
    class A {
                // Declarative scope of 'class A {' began
                // Declarative scope of 'class A {' ended
    }
           // Procedural scope of 'class A {' ended
        // Procedural scope of 'let a = 0' ended
    // Procedural scope of 'do {' ended
}
```

These scopes imply an order of declarations.
So you can use only the variable, class or any declared values declared before current line in procedural scope.

```swift
do {
    let a = b // invalid
    let b = 0

    class A {
        let a = B() // invalid
    }
    class B {}
}
```

### Declarative scope

Block scopes created for non-main file, enum, struct, class, protocol, extension are classified as a declarative scope.

In this scope, all declarations are treated as a member of the current scope.
So, references pointing at its members are not restricted in the declaration order.

```swift
class A {
    class B {
        let a = C() // valid
    }
    class C {}
}
```

For the fact that non-main file creates declarative scope, you can use these files like a library.
But in a main file, you should declare the enums, structures or some declarations before the line which refer these.

```swift
// main.swift
class A {
    let a = B() // invalid
}
class B {}
```

This is the biggest difference between Apple's Swift and TreeSwift.
Maybe some users feel like the restriction in main file is somewhat irritating.
But take some time to think about it.
The referencing rule in TreeSwift is simpler than the Apple's.
And as you know, we should not write complex declarations on the main file.