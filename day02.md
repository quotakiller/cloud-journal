# day 2 

##objective
day 2 has been about practicing file permissions & testing system health & networking on linux
## commands and results

root@ubuntu:~$ whoami
root
root@ubuntu:~$ id
uid=0(root) gid=0(root) groups=0(root)
root@ubuntu:~$ groups
root
root@ubuntu:~$ pwd
/root
root@ubuntu:~$ 

root@ubuntu:~$ mkdir -p ~/cloud-lab/{docs,scripts,logs}
root@ubuntu:~$ echo "day 2 lab" > ~/cloud-lab/docs/notes.txt
root@ubuntu:~$ cp ~/cloud-lab/docs/notes.txt ~/cloud-lab/docs/notes-copy.txt
root@ubuntu:~$ mv ~/cloud-lab/docs/notes-copy.txt ~/cloud-lab/logs/notes.log
root@ubuntu:~$ chmod 640 ~/cloud-lab/docs/notes.txt
root@ubuntu:~$ chmod 750 ~/cloud-lab/scripts
root@ubuntu:~$ ls -la ~/cloud-lab
total 20
drwx------ 5 root root 4096 Dec 23 00:18 .
drwx------ 5 root root 4096 Dec 23 00:18 ..
drwx------ 2 root root 4096 Dec 23 00:22 docs
drwx------ 2 root root 4096 Dec 23 00:22 logs
drwxr-x--- 2 root root 4096 Dec 23 00:18 scripts
root@ubuntu:~$ ls -l ~/cloud-lab/docs/notes.txt
-rw-r----- 1 root root 10 Dec 23 00:19 /root/cloud-lab/docs/notes.txt
root@ubuntu:~$ cat ~/cloud-lab/docs/notes.txt
day 2 lab

//
lab 2: name -a

root@ubuntu:~$ uname -a 
Linux ubuntu 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
root@ubuntu:~$ uptime
 00:38:21 up  1:19,  0 user,  load average: 0.03, 0.13, 0.09
root@ubuntu:~$ free 0h

Usage:
 free [options]

Options:
 -b, --bytes         show output in bytes
     --kilo          show output in kilobytes
     --mega          show output in megabytes
     --giga          show output in gigabytes
     --tera          show output in terabytes
     --peta          show output in petabytes
 -k, --kibi          show output in kibibytes
 -m, --mebi          show output in mebibytes
 -g, --gibi          show output in gibibytes
     --tebi          show output in tebibytes
     --pebi          show output in pebibytes
 -h, --human         show human-readable output
     --si            use powers of 1000 not 1024
 -l, --lohi          show detailed low and high memory statistics
 -L, --line          show output on a single line
 -t, --total         show total for RAM + swap
 -v, --committed     show committed memory and commit limit
 -s N, --seconds N   repeat printing every N seconds
 -c N, --count N     repeat printing N times, then exit
 -w, --wide          wide output

     --help     display this help and exit
 -V, --version  output version information and exit

For more details see free(1).
root@ubuntu:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           191M  992K  190M   1% /run
/dev/vda1        19G  5.5G   13G  30% /
tmpfs           952M   84K  952M   1% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda16      881M  117M  703M  15% /boot
/dev/vda15      105M  6.2M   99M   6% /boot/efi
root@ubuntu:~$ ps aux | head
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.6  21972 13260 ?        Ss   Dec22   0:01 /sbin/init
root           2  0.0  0.0      0     0 ?        S    Dec22   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    Dec22   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   Dec22   0:00 [kworker/R-rcu_g]
root           5  0.0  0.0      0     0 ?        I<   Dec22   0:00 [kworker/R-rcu_p]
root           6  0.0  0.0      0     0 ?        I<   Dec22   0:00 [kworker/R-slub_]
root           7  0.0  0.0      0     0 ?        I<   Dec22   0:00 [kworker/R-netns]
root           8  0.0  0.0      0     0 ?        I    Dec22   0:00 [kworker/0:0-events]
root          10  0.0  0.0      0     0 ?        I<   Dec22   0:00 [kworker/0:0H-events_highpri]
root@ubuntu:~$ ss -tuln
Netid  State   Recv-Q  Send-Q                        Local Address:Port    Peer Address:Port Process 
udp    UNCONN  0       0                                127.0.0.54:53           0.0.0.0:*            
udp    UNCONN  0       0                             127.0.0.53%lo:53           0.0.0.0:*            
udp    UNCONN  0       0                                172.30.1.2:68           0.0.0.0:*            
udp    UNCONN  0       0                         172.30.1.2%enp1s0:68           0.0.0.0:*            
udp    UNCONN  0       0        [fe80::2e5e:6e54:9d03:460e]%enp1s0:546             [::]:*            
tcp    LISTEN  0       128                                 0.0.0.0:40200        0.0.0.0:*            
tcp    LISTEN  0       511                                 0.0.0.0:40205        0.0.0.0:*            
tcp    LISTEN  0       4096                             127.0.0.54:53           0.0.0.0:*            
tcp    LISTEN  0       4096                                0.0.0.0:22           0.0.0.0:*            
tcp    LISTEN  0       4096                              127.0.0.1:33509        0.0.0.0:*            
tcp    LISTEN  0       4096                          127.0.0.53%lo:53           0.0.0.0:*            
tcp    LISTEN  0       4096                                      *:40300              *:*            
tcp    LISTEN  0       4096                                   [::]:22              [::]:*            
root@ubuntu:~$ 


## what i learned
640 vs 750 
640 means owner can read and write
750 means the owner can read write and enter and the rest get nothing

//lab 2
name -a: tells the tech which operating the system & kernel are running on machine
uptime: shows how long the machine has been running & how busy it is
free -h: shows weather machine is running out of memory or not
df -h: shows weather disk is full or not
ps aux | head: shows which programs are running & amount of cpu they are using 
ss -tuln: shows which ports are open & listening so techs can check weather a service is actually running or not.

//lab3
root@ubuntu:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp1s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc fq_codel state UP group default qlen 1000
    link/ether 46:c8:ff:63:aa:2e brd ff:ff:ff:ff:ff:ff
    inet 172.30.1.2/24 brd 172.30.1.255 scope global dynamic noprefixroute enp1s0
       valid_lft 86308251sec preferred_lft 75519051sec
    inet6 fe80::2e5e:6e54:9d03:460e/64 scope link 
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1454 qdisc noqueue state DOWN group default 
    link/ether 76:7a:c2:d9:17:6d brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
root@ubuntu:~$ ip route
default via 172.30.1.1 dev enp1s0 proto dhcp src 172.30.1.2 metric 1002 mtu 1450 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
172.30.1.0/24 dev enp1s0 proto dhcp scope link src 172.30.1.2 metric 1002 mtu 1450 
root@ubuntu:~$ ping -c 3 1.1.1.1
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=55 time=12.1 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=55 time=12.2 ms
ns64 bytes from 1.1.1.1: icmp_seq=3 ttl=55 time=12.3 ms

--- 1.1.1.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 12.081/12.178/12.292/0.086 ms
root@ubuntu:~$ nslookup example.com
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   example.com
Address: 172.66.147.243
Name:   example.com
Address: 104.20.23.154
Name:   example.com
Address: 2606:4700:10::6814:179a
Name:   example.com
Address: 2606:4700:10::ac42:93f3

root@ubuntu:~$ curl -I https://example.com
HTTP/2 200 
date: Wed, 23 Dec 2026 00:49:15 GMT
content-type: text/html; charset=utf-8
server: cloudflare
last-modified: Mon, 21 Dec 2026 18:01:55 GMT
allow: GET, HEAD
accept-ranges: bytes
age: 5
cf-cache-status: HIT
cf-ray: a6e35d86b9c71d63-EWR
alt-svc: h3=":443"; ma=86400
//
my interface name is enp1s0 which is active with state UP.
my private ip is 172.30.1.2.
my default gateway is 172.30.1.1.
ping 3 packets transmitted 3 received, 0% packet loss means internet connection works
DNS worked because it retuned ip adresses such as 104.20.23.154 for example.com when i ran nslookup

//
## mistake and fix
mistake:
i uploaded a screenshot of my account id & accidentally created a risk.
fix: i removed the image using git rm committed & pushed 
lesson learned on not always screenshooting items.