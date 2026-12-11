>Bandit is OverTheWire's intro wargame. Each level is a Linux box you can SSH into while the "flag" is a password for the next level. I went through it to sharpen my bash and get comfortable poking around a box without a GUI. The notes below is a somewhat cleaned up version of my notes when I was trying to solve the challenge. Some of it is straight-up the solution while others contain a mixed of random ideas I had along the way which may or may not have panned out (a few definitely didn't). The point of this is to show how I actually think through a problem, not just the tidy version that worked.

### **Level0**

The password for the next level is stored in a file called readme located in the home directory.

I am using Putty to access to server but you also connect to the host using ssh directly in your terminal

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

```bash
ls
cat readme
password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

I tried to figure out how to switch users without having to open a new terminal in Putty but both methods below did not work. Although, I did figure out that in a regular terminal we just use exit and ssh back as a new user.

```bash
exec su - new_username  # Switch user
su - new_username       # Open new session (Switch Temporarily)
```

### **Level1**

The password file was literally named as a dash -. cat - on its own gets interpreted as "read from stdin" not "read the file called dash". To solve this we have to be explicit about the path by specifying the current repo ./ before following by the filename.

```bash
cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```

### **Level2**

Similar to level 1, this level is also about how the shell interpret names. To cat file with space, we can either escape the space using backslash (\ ) or wrap the entire filename in quotes.

```bash
cat ./--spaces\ in\ this\ filename--
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```

### **Level3**

This level teaches about about hidden file. We can view it using `ls -a`. I usually use ls -la to list all the files since it shows us all the hidden file and the file details.

```bash
ls -a
cat ...Hiding-From-You
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```

### **Lavel4**

Password for the next level is stored in the only human-readable file in the **inhere** directory

We can use the `file` command to view the file type. To speed up the process we can use the asterisk (`*`) symbol which serves as a wildcard character.

```bash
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
```

```
bandit4@bandit:~/inhere$ cat ./-file07
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```

### **Level5**

inhere directory and has all of the following properties:

- human-readable
- 1033 bytes in size
- not executable
This time the password file is buried somewhere under `inhere/` At first glance we can see here that all of the items in are directories

```bash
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
```

We need to narrow down our search by specifying the properties of the file we are looking for.

```
bandit5@bandit:~/inhere$ find . -type f -size 1033c
./maybehere07/.file2
bandit5@bandit:~/inhere$ cd maybehere07
bandit5@bandit:~/inhere/maybehere07$ cat .file2
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```

- `.`: Only search through the current working directory
- `type f`: Look for files (Exclude directories)
- `size 1033c` : Look for files that are exactly 1033 bytes in size (the `c` suffix means bytes)407

### **Level6**

Somewhere on the server and has all of the following properties:

- owned by user bandit7
- owned by group bandit6
- 33 bytes in size

had to `cd ../../` before finding

```bash
find . -size 33c -exec ls -l {} + | grep "bandit6"
-rw-r----- 1 bandit7     bandit6     33 Jun 24 14:59 ./var/lib/dpkg/info/bandit7.password
```

```bash
cat ./var/lib/dpkg/info/bandit7.password
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
```

### **Level7**

The password for the next level is stored in the file data.txt next to the word millionth.

```
bandit7@bandit:~$ cat data.txt | grep "millionth"
millionth       VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```

### **Level8**

```bash
sort data.txt | uniq -u
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```

- `sort data.txt`: Rearranges all the lines in our file alphabetically. It places identical lines right next to each other. This is necessary since `uniq` command only check adjacent lines, so we need to sort the data first so `uniq` can detect it properly.
- `uniq -u`: The `u` flag stands for "unique". This makes sure it only output lines that appear exactly once in the file.399

### **Level9**

Password is stored in the file stored in the data.txt. It is one of the few human-readable strings, preceded by several ‘=’ characters.

The `strings` command pulls out printable character sequences from our file. Given the hint telling us the password will be preceded by several ‘=’ characters we can narrow our search down using `grep "=="`

```bash
strings data.txt | grep " == "
========== the
p+
========== password
Y========== is
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
```

### **Level10**

Password is directly stored in the file we just need to decode it. We can specify this using `-d`

```bash
cat data.txt | base64 -d
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```

### **Level11**

All lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions (ROT13)

tr - translate or delete characters

tr 'A-Za-z' 'N-ZA-Mn-za-m': The translate command (tr) maps character sets one-to-one.

!image.png

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```

### **Level12**

The password for the next level is stored in the file **data.txt**, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work. Use mkdir with a hard to guess directory name. Or better, use the command `mktemp -d` . Then copy the datafile using `cp` , and rename it using `mv` (read the manpages!)

```
bandit12@bandit:/tmp/t$ cp ../../home/bandit12/data.txt data.txt
bandit12@bandit:/tmp/t$ xxd -r data.txt > data.bin
bandit12@bandit:/tmp/t$ file data.bin
data.bin: gzip compressed data, was "data2.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 580

bandit12@bandit:/tmp/t$ gzip -d data.gz
bandit12@bandit:/tmp/t$ file data
data: bzip2 compressed data, block size = 900k

bandit12@bandit:/tmp/t$ bzip2 -d data
bzip2: Can't guess original name for data -- using data.out

bandit12@bandit:/tmp/t$ file data.out
data.out: gzip compressed data, was "data4.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 20480

bandit12@bandit:/tmp/t$ cp data.out data.gz
bandit12@bandit:/tmp/t$ gzip -d data.gz
file data
data: POSIX tar archive (GNU)
Extract a .tar archive: tar -xvf archive_name.tar![[bandit12_gzip.png|402]]

bandit12@bandit:/tmp/t$ tar -xvf data
data5.bin

bandit12@bandit:/tmp/t$ file data5.bin
data5.bin: POSIX tar archive (GNU)

bandit12@bandit:/tmp/t$ tar -xvf data5.bin
data6.bin

bandit12@bandit:/tmp/t$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
bzip2 -d data6.bin
bzip2: Can't guess original name for data6.bin -- using data6.bin.out

bandit12@bandit:/tmp/t$ file data6.bin.out
data6.bin.out: POSIX tar archive (GNU)

bandit12@bandit:/tmp/t$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Wed Jun 24 14:58:46 2026, max compression, from Unix, original size modulo 2^32 49

bandit12@bandit:/tmp/t$ cp data8.bin data8.gz
bandit12@bandit:/tmp/t$ gzip -d data8.gz
bandit12@bandit:/tmp/t$ ls
data8  data8.bin
bandit12@bandit:/tmp/t$ file data8
data8: ASCII text

bandit12@bandit:/tmp/t$ cat data8
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

### **Level13**

```bash
ssh -i /path/to/private_key username@server_ip
ssh -p 2222 username@server_ip
```

```
bandit13@bandit:~$ cat sshkey.private
```

Easiest way to solve it is to copy the private key into a new file to open the connection. Or we can also use scp to copy the file in our directory on my local machine

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
```

```
Permissions 0777 for 'sshkey.private' are too open.
It is required that your private key files are NOT accessible by others.
```

We received this error. To fix the issue we can use either of these command

```bash
chmod 600 'sshkey.private' # (r/w only for owner)
chmod 400                  # (r only for owner)
```

WSL on windows often have permission issues

https://share.google/aimode/THMjwwvIIXSJTCvT4

Linux attempts to map Windows permissions. Often, Windows marks files as readable/executable for everyone, forcing it to display as -r-xr-xr-x regardless of your chmod command

I solve this by moving the file to my linux env

```bash
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
```

Don’t forget to dd empty line at the end of the file

### **Level14**

The password for the next level can be retrieved by submitting the password of the current level to port 30000 on localhost.

To submit password we can try

```bash
echo "password" | nc localhost 30000
nc localhost 30000 (then typed password)
```

from level13

The password for the next level is stored in `/etc/bandit_pass/bandit14` and can only be read by user bandit14.

```bash
cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65

nc localhost 30000
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
```

### **Level15**

The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL/TLS encryption.

So we need to submit pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

```bash
openssl s_client -connect localhost:30001

read R BLOCK
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
```

### **Level16**

The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. First find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don’t. There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

TCP Port scanner

```bash
nmap -p 1-100 target
nmap -p 31000-32000 localhost
```

- `-sV` flag in Nmap enables service and version detection. Instead of just identifying which ports are open, it actively probes those ports to determine the exact application name, version number, hostname, and operating system of the running service.

```
bandit16@bandit:~$ nmap -sV -p 31000-32000 localhost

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
```

We can see that this port is the correct port

```
31790/tcp open  ssl/unknown
```

```bash
openssl s_client -connect localhost:31790
send kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

read R BLOCK
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
KEYUPDATE
```

k triggers a KeyUpdate message to the server, updating the local sending keys

Bypass this behavior by appending the `-nocommands`

```
openssl s_client -connect localhost:31790 -nocommands

Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
...
```

### **Level17**

```bash
ssh -i sshkey.private -p 2220 bandit17@bandit.labs.overthewire.org

diff passwords.old passwords.new
42c42
qOg5pVOjPx9x9VccyYBADiT4xxyoUB8D
OQxXZjELndr90zuhOTDYBEomI0SZITXI
```

The new password is OQxXZjELndr90zuhOTDYBEomI0SZITXI

### **Level18**

Using the new password OQxXZjELndr90zuhOTDYBEomI0SZITXI for some reason just close my Putty terminal. So I tried it with my usual terminal instead

```bash
ssh -p 2220 bandit18@bandit.labs.overthewire.org
```

From level17 we are told that `NOTE: if you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19`

This is what I got from my screen

```
Enjoy your stay!
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

I assume it is some sort of timeout or limit time connection? This can be seen from the level note

The password for the next level is stored in a file **readme** in the home directory. Unfortunately, someone has modified **.bashrc** to log you out when you log in with SSH.

We can try to bypass the initialization script by forcing SSH to run an alternative shell or command.

```bash
ssh -p 2220 -t bandit18@bandit.labs.overthewire.org "bash --norc --noprofile"
```

!image.png

```
bash-5.3$ ls
readme
bash-5.3$ cat readme
KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI
```

### **Level19**

To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (`/etc/bandit_pass`), after you have used the setuid binary.

It seems like we need to become bandit20 for this to work?

```
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do whoami
bandit20
bandit19@bandit:~$ whoami
bandit19
```

```bash
ls /etc/bandit_pass
bandit0   bandit13  bandit18  bandit22  bandit27  bandit31  bandit6
bandit1   bandit14  bandit19  bandit23  bandit28  bandit32  bandit7
bandit10  bandit15  bandit2   bandit24  bandit29  bandit33  bandit8
bandit11  bandit16  bandit20  bandit25  bandit3   bandit4   bandit9
bandit12  bandit17  bandit21  bandit26  bandit30  bandit5
bandit19@bandit:~$ cat /etc/bandit_pass/bandit20
cat: /etc/bandit_pass/bandit20: Permission denied
```

I think we need to use this to run command as bandit20

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
```

### **Level20**

There is a setuid binary in the home directory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).

Check with port on localhost are already open and listening

```
bandit20@bandit:~$ netstat -tulpn | grep LISTEN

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

```bash
echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -l -p 1234 &
```

!image.png

bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY

### **Level21**

A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in `/etc/cron.d/` for the configuration and see what command is being executed.

cron, crontab, crontab(5) (use “man 5 crontab” to access this)

!image.png

```
bandit21@bandit:~$ cat /etc/cron.d/cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
```

Which tells us that when the system is rebooted the cron job will run. 

Let's take a look at what is at /usr/bin/cronjob_bandit22.sh

```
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

```
bandit22@bandit:~$ cat /etc/cron.d/cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
```

```
bandit22@bandit:~$ cat /usr/bin/cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

If we try running the script directly it will just copy our current password into a file (where filename is the md5 hash of our user)

```
bandit22@bandit:~$ /usr/bin/cronjob_bandit23.sh
Copying passwordfile /etc/bandit_pass/bandit22 to /tmp/8169b67bd894ddbb4412f91573b38db3
bandit22@bandit:~$ cat /tmp/8169b67bd894ddbb4412f91573b38db3
RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz
```

My initial thought was to bypass the `whoami`command. We can try making a alias.

```bash
alias whoami='echo "bandit23" ; /usr/bin/whoami' | /usr/bin/cronjob_bandit23.sh
```

That doesn't actually do anything useful, and thinking about it after, it's obviously broken for two separate reasons: piping into a script like that doesn't feed the alias definition into it as a command. The pipe just becomes the script's stdin which the script never reads from. Aliases are a shell-level, interactive-session feature which mean they don't get inherited by a script running via `bash /path/to/script.sh` regardless of how you invoke it, since the script isn't parsed by the interactive alias-expanding part of the shell at all. Even if I'd wired the alias into my *own* shell first, it still wouldn't touch what the cron daemon runs. 

After thinking this through. I figure out that we don't need to intercept the `whoami` command at all. Cron already run the script and our file exist somewhere in `/tmp`. We just need to figure out the file name. Since we can't directly use ls on `/tmp` folder. We will figure out the filename by substituting the variable `$myname` with `bandit23` 

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
```

then we can just
```bash
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw
```