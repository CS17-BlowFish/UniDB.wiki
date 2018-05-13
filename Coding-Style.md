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
- [5. Blank Lines](#5-blank-lines)
- [6. `namespace` directives](#6-namespace-directives)
- [7. `if-else`](#7-if-else)
- [8. Loops (`for`, `while`, `do-while`)](#8-loops-for-while-do-while)
- [9. `switch-case`](#9-switch-case)
- [10. Boolean Expressions](#10-boolean-expressions)
- [11. Classes](#11-classes)
    - [11.1. Code Organization](#111-code-organization)
    - [11.2. Struct vs. Class](#112-struct-vs-class)
    - [11.3. Class vs. Namespace](#113-class-vs-namespace)
- [12. Namespaces](#12-namespaces)
    - [12.1. When to use](#121-when-to-use)
    - [12.2. Code Organization](#122-code-organization)
- [13. Constants](#13-constants)
- [14. Header files](#14-header-files)
    - [14.1. `#define` guards](#141-define-guards)
    - [14.2. `.cpp` and `.h`](#142-cpp-and-h)
    - [14.3. Example: `.cpp` and `.h` containing a Namespace](#143-example-cpp-and-h-containing-a-namespace)
    - [14.4. Example: `.cpp` and `.h` containing a Class](#144-example-cpp-and-h-containing-a-class)
- [15. Naming](#15-naming)
    - [15.1. General Rule](#151-general-rule)
    - [15.2. Variables](#152-variables)
    - [15.3. Struct/Class Constructor Parameters](#153-structclass-constructor-parameters)
    - [15.4. Constants](#154-constants)
    - [15.5. Functions](#155-functions)
    - [15.6. Struct and Class](#156-struct-and-class)
    - [15.7. Namespace](#157-namespace)
    - [15.8. Files](#158-files)


--------------------------------------
## 1. Indentation
:+1: 4 spaces for 1 level of indentation.

:-1: Do NOT use TAB.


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
## 5. Blank Lines
* 1 blank line between:
    * logical blocks. (this is optional to make code clearer)
    * list of `#include` for STL libraries and
    list of `#include` for user-defined header files.
    * `private` list and `public` list in a class.
* 2 blank lines between:
    * A list of `#include` and a list of global variables/constants.
    * A list of `#include` and a function.
    * A list of global variables/constants and a function.
    * Two global functions.
    * Two functions of a class/namespace in a `.cpp` file. (not a `.h` file)
```cpp
#include <iostream>
#include <math.h>
#include <vector>      // 1 blank lines after this

#include "iohandler.h" // 2 blank lines after this


int main() {
    int num_elements;
    std::cin >> num_elements;   // blank line after this is optional - to make code clearer

    std::vector<int> elements;  // blank line after this is optional - to make code clearer

    for (int i = 0; i < num_elements; i++) {
        int tmp;
        std::cin >> tmp;
        elements.push_back(tmp);
    }                           // blank line after this is optional - to make code clearer

    for (int i = 0; i < num_elements; i++) {
        std::cout << "Element #" << i << " = " << elements[i] << "\n";
    }                           // blank line after this is optional - to make code clearer

    return 0;
}
```
*See more examples in [part 14](#14-header-files) for correct use of blank lines.*


--------------------------------------
## 6. `namespace` directives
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
## 7. `if-else`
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
## 8. Loops (`for`, `while`, `do-while`)
* Mostly similar to `if-else`.
* For the `do-while` loop, `while` should come right after the closing bracket `}` (on the same line).


--------------------------------------
## 9. `switch-case`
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
## 10. Boolean Expressions
* If one boolean expression is too long, consider breaking it into new lines.


```cpp
if (this_one_thing > this_other_thing
    && a_third_thing == a_fourth_thing
    && yet_another && last_one) {
    ...
}
```


--------------------------------------
## 11. Classes
### 11.1. Code Organization
* Any class should be split into 2 parts:
    * Declaration part in the header `.h` file.
    * Implementation part in the source `.cpp` file.

*See [part 14.4](#144-example-cpp-and-h-containing-a-class) for more info.*


### 11.2. Accessibility
* All class variables should be **private**. If you need to access them outside
the class, use a public function.
* Any function that is not used outside the class should also be **private**.


### 11.3. Constructor and Destructor
* Always declare a constructor and a destructor for each class,
even if they are completely empty, to override the "default constructor"
and "default destructor" of the compiler.
* If you do this, when creating an object, always follow it with a pair of
single brackets.

Example:
```cpp
// class_name.h
class Class_name {
    private:
        ...

    public:
        Class_name();
        ...
        ~Class_name();
}


// class_name.cpp
void Class_name::Class_name() {
}

...

void Class_name::~Class_name() {
}


// main.cpp
int main() {
    Class_name class_object(); // there should always be a pair of
                               // bracket here, even if there is no
                               // parameter needed
    return 0;
}
```


### 11.4. Struct vs. Class
Use a struct only for passive objects that carry data; everything else is a class.


### 11.5. Class vs. Namespace
If you want to group some similar functions, then namespace is more likely to be
the better choice.


--------------------------------------
## 12. Namespaces
### 12.1. When to use
Any public function that is not part of any class should be put in a namespace.
### 12.2. Code Organization
* Any class should be split into 2 parts:
    * Declaration part in the header `.h` file.
    * Implementation part in the source `.cpp` file.

*See [part 14.3](#143-example-cpp-and-h-containing-a-namespace) for more info.*


--------------------------------------
## 13. Constants
* :+1: Declare constants with the keyword `const`.
* :-1: Do NOT use #define to declare constants.
```cpp
const int MAX_NUM_STUDENTS = 1000; // this is GOOD
#define MAX_NUM_STUDENT 1000       // this is NOT GOOD
```


--------------------------------------
## 14. Header files
### 14.1. #define guards
* All header files should have #define guards to prevent multiple inclusion.
Syntax:
```cpp
#ifndef FILENAME_H
#define FILENAME_H
...
#endif // FILENAME_H
```
### 14.2. `.cpp` and `.h`
* Each `.cpp` file must have a corresponding `.h` file (except for the `main.cpp` file).
They should have the same name.
* The `.h` file must be included with `#include` in the corresponding `.cpp` file.

### 14.3. Example: `.cpp` and `.h` containing a Namespace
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


### 14.4. Example: `.cpp` and `.h` containing a Class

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


double Length() const {
    return sqrt(x * x + y * y);
}


Vector2D::~Vector2D() {
}
```


## 15. Naming
### 15.1. General Rule
* Names should be understandable.
* Avoid using abbreviations.
* Only in some special cases, one-letter variables are acceptable:
    * Counters in a loop (`i`, `j`, etc.)
    * Trivial parameters for simple functions `void BubbleSort(int[] a, int n)`
    * Mathematics variables (`x`, `y`, etc.)


### 15.2. Variables
All lowercase, with underscores between words.

```cpp
int num_students;
```


### 15.3. Struct/Class Constructor Parameters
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


### 15.4. Constants
All uppercase, with underscores between words;


```cpp
const double PI = acos(-1);
const int NUM_EMPLOYEES = 200;
```

### 15.5. Functions
Start with a capital letter and have a capital letter for each new word.

```cpp
void AddTableEntry(int[][] table, int entry) {
    ...
}


std::string HashPassword(std::string password) {
    ...
}
```


### 15.6. Struct and Class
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

### 15.7. Namespace
All lowercase.


### 15.8. Files
All lowercase, with underscore between words.

Example: `process_input.cpp`, `student.cpp`, etc.
