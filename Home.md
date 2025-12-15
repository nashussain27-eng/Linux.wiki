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

  
