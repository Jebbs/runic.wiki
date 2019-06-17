### Implicit Conversions
__Literal Conversions__

Literals can be implicitly converted to the requested type assuming that there are enough bits to store the value and the literal is compatible with the type.

```
// Signed Integers
short s = 200; // OK
byte b = 200;  // Error
int i = -1;    // OK

// Unsigned Integers
ubyte ub = 200; // OK
ushort us = -1; //Error

float f = 1.1;  // OK
double d = 1.1; // OK
quad q = 1.1;   // OK
long l = 1.1;   // Error
```
__Pointers and References__

References are implicitly convertible to pointers, but the other is not true. Pointers can be converted to references using an explicit cast, but only in code marked `@trusted`.

```
int x = 10;
int& xRef = &x;

int* xPtr1 = xref; // OK
int* xPtr2 = &x;   // Also OK

int y = 20;
int* yPtr = &y;

int& yRef1 = yPtr; // Error

@trusted
{
 int& yRef2 = cast(int&)yPtr; // OK, for the remainder of the scope
}

```

__Booleans and Characters__

In Runic, booleans and character types are not considered numeric types and will not implicitly convert or promote to them. If you want to use a boolean or character as a numeric type, it must be converted using an explicit cast.

```
bool b = true;
int i = cast(int)b; // OK, i == 1

wchar wc = 'a';
short s = cast(short)wc; // OK, s == 97
```

### Integer Promotions

Integer types may be promoted to another integer type to perform an operation.