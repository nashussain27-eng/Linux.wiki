Welcome to my Linux learning blog. 

### In this blog, you will find all the commands that I had learnt during the Linux module on CoderCo. 

# Useful commands when navigating through the Linux file system. 
* pwd - prints you current location 
* cd /path - changes the directory e.g. cd /home
* cd .. - goes directory up a level 
* cd ~ - goes back to the home directory

### What is Linux?
Before I go into, firstly I would like to highlight what Linux is. 
Linux is an open source operating system known for its security, flexibility and strong community support. 

It is actually the backbone of many servers that are ran today such as AWS and AZURE. It is cost effective and highly customizable. 

There are also many different versions of Linux called distributions. The popular ones are Ubuntu, Sanos and Debian. Each version is suited towards its strengths and usage. 

## The Terminal 
This is one of the most important tools in Linux. It is a command Line interface that allows you to interact with your OS using commands and scripts. It includes features such as: 
* Organize the file system 
* Install and configure software 
* Perform administrative tasks 
* Gives you direct control of your system

## What are commands: 
Textual instruction that tells the OS what to do and they are directly entered into the terminal. 
Commands a case senesitive so it is important to enter the exact command characters.
They have various options and arguments that can modify thier behaviour. Every command has an instruction manual.  

A shortcut to open the terminal on Ubuntu is Ctrl+Alt+T. Popular commands that are ran in the terminal are: 
* pwd - prints you current location 
* cd /path - changes the directory e.g. cd /home
* cd .. - goes directory up a level 
* cd ~ - goes back to the home directory
* pwd - prints the current working directory 
* mkdir - Make a directory 
* rmdir - remove directory 
* touch - create a file e.g. touch hello.txt 
* rm - remove file
* cat - used to quickly read a file and output its contant to the standard output. 
* mv - Move and rename files 
* cp - command to copy file from the current directory to another directory. 
* locate - use this command to locate a file just like the search command in Linux. 

## Options and arguments (what are options and arguments): 
A command has 3 attributes: 
* The command itself e.g ls
* The options that can be used with the command e.g. ls -a 
* The arguments it can be used with. ls -a. 

# The Manual Page 
A page that tells you how to use a command. 
It gives you the options and arguments for a command 
The description of a command. 

It comes in handy if you've never used a command before. 

Ctrl+L - clears the terminal. 

If you enter "man" by itself, it will prompt for a argument. You can use "man ls" and it will tell you everything about that command. 


"ls -a" will show the hidden directories within your Linux file system. 


<img width="677" height="389" alt="image" src="https://github.com/user-attachments/assets/613d8598-78b8-40ed-aa78-a87e988ba450" />

"man man" is a command that will show you how to use the manual page. 


<img width="830" height="594" alt="image" src="https://github.com/user-attachments/assets/0f6ee790-833e-4ac7-ac16-e4c30ea034bc" />


## My first set of commands: 
cd .. - takes you up 1 directory from your current directory.
ls -a - will give you the hidden directories. 
sudo mkdir .linux - bypasses permissions and create a new directory.
ls - a day to day basis command
mkdir .linux - create hidden directory 

## Echo, Grep, cat and creating files
grep - used to search for specific patterns or content of text within a file
echo - output a string of text you provide 

echo "Hello World" > file.txt       Prints text onto that file
grep "Hello" file.txt 


<img width="436" height="74" alt="image" src="https://github.com/user-attachments/assets/d4e305b1-49dc-4a8a-9b84-27de1b8ec665" />


">"This is an append character 
">>" Adds 2 lines to the txt file. 

echo "Test" >> myfile.txt 


<img width="385" height="121" alt="image" src="https://github.com/user-attachments/assets/9743510d-eb4b-474b-889d-3322b563c77c" />



## Shell, Program and Binaries
Linux commands are just instructions and you are communicating with computer's OS with something called the shell. Shell is a translator that takes our commands and makes the computer do what we want. 

Shell is a special program and a common type of shell is Bash. Just like we have different languages, Linux has different shells in Unix.  

Bash = Born again Shell

echo $SHELL - This will display the path to the user's default login shell in Linux or Unix like operating system. This commands shows what shell you are using. 

Binary is a program that is compiled. Compiled into a format that the computer can execute. 

Shells and commands such as echo and grep are small programs written in a programming language. 


## Programs and Binaries: 
The commands that we write in Linux are small programs written in a programming language that are compiled in a format that the computers can execute. This is called a binary. 

Binary: Compiled versions of programs that the computer can run directly. 

Program: Written by developers to perform specific tasks such as the ls command. 

The shell reads a program by searching or contain directories on the computer which are listed in something called the path environment variable. 

When we run the ls command: $ls - it goes through the process of: 
* Shell interpretation
* Finding the program
* Executing the program

Once shell finds the ls program, it runs it and the ls program then lists the content of the current directory and displays them on the terminal. 

Path environment variable tells the shell where it needs to search for these programs. 

echo $PATH - Displays the current value of the PATH environment variable on Linux. When you run it, you will see a string of directories. 


<img width="807" height="65" alt="image" src="https://github.com/user-attachments/assets/d0f79285-d18c-43aa-aa57-f72c9b201c66" />


The Bin in the directories means binary. This is what happens behind the scenes. It looks for the binary in the path environment variable. You are giving instructions through the shell which helps interact with the computer using files and texts. 


## Introduction to the Shell
The shell is a user interface that provides access to the operating system. Essentially the layer between you and the operating system is what translates your commands into actions. 

User> Shell > Kernel > Hardware

There are variety of different shells that has its own purpose with its own features and capabilities. Here are a few examples: 
* Bash Shell
* Csh/Tsh
* Ksh
* Zsh
* Fish

The shell is very important for scripting and executing commands. 

## Other Shells
echo $SHELL - shows what shell you are using which is the bash shell. Each shell offers unique features that better suit your needs. 

cat /etc/shells - Shows the different shells you have installed and useful for locating the file path of shells. 


<img width="350" height="316" alt="image" src="https://github.com/user-attachments/assets/c41735bb-5d6f-4bcc-8af4-089d10dbb6a7" />


## Installing the Zsh shell 
zsh is one of the most popular shells in linux as it has advanced features which includes powerful autocompletion, spelling correction and extensive customization options. 

You are able to customize the shell you are using. Zsh is used by a lot of developers. 

To install zsh shell, run the command: 
sudo apt-get install zsh 
apt-get    Manages packages we can use to install. 
zsh - The program we want to use. The command is genuinly a binary. 

## Setting ZSH to be a default shell 
To set zsh to be default shell, run the command: 
chsh -s /bin/zsh

Once the command has been ran, you will need to restart the terminal session 

## Debugging - Changing shell to ZSH permanently. 
chsh -s /usr/bin/zsh 
Then reboot the machine. 

To find the path, run: 
cat /etc/shells


# Intro to the Linux File system 
Linux file system is a hierarchical structure starting from the root directory. 

All directories start with a forward slash / 

/ represents the root directory

/home is where the user lives. 
contains personal directories for each user. 

Linux tracks everything as a file including devices and processes. 

## Linux file system directories
Root directory is a top level directory in a linux file system 

cd / - takes you back to the root directory 

"bin" directory - contains binary containable with common commands like "ls, tp, mv, pwd" They are all present within the binary directory. 

boot contains files relating to the booting process including the link kernel. 

dev holds device file (special files) - Special files that represent devices attached to the system like disks and terminals. 

etc directory contains shell scripts and containment files such as cd, bin and cd. 

cd home - home are where the directory of users are present.   
