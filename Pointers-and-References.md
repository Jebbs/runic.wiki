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