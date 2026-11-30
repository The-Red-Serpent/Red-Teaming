# Preprocessor
A preprocessor is a program that processes the C source code before it is passed to the compiler.It handles special instructions called preprocessor directives.

Preprocessor directives always begin with #.They do not end with a semicolon.They are executed before the actual compilation process.

Example:
#include <stdio.h>
#define PI 3.14

## Types of Preprocessor Directives

There are mainly four categories:

1. Macro substitution
2. File inclusion
3. Conditional compilation
4. Miscellaneous directives

## Macro Substitution (#define)
The #define directive is used to define constants and macros.
A. Object-like Macro
It defines a symbolic name for a value.

Syntax:

#define name value

Example:

#include <stdio.h>
#define PI 3.14

int main() {
    float r = 5;
    float area = PI * r * r;

    printf("Area = %f", area);

    return 0;
}

Output:

Area = 78.500000

Here, the preprocessor replaces PI with 3.14.

B. Function-like Macro

It behaves like a function but performs text substitution.

Example:

#include <stdio.h>

#define SQUARE(x) ((x) * (x))

int main() {
    printf("%d", SQUARE(5));
    return 0;
}

Output:

25

Difference:

Object-like Macro	Function-like Macro

Does not take arguments	Takes arguments
#define PI 3.14	#define SQUARE(x) ((x)*(x))
Used for constants	Used for operations

## File Inclusion (#include)
The #include directive is used to include header files in a C program.

There are two types:

A. Angle Brackets < >

Used mainly for standard library header files.

Example:

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

B. Double Quotes " "

Used mainly for user-defined header files.

Example:

#include "myheader.h"

Difference:

< >	" "

Standard header files	User-defined header files
Searches standard include directories	Searches the source file's directory first, then other include directories

## Conditional Compilation
Conditional compilation allows us to compile specific parts of a program depending on certain conditions.

Important directives:

Directive	Purpose

#if	Checks a condition
#ifdef	Checks whether a macro is defined
#ifndef	Checks whether a macro is not defined
#else	Executes alternative code
#elif	Checks another condition
#endif	Ends the conditional block


A. #ifdef

Checks whether a macro is defined.

Example:

#include <stdio.h>

#define AGE 20

int main() {

#ifdef AGE
    printf("AGE is defined");
#endif

    return 0;
}

Output:

AGE is defined

B. #ifndef

Checks whether a macro is not defined.

Example:

#include <stdio.h>

#ifndef PI
#define PI 3.14
#endif

int main() {
    printf("%f", PI);
    return 0;
}

Output:

3.140000

C. #if and #else

Used to check conditions.

Example:

#include <stdio.h>

#define NUM 10

int main() {

#if NUM > 5
    printf("Number is greater than 5");
#else
    printf("Number is smaller than or equal to 5");
#endif

    return 0;
}

Output:

Number is greater than 5

## #undef Directive
The #undef directive is used to undefine an already defined macro.

Example:

#include <stdio.h>

#define VALUE 100

#undef VALUE

int main() {
    printf("Macro undefined");
    return 0;
}

Output:

Macro undefined

After #undef VALUE, the macro VALUE is no longer defined.

## Predefined Macros
C provides some predefined macros that give information about the program.

Macro	Meaning

__DATE__	Current compilation date
__TIME__	Current compilation time
__FILE__	Name of the current source file
__LINE__	Current line number
__STDC__	Indicates standard C conformance when defined


Example:

#include <stdio.h>

int main() {

    printf("Date: %s\n", __DATE__);
    printf("Time: %s\n", __TIME__);
    printf("File: %s\n", __FILE__);
    printf("Line: %d\n", __LINE__);

    return 0;
}


## Compilation Process in C

A C program generally passes through four main stages:

SOURCE CODE
            |
            v
       PREPROCESSOR
            |
            v
     EXPANDED SOURCE CODE
            |
            v
         COMPILER
            |
            v
       ASSEMBLER
            |
            v
          LINKER
            |
            v
      EXECUTABLE FILE

Stage	Function

Preprocessor	Processes directives
Compiler	Converts C code into assembly code
Assembler	Converts assembly into object code
Linker	Combines object files and libraries



## Directive	Use

#include	Includes header files
#define	Defines macros
#undef	Removes macro definition
#ifdef	Checks if macro is defined
#ifndef	Checks if macro is not defined
#if	Checks a condition
#else	Alternative condition
#elif	Additional condition
#endif	Ends conditional compilation
#pragma	Gives compiler-specific instructions
#error	Generates a compilation error


My suggestion: Focus especially on #include, #define, #undef, #ifdef, #ifndef and conditional compilation. Understand their syntax and practise one program for each.

These are the fundamentals you should know before moving to advanced C topics. 😊
