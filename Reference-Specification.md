References, not to be confused with object references, are mainly used to modify values without direct access, and have a short lifetime. They cannot be stored in variables or passed as arguments, and attempting to do so will just copy the value that the reference is pointing to. Return types are the only way to create references.

Here is an example of how a reference works:

```javascript
class int_arr {
    
    // initialize int array to 0
    int[] arr = int[64]; // array syntax is subject to change

    function operator[](int index) -> int& { // int& is a reference to an int
        return arr[index]; // returns a reference to the specified element
    }
   
}

let arr = int_arr()
arr[32] = 5 // assign to 5 using the reference returned by operator[]
print(arr[32]) // 5
```

The main idea behind a reference is to provide two-way access to a return value as if it were an lvalue. This means that instead of creating `get()` and `set()` methods for example, you could make a single `at()` method return a reference that can be assigned to, added to, or modified with any other operator. The _value_ of the reference could also be assigned to a variable or passed as an argument.

References themselves can't be stored because that wouldn't be memory safe. For example, if you made a structure that resizes its contents to store an arbitrary number of items (e.g. a hashmap or vector), then storing a reference to an item in that structure could point to an invalid region of memory after the structure's contents are resized. Even if the structure was storing object references, this would cause problems because a reference to one of these items would refer to the _object reference_ rather than the object itself, and while the object would remain in the same memory location after the structure's contents are resized, the object reference would not.