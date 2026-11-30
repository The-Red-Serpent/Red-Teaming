# Typedef

`typedef` is a keyword in C used to create an alias (another name) for an existing data type.

It makes code shorter, cleaner, and easier to read.

## Syntax


```c
typedef existing_data_type new_name;
```

Example:


```c
typedef unsigned int uint;

uint age = 25;
```

Here, `uint` is an alias for `unsigned int`.

## Typedef with Struct

Without typedef:

```c
struct Point {
    double x;
    double y;
};

struct Point p = {3.0, 4.0};
```

With typedef:

```c
typedef struct Point {
    double x;
    double y;
} Point;

Point p = {3.0, 4.0};
```

Using `typedef`, we can write `Point` instead of `struct Point`.

## Understanding the Syntax

```c
typedef struct Point {
    double x;
    double y;
} Point;
```

- `typedef` – Creates an alias.
- `struct Point` – Defines a structure with the tag `Point`.
- `double x, y` – Structure members.
- Final `Point` – Alias for `struct Point`.

Both `struct Point` and `Point` refer to the same structure type.

## Typedef with Anonymous Struct

We can also define a structure without giving it a tag.

```c
typedef struct {
    int age;
    double salary;
} Employee;

Employee e1 = {25, 50000.0};
```

Here, `Employee` is the alias for the anonymous structure type.

## Typedef with Pointers

`typedef` can also create aliases for pointer types.

```c
typedef int* IntPtr;

int main(void) {
    int x = 10;
    IntPtr p = &x;

    printf("%d", *p);

    return 0;
}
```

Here, `IntPtr` is another name for `int *`.

Note:

```c
IntPtr a, b;
```

Both `a` and `b` are pointers to integers.

## Typedef vs Normal Declaration

| Without typedef | With typedef |
| --- | --- |
| `struct Point p;` | `Point p;` |
| `unsigned int age;` | `uint age;` |
| `int *ptr;` | `IntPtr ptr;` |

