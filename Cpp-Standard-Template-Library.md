# C++ Standard Template Library (C++ STL)


STL is my favorite feature of C++.


## 1. `std::vector`

### 1.1. Introduction

Vector is a great alternative for array.
* Similarity: both acts as lists of items
* Difference:
    * the size of the array must be known when it is declared, and
    unchanged throughout the program.
    * when a vector is declared, the specific size is not required;
    it can be changed throughout the program.


### 1.2. `include` directive
```cpp
#include <vector>
```


### 1.3. Declaration
Example of vector declaration:
```cpp
    std::vector<int> vi;             // empty vector of integer
    std::vector<vector<double> > vd; // empty vector of vector of double (2D)
    std::vector<Student> students;   // empty vector of objects of class Student

    std::vector<int> vi2(n);         // vector of integer containing n empty elements
```

### 1.4. Member functions

#### Operator []
Access the element at a position (similar to array).

#### `size`
Return the size of the vector.
*The return type is `unsigned int`. Oftentimes, you want to cast to `int` to
avoid compiler's warning.*

```cpp
    for (int i = 0; i < (int) v.size(); i++) {
        std::cout << "Element number " << i << " is " << v[i] << "\n";
    }
```

#### `push_back` and `emplace_back`
Both `push_back` and `emplace_back` add an element to the end of the vector.
`push_back` has been around with C++ for a long time while `emplace_back`
is a new feature introduced with C++11.

*Reminder: if you forgot to set Code::Blocks setting to C++14, please return to
my previous instruction.*

```cpp
    std::vector<int> v;       // v = {}
    v.push_back(1);           // v = {1}
    v.emplace_back(2);        // v = {1, 2}
```

There is almost no difference between `push_back` and `emplace_back` when we add
elements to a vector of primitive types (`int`, `double`, `char`, etc.).

However, when it comes to vector of class object, there are some differences.

```cpp
class Student() {
    private:
        std::string id;
        std::string name;

    public:
        Student(std::string _id, std::string _name) {
            id   = _id;
            name = _name;
        }
}


int main() {
    std::vector<Student> students;
    students.push_back(Student("12345", "Sherlock Holmes"));  // you need to pass the whole constructor
    students.emplace_back("12345", "Sherlock Holmes");        // you only need to pass the parameters of the constructor
                                                              // emplace_back will call the constructor for you!
    return 0;
}
```

If you are not bothered with how the two are different on the inside, just use
`emplace_back`.

*`push_back` creates an object, then pass its reference to the end of the vector,
while `emplace_back` creates the object directly at the end of the vector.
Therefore, `emplace_back` is faster.*


### 1.5. Range-based loop
Another great feature introduced with C++11 is range-based loop for
`std::vector` and some other containers. Range-based loop makes code much more
readable.

```cpp
int main() {
    std::vector<Student> students;

    for (int i = 0; i < (int) students.size(); i++) {
        std::cout << students[i].name << "\n";
    }

    // The following loop does the same thing
    for (Student& student : students) {
        std::cout << student.name << "\n";
    }
}
```


## 2. `std::algorithm`

### 2.1. `include` directive
```cpp
#include <algorithm>
```


### 2.2. `std::fill`

`std::fill` fills the range `[begin, end)` of an array or a vector with the
same value.

* **Syntax**
```
    fill(ptr_begin, ptr_end);
```
where `ptr_begin` is the pointer to the beginning of the container,
`ptr_end` is the pointer to the end of the container.

*The more accurate terminology to use is not pointer, but iterator*.

* **Example**

```cpp
    int n = 5;
    int x = 3;

    int a[n];
    fill(a, a + n, x); // a = {3, 3, 3, 3, 3}

    vector<int> v(n);
    fill(v.begin(), v.end(), x); // v = {3, 3, 3, 3, 3}
```

### 2.3. `std::sort`

`std::sort` sorts the range `[begin, end)` of an array or a vector in
non-decreasing order.
* **Syntax**
```cpp
    fill(ptr_begin, ptr_end);
```

* **Example**
```cpp
    sort(a, a + n);           // array a
    sort(v.begin(), v.end()); // vector v
```

* To sort in the reverse order:

```cpp
#include <algorithm>  // std::sort
#include <functional> // std::greater

const int N = 10;

int main() {
    int a[N];
    vector<int> v(N);

    sort(a, a + n, greater<int>());
    sort(v.begin(), v.end(), greater<int>());    
    return 0;
}
```

* To sort class objects or struct objects, use operator overloading.

```cpp
#include <algorithm>
#include <vector>

class Student {
    private:
        double gpa;
        double bonus;
    public:
        Student() {}

        Student operator < (const Student& other) {
            if (gpa < other.gpa) {
                return true;
            }
            if (gpa == other.gpa) {
                if (bonus < other.bonus) {
                    return true;
                }
            }
            return false;
        }

        ~Student() {}
};


int main() {
    std::vector<Student> students;

    ...

    std::sort(student.begin(), student.end()); // just use std::sort normally like primitive types here

    return 0;
}
```
