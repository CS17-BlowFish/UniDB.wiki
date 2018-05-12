# Coding Style
--------------------------------------

The following rules are based on the standard Google C++ style
(with some minor modification).

Contents
--------
- [1. Indentation](#1-indentation)
- [2. Line Length](#2-line-length)
- [3. Operators](#3-operators)
    - [3.1. Spacing](#31-spacing)
    - [3.2. Long operations](#32-long-operations)
- [4. Bracket Placing](#4-bracket-placing)
- [5. `namespace` directives](#5-namespace-directives)
- [6. `if-else`](#6-if-else)
- [7. Loops (`for`, `while`, `do-while`)](#7-loops-for-while-do-while)
- [8. `switch-case`](#8-switch-case)
- [9. Boolean Expressions](#9-boolean-expressions)
- [10. Class](#10-class)
    - [10.1. Code Organization](#101-code-organization)
    - [10.2. Struct vs. Class](#102-struct-vs-class)
    - [10.3. Class vs. Namespace](#103-class-vs-namespace)
- [11. Namespace](#11-namespace)
    - [11.1. When to use](#111-when-to-use)
    - [11.2. Code Organization](#112-code-organization)
- [12. Header files](#12-header-files)
    - [12.1. `#define` guards](#121-define-guards)
    - [12.2. `.cpp` and `.h`](#122-cpp-and-h)
    - [12.3. Example: `.cpp` and `.h` containing a Namespace](#123-example-cpp-and-h-containing-a-namespace)
    - [12.4. Example: `.cpp` and `.h` containing a Class](#124-example-cpp-and-h-containing-a-class)

--------------------------------------
## 1. Indentation
:+1: 4 spaces for 1 level of indentation.

:-1: Do NOT use TAB.

__Clarification__: *What I mean IS NOT "do not press the TAB button to indent". What I really mean IS "set your text editor/IDE to insert 4 spaces each time you press TAB". For proper Code::Blocks setting, check the [Code::Blocks instruction](https://github.com/CS17-BlowFish/UniDB/wiki/Setting-up-&-Using-Code::Blocks-IDE#4-set-4-space-indentation)*.

--------------------------------------
## 2. Line Length
* Each line of code should not be longer than 80 characters (including spaces).
If it is longer, your code is **very likely to be redundant** and
**you should consider rewriting it!**
* If some conditional statements or arithmetic operations are too long, consider breaking them
into new lines. (see the Operators and if-else part)


--------------------------------------
## 3. Operators
### 3.1. Spacing
Each operator must have **one space before** and **one space after** it.

:-1: This is BAD.
```cpp
c=a+b;
x= arr[i+1];
std::cin>>x;
```

:+1: This is GOOD.
```cpp
c = a + b;
x = arr[i + 1];
std::cin >> x;
```

### 3.2. Long operations
If an operation is too long, consider breaking them into new lines.
```cpp
int x = x1 * x2 * x3
      + x2 * x3
      + x4
      + x5 * x6;
```

--------------------------------------
## 4. Bracket Placing
* Put the opening brace last on the line, and put the closing brace first on the line.
```cpp
void ToBinaryString() {
    for (int i = 0; i < 10; i++) {
        ...
    }
}
```
* There should be a space before the opening `{` brace.


--------------------------------------
## 5. `namespace` directives
* :-1: Do NOT use `using namespace std`, since it is a bad practice.
More info about why can be found [here](https://stackoverflow.com/questions/1452721/why-is-using-namespace-std-considered-bad-practice).

```cpp
using namespace std;
...
cin >> x;
```

* :+1: Instead:
```cpp
std::cin >> x;
```


--------------------------------------
## 6. `if-else`
* :-1: Never omit the curly brackets `{}`.
```cpp
    // This is GOOD
    if (n <= 1) {
        return true;
    } else {
        return false;
    }

    // This is BAD
    if (n <= 1) return true;
    else return false;
```

* :+1: `else` should come right after the closing bracket `}` (on the same line).
```cpp
    // This is GOOD
    if (n <= 1) {
        return true;
    } else if (n >= 5) {
        return false;
    }

    // This is NOT GOOD
    if (n <= 1) {
        return true;
    }
    else {
        return false;
    }
```


--------------------------------------
* There should be a space between the condition `(condition)` and the open bracket `{`.
```cpp
    // This is GOOD
    if (n <= 1) {
    }

    // This is BAD
    if (n <= 1){
    }
```


--------------------------------------
## 7. Loops (`for`, `while`, `do-while`)
* Mostly similar to `if-else`.
* For the `do-while` loop, `while` should come right after the closing bracket `}` (on the same line).


--------------------------------------
## 8. `switch-case`
```cpp
    switch (x) {
        case 0: {
            ...
            break;
        }
        case 1: {
            ...
            break;
        }
        ...
        default: {
            break;
        }
    }
```


--------------------------------------
## 9. Boolean Expressions
* If one boolean expression is too long, consider breaking it into new lines.


```cpp
if (this_one_thing > this_other_thing
    && a_third_thing == a_fourth_thing
    && yet_another && last_one) {
    ...
}
```


--------------------------------------
## 10. Class
### 10.1. Code Organization
* Any class should be split into 2 parts:
    * Declaration part in the header `.h` file.
    * Implementation part in the source `.cpp` file.

(See Header files part for more info)


### 10.2. Struct vs. Class
Use a struct only for passive objects that carry data; everything else is a class.


### 10.3. Class vs. Namespace
If you want to group a group of functions, then namespace is more likely to be a better choice.


--------------------------------------
## 11. Namespace
### 11.1. When to use
Any public function that is not part of any class should be put in a namespace.
### 11.2. Code Organization
* Any class should be split into 2 parts:
    * Declaration part in the header `.h` file.
    * Implementation part in the source `.cpp` file.
(See Header files part for more info)


--------------------------------------
## 12. Header files
### 12.1. #define guards
* All header files should have #define guards to prevent multiple inclusion.
Syntax:
```cpp
#ifndef FILENAME_H
#define FILENAME_H
...
#endif // FILENAME_H
```
### 12.2. `.cpp` and `.h`
* Each `.cpp` file must have a corresponding `.h` file (except for the `main.cpp` file).
They should have the same name.
* The `.h` file must be included with `#include` in the corresponding `.cpp` file.

### 12.3. Example: `.cpp` and `.h` containing a Namespace
* If a pair of `.cpp` file contains functions, the corresponding `.h` file
should contains all those function declarations. However, it is better to wrap
all public functions (functions that are not parts of any class) in namespaces.

:hammer: `iohandler.h` file:
```cpp
#ifndef IOHANDLER_H
#define IOHANDLER_H

#include <string>

namespace iohandler {
    void ReadUserInput();
    void ProcessUserInput(std::string user_input);
}

#endif // IOHANDLER_H
```

:hammer: `iohandler.cpp` file:
```cpp
// All standard libraries come first
#include <iostream>
#include <string>
#include <vector>

// Then the other header files in the project
#include "helper.h"
#include "string_manip.h"

// Then the corresponding header file of this file
#include "iohandler.h"

void iohandler::ReadUserInput() {
    ...
}

void iohandler::ProcessUserInput(std::string user_input) {
    ...
}

```


### 12.4. Example: `.cpp` and `.h` containing a Class

:hammer: `vector2d.h` file:
```cpp
#ifndef VECTOR2D_H
#define VECTOR2D_H

class Vector2D {
private:
    double x;
    double y;
public:
    Vector2D(double _x, double _y);
    double GetX() const;
    double GetY() const;
    double Length() const;
    double DotProduct(Vector2D v);
    ~Vector2D();
};

#endif // VECTOR2D_H
```
:hammer: `vector2d.cpp` file:
```cpp
#include <math.h>
#include "vector2d.h"

Vector2D::Vector2D(double _x, double _y) {
    x = _x;
    y = _y;
}

double Vector2D::GetX() const {
    return x;
}

double Vector2D::GetY() const {
    return y;
}

double Vector2D::DotProduct(Vector2D v) {
    return (x * v.GetX() + y * v.GetY());
}

double Length

Vector2D::~Vector2D() {
}
```


## Naming
### General Rule
* Names should be understandable.
* Avoid using abbreviations.
* Only in some special cases, one-letter variables are acceptable:
    * Counters in a loop (`i`, `j`, etc.)
    * Trivial parameters for simple functions `void BubbleSort(int[] a, int n)`
    * Mathematics variables (`x`, `y`, etc.)


### Variables
All lowercase, with underscores between words.
```cpp
int num_students;
```


### Struct/Class Constructor Parameters
The same with normal variables, but having one additional underscore at the start.

```cpp
class Student {
private:
    std::string name;
    int age;
public:
    Student(std::string _name, int _age);
};


Student::Student(std::string _name, int _age) {
    name = _name;
    age  = _age;
}
```


### Constants
All uppercase, with underscores between words;


```cpp
const double PI = acos(-1);
const int NUM_EMPLOYEES = 200;
```

### Functions
Start with a capital letter and have a capital letter for each new word.

```cpp
void AddTableEntry(int[][] table, int entry) {
    ...
}

std::string HashPassword(std::string password) {
    ...
}
```


### Struct and Class
Similar to function naming: Start with a capital letter and have a capital letter for
each new word.

```cpp
class Student {
...
};


struct Vector2D {
...
};
```

### Namespace
All lowercase.


### Files
All lowercase, with underscore between words.

Example: `process_input.cpp`, `student.cpp`, etc.
