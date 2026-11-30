# File Operations
File handling in C allows us to create, open, read, write, append, and close files. C provides built-in functions through the stdio.h header file.

1. File Pointer
A file pointer is used to access and perform operations on a file.

Syntax:
```
FILE *fp;
```

Here, FILE is a predefined structure, and fp is a file pointer.

2. Opening a File (fopen())

The fopen() function is used to open a file.

Syntax:
```
fp = fopen("filename", "mode");
```

File Opening Modes

Mode	Description

r	Opens a file for reading.
w	Opens a file for writing. Creates a new file or overwrites an existing file.
a	Opens a file for appending data.
r+	Opens a file for both reading and writing.
w+	Opens a file for reading and writing. Overwrites existing content.
a+	Opens a file for reading and appending.
rb	Opens a binary file for reading.
wb	Opens a binary file for writing.


3. Closing a File (fclose())

The fclose() function is used to close an opened file.

Syntax:

```
fclose(fp);
```

4. Writing to a File

C provides different functions to write data into a file.

a) fprintf()

Writes formatted data into a file.

fprintf(fp, "Hello World");

b) fputc()

Writes a single character into a file.

fputc('A', fp);

c) fputs()

Writes a string into a file.

fputs("Hello C Programming", fp);


5. Reading from a File

C provides different functions to read data from a file.

a) fscanf()

Reads formatted data from a file.

fscanf(fp, "%d", &num);

b) fgetc()

Reads a single character from a file.

ch = fgetc(fp);

c) fgets()

Reads a string or a line from a file.

fgets(str, 100, fp);


6. Appending to a File

Appending means adding new data at the end of an existing file without deleting its previous contents.

fp = fopen("data.txt", "a");
fprintf(fp, "New Data");
fclose(fp);


7. Other Important File Functions

Function	Description

fseek()	Moves the file pointer to a specific position.
ftell()	Returns the current position of the file pointer.
rewind()	Moves the file pointer to the beginning.
feof()	Checks whether the end of the file has been reached.
remove()	Deletes a file.
rename()	Renames a file.
fread()	Reads binary data from a file.
fwrite()	Writes binary data into a file.


8. Example Program: Write and Read a File

#include <stdio.h>

int main()
{
    FILE *fp;
    char str[100];

    // Writing into file
    fp = fopen("data.txt", "w");

    if (fp == NULL)
    {
        printf("File cannot be opened");
        return 1;
    }

    fprintf(fp, "Welcome to C Programming");

    fclose(fp);

    // Reading from file
    fp = fopen("data.txt", "r");

    if (fp == NULL)
    {
        printf("File cannot be opened");
        return 1;
    }

    fgets(str, 100, fp);

    printf("File Content: %s", str);

    fclose(fp);

    return 0;
}

Output:
File Content: Welcome to C Programming
