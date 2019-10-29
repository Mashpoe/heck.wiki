Heck is designed to give the user a lot of control while still having a low bar of entry for beginners, and this is mostly because of its typing system. Any programmer who has experience with a statically-typed language will probably fully understand Heck's typing system very quickly, and programmers who have only used dynamically-typed languages shouldn't have much difficulty either, as the language can almost always deduce types when they aren't specified.

Below are two examples showing equivalent code. The first example has implicit type declarations while the second has explicit type declarations.

Implicit type declarations:
```javascript
function add(a, b) {
    return a + b
}

let num = add(1, 2) // since the function is adding two int arguments, num will be an int
```

Explicit type declarations:
```javascript
function add(int a, int b) -> int {
    return a + b
}

let int num = add(1, 2)
```

# Type Casting

let obj<a> a2 = obj()

Heck also supports something similar to a c-style cast, but it uses angle brackets (e.g. `<type>val`) instead of parentheses (e.g. `(type)val`).

Angle brackets were chosen because they are already associated with type arguments, it makes it easier for the parser (as the parser doesn't necessarily expect a type when it sees an opening parenthesis), and it's easier to read.

Casting may be necessary for the compiler to identify type arguments for callbacks and class types, although these can be deduced most of the time:

Implicit casting:
```javascript
let vector<int> obj = vector() // deduce class type

function useCallback(function<int, int> -> int callback) {
    return callback(1, 2)
}

// generic add function
function add(a, b) {
    return a + b
}

// add will be cast to function<int, int> -> int
let num = useCallback(add) // 3
```
Explicit casting:
```javascript
let obj = <vector<int>>vector()

// useCallback is generic this time
function useCallback(callback) {
    return callback(1, 2)
}

// add is still generic, has to be cast in order to be passed as a callback
function add(a, b) {
    return a + b
}

// note: the return type of add does not have to be specified here because it can be deduced
let num = useCallback(<function<int, int>>add) // 3
```
Unfortunately, the vector in the second example can't just be initialized like `vector<int>()` because calling functions in this manner could be interpreted as a series of less than and greater than expressions. For example, `funcname<classname>(argument)` could be interpreted as the following expression: `(funcname < classname) > (argument)`. The reason other languages can get away with this syntax is because all types must be known ahead of time, meaning you can't use a class without a declaration of some kind.