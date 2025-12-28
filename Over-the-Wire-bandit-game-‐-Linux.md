## Level 1 

ran command as instructed: ssh bandit0@bandit.labs.overthewire.org -p 2220
Password was: bandit0


<img width="828" height="595" alt="image" src="https://github.com/user-attachments/assets/b4b1fd4e-4e6e-46df-bee4-8adbd184bf3e" />



ran the "ls" and the "ls -l" to find out what permission the readme file is under. 
Then I ran "cat readme" and it outputted the password. 


<img width="820" height="404" alt="image" src="https://github.com/user-attachments/assets/b5be4ace-a9a1-42bb-b9f5-3d688dd96b77" />



<img width="758" height="315" alt="image" src="https://github.com/user-attachments/assets/c916ba84-ebd8-4c8b-acd4-d4b75d2f2850" />



## Level 2
ran the "cat ./-" command.

<img width="819" height="73" alt="image" src="https://github.com/user-attachments/assets/24671fda-3f45-4277-8407-0b1531ae57a6" />



## Level 2-3

First ran the ls command.


<img width="309" height="55" alt="image" src="https://github.com/user-attachments/assets/7c430ed5-4f3b-46e9-8a63-22206b0d6d88" />



Seen the file has -- in there so I ran the following command: cat "./--spaces in this filename--". It then outputted the password. 



<img width="569" height="47" alt="image" src="https://github.com/user-attachments/assets/07a1bcc1-238a-40fe-91a8-2b38ed5c66d1" />




## Level 3-4

Ran ls -l and had noticed that "inhere" was a directory. 
ran "cd inhere/" to enter the directory 
ran ls and nothing appeared. 
Referred back to the question and mentioned there was a hidden file so I ran "ls -a"
Then it outputted the hidden file. I ran the command "cat ...Hiding-From-You" which then gave me the password


<img width="552" height="140" alt="image" src="https://github.com/user-attachments/assets/5ab0a9bc-7890-4174-9156-160843737658" />




## Level 4-5


ran "ls" first and seen the bandit server had the directory "inhere". 


I then ran "cd inhere/" to enter the directory. When gaining entry, I ran the ls command which then gave a list of the files within that directory. 
Seem multiple files beginning within "-file0". 
So I then ran "cat ./file0". I seem file07 was human readable so I generated the output of the file using the cat command: 
cat ./-file07



<img width="488" height="491" alt="image" src="https://github.com/user-attachments/assets/c6bc87f4-7d84-4bc4-83cd-d439c66314ea" />



## Level 5-6 


The question in the level was: The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:
* human-readable
* 1033 bytes in size
* not executable


First ran the "ls" command. Then inputted cd inhere/ to enter the directory. 
Ran "ls" again and seen multiple files beginning with "maybehere". 

I then used the "find ." to search for the file based off the requirements. Once I found the file, I ran "cat" to print the outputs of that file. 






<img width="705" height="281" alt="image" src="https://github.com/user-attachments/assets/57f904f6-a582-48a0-8942-9bac2acda5d4" />



## Level 6-7
This is the hint for bandit level 6. 



<img width="756" height="363" alt="image" src="https://github.com/user-attachments/assets/575a1e98-17fd-4260-ae59-5371de620a53" />



To solve Bandit Level 6, I used the find command to search the entire root directory (/) for a specific file that matches three distinct criteria: it is exactly 33 bytes in size (-size 33c), belongs to the group bandit6 (-group bandit6), and is owned by the user bandit7 (-user bandit7). By adding 2>/dev/null to the end of the command, I suppressed all "Permission denied" errors, allowing me to easily spot the correct file path at /var/lib/dpkg/info/bandit7.password. Finally, I used the cat command on that path to read the file and reveal the password for the next level.


<img width="776" height="244" alt="image" src="https://github.com/user-attachments/assets/4c5e246f-1630-4204-a7f2-6449489e34bf" />







## Level 7-8

To solve Bandit Level 7, you use the grep command to search the file data.txt for the word "millionth," which immediately reveals the password located on that same line.



<img width="513" height="125" alt="image" src="https://github.com/user-attachments/assets/be01b1e7-22f7-4555-934f-151dbb7e69ba" />



## Level 8-9

To solve Bandit Level 8, you pipe the contents of data.txt through the sort command and then use uniq -u to filter out all repeated lines, leaving only the single unique line that contains the password.

The uniq command is a bit "lazy"—it only compares a line to the one immediately following it, meaning it only detects duplicate lines if they are right next to each other.


By using sort first, you rearrange the file so that all identical lines are grouped together in a block, which allows uniq -u to successfully identify and remove them all, leaving only the one line that occurs exactly once.



<img width="460" height="128" alt="image" src="https://github.com/user-attachments/assets/635aab3c-7668-4111-a49e-7677ea0c9d71" />



## Level 9-10
To solve Bandit Level 9, you use the strings command to extract human-readable text from the binary file data.txt and pipe it into grep "==" to find the specific line containing the password.



<img width="531" height="180" alt="image" src="https://github.com/user-attachments/assets/4e050c90-522f-47b7-92a0-8b290d5482a8" />



## Level 10-11
To solve Bandit Level 10, you use the base64 -d command to decode the Base64-encoded string stored in data.txt, which prints the plain-text password to the terminal.


<img width="612" height="266" alt="image" src="https://github.com/user-attachments/assets/f0155197-d2da-4cab-86da-62041376d1ea" />



## Level 11-12 
To solve Bandit Level 11, you pipe the contents of data.txt into the tr command to perform a ROT13 Caesar cipher shift, which rotates every character 13 places in the alphabet to reveal the decoded password.


<img width="815" height="153" alt="image" src="https://github.com/user-attachments/assets/43d699c9-ddad-423f-a136-2fe2086ea4b5" />



## Level 12-13

In Bandit Level 12, I begin by creating a workspace in the /tmp directory using mkdir /tmp/level12 because you do not have write permissions in your home directory to perform the complex file extractions required for this level. After copying the original data.txt file into this new folder with the cp command and switching into that directory using cd, it prepared me to start the repetitive process of decompressing the file. This initial setup is vital because the level involves multiple layers of compression (gzip, bzip2, and tar) that require you to rename and modify files frequently.



<img width="472" height="198" alt="image" src="https://github.com/user-attachments/assets/fd2482dd-c0f5-4e2c-865b-854ed7182a96" />


Now that I have copied the "data.txt to a the tmp folder, I can start performing the recursive decompression process. Using file command to identify the compression type of the data and then applying the corresponding tool to unpack it.
I will first use xxd -r to convert the hexdump back into a binary file, then repeatedly rename files with the correct extensions—such as .gz for gzip and .bz2 for bzip2—so that decompression utilities like gzip -d and bzip2 -d can process them. This "Russian Nesting Doll" approach is necessary because the password is buried under multiple layers of different archive formats that must be stripped away one by one.



<img width="827" height="551" alt="image" src="https://github.com/user-attachments/assets/3e26b17d-3d19-485a-b5c5-11fc8233e5c0" />


Continuing the repetitive cycle of identifying and extracting multiple layers of archive files to reach the password. I used the file command to discover that the current data is a POSIX tar archive, prompting you to rename it with a .tar extension and extract it using tar xf.
As I am stripping away these layers, I executed the rm command to delete the intermediate archive files keeping the /tmp/level12 workspace clean as you navigate through several more rounds of tar and bzip2 decompression to eventually find the flat text file containing the password.




<img width="571" height="538" alt="image" src="https://github.com/user-attachments/assets/7d5f3961-5ac8-4f1e-a460-1c2d04564042" />


In this final step of Bandit Level 12, I finally stripped away the last layer of the "compression onion" to reveal the password. After decompressing another POSIX tar archive and identifying the resulting file as gzip compressed data, I renamed it with a .gz extension and ran gzip -d one last time. This yielded a file named data, which the file command confirmed was finally ASCII text; I then used cat data to output the cleartext password for Level 13.




<img width="816" height="377" alt="image" src="https://github.com/user-attachments/assets/5ee1a417-9c29-4819-8ccb-c2edb95ae2ce" />



https://www.youtube.com/watch?v=n4tROT45ipU




## Level 13-14

When I entered bandit level 13, I had ran the "ls" command and seen a file called "sshkey.private" I then entered the "cat" command for it and it outputted a private key. Used the "ls -l" command to check the permissions for it. 



<img width="679" height="667" alt="image" src="https://github.com/user-attachments/assets/889c2089-8984-487b-ad60-4261dfa71cfa" />


I created a file where I can store the private key on the local machine. To create it, I used the echo command, copied and pasted the private key then redirected it to sshkey.private/ As you can see on the next 2 screenshots, I ran ls and cat to confirm the file has been created with the private key stored in there. 



<img width="864" height="200" alt="image" src="https://github.com/user-attachments/assets/12aadbdb-69d2-4b4a-9c8f-01cf432c6307" />



<img width="688" height="614" alt="image" src="https://github.com/user-attachments/assets/38a0f7e7-7fcd-4d3b-9b12-c710cdc3893d" />


I used the private SSH key retrieved in the previous level to log in as the next user. But before I done that, I used the "chmod 400 sshkey.private" to restrict the file's permissions as SSH requires private keys to have strict permissions meaning only the owner can read them. 


It will refuse a key that is "too open" or accessible by others. 

Once I corrected the permissions, I executed the ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220.

The "-i" flag specify's the identity file for authentication instead of a password.


<img width="782" height="157" alt="image" src="https://github.com/user-attachments/assets/2be926fe-3677-4d47-9a25-8cc54faf9333" />




## Level 14-15
To solve Bandit Level 14, you retrieve the current password from /etc/bandit_pass/bandit14 and submit it to the local server on port 30000 using the nc (netcat) command, which returns the password for Level 15.



<img width="586" height="401" alt="image" src="https://github.com/user-attachments/assets/b0b1c0b5-1138-4d50-9907-39e67d85eab2" />




## Level 15-16
To solve Bandit Level 15, you use the openssl s_client command to establish an encrypted SSL connection to the local server on port 30001. Because the server requires SSL/TLS encryption, standard tools like nc (netcat) used in previous levels would fail to communicate. Once the secure handshake is complete and the connection is established, you submit the password for Level 14, which prompts the server to return the password for Level 16.




<img width="844" height="599" alt="image" src="https://github.com/user-attachments/assets/bfa62b75-657d-4908-8c4f-f05e9d734303" />




<img width="451" height="179" alt="image" src="https://github.com/user-attachments/assets/8638cef7-73c7-47f1-901d-9f798da2e515" />



https://www.youtube.com/watch?v=dC-YYMwL6rk



## Level 16-17

To solve Bandit Level 16, you use nmap to scan a range of ports (31000 to 32000) to find which ones are running SSL services, then use openssl s_client to connect to the correct port and submit the current password, which triggers the server to return a private SSH key for Level 17.


<img width="692" height="339" alt="image" src="https://github.com/user-attachments/assets/814f33cd-e248-4cd3-ab93-bb830b39584e" />


You can use nmap -A to perform aggressive service detection on the open ports you discovered, identifying that port 31790 is the correct SSL/TLS service because it specifically prompts you to "enter the correct current password".



<img width="1147" height="684" alt="image" src="https://github.com/user-attachments/assets/40402132-90b3-4071-9e93-b9a93d134e9e" />


You can use the openssl s_client command to establish a secure, encrypted connection to a service running on localhost:31790. The -connect flag specifies the destination host and port, while the -ign_eof (ignore end-of-file) flag is crucial because it keeps the connection open after you send the password, ensuring you stay connected long enough to receive the RSA private key sent back by the server. This command is necessary because the target port was identified in your previous scan as an SSL/TLS service that standard networking tools cannot communicate with directly.



<img width="724" height="54" alt="image" src="https://github.com/user-attachments/assets/cfac31ed-caae-4f82-9272-93c30e98e0a4" />


I entered the password on the current level and it gave me a private key to move onto the next level. 



<img width="667" height="690" alt="image" src="https://github.com/user-attachments/assets/0ee7f32a-445e-4798-b60a-c9cc677f0cb5" />



I created a file in my local machine called "sshkey.private2" then ran it when entering into bandit level 17.


<img width="797" height="209" alt="image" src="https://github.com/user-attachments/assets/4233ee9f-98e4-4280-a4af-c8d6c935d793" />




## Level 17-18

To solve Bandit Level 17, you use the diff command to compare two files, passwords.new and passwords.old, which identifies the only line of text that has been changed between the two versions. The output displays the unique string preceded by a < or > symbol, indicating which file the specific line belongs to, effectively revealing the new password for Level 18.



<img width="555" height="311" alt="image" src="https://github.com/user-attachments/assets/ac040116-e4ae-4499-b944-280e50ed57ba" />



## Level 18-19 

To solve Bandit Level 18, you must bypass a .bashrc file that has been modified to kick you off the server immediately upon login. Instead of attempting a standard interactive session, you append a command—specifically cat readme—directly to your SSH login string. This forces the server to execute that single command and display the contents of the readme file (which contains the password for Level 19) before the login script has a chance to terminate your connection.



<img width="847" height="700" alt="image" src="https://github.com/user-attachments/assets/1288ad9b-0d31-4232-8954-e4c267446096" />



## Level 19-20

To solve Bandit Level 19, you utilize a setuid binary named bandit20-do, which is designed to execute commands with the privileges of the bandit20 user. By running the command ./bandit20-do cat /etc/bandit_pass/bandit20, you essentially "borrow" the permissions of the next level's user to read a protected password file that your current account normally cannot access. This demonstrates a common privilege escalation vector where a misconfigured or specifically designed executable allows a lower-privileged user to perform actions as a higher-privileged one.



<img width="1134" height="390" alt="image" src="https://github.com/user-attachments/assets/17c60e6c-0a5c-447e-9508-de714556e841" />



## Level 20-21

To solve Bandit Level 20, you must establish a connection between two separate terminal sessions to exchange passwords using a provided setuid binary called suconnect. In the first terminal, you use nc -lvp 9999 to set up a listener on port 9999. In the second terminal, you execute ./suconnect 9999, which connects to your listener; once you send the current password for Level 20 through the netcat session, the binary validates it and transmits the password for Level 21 back to the listener.




<img width="1190" height="214" alt="image" src="https://github.com/user-attachments/assets/ec0c4228-8df8-489c-b0fd-07708cec1561" />




<img width="829" height="160" alt="image" src="https://github.com/user-attachments/assets/60284646-f1b7-4bfd-9841-7da7a287922b" />





