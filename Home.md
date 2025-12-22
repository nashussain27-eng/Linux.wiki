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


## Touch and echo commands - Creating files 

touch is primaily used to create empty files
e.g.   touch myfile.txt 

cat myfile.txt   Prints the contents of myfile.txt 

ls -l   gives details about the timestamp and file permissions. 

echo - display line of text or string that is passed as an argument

echo "Hello World" > myfile.txt 
If the file does not exit, it will be created but if it is created, it will be overwritten over its contents. 

touch command - create empty files and edit their timestamps
echo command - display text and write files 


## "cat" Command 
cat command is one of the most frequently used commands. It reads data from thier files and outputs thier contents.

Can use the "cat" command to combine multiple files to one. 

echo "This is the second file" > myfile2.txt 

cat myfile.txt myfile2.txt > combined.txt 
The command above combines the txt files into the combined.txt 

Ctrl+D will take you back to the terminal. 


## "head" and "tail" command 
Useful for viewing the beginning and end of files 

head multiline.txt         Shows the first 10 lines
head -n 5 multiline.txt    Displays the first 5 lines 
tail multiline.txt         Shows the first 10 lines 
tail -n 3 multiline.txt    Shows the last 3 lines 

head -n 10 | tail -n 5 
This command will print lines 6 to 10 - it can be useful when reading log files or a large file. 


## File management - "cp" command 
cp - copy 
mv - move 
rm - remove 

cp multiline.txt multiline_copy.txt     Creates the duplicate of multiline to multiline_copy     This command does not copy directories 
cp -r   Copy a directory 
mkdir - Make a directory 

ls -l - shows the directories in your file system, anything that begins witha "d". 


<img width="701" height="399" alt="image" src="https://github.com/user-attachments/assets/4fe8e2d6-33e3-48c5-9997-75984f638cb6" />


cp -r : copies directories, the -r represents directories 
cp -r my_directory my_directory_copy 


## File management - "mv" and "rm" commands
mv - move command can be used to move files or rename directories. 
mv multiline_copy.txt multiline_backup.txt    This will rename the directory 
mv multiline_backup.txt my_directory    This copies the text file to the directory. 

Can use the "ls" command to confirm this. Simply run: 
ls my_directory

rm multiline_backup.txt    Deletes the txt file  
rm -r my_directory         Removes the directory 


cp, mv and rm are commonly used commands as they are fundamentally used to manage files. 


## Directories - mkdir, rmdir and rm-r 
mkdir
rmdir
rm -r 
These are also commonly used commands when working with directories. 

Use "ls -l" to verify the directory has been made. 

mkdir -p project/src/components     This will create nested directories. The -p stands for parent. If you ran mkdir on its own, it will not work. 

ls -r project   Lists the directories within project. 

rmdir - remove directory, can only be used to remove empty directories. 
run command: rmdir projects/src/components     Use ls-r to verify this

rm -r : will remove the directory and all of its contents. 
e.g rm -r project 

## Dealing with spaces in folder names
It is important how you manage folders and files with names. 
For example, if you run: mkdir my project  | it will create 2 folders. 

However, if you run: mkdir "My Project" | it will make the directory with spaces. 
mkdir my\project\2 will also make the directories with spaces. 

Same rule applies when changing into a directory with spaces: 
cd "My Project" 
cd My\Project\2 


## Vim Text editor 
Vim is a popular and powerful text editor used for its efficiency and extensive feature set.
 
Run command: vim example.txt
This will first take you into command mode. You will be able to move around the file and perform various operations such as deleting text or hopping lines. 

it is also used to create scripts  
vim example.txt 	takes you into command mode first 

I - Press I key to insert and edit text 

V - Used for selecting text in a visual format 

ESC - Go back in command mode 

:wq - quits and saves 

:wq! - force quit and save 

:q - exits text editor but does not save 

:q - forces quit 

## VIM Navigation 
vim shortcuts in command mode (all commands are stored in etc): 
o	moves to beginning 

star	moves to the end of the line 

w	1 word forward
 
b	1 word backward 

:1	takes you to line 1

:2	takes you to line 2

:3	takes you to line 3

/example	search for specific word
 
n or N for multiple occurences of words.
 
Y	Copy

P	Paste

U	Undo

Ctrl+R	Redo

Practice these command to increase practivity with Vim. 

## Sudo command 
Sudo super user do 
Command that allows a permitted user to execute a command as a super user. Superuser just means root user. It gives yourself elevated privileges to run commands the root user can only do.  

sudo apt-get update	updates packages 

Some vim and etc file requires privileges when editing such as vim /etc/hosts
Some packages will als require permission to update or install package. 

!!then tab to go back previous command 


## The root user +  A very dangerous command
Some points you may need to switch to the root user to perform multiple administrative tasks.
 
sudo su - ideal if you want to run multiple commands that require superuser permissions
super su will put you in the root command which can be very risky when entering commands 

rm rf/ - removes everything including your files in the OS

whoami - Shows which user you are. 

sudo tail /var/log/auth.log

sudo /var/log - shows the last 10 times you have used sudo 


## Users 
sudo useradd newuser  creates a new user 
sudo passwd newuser   sets password for new user

su stands for substitute user 
su -newuser   swaps over to new user 

Use whoami to veriy that you logged into the new user 
Sudo command will not work when you have logged into the newuser 

To add newuser to the sudo group, run command: 
sudo usermod -aG sudo newuser

sudo ls /root   lists the content of the root directory 

To delete a user, run the command: sudo deluser 
sudo deluser newuser sudo   : removes user from sudo group

Managing users and thier priviledges is a crucial part of system administration 

This makes sure only administrative tasks are performed by authorised users. 


## Groups
cat /etc/group - displays all the groups available 
sudo groupadd devops     Creates a new group called devops
sudo usermod -aG devops newuser      Adds newuser to devops. 


The command "groups" will show what group the user is in. 

sudo gpasswd -d newuser devops      This command removes newuser from the devops group.

sudo groupdel devops    Deletes the devops group
run "grep devops /etc/group" to verify the devops group has been deleted.
can run "cat etc/group" too. 
 
grep root /etc/group 
sudo groupadd admin

sudo usermod -aG admin newuser     adds newuser to the admin group 
Can use groups to verify it has been added to the group. 

group management is crucial for controlling user permissions and organising access within your system. 

 -aG= append to group 

devops 	Target Group	Group the user is being added to
newuser Target User 	name of the user whose account is being modified 

command "groups" will show what group the user is in 

sudo gpasswd -d newuser devop	removes newuser from devops group

gpasswd -utility to manage administrative tasks such as adding or removing members 

-d - the option that tells gpasswd t remove a member from the group

newuser - name of the user the account is being removed from 

devops - group from which the user is being removed from

sudo groupdel devops	deletes the devops group from cat /etc/group

grep devops /etc/groups - to verify that devops group has been deleted

grep root /etc/group

grep stands global regular expression print - prints lines where the pattern is found 

root is the search pattern

/etc/group is the target file 

sudo user -aG admin newuser

creates admin group and adds newuser in there



## Introduction to file permissions 
Run "ls -l" gives information about directories wihin your linux file system. 

rwx stands for read, write and execute. 

Read - View the file contents
Write - Modify the file content
Execute - Run the file as a program 

Permissions are assigned to 3 categories: 
User category - owner of the file 
Group category - group of users with similar permissions
Other category - Represents everyone else 

Properly managing file permissions is crucial for maintaining security and order on your system. 


## Binary, Octal and String representation
RWX can be represented in different formats which can be binary, octal and string representation. 

Binary format is basically where permissions use representaions as binary digits. 

Binary is a set of digits that are 0 and 1 that have base. 
Octal - compact representations using numbers 


<img width="1400" height="700" alt="image" src="https://github.com/user-attachments/assets/1cee32f5-b747-4a44-a50b-9e6f1845c6ac" />


1 means you have give it a permission, 0 means that there are no permissions. 

Imaginary numbers are 4:2:1

rwx - user 
rw_ - group 
r_w - others

Read      Write      Execute
  4         2           1
  0         0           0      No permissions


### Octal (Chmod) calculator... Built by CoderCo
There are online tools that can convert permissions for you. It sets the octal notation and the string representations. 

For example;

     7        4        4
   Owner    Group    Public 
    rwx      r_ _     r _ _

Practice the chmod calculator by running the ls -l command. 


## Chmod Command : Symbolic and numeric 
The chmod command allows us to change the permission of a file or directory. 

Symbolic file permissions - Use these letters, rwx to represent the permissions for the users, groups and others. 

chmod allows you to modify the permissions. 

example.txt   rw_rw_r__
We want to give example.txt execute permissions. 
run command: chmod u+x,g+r,o-w example.txt
example.txt is now rwxr_x___

When creating scripts such as; vim set_permissions.sh   
Scripts are basically executable files that can be read as a program. 

The Script:
#!/bin/bash
# Change the permissions of example.txt to be executable by the user 
chmod u-x example.txt 
echo "Permissions changed for example.txt" 

Once the script has been created, run command:
chmod +x set_permissions,sh 
This will give it the executable permission in user, group and others. 

Then run: ./set_permissions.sh

Can also change the command to remove executable by vim in to the file and change it to: 
chmod u-x example.txt 

The #!/bin/bash is non-comment line that appears at very first line of the executable script
The #! are the magic numbers that identify the line as a shebang, 
The /bin/bash	absolute path to the bash shell executable. 

when you execute the .\set_permissions.sh script, the kernel see the shebang line #!/bin/bash
if shebang is not ran on the script file, OS would not know its a shell script and will run it as a standard executable program that will result in an error.
bash executes the commands in the script one by one. 



## Grouping permissions using symbolic operations
Using the equal operator
chmod ug=rw,o=r myfile.txt

## Changing file/dir ownership for users/groups!
There are owners and groups. 

chwon - changes the owner 
chgrp - changes the group

Useful for managing access and modifying who can access files and directories. 

sudo chown newuser example.txt - changes the owner of example.txt 
sudo chgrp admin2 example.txt 

Can run ls -l to verify the owner and group of the file has been changed. 

sudo chown ubuntu:admin2 example.txt


<img width="719" height="489" alt="image" src="https://github.com/user-attachments/assets/83967b07-cc54-4792-9867-02bc41da82bd" />



touch my_directory_copy/hello.txt 
The command touch my_directory_copy/hello.txt is used to create a new, empty file or to update the timestamps of an existing one. 


<img width="673" height="152" alt="image" src="https://github.com/user-attachments/assets/d7e962c8-82c0-49ec-86fd-d8ab322ee519" />


sudo chown -R newuser:admin2 my_directory_copy   -    This command will change the ownership of a directory and everything inside it in one go. 
The most important part of this command is -R which stands for recursive and it tells the command that it is a directory we are changing the permissions for. 

## Introduction to standard streams
Data redirection

Understanding data streams is crucial for handling input and output effectively. 

Standard input - stream that provides input to commands e.g. typing something into your keyboard is past into the running program. 

stdin command is actively being used whenever you type. 
stdout - stream where commands send the output. This is displayed in the terminal screen. 


<img width="266" height="189" alt="image" src="https://github.com/user-attachments/assets/02c1e155-92fe-477d-a648-90a5f1f0f1cf" />



When you run ls to list directory contents, results are shown in the terminal by a standard out. 
run ls - prints it out in your screen on the terminal. 

stdin, stdout and stderr control how input and output are handled in scripts and commands. 


## Standard input, output and error streams
The "cat" command reads input from standard in. 
Ctrl+D will end the input. 
Cat outputs what you have just typed. 

echo "This is a test file" > input.txt 
When you run this command, you'll notice you don't get any output but that is because the contents have been directed to input.txt using the > (append) command. 

cat < input.txt   -   Takes the input from the txt file. 

Standard output is a stream where a program writes its output data e.g: 
echo "This is a test file"    -   Uses the terminal as output

echo "This is a test file" > output.txt
This command directs the standard out to output.txt and this is a process known as redirection. 

echo "this is a test file2" >> output.txt

Standard error (stderr) - The stream where a program writes its error messages by default. Standard error is also the terminal screen. 
If you run the command: 
ls nonexistent
It will show an error message which is printed out on the terminal screen. 

ls nonexistent 2 > error.txt 
ls nonexistent mydirectory copy &> all_output txt
ls nonexistent 2 > /dev/null - command that is discarding the error message from ls. 


/dev/null - a device driver that follows 2 specific rules. Anything you send to /dev/null is immediately discarded. If you try to read from /dev/null, it returns nothing. 


## Environment Variables 
Variables that are set in the environment and affect the behaviour of processes on your system. Manage and customize system effectively. 

They store configurations settings and important system information. Here are a few examples: 
* $PATH - gives the search path for commands
* $EDITOR - gives default file editor 
* $HOME - gives path to home directory
* $HOSTNAME - gives name of the host
* $USER - gives user path for command
* $UID - gives user ID of current user
* $PWD - gives the path of present working directory
* $LANG - gives the defult system language

Can be used for scripts to control behaviours 

$PATH looks for executable files. 

Path - Directories where the system looks for executables
Home - The current user's home directory 
User -The current user's username 
Shell - The shell program in use 

Temporary settings: 
export NAME = value 
export NAME = value
#export JAVA_HOME = /usr/bin/java
echo $JAVA_HOME

Temporarily sets variable.

.zshrc and bashrc file. Bash and Zsh are configuration files located in the home directory. 
Bash is used for configuring the interactive bash shell while Zsh is used for customising the Zsh interactive shell. 

Bash Usage: 
* Setting aliases and environment variables 
* Defining functions
* Configuring the shell prompt 

Zsh Usage: 
* Defining aliases 
* Setting environment variables
* Configuring the prompt

You get to customize your work environment and streamline your workflow. 


## Environment variable in the terminal, dynamic values that effect the way processes behave ona system. 
Used to store information such as user preferences, system paths and configuration settings. 

printenv or env
echo $HOME

export MY_VAR="Hello World"
echo $MY_VAR

To set permanately: 
vim .zshrc 
export MY_VAR="Hello World"
esc + !wq which force saves it. 
Source .zshrc 

echo $MY_VAR - To verify it has been sent. 

To add a new directory to the setup directories: 
export PATH=$PATH:/home/vboxuser

You can create any script in home/vboxuser as a program. 

Environment variables are often using scripts to make them more flexible. 

Create script: 
vim greet.sh 
#!/bin/bash 
# A simple script to greet the user
echo "Hello, $USER! Welcome to $HOSTNAME."

Now we want to give it the executable permission. To run the executable permission: 
* chmod +x greet.sh
* ./greet.sh

greet.sh - because we have added home/vboxuser to the path environment, we can type greet.sh on its own as it recognises it as a program. 

We can also configure it to not include sh. The idea is to change scripts into binary that the linux files understands as we have /home/vboxuser to the path where it looks for binaries.  

## Aliases - The command short-cutter 
Aliases are shortcuts that allow you to create custom commands. Useful for simplifying long commands or commands that you use frequently. 

As a devops engineer, there are multiple commands that you are going to use frequently, it might used for git, docker or kubernetes. 

By using aliases, it simplifies the use of long commmands. 

To view the current aliases, type: alias


<img width="519" height="149" alt="image" src="https://github.com/user-attachments/assets/a5e63d58-12b8-4c3c-8d05-6a3d7d06adb8" />


Creating an example of alias, run command: 
alias hello = 'echo "Hello World"'

To make the alias permanent: 
vim .zshrc
alias Hello = 'echo "Hello World"'
press esc wq! then source .zshrc 
Exit the terminal to refresh the session. 

Aliases can also be used in scripts but you need to enable alias expansion which is usually disabled by default in non-interactive shells. 

My Alias: 
alias l='ls -l'
alias rd='rmdir'


## Linux CLI shortcuts
Saves time and makes workflow smoother

If you run the 'history' command, it will show the history of the commands you have used in the current session. 

Ctrl+D - Reverse searches through commands. You can keep pressing the button untill you've found the command you were looking for. 
Ctrl+J - Insert the command into CMD rather than executing the command. 



 
