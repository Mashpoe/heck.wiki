Heck aims to have powerful yet simple operator overloading. Binary operator overloads take only *one* argument and unary operator overloads take *no* arguments.

Here's an example to illustrate how this works:

```javascript

class A {
    
    a = 0
    b = 0

    function A(int a, int b) {
        this.a = a
        this.b = b
    }
    
    function operator+(A val) {
        return A(a + val.a, b + val.b) // returns new A object
    }
}

let a1 = A(1, 2)
let a2 = A(3, 4)
let a3 = a1 + a2

print(a3.a, a3.b) // 4 6

```

You can also include multiple overloads to target specific types:

```javascript

class B {
    
    value = "" // an empty string
    
    function B(string value) {
        this.value = value
    }
    
    // operator overloads
    function operator+(B b) {
        return B(value + b.value)
    }
    
    function operator+(A a) {
        return B(value + a.a + a.b)
    }
    
    // generic overload
    function operator+(gen) {
        return B(value + gen)
    }
    
}

let b1 = B("hello")
let b2 = B("world")
let a4 = A(5, 6)

let b3 = b1 + b2 + a4

print(b3.value) // helloworld56

// calls the generic operator overload
let b4 = b1 + 11 + "foo"

print(b4.value) // hello11foo

```

Operator overloads can also be position sensitive. In the above example, adding a number and a `Bar` object gives the same result no matter what order you put them in:

```javascript

let a = Bar("hunter")

// adding the same values in different orders
let b = a + 2
print(b.value) // hunter2

let c = 2 + a
print(c.value) // hunter2

```

You can override this behavior by defining a position-sensitive overload, e.g. `operator:+` of `operator+:` instead of just `operator+`:

```javascript

class C {
    
    let value = ""
    
    function C(string value) {
        this.value = value
    }
    
    // operator overloads
    function operator+(int n) {
        return C(value + n)
    }
    
    // overrides int + C
    function operator:+(int n) {
        return C(n + value)
    }
    
}

let c1 = C("hunter")

// adding the same values in different orders
let c2 = c1 + 2
print(c2.value) // hunter2

let c3 = 2 + c1
print(c3.value) // 2hunter

```
When overloading a binary operator (an operator with two operands), you don't always have support both sides. Using only one position sensitive operator is perfectly fine, but you may get an error if you try to use the operator from the other side depending on the type of operator and the other operand's overloads:

```javascript

class D {
    
    value = 0
    
    function D(int value) {
        this.value = value
    }
    
    function operator:+(int n) {
        return D(value + n)
    }

}

class E {
    
    value = 0
    
    function E(int value) {
        this.value = value
    }
    
    function operator+:(int n) {
        return E(n + value)
    }

}

let d1 = D(0)

let d2 = d1 + 2
let d3 = 2 + d1 // error


let e1 = E(0)

let e2 = e1 + 2 // error
let e3 = 2 + e1

```

The variations of the assignment operator (e.g. `+=`), as well as the `++` and `--` operators, can be overloaded to either modify the left hand operand or to assign a new value to it. If you overload one of these variations with a return type other than `void`, the left hand operand will be assigned to that return value. This is useful for immutable types such as strings. Either way, an expression using one of these variations will always return the left hand operand after it gets modified or assigned, except for the post `++` and `--` operators, in which case the left hand operand is returned before modification when there is no return value.

Here is an example:

```javascript
class M { // mutable object
    
    int count = 0
    function M(int count) {
        this.count = count
    }

    function operator+=(M value) -> void { // explicit return type isn't necessary
        this.count = value.count // modify the actual object
    }
}

class I { // "immutable" type
    
    int count = 0
    function I(int count) {
        this.count = count
    }
    
    function operator+=(I value) -> I { // explicit return type isn't necessary
        return I(this.count + value.count)
    }
    
}

let m1 = M(5)
let m2 = m1 // reference to the same object as m1
let m3 = M(2)
m2 += m3

// both print 7 because the original object was modified
print(m1.count) // 7
print(m2.count) // 7

let i1 = I(5)
let i2 = i1 // reference to the same object as i1
let i3 = I(2)
i2 += i3 // i2 now references a new object

// different values are printed because i2 now references a different object
print(i1.count) // 5
print(i2.count) // 7

```

Here is a list of every operator that can be overloaded:

| Operator | Name                              | Definition             | Position Sensitive |
|----------|-----------------------------------|------------------------|--------------------|
| type()   | type cast                         | `operator type ()`     | no                 |
| ()       | function call                     | `operator () (...)`    | no                 |
| []       | array subscript                   | `operator [] (param)`  | no                 |
| **       | power                             | `operator ** (param)`  | yes                |
| *        | multiplication                    | `operator * (param)`   | yes                |
| /        | division                          | `operator / (param)`   | yes                |
| %        | modulus                           | `operator % (param)`   | yes                |
| +        | addition                          | `operator + (param)`   | yes                |
| -        | subtraction                       | `operator - (param)`   | yes                |
| <<       | left shift                        | `operator << (param)`  | yes                |
| >>       | right shift                       | `operator >> (param)`  | yes                |
| &        | bitwise AND                       | `operator & (param)`   | yes                |
| ^        | bitwise XOR                       | `operator ^ (param)`   | yes                |
| \|       | bitwise OR                        | `operator \| (param)`  | yes                |
| ==       | equality                          | `operator == (param)`  | yes                |
| <        | less than                         | `operator < (param)`   | yes                |
| <=       | less than or equal to             | `operator <= (param)`  | yes                |
| >        | greater than                      | `operator > (param)`   | yes                |
| >=       | greater than or equal to          | `operator >= (param)`  | yes                |
| =        | direct assignment                 | `operator = (param)`   | no                 |
| +=       | assignment by sum                 | `operator += (param)`  | no                 |
| -=       | assignment by difference          | `operator -= (param)`  | no                 |
| *=       | assignment by product             | `operator *= (param)`  | no                 |
| /=       | assignment by quotient            | `operator /= (param)`  | no                 |
| %=       | assignment by remainder           | `operator %= (param)`  | no                 |
| <<=      | assignment by bitwise left shift  | `operator <<= (param)` | no                 |
| >>=      | assignment by bitwise right shift | `operator >>= (param)` | no                 |
| &=       | assignment by bitwise AND         | `operator &= (param)`  | no                 |
| ^=       | assignment by bitwise XOR         | `operator ^= (param)`  | no                 |
| \|=      | assignment by bitwise OR          | `operator \|= (param)` | no                 |

\*Note: (...) denotes optional parameter(s)

\*Note: overloading the type cast operator for boolean conversions (e.g. `operator bool`) will technically overload the `!`, `&&`, `^^`, and `||` operators.