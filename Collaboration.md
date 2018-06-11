# Collaboration

## Contents
* [Register for an account](#register-for-an-account)
* [Clone (Download) the repository](#clone--download--the-repository)
* [Create a Code::Blocks project](#create-a-code--blocks-project)
* [Download the scripts](#download-the-scripts)
* [How to use the scripts](#how-to-use-the-scripts)

## Register for an account

* Register for a Github account. **Notify me your account so that I can add you to our organization**.
* On your computer, open the terminal/cmd and type in these commands:
```
git config --global user.name "your Github username"
git config --global user.email "your Github email"
```
**Note that you need to type in exactly your Github username and email.**


## Clone (Download) the repository
You need to clone the repository to your computer by using this command:
```
git clone https://github.com/CS17-BlowFish/UniDB.git
```


## Create a Code::Blocks project
Steps
* Create a new project like I have already shown you **until you see this dialog**:
![](https://i.imgur.com/wkKzvQ7.jpg)
* Click on the "..." button and choose the UniDB folder that you have just cloned.
* In the Project title box, type in `uni-db`.
* If you do correctly, the *Resulting filename* box should show something like this:
```
...\UniDB\uni-db\uni-db.cbp
```
* Click next until finish.
* Choose *Project - Add files*.
* Choose all `.cpp` and `.h` files in the `uni-db` folder (to choose multiple files at once, hold Shift).
* Click OK.


## Download the scripts
*If you're using Mac, use the `.sh` files instead of the `.bat` files.*

* Each member will go to this [link](https://drive.google.com/drive/folders/1iFeGNgz01FG_nlGIUP_kYLUjmPrnJ6He?usp=sharing), and download the two scripts, `commit.bat` and `update.bat`.
(Choose the folder with has your name). Put the two files inside the UniDB folder like this:
```
+-- UniDB
|   +-- uni-db
|   +-- README.md
|   +-- commit.bat
|   +-- update.bat
```


## How to use the scripts
* Run the `update` file **only once right after moving it into the UniDB folder** and never touch it again. (if you want, you can delete it).
* Run the `commit` file *only when* you have done with one function and tested it carefully.

To run the script file:
* On Windows, to run a `.bat` file, you can simply double-click on it. In case it does not work, open the cmd/PowerShell, navigate to the `UniDB` folder
and type in, for example:
```
commit.bat
```
* On Mac, to run a `.sh` file, you need two commands:
```
chmod +x commit.sh
./commit.sh
```
You only need the first command the first time you use the shell script. Next time, you just need to type the second command.