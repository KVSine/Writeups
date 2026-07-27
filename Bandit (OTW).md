### **Level0**
The password for the next level is stored in a file called readme located in the home directory. 
```bash
ls
cat readme
password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

switch user: exec su - new_username
open new seesion (Switch Temporarily): su - new_username
### **Level1**
password was in a file name -
```bash
cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```
### **Level2**
```bash
cat ./--spaces\ in\ this\ filename--
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```
### **Level3**
```console
cat ...Hiding-From-You
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```
### **Lavel4**
Password for the next level is stored in the only human-readable file in the **inhere** directory
```console
file ./-file0*
./-file00: data
./-file01: data
./-file02: OpenPGP Secret Key
./-file03: data
./-file04: data
./-file05: data
./-file06: Non-ISO extended-ASCII text, with NEL line terminators
./-file07: ASCII text
./-file08: data
./-file09: data
bandit4@bandit:~/inhere$ cat ./-file07
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```
### **Level5**
inhere directory and has all of the following properties:
human-readable
1033 bytes in size
not executable

but all of them are directories
file maybehere*
maybehere00: directory
maybehere01: directory
maybehere02: directory
maybehere03: directory
maybehere04: directory
maybehere05: directory
maybehere06: directory
maybehere07: directory
maybehere08: directory
maybehere09: directory
maybehere10: directory
maybehere11: directory
maybehere12: directory
maybehere13: directory
maybehere14: directory
maybehere15: directory
maybehere16: directory
maybehere17: directory
maybehere18: directory
maybehere19: directory

```console
find . -type f -size 1033c
./maybehere07/.file2
bandit5@bandit:~/inhere/maybehere07$ cat .file2
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```
[![[bandit5_sol.png|407]]](http://david-varghese.medium.com/overthewire-bandit-level-5-level-6-aa853b431c1d)
### **Level6**
somewhere on the server and has all of the following properties:

owned by user bandit7
owned by group bandit6
33 bytes in size

find . -size 33c -exec ls -l {} + | grep "bandit6"
 had to cd ../../ before finding

```bash 
-rw-r----- 1 bandit7     bandit6     33 Jun 24 14:59 ./var/lib/dpkg/info/bandit7.password
```

```bash
cat ./var/lib/dpkg/info/bandit7.password
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
```
### **Level7**
password for the next level is stored in the file data.txt next to the word millionth
```bash
bandit7@bandit:~$ cat data.txt | grep "millionth"
millionth       VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```
### **Level8**
```bash
sort data.txt | uniq -u
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```
![[bandit8_solex.png|399]]
### **Level9**
```bash 
strings data.txt | grep " == "
========== the
p+
========== password
Y========== is
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
```
### **Level10**
```bash 
cat data.txt | base64 -d
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```
### **Level11**

All lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions (ROT13)
tr - translate or delete characters
tr 'A-Za-z' 'N-ZA-Mn-za-m': The translate command (tr) maps character sets one-to-one.
 ![[bandit11_tr.png]]
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```
### **Level12**
The password for the next level is stored in the file **data.txt**, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command “mktemp -d”. Then copy the datafile using cp, and rename it using mv (read the manpages!)
https://samelsaid.medium.com/permissions-hexdump-zip-files-and-password-less-login-8ab3721bef6c

```bash
bandit12@bandit:/tmp/t$ cp ../../home/bandit12/data.txt data.txt
xxd -r data.txt > data.bin
bandit12@bandit:/tmp/t$ file data.bin
data.bin: gzip compressed data, was "data2.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 580

gzip -d data.gz
file data
data: bzip2 compressed data, block size = 900k
bzip2 -d data
bzip2: Can't guess original name for data -- using data.out
bandit12@bandit:/tmp/t$ file data.out
data.out: gzip compressed data, was "data4.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 20480

cp data.out data.gz
bandit12@bandit:/tmp/t$ gzip -d data.gz
file data
data: POSIX tar archive (GNU)
Extract a .tar archive: tar -xvf archive_name.tar![[bandit12_gzip.png|402]]

tar -xvf data
data5.bin
bandit12@bandit:/tmp/t$ file data5.bin
data5.bin: POSIX tar archive (GNU)
 tar -xvf data5.bin
data6.bin
bandit12@bandit:/tmp/t$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
 bzip2 -d data6.bin
bzip2: Can't guess original name for data6.bin -- using data6.bin.out
bandit12@bandit:/tmp/t$ file data6.bin.out
data6.bin.out: POSIX tar archive (GNU)
file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 49
cp data8.bin data8.gz
bandit12@bandit:/tmp/t$ gzip -d data8.gz
bandit12@bandit:/tmp/t$ ls
data8  data8.bin
bandit12@bandit:/tmp/t$ file data8
data8: ASCII text
bandit12@bandit:/tmp/t$ cat data8
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```
### **Level13**
ssh -i /path/to/private_key username@server_ip
ssh -p 2222 username@server_ip

 cat sshkey.private
-----BEGIN OPENSSH PRIVATE KEY-----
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
-----END OPENSSH PRIVATE KEY-----

copy the private key into a new file to open the connection

Permissions 0777 for 'sshkey.private' are too open.
It is required that your private key files are NOT accessible by others
chmod 600 'sshkey.private' (r/w only for owner)
chmod 400 (r only for owner)

WSL on windows often have permission issues
https://share.google/aimode/THMjwwvIIXSJTCvT4
Linux attempts to map Windows permissions. Often, Windows marks files as readable/executable for everyone, forcing it to display as -r-xr-xr-x regardless of your chmod command

I solve this by moving the file to my linux env
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org

Load key "sshkey.private": error in libcrypto
add empty line

### **Level14**
The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.
To submit password we can try
echo "password" | nc localhost 30000
nc localhost 30000 (then typed password)

from level13
The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14.

cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65

nc localhost 30000
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

### **Level15**
The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.

So we need to submit pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

openssl s_client -connect localhost:30001 

read R BLOCK
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

### **Level16**
The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

TCP Port scanner
nmap -p 1-100 target
nmap -p 31000-32000 localhost

-sV flag in Nmap enables service and version detection. Instead of just identifying which ports are open, it actively probes those ports to determine the exact application name, version number, hostname, and operating system of the running service.

nmap -sV -p 31000-32000 localhost

Starting Nmap 7.98 ( https://nmap.org ) at 2026-07-17 02:10 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00013s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port31790-TCP:V=7.98%T=SSL%I=7%D=7/17%Time=6A598F0A%P=x86_64-pc-linux-g
SF:nu%r(GenericLines,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20cu
SF:rrent\x20password\.\n")%r(GetRequest,32,"Wrong!\x20Please\x20enter\x20t
SF:he\x20correct\x20current\x20password\.\n")%r(HTTPOptions,32,"Wrong!\x20
SF:Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r(RTSPRe
SF:quest,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\x20pas
SF:sword\.\n")%r(Help,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20c
SF:urrent\x20password\.\n")%r(FourOhFourRequest,32,"Wrong!\x20Please\x20en
SF:ter\x20the\x20correct\x20current\x20password\.\n")%r(LPDString,32,"Wron
SF:g!\x20Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r(
SF:SIPOptions,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\x
SF:20password\.\n");

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 122.74 seconds

We can see that this port is the correct port
31790/tcp open  ssl/unknown

openssl s_client -connect localhost:31790 
send kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

read R BLOCK
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
KEYUPDATE

k triggers a KeyUpdate message to the server, updating the local sending keys
Bypass this behavior by appending the -nocommands

openssl s_client -connect localhost:31790 -nocommands

Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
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
-----END OPENSSH PRIVATE KEY-----

### **Level17**
ssh -i sshkey.private -p 2220 bandit17@bandit.labs.overthewire.org

diff passwords.old passwords.new 
42c42
qOg5pVOjPx9x9VccyYBADiT4xxyoUB8D
OQxXZjELndr90zuhOTDYBEomI0SZITXI

The new password is OQxXZjELndr90zuhOTDYBEomI0SZITXI

### **Level18**
okay so using the new and correct password OQxXZjELndr90zuhOTDYBEomI0SZITXI for some reason just clsoe my putty terminal. SO i try with my usual terminal instead

ssh -p 2220 bandit18@bandit.labs.overthewire.org

From level17
NOTE: if you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19

This is what I got from my screen
Enjoy your stay!
Byebye !
Connection to bandit.labs.overthewire.org closed.

I assume it is some sort of timeout or limit time connection? This can be seen from the level note
The password for the next level is stored in a file **readme** in the homedirectory. Unfortunately, someone has modified **.bashrc** to log you out when you log in with SSH.

We can try to bypass the initialization script by forcing SSH to run an alternative shell or command.

ssh -p 2220 -t bandit18@bandit.labs.overthewire.org "bash --norc --noprofile"
![[bandit18_solex.png]]
bash-5.3$ ls
readme
bash-5.3$ cat readme
KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI

### **Level19**
To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

It seems like we need to become bandit20 for this to work?

bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do whoami
bandit20
bandit19@bandit:~$ whoami
bandit19

ls /etc/bandit_pass
bandit0   bandit13  bandit18  bandit22  bandit27  bandit31  bandit6
bandit1   bandit14  bandit19  bandit23  bandit28  bandit32  bandit7
bandit10  bandit15  bandit2   bandit24  bandit29  bandit33  bandit8
bandit11  bandit16  bandit20  bandit25  bandit3   bandit4   bandit9
bandit12  bandit17  bandit21  bandit26  bandit30  bandit5
bandit19@bandit:~$ cat /etc/bandit_pass/bandit20
cat: /etc/bandit_pass/bandit20: Permission denied

I think we need to use this to run command as bandit20
./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA

### **Level20**
There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).
Check with port on localhost are already open and listening
netstat -tulpn | grep LISTEN
```bash
(No info could be read for "-p": geteuid()=11020 but you should be root.)
netstat: no support for `AF INET (tcp)' on this system.
tcp6       0      0 :::31960                :::*                    LISTEN      -  
tcp6       0      0 :::2232                 :::*                    LISTEN      -  
tcp6       0      0 :::2228                 :::*                    LISTEN      -  
tcp6       0      0 :::2231                 :::*                    LISTEN      -  
tcp6       0      0 :::2230                 :::*                    LISTEN      -  
tcp6       0      0 :::2225                 :::*                    LISTEN      -  
tcp6       0      0 :::2224                 :::*                    LISTEN      -  
tcp6       0      0 :::2227                 :::*                    LISTEN      -  
tcp6       0      0 :::2226                 :::*                    LISTEN      -  
tcp6       0      0 :::2221                 :::*                    LISTEN      -  
tcp6       0      0 :::2220                 :::*                    LISTEN      -  
tcp6       0      0 :::2223                 :::*                    LISTEN      -  
tcp6       0      0 :::22                   :::*                    LISTEN      -  
tcp6       0      0 :::31046                :::*                    LISTEN      -  
tcp6       0      0 :::31691                :::*                    LISTEN      -  
```

Now we use nc to make our own server on localhost
-l to specify listening and -p to specify port. We also need it to run in the background since we will need the terminal to run the suid so we add &

``` echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -l -p 1234 & ```
![[bandit20_sol.png]]
bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY

### **Level21**
A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.
cron, crontab, crontab(5) (use “man 5 crontab” to access this)

![[natas21_lscron.png]]

```
bandit21@bandit:~$ cat /etc/cron.d/cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
```
Which tells us that when the system is rebooted the cron job will run
Let's take a look at what is at /usr/bin/cronjob_bandit22.sh 
```bash
bandit21@bandit:~$ cat /usr/bin/cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
bandit21@bandit:~$ cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz
```
It copies the password of bandit22 into the tmp directory. We can cat the file and get the password for the next level: RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz

### **Level22**
A program is running automatically at regular intervals from **cron**, the time-based job scheduler. Look in **/etc/cron.d/** for the configuration and see what command is being executed.

**NOTE:** Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.

```bash
bandit22@bandit:~$ cat /etc/cron.d/cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
```

```bash
bandit22@bandit:~$ cat /usr/bin/cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

If we try running the script directly it will just copy our current password into a file (where filename is the md5 hash of our user)
```bash
bandit22@bandit:~$ /usr/bin/cronjob_bandit23.sh
Copying passwordfile /etc/bandit_pass/bandit22 to /tmp/8169b67bd894ddbb4412f91573b38db3
bandit22@bandit:~$ cat /tmp/8169b67bd894ddbb4412f91573b38db3
RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz
```
How do we bypass the whoami command. We can try making a alias
```bash
alias whoami='echo "bandit23" ; /usr/bin/whoami' | /usr/bin/cronjob_bandit23.sh
```

Okay maybe we are thinking this to complicately. The script is run at reboot and oreseumanbly it is possible that the file already existed we just need to figure out the file name. Since we can't directly use ls on /tmp folder. We will just substitute the variable $myname with bandit23
```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
```
then we can just
```bash
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw
```

### **Level23**

