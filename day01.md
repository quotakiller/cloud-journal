day 01.md

root@ubuntu:~$ adduser student  
info: Adding user `student' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `student' (1001) ...
info: Adding new user `student' (1001) with group `student (1001)' ...
info: Creating home directory `/home/student' ...
i used adducer to create a new user named student with its own home folder.
info: Copying files from `/etc/skel' ...
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for student
Enter the new value, or press ENTER for the default
        Full Name []: 
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] y
info: Adding new user `student' to supplemental / extra groups `users' ...
info: Adding user `student' to group `users' ...
root@ubuntu:~$ usermod -aG sudo student

-aG means append to a group which is what i did i added student to the sudo group which members are allowed to run commands with admin power

root@ubuntu:~$ su - student 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

su = switch user & prompt changed from root@unbuntu to student@unbuntu 

student@ubuntu:~$ sudo whoami
[sudo] password for student: 
root

this proves student can borrow root power upon request
student@ubuntu:~$ exit

leaving student session & dropping to root

logout
root@ubuntu:~$ apt update
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Get:3 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:4 http://archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]
Get:5 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1507 kB]
Get:6 http://archive.ubuntu.com/ubuntu noble-updates/main Translation-en [322 kB]
Get:7 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [181 kB]
Get:8 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1726 kB]
Get:9 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1248 kB]
Get:10 http://archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [347 kB]   
Get:11 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [388 kB]       
Get:12 http://archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [1978 kB]        
Get:13 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [245 kB]
Get:14 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [46.4 kB]     
Get:15 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1244 kB]            
Get:16 http://security.ubuntu.com/ubuntu noble-security/universe Translation-en [251 kB]   
Get:17 http://archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [448 kB]         
Get:18 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.8 kB]
Get:19 http://security.ubuntu.com/ubuntu noble-security/restricted amd64 Packages [1874 kB]         
Get:20 http://archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [50.7 kB]       
Get:21 http://security.ubuntu.com/ubuntu noble-security/restricted Translation-en [429 kB]
Get:22 http://archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [14.6 kB]          
Get:23 http://archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]          
Get:24 http://security.ubuntu.com/ubuntu noble-security/multiverse amd64 Packages [45.4 kB]        
Get:25 http://security.ubuntu.com/ubuntu noble-security/multiverse Translation-en [12.7 kB]
Get:26 http://archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5760 B]
Get:27 http://archive.ubuntu.com/ubuntu noble-backports/universe amd64 Packages [31.2 kB]
Get:28 http://archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]
Fetched 12.9 MB in 4s (3643 kB/s)                                        
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
87 packages can be upgraded. Run 'apt list --upgradable' to see them.

just refreshed Ubuntu’s list of available software it doesn’t install anything

root@ubuntu:~$ apt install -y tree
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following package was automatically installed and is no longer required:
  squashfs-tools
Use 'apt autoremove' to remove it.
The following NEW packages will be installed:
  tree
0 upgraded, 1 newly installed, 0 to remove and 87 not upgraded.
Need to get 47.4 kB of archives.
After this operation, 111 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 tree amd64 2.1.1-2ubuntu3.24.04.2 [47.4 kB]
Fetched 47.4 kB in 0s (772 kB/s)
Selecting previously unselected package tree.
(Reading database ... 114154 files and directories currently installed.)
Preparing to unpack .../tree_2.1.1-2ubuntu3.24.04.2_amd64.deb ...
Unpacking tree (2.1.1-2ubuntu3.24.04.2) ...
Setting up tree (2.1.1-2ubuntu3.24.04.2) ...
Processing triggers for man-db (2.12.0-4build2) ...
Scanning processes...                                                                                     
Scanning linux images...                                                                                  

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@ubuntu:~$ apt install -y tree
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
tree is already the newest version (2.1.1-2ubuntu3.24.04.2).
The following package was automatically installed and is no longer required:
  squashfs-tools
Use 'apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 87 not upgraded.

this command downloads & installs a program called tree which draws folders as a tree diagram

root@ubuntu:~$ mkdir -p /tmp/practice && echo hello > /tmp/practice && echo hello > /tmp/practice/file1.txt
bash: /tmp/practice: Is a directory


~$ mkdir -p /tmp/practice && echo hello > /tmp/practice && echo hello > /tmp/practice/file1.txt
makes a folder then (&& means “and then if that worked” writes the word hello into a new file inside it. prints nothing when it works 


root@ubuntu:~$ find /tmp -name "*.txt"
root@ubuntu:~$ less /etc/passwd  
root@ubuntu:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc fq_codel state UP group default qlen 1000
    link/ether 2a:b8:df:f5:2c:e9 brd ff:ff:ff:ff:ff:ff
    inet 172.30.1.2/24 brd 172.30.1.255 scope global dynamic noprefixroute enp1s0
       valid_lft 86312279sec preferred_lft 75523079sec
    inet6 fe80::7001:327b:d531:b247/64 scope link 
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1454 qdisc noqueue state DOWN group default 
    link/ether a2:9e:da:af:63:d9 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever



then i searched the tmp & everything under it for files ending in .txt it printed the path tmp practice file.txt 




less /etc/passswd opens the file that lists the systems users one page at a time


top a live view of running programs & how much cpu & memory they use 

ip lists the machines network interface 
day 01.md

root@ubuntu:~$ adduser student  
info: Adding user `student' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `student' (1001) ...
info: Adding new user `student' (1001) with group `student (1001)' ...
info: Creating home directory `/home/student' ...
i used adducer to create a new user named student with its own home folder.
info: Copying files from `/etc/skel' ...
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for student
Enter the new value, or press ENTER for the default
        Full Name []: 
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] y
info: Adding new user `student' to supplemental / extra groups `users' ...
info: Adding user `student' to group `users' ...
root@ubuntu:~$ usermod -aG sudo student

-aG means append to a group which is what i did i added student to the sudo group which members are allowed to run commands with admin power

root@ubuntu:~$ su - student 
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

su = switch user & prompt changed from root@unbuntu to student@unbuntu 

student@ubuntu:~$ sudo whoami
[sudo] password for student: 
root

this proves student can borrow root power upon request
student@ubuntu:~$ exit

leaving student session & dropping to root

logout
root@ubuntu:~$ apt update
Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Get:3 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:4 http://archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]
Get:5 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1507 kB]
Get:6 http://archive.ubuntu.com/ubuntu noble-updates/main Translation-en [322 kB]
Get:7 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [181 kB]
Get:8 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1726 kB]
Get:9 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1248 kB]
Get:10 http://archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [347 kB]   
Get:11 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [388 kB]       
Get:12 http://archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [1978 kB]        
Get:13 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [245 kB]
Get:14 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [46.4 kB]     
Get:15 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1244 kB]            
Get:16 http://security.ubuntu.com/ubuntu noble-security/universe Translation-en [251 kB]   
Get:17 http://archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [448 kB]         
Get:18 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.8 kB]
Get:19 http://security.ubuntu.com/ubuntu noble-security/restricted amd64 Packages [1874 kB]         
Get:20 http://archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [50.7 kB]       
Get:21 http://security.ubuntu.com/ubuntu noble-security/restricted Translation-en [429 kB]
Get:22 http://archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [14.6 kB]          
Get:23 http://archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]          
Get:24 http://security.ubuntu.com/ubuntu noble-security/multiverse amd64 Packages [45.4 kB]        
Get:25 http://security.ubuntu.com/ubuntu noble-security/multiverse Translation-en [12.7 kB]
Get:26 http://archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5760 B]
Get:27 http://archive.ubuntu.com/ubuntu noble-backports/universe amd64 Packages [31.2 kB]
Get:28 http://archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]
Fetched 12.9 MB in 4s (3643 kB/s)                                        
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
87 packages can be upgraded. Run 'apt list --upgradable' to see them.

just refreshed Ubuntu’s list of available software it doesn’t install anything

root@ubuntu:~$ apt install -y tree
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following package was automatically installed and is no longer required:
  squashfs-tools
Use 'apt autoremove' to remove it.
The following NEW packages will be installed:
  tree
0 upgraded, 1 newly installed, 0 to remove and 87 not upgraded.
Need to get 47.4 kB of archives.
After this operation, 111 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu noble-updates/universe amd64 tree amd64 2.1.1-2ubuntu3.24.04.2 [47.4 kB]
Fetched 47.4 kB in 0s (772 kB/s)
Selecting previously unselected package tree.
(Reading database ... 114154 files and directories currently installed.)
Preparing to unpack .../tree_2.1.1-2ubuntu3.24.04.2_amd64.deb ...
Unpacking tree (2.1.1-2ubuntu3.24.04.2) ...
Setting up tree (2.1.1-2ubuntu3.24.04.2) ...
Processing triggers for man-db (2.12.0-4build2) ...
Scanning processes...                                                                                     
Scanning linux images...                                                                                  

Running kernel seems to be up-to-date.

No services need to be restarted.

No containers need to be restarted.

No user sessions are running outdated binaries.

No VM guests are running outdated hypervisor (qemu) binaries on this host.
root@ubuntu:~$ apt install -y tree
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
tree is already the newest version (2.1.1-2ubuntu3.24.04.2).
The following package was automatically installed and is no longer required:
  squashfs-tools
Use 'apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 87 not upgraded.

this command downloads & installs a program called tree which draws folders as a tree diagram

root@ubuntu:~$ mkdir -p /tmp/practice && echo hello > /tmp/practice && echo hello > /tmp/practice/file1.txt
bash: /tmp/practice: Is a directory


~$ mkdir -p /tmp/practice && echo hello > /tmp/practice && echo hello > /tmp/practice/file1.txt
makes a folder then (&& means “and then if that worked” writes the word hello into a new file inside it. prints nothing when it works 


root@ubuntu:~$ find /tmp -name "*.txt"
root@ubuntu:~$ less /etc/passwd  
root@ubuntu:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc fq_codel state UP group default qlen 1000
    link/ether 2a:b8:df:f5:2c:e9 brd ff:ff:ff:ff:ff:ff
    inet 172.30.1.2/24 brd 172.30.1.255 scope global dynamic noprefixroute enp1s0
       valid_lft 86312279sec preferred_lft 75523079sec
    inet6 fe80::7001:327b:d531:b247/64 scope link 
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1454 qdisc noqueue state DOWN group default 
    link/ether a2:9e:da:af:63:d9 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever



then i searched the tmp & everything under it for files ending in .txt it printed the path tmp practice file.txt 




less /etc/passswd opens the file that lists the systems users one page at a time


top a live view of running programs & how much cpu & memory they use 

ip lists the machines network interface 
