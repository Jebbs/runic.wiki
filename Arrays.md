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