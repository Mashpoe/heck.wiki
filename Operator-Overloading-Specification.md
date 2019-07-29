Heck aims to have powerful yet simple operator overloading. Binary operator overloads take *only one* argument and unary operator overloads take *no* arguments.

Here's an example to illustrate how this works:

```javascript

class Foo {
    
    a = 0
    b = 0

    function Foo(num a, num b) {
        this.a = a
        this.b = b
    }
    
    function operator+(Foo f) {
        return Foo(a + f.a, b + f.b) // returns new Foo object
    }
}

let f1 = Foo(1, 2)
let f2 = Foo(3, 4)
let f3 = f1 + f2

print(f3.a, f3.b) // 4 6

```

You can also include multiple overloads to target specific types:

```javascript

class Bar {
    
    value = "" // an empty string
    
    function Bar(string value) {
        this.value = value
    }
    
    // operator overloads
    function operator+(Bar b) {
        return value + b.value
    }
    
    function operator+(Foo f) {
        return value + f.a + f.b
    }
    
    // generic overload
    function operator+(gen) {
        return value + gen
    }
    
}

let b1 = Bar("hello")
let b2 = Bar("world")
let f4 = Foo(5, 6)

let b3 = b1 + b2 + f4

print(b3.value) // helloworld11

// calls the generic operator overload
let b4 = b1 + 56 + "baz"

print(b4.value) // hello56baz

```

Operator overloads can also be position sensitive. In the above example, adding a number to a `Bar` object gives the same result no matter what order you put them in:

```javascript

let bar1 = Bar("hunter")

// adding the same values in different orders
let bar2 = bar1 + 2
print(bar2.value) // hunter2

let bar3 = 2 + bar1
print(bar3.value) // hunter2

```

You can override this behavior by defining a position-sensitive overload, e.g. `+operator` instead of `operator+`:

```javascript

class Baz {
    
    let value = ""
    
    function Baz(string value) {
        this.value = value
    }
    
    // operator overloads
    function operator+(num n) {
        return value + n
    }
    
    // overloads num + Baz
    function +operator(num n) {
        return n + value
    }
    
}

let baz1 = Baz("hunter")

// adding the same values in different orders
let baz2 = baz1 + 2
print(baz2) // hunter2

let baz3 = 2 + baz1
print(baz3) // 2hunter

```

