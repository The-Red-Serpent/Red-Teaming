# Type Casting
Type casting in C is the process of converting a variable or expression from one data type to another. C handles this in two ways: 
- automatically by the compiler (implicit)
- manually by the programmer (explicit).

## Implicit Type Casting (Automatic / Type Coercion)

- Implicit conversion happens automatically when values of different data types are mixed in an expression or assigned to another type.
- Type Promotion. To prevent data loss during calculations, the compiler automatically converts smaller data types into the largest data type present in the expression (e.g., char → int → long → float → double)

• Example:
```
int x = 10;
float y = x + 2.5; // 'x' becomes 10.0 automatically; y = 12.5
```

## Explicit Type Casting (Manual)
- Explicit conversion is forced manually by placing the target data type in parentheses (type) directly before the variable or expression.
- Preventing Integer Division. Dividing two integers in C discards the remainder. Casting one operand to a floating-point type forces floating-point division
• Example:
```
int a = 5, b = 2;
float res = (float)a / b; // Casts 'a' to 5.0 first; res = 2.5
```

