## Pointers
A pointer is simply a variable that stores the memory address of another variable. The computer's memory is a sequential store of data, and a pointer points to a specific part of the memory. Our program can use pointers in such a way that the pointers point to a large amount of memory - depending on how much we decide to read from that point on.
![image](https://codeforwin.org/wp-content/uploads/2017/10/pointer-to-pointer.png)
```
int x = 42;
int *p = &x;
```
- x contains the value 42.
- x lives at memory address 1000 (illustrative).
- p contains 1000, so p points to x.

## Visual Diagram
```
                    MEMORY
              ┌─────────────────┐
Address 1000  │       42        │
              └─────────────────┘
                       ▲
                       │
                       │ points to
                       │
              ┌─────────────────┐
Address 2000  │      1000       │
              └─────────────────┘
                    p
```

## Dereferecing
Dereferencing is the operation of accessing or modifying the value stored at the memory address held by a pointer. Dereferencing a pointer is done using the asterisk operator *.

Example:

```c
int x = 10;
int *p = &x;

printf("%d", *p);  // 10
```

Here, `p` stores the address of `x`, and `*p` **dereferences `p`**, meaning it accesses the value stored at that address.

```text
p
│
│ stores address of x
▼
┌───────────┐
│  address  │
└─────┬─────┘
      │
      │ dereference (*p)
      ▼
┌───────────┐
│    10     │  ← value of x
└───────────┘
```

## Pointer arithmetic

Pointer arithmetic is the process of performing arithmetic operations on a pointer to move it between elements of a data structure, typically an array.

```c
int arr[] = {10, 20, 30};
int *p = arr;

p++; or *(p+1)
```

Here, `p++` moves the pointer from `arr[0]` to `arr[1]`.

```text
Before p++:

 p
 ↓
┌────┬────┬────┐
│ 10 │ 20 │ 30 │
└────┴────┴────┘
  0    1    2


After p++:

      p
      ↓
┌────┬────┬────┐
│ 10 │ 20 │ 30 │
└────┴────┴────┘
  0    1    2
```

Common pointer arithmetic operations are:

```c
p + 1
p - 1
p++
p--
```


## Writing Through a Pointer (Indirect Assignment)

Writing through a pointer is the process of modifying the value of a variable indirectly using a pointer.Instead of accessing the variable directly, we use the dereference operator `*` to modify the value stored at the memory address held by the pointer.

Example:

c

```c
int x = 10;
int *p = &x;

*p = 42;

printf("%d", x);  // 42
```

- `x` initially contains the value `10`.
- `p` stores the memory address of `x`.
- `*p` accesses the value stored at that address.
- `*p = 42` modifies the value of `x` through the pointer.
- Now `x` contains `42`.

### Visual Diagram

text

```text
       BEFORE MODIFICATION

              p
              │
              │ stores address of x
              ▼
       ┌─────────────┐
       │     10      │
       └─────────────┘
              x


       AFTER *p = 42

              p
              │
              │ dereference (*p)
              ▼
       ┌─────────────┐
       │     42      │
       └─────────────┘
              x
```


## Function Pointer
A function pointer is a pointer that stores the address of a function, allowing the function to be called indirectly through the pointer. It provides flexibility in invoking functions dynamically. The parenthesis around the pointer_name is necessary, otherwise, it will be treated as a function declaration with the return type of return_type* and name pointer_name.A function pointer must have the same return type and parameter types as the function it points to.Declaring the function pointer with the correct function signature ensures that the function can be called safely through the pointer.

Syntax:
```
function_return_type(*Pointer_name)(function argument list)
```

Example:
```
void (*ptr)() = &hello;
```
- return_type: The type of the value that the function returns.
- parameter_types: The types of the parameters the function takes.
- pointer_name: The name of the function pointer.

Example: 
```
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    // 1. Declaration: return_type (*pointer_name)(param_types)
    int (*fptr)(int, int);

    // 2. Assignment: '&' is optional because a function name decays to its address
    fptr = add; 

    // 3. Calling: Both dereferencing (*fptr) and direct calls (fptr) work
    printf("Result: %d\n", fptr(10, 5)); // Outputs 15
    return 0;
}

```

## Structure Pointer
A structure pointer in C is a pointer variable that stores the memory address of a structure variable. It is used to access and modify the members of a structure using the -> (arrow) operator.

Syntax:
```
struct structure_name *pointer_name;
```
Example:
```
#include <stdio.h>

struct Student {
    int id;
    float marks;
};

int main() {
    struct Student s1 = {101, 85.5};

    struct Student *ptr;

    ptr = &s1;

    printf("ID = %d\n", ptr->id);
    printf("Marks = %.2f\n", ptr->marks);

    return 0;
}
```
