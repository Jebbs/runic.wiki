#### Arrays

| Syntax | Example | Description |
|---|---|---|
| `<type>[integer] <name>` | `int[10] intArr` | Static Array, a fixed sized array |
| `<type>[] <name>` | `int[] intArr` | Dynamic Array, an array allocated at runtime |

Arrays are contiguous collections of elements. Each element in the array can be
identified by an index. When an array is allocated, either on the stack or on
the heap, each element is assigned its default value.

Internally, the static array and dynamic array implementations looks a lot like this:
```
class<T> StaticArray
{
    T* m_buffer;
    const(size_t) length;
}

class<T> DynamicArray
{
    T* m_buffer;
    size_t length;
    size_t capacity
}
```

That is, an array is a wrapper around a raw pointer that has information about its own length and storage boundaries.

#### Slices
Because of the way dynamic arrays are implemented, they can be used to refer to other arrays, subsets of other arrays, or a chunk of memory referred to by a pointer. A dynamic array created in one of these ways is referred to as a _slice_.

```
int[10] arr = [1,2,3,4,5,6,7,8,9,10];

// refers to the whole of arr (length == 10 and capacity == 0)
int[] s1 = arr;

// refers to elements 2, 3, and 4 of arr (length == 3 and capacity == 0)
int[] s2 = arr[2 .. 5] ;

int* ptr;

// allocate some memory for ptr

// need trusted here because slicing a pointer is potentially unsafe
@trusted
{
    // reference to ptr as a set of elements of type int (length == ptrLength and capacity == 0)
    int[] s3 = ptr[0 .. ptrLength];
}
```

Slices can also be used as function parameters to allow static arrays, dynamic arrays, and existing slices to be passed to the same function.

```
void func(int[] a)
{
    // do something with a
}

void main()
{
    int[10] arr = [1,2,3,4,5,6,7,8,9,10];
    int[] d_arr = new int[5];
    int* ptr;
    // fill d_arr and ptr with elements


    func(arr);   // OK
    func(d_arr); // OK
    func(ptr);   // Error

    func(arr[0 .. 3]);          // OK    
    func(d_arr[1 ..2]);         // OK
    @trusted func(ptr[0 .. 5]); // OK, but potentially unsafe hence the trusted attribute
}
```

#### Associative Arrays

| Syntax | Example | Description |
|---|---|---|
| `<value type>[<key type>] <name>` | `int[string] aa` | A collection of integers that are looked up by a string |

Associative arrays are collections of key/value pairs where a key can be used to
identify a unique value. Internally, these are implemented as a balanced binary search tree for simplicity.

```
int[string] aa;

aa["one"] = 1;

int* ptr1 = aa["one"]; // *ptr1 == 1
int* ptr2 = aa["two"]; // *ptr2 == null
```
