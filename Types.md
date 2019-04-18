# Types

Runic is a statically typed language. It also ensures that each type has a default value when an object is initialized (except in the case of references, which must be initialized to an existing object).

## Primitive Types

Primitive types are those that the language defines. They are the building blocks for other types.

#### Integer Types

Integer types store numerical, non-floating point values. 

| Keyword | Alias | Default Value | Description |
|---|---|---|---|
| `byte` | `int8` | `0` | Signed 8-bit integer |
| `short` | `int16` | `0` | Signed 16-bit integer |
| `int` | `int32` | `0` | Signed 32-bit integer |
| `long` | `int64` | `0` | Signed 64-bit integer |
| `tetra` | `int128` | `0` | Signed 128-bit integer |
| `ubyte` | `uint8` | `0` | Unsigned 8-bit integer |
| `ushort` | `uint16` | `0` | Unsigned 16-bit integer |
| `uint` | `uint32` | `0` | Unsigned 32-bit integer |
| `ulong` | `uint64` | `0` | Unsigned 64-bit integer |
| `utetra` | `uint128` | `0` | Unsigned 128-bit integer |

#### Floating-point Types

Floating-point types store numerical floating-point values. They are defined by
IEEE 754-2008.

| Keyword | Alias | Default Value | Description |
|---|---|---|---|
| `float` | `float32` | `0` | 32-bit IEEE floating-point |
| `double` | `float64` | `0` | 64-bit IEEE floating-point |
| `quad` | `float128` | `0` | 128-bit IEEE floating-point |

#### Character Types

Character types store UTF encoded values.

| Keyword | Alias | Default Value |Description |
|---|---|---|---|
| `char` | `utf8` | `0xFF` | UTF-8 encoded character |
| `wchar` | `utf16` | `0xFFFF` | UTF-16 encoded character |
| `?` | `utf32` | `0x0000FFFF` | UTF-32 encoded character |

#### Boolean Type

Boolean types store `true` or `false`.

| Keyword | Alias | Default Value | Description |
|---|---|---|---|
| `bool` | n/a | `false` | Boolean value type |

## User Defined Types

User defined types are used to create new types according to blueprints
supplied by the user. Their default values are specific to the type base.

| Keyword | Description |
|---|---|
| `enum` | Collection of one or more compile time constants |
| `union` | Collection of one or more types stored at the same memory location |
| `class` | A composition of one or more types in the same object |

## Derived Types

Derived types are those which are derived from existing types. That is, they
cannot exist without the underlying type existing first and are an extention
built on that type.

#### Pointers

| Syntax | Example | Default Value |
|---|---|---|
| `<type>* <name>` | `int* intPtr` | `null` |

Pointers are objects that store the memory address of the type it points to. A
pointer can be dereferenced to access the object pointed to directly, or it can
be indexed much like an array.

Pointer are only allowed in code marked as `trusted` as potentially unsafe
operations can be performed on pointers (e.g., pointer arithmatic, null pointer
dereferencing, etc.).

#### References

| Syntax | Example |
|---|---|
| `<type>& <name>` | `int& intRef` |

Reference types are special varients of pointers in that they are guaranteed to
refer to a valid object. References are rebindable.

Unlike all other types, References do not have a default value they are
initialized to. Instead, they must be initialized by the programmer explicitly
to refer to an existing object using the reference operator `&`:

```
int x;
int& xRef = &x;
```

#### Arrays

| Syntax | Example | Description |
|---|---|---|
| `<type>[integer] <name>` | `int[10] intArr` | Static Array, a fixed sized array |
| `<type>[] <name>` | `int[] intArr` | Dynamic Array, an array allocated at runtime |

Arrays are contiguous collections of elements. Each element in the array can be
identified by an index. When an array is allocated, either on the stack or on
the heap, each element is assigned its default value. 

#### Associative Arrays

| Syntax | Example |
|---|---|
| `<value type>[<key type>] <name>` | `int[string] aa` |

Associative arrays are collections of key/value pairs where a key can be used to
identify a unique value.
