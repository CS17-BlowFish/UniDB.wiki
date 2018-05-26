# Quick Guide to Windows cmd and UNIX Terminal

--------------------------------------


## Content
-------
- [1. Windows cmd](#1-windows-cmd)
    - [1.0. Clear the cmd](#10-clear-the-cmd)
    - [1.1. Show the content of a directory](#11-show-the-content-of-a-directory)
    - [1.2. Change to a directory](#12-change-to-a-directory)
    - [1.3. Create a directory](#13-create-a-directory)
    - [1.4. Delete a file](#14-delete-a-file)
    - [1.5. Delete a directory](#15-delete-a-directory)
- [2. UNIX terminal](#2-unix-terminal)
    - [2.0. Clear the terminal](#20-clear-the-terminal)
    - [2.1. Show the content of a directory](#21-show-the-content-of-a-directory)
    - [2.2. Change to a directory](#22-change-to-a-directory)
    - [2.3. Create a directory](#23-create-a-directory)
    - [2.4. Delete a file](#24-delete-a-file)
    - [2.5. Delete a directory](#25-delete-a-directory)



__*Note*__: ***directory*** *and* ***folder*** *are the same things*.


--------------------------------------
## 1. Windows cmd

### 1.0. Clear the cmd

:heavy_check_mark: **Command**: `cls`


### 1.1. Show the content of a directory

:heavy_check_mark: **Command**: `dir`

This command shows the files/folders with some details.


### 1.2. Change to a directory

:heavy_check_mark: **Command**: `cd`

*Note: if the directory name contains whitespace (which it shouldn't),
you must wrap it inside a pair of double-quotation mark. ("<directory name>")*

**Example**: Given the folder structure below:

```
+-- project
|   +-- README.md
|   +-- file001.txt
+-- folder1
|   +-- file011.txt
|   +-- file012.txt
|   +-- subfolder1
|   |   +-- file111.txt
|   |   +-- file112.txt
+-- folder2
|   +-- file021.txt
|   +-- file022.txt
```

* Suppose you are in the folder `folder1`. To move into the folder `subfolder1`:
```
cd subfolder1
```

* Suppose you are in the folder `folder1`. To move out one level to the folder `project`:
```
cd ..
```

* To move to a different disk (D: for example), you have some options:
    * Most simple way:
```
D:
```
    * More complicated way:
```
cd /d D:
```

* To move to a directory given its full path:
```
cd /d <full path>
```

*Note: if the path contains whitespace,
you must wrap it inside a pair of double-quotation mark. ("<path>")*


### 1.3. Create a directory

:heavy_check_mark: **Command**: `mkdir <directory name>`

This command create a directory inside the current directory.

*Note: if the directory name contains whitespace (which it shouldn't),
you must wrap it inside a pair of double-quotation mark. ("<directory name>")*


### 1.4. Delete a file

:heavy_check_mark: **Command**: `rm <file name>`

*Note: if the file's name contains whitespace,
you must wrap it inside a pair of double-quotation mark. ("<file name>")*


### 1.5. Delete a directory

:heavy_check_mark: **Command**: `rmdir <folder name> /s /q`

*Note: if the directory name contains whitespace,
you must wrap it inside a pair of double-quotation mark. ("<directory name>")*


--------------------------------------
## 2. UNIX terminal

### 2.0. Clear the terminal

:heavy_check_mark: **Command**: `clear`


### 2.1. Show the content of a directory

:heavy_check_mark: **Command**: `ls`

This command only shows the name of the files/folders.

:heavy_check_mark: **Command**: `la`

This command shows the files/folders with more details.


### 2.2. Change to a directory

:heavy_check_mark: **Command**: `cd`

**Example**: Given the folder structure below:

```
+-- project
|   +-- README.md
|   +-- file001.txt
+-- folder1
|   +-- file011.txt
|   +-- file012.txt
|   +-- subfolder1
|   |   +-- file111.txt
|   |   +-- file112.txt
+-- folder2
|   +-- file021.txt
|   +-- file022.txt
```

* Suppose you are in the folder `folder1`. To move into the folder `subfolder1`:
```
cd subfolder1
```

* Suppose  you are in the folder `folder1`. To move out one level to the folder `project`:
```
cd ..
```

* To move to the HOME directory of your computer:
```
cd ~
```


### 2.3. Create a directory

:heavy_check_mark: **Command**: `mkdir <directory name>`

This command create a directory inside the current directory.


### 2.4. Delete a file

:heavy_check_mark: **Command**: `rm <file name>`

*Note: if the file's name contains whitespace,
you must wrap it inside a pair of double-quotation mark. ("<file name>")*


### 2.5. Delete a directory

:heavy_check_mark: **Command**: `rm -rf <folder name>`

*Note: if the directory name contains whitespace,
you must wrap it inside a pair of double-quotation mark. ("<directory name>")*
