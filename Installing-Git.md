# Installing Git


## 1. Download
Follow this [link](https://git-scm.com/downloads) to the download page.


## 2. Installation on Windows
### 2.1. Install
* First, download and install Notepad++ ([link](https://notepad-plus-plus.org/download/v7.5.6.html)).
Choose "Notepad++ Installer 32-bit x86" or "Notepad++ Installer 64-bit x64" according to
your computer.
* Run the git installer.
* Click "Next" until seeing **Choosing the default editor used by Git**. If it shows "Use Vim ..."
I would recommend changing it to Notepad++ - since Vim is super painful if you are not
familiar with it.
![](https://i.imgur.com/D5Lk9B3.jpg)
* Next, in the **Adjusting your PATH environment** dialog, choose "Use Git from the Windows Command 
![](https://i.imgur.com/lJ94cTr.jpg)
* Click "Next" until the end.


### 2.2. Check if git has been installed properly
* First, after installing git, restart your computer.
* Open up the command prompt and type in the following command:
```
git --version
```

If you get something like `git version 2.17.0...` then git has been installed properly.

If you receive an error, please follow the next part.


### 2.3. Add git to `PATH`
*If git has been installed properly, please ignore this part*.

If you type in `git --version` and there is an error, there is a high chance that git has not been added to `PATH`.

To add git to `PATH`, follow these steps:
* Open up File Explorer and navigate to the folder where `git.exe` was installed. Normally,
the path would look like this:
```
C:\Program Files\Git\cmd
```
* Copy the path.
* Open *Control Panel* :arrow_right: *System* :arrow_right: *Advanced system settings* :arrow_right: *Environment Variables*.
* In the *System Variables* part, choose *Path* and click *Edit*.
![](https://i.imgur.com/f3JtU0l.jpg)
* A new window come up. Click *New* and paste in the path to `git.exe`.
* Click *OK* and you're done.
* Turn off the command prompt (if it is opened) and open it up again. Check if git has been installed properly by testing like mentioned in the previous part.


## 3. Installation on MacOS
:exclamation: *I do not have a Mac machine so I write this according to my experience with Linux.
You can read through the Installation on Windows part to get the general idea of the steps you have to do,
although the way to do them on MacOS is quite different.*
### 3.1. Install
* Install the TextMate text editor if it has not been installed on your machine. ([link](https://macromates.com/)).
* Run the git installer and follow its instruction. 


### 3.2. Check if git has been installed properly
* First, after installing git, restart your computer.
* Open up the command prompt and type in the following command:
```
git --version
```
If you get something like `git version 2.17.0...` then git has been installed properly.
If you receive an error, please follow the next part.


### 3.3. Add git to `PATH`
*If git has been installed properly, please ignore this part*.

If you type in `git --version` and there is an error, there is a high chance that git has not been added to `PATH`.

To add git to path on MacOS:
* Open up the terminal.
* Open the `bash_profile` file by typing into the terminal:
```
mate ~/bash_profile
```
* Paste this line into the `bash_profile` file:
```
export PATH=/usr/local/git/bin:$PATH
```
* Turn off the terminal (if it is opened) and open it up again. Check if git has been installed properly by testing like mentioned in the previous part.


### 4. Installing Github Desktop (optional)
I have no experience with this software. You can use Git and Github without touching it at all.

You can install it if you want though. I heard it provides a very nice GUI for Git. :)