# Setting up & Using Code::Blocks IDE
------------------------------

Contents
- [1. Download](#1-download)
- [2. Install](#2-install)
- [3. Set Compiler Flags](#3-set-compiler-flags)
- [4. Set 4-space Indentation](#4-set-4-space-indentation)
- [5. Create a new Project](#5-create-a-new-project)
- [6. Add Files to Project](#6-add-files-to-project)

------------------------------
## 1. Download
* Download: [link](http://www.codeblocks.org/downloads/26)
* Choose `codeblocks-<version>mingw-setup.exe`
(this version comes with MinGW compiler).


------------------------------
## 2. Install
Easy setup: Yes and Accept everything.

After the installation, this dialog should come up. Click OK.

![](https://i.imgur.com/kX1ni0T.png)


------------------------------
## 3. Set Compiler Flags
### Set flag for C++14
`Settings` :arrow_right: `Compiler...` :arrow_right:
Tick the option "Have g++ follow the C++14 ISO C++ language standard `[-std=c++14]`".

__Note__: *If you do not see this option, there is a high chance that your Code::Blocks version is outdated.
In that case, please fully reinstall your Code::Blocks following part 1!*

This option forces the compiler to compile according to the C++14 standard (latest C++ version).

![](https://i.imgur.com/82ShRKs.jpg)
### Set flags for warnings
In the same dialog, scroll down and tick on these options: `[-Wall]` and `[-Wextra]`.

![](https://i.imgur.com/oTt3S7N.jpg)


------------------------------
## 4. Set 4-space Indentation
`Settings` :arrow_right: `Editor...` :arrow_right: `General Setting`

In the Editor setting tab:
* Tick on "TAB indents"
* Set "TAB size in spaces" to 4.

![](https://i.imgur.com/gtZfCel.jpg)


------------------------------
## 5. Create a new Project
* `File` :arrow_right: `New` :arrow_right: `Project...`
* In the "Category" box, choose "Console".
* Choose "Console Application" and click "Go".
* Select Language: C++.
* Set "Project title" and "Folder to create project in".
* Click "Next" for everything else and then click "Finish".


------------------------------
## 6. Add Files to Project
To add a file to the project (either a `.cpp` or a `.h` file), follow these steps:
1. `File` :arrow_right: `New` :arrow_right: `File...`
2. Choose the file you want to create and follow the instructions of the IDE
3. `Project` :arrow_right: `Add Files` :arrow_right: Choose the file that you have
just created and click open.
