## Enum
An enumeration (enum) is a user-defined data type that assigns meaningful names to a set of integer constants.By default, the first enum constant has the value 0, and each subsequent constant is incremented by 1.
Enums improve code readability and maintainability by replacing numeric values with descriptive names. By default, the first constant is assigned 0, and each subsequent constant increments by 1. However, you can manually assign specific integer values to any or all items

Syntax
```
enum enum_name {
    constant1,
    constant2,
    constant3,
    ...
};
```

Example
```
#include <stdio.h>

enum Days {
    MONDAY,       // 0
    TUESDAY,      // 1
    WEDNESDAY,    // 2
    THURSDAY      // 3
};

enum Status {
    SUCCESS = 1,
    FAILURE = 0,
    PENDING = 5
};

int main() {

    enum Days today = WEDNESDAY;
    enum Status result = PENDING;

    printf("Today: %d\n", today);
    printf("Success: %d\n", SUCCESS);
    printf("Failure: %d\n", FAILURE);
    printf("Pending: %d\n", result);

    return 0;
}
```

Output:
```
Today: 2
Success: 1
Failure: 0
Pending: 5
```
