In this page, I am documenting the linux assignment on CoderCo. Here, you will find the commands I used and the purpose of those commands within my Linux file system. 

"uname -a" stands for Unix Namme -all and it displays a complete summary of your system's kernel and hardware information. 

## Task 1


<img width="890" height="297" alt="image" src="https://github.com/user-attachments/assets/8df33d8b-14bb-40eb-97ee-f3332f8d731e" />



## Task 2
mkdir -p allows you to create nested directories. 
mkdir -p project/demo
cp test.txt 
cp test.txt projects/demo/
mv projects/demo/test.txt projects/demo/backup.txt
rm projects/demo/backup.txt


<img width="846" height="422" alt="image" src="https://github.com/user-attachments/assets/79eb4922-db55-4124-aa74-0b4925a5b886" />


### Task 2 Part 2 - Viewing files 
cat /etc/passwd
less /var/log/syslog

less - lets you view content of a file a page at a time 
/var/log - The standard directory where linux stores its files 
/syslog - specific file that contains general system activity messages

tail -f /var/log/auth.log 
/var/log/auth.log
/var/log/auth.log is a crucial Linux system log file, primarily found on Debian-based systems (like Ubuntu), that records security-related events, including successful and failed user logins (SSH, local), sudo command usage, authentication attempts, and system authorization changes, acting as a vital security audit trail for administrators to monitor access and detect unauthorized activity. 

Tail -f shows a live feed of the last logs. 


## Task 3: Permissions and Ownership


<img width="675" height="178" alt="image" src="https://github.com/user-attachments/assets/1bf84932-b236-4613-963c-2be8df285bd7" />


## Task 4 Process management: 







