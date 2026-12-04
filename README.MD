# Linux Basic Commands – Practical Learning

## About This Project
This repository contains my Linux command practice as part of my DevOps learning journey.

## 1. Directory Management
| Command | Description |
|---|---|
| `ls` | List files and directories |
| `cd /` | Go to root directory |
| `cd tmp` | Enter tmp directory |
| `pwd` | Show current directory |
| `mkdir asha1` | Create directory |
| `ls -l` | Show detailed file information |

## 2. File Management
| Command | Description |
|---|---|
| `touch nn` | Create empty file |
| `cp nn gupta` | Copy file |
| `mv nn asha` | Rename or move file |
| `cat 123` | Display file content |
| `vi 123` | Edit file |
| `more 123` | Read file page by page |

## 3. System Information
| Command | Description |
|---|---|
| `hostname` | Display hostname |
| `hostname -i` | Display hostname IP |
| `curl ifconfig.me` | Check public IP |
| `uname` | Display kernel name |
| `uname -i` | Display hardware platform |
| `uname -a` | Display complete system information |

## 4. Memory and Disk Management
| Command | Description |
|---|---|
| `free -h` | Check RAM usage |
| `df -h` | Check disk space |

## 5. Process Monitoring
| Command | Description |
|---|---|
| `top` | Monitor running processes |
| `htop` | Interactive process monitoring |

## 6. User Management
| Command | Description |
|---|---|
| `who` | Show logged-in users |
| `w` | Show user activity |
| `whoami` | Show current username |

## 7. System Monitoring
| Command | Description |
|---|---|
| `uptime` | Show system running time |
| `man w` | Open command manual |
| `history` | Show previously executed commands |

## Practical Exercise

```bash
ls
cd /
ls
cd /tmp
ls
touch nn
cp nn gupta
mv nn asha
mkdir asha1
ls -l
cd asha1
touch 123
vi 123
cat 123
more 123
hostname
hostname -i
curl ifconfig.me
uname -a
free -h
df -h
top
htop
who
w
whoami
uptime
history
```

## Skills Practiced
- Linux Navigation
- File and Directory Management
- System Information
- Memory and Disk Monitoring
- Process Monitoring
- User Information

## About This Project

This repository contains my hands-on Linux command practice. I am learning Linux system administration, process monitoring, networking, shell scripting and SSH authentication.

## 1. System Information

```bash
uname -a
uptime
hostname
```

## 2. Process Management

| Command | Description |
|---|---|
| `top` | Monitor running processes |
| `ps` | Display current terminal processes |
| `ps -ef` | Display all running processes |
| `ps -ef \| grep java` | Search Java processes |

## 3. RAM Monitoring

| Command | Description |
|---|---|
| `free` | Display memory usage |
| `free -g` | Display memory in GB |
| `free -m` | Display memory in MB |
| `free -h` | Display human-readable memory |

## 4. Disk Management

| Command | Description |
|---|---|
| `df` | Display filesystem disk usage |
| `df -m` | Display disk usage in MB |
| `df -h` | Display disk usage in human-readable format |
| `du` | Check directory disk usage |
| `du -sh *` | Check individual file and folder sizes |

## 5. Network Troubleshooting

```bash
ping google.com
curl ifconfig.me
```

- `ping`: Tests network connectivity.
- `curl ifconfig.me`: Displays public IP address.

## 6. File Searching

```bash
locate "*.txt"
sudo apt install plocate
sudo updatedb
```

- `locate`: Searches files using its database.
- `plocate`: File searching utility.
- `updatedb`: Updates the file search database.

## 7. Shell Scripting

Create a shell script:

```bash
vim ajay.sh
```

Example script:

```bash
#!/bin/bash

echo "Hello Vikesh"
echo "Learning Linux and DevOps"
hostname
date
uptime
```

Give executable permission:

```bash
chmod +x ajay.sh
```

Execute script:

```bash
./ajay.sh
```

## 8. SSH Key Generation

```bash
ssh-keygen
cd /root/.ssh
ls
```

SSH key types:

- `id_rsa`: Private key.
- `id_rsa.pub`: Public key.
- `known_hosts`: Stores identities of previously contacted SSH servers.

**Security:** Never share your private SSH key.

## 9. Practical Skills Learned

- Linux System Information
- Process Monitoring
- RAM Management
- Disk Space Monitoring
- Network Troubleshooting
- File Searching
- Shell Scripting
- File Permissions
- SSH Key Authentication

## 1. User Management

| Command | Description |
|---|---|
| `su annu` | Switch to another user |
| `adduser anushka` | Create a new user |
| `su - anushka` | Switch user with login environment |
| `passwd anushka` | Change user password |
| `userdel anushka` | Delete a user |

## 2. Group Management

| Command | Description |
|---|---|
| `addgroup devops` | Create a group |
| `getent group` | Display available groups |
| `usermod -aG devops anushka` | Add user to DevOps group |
| `getent group devops` | Check DevOps group membership |
| `delgroup devops` | Delete a group |

## 3. Password Management

| Command | Description |
|---|---|
| `chage -l anushka` | Check password expiry information |
| `chage -M 90 anushka` | Set maximum password age |
| `chage -m 7 anushka` | Set minimum password age |

## 4. Important Linux Configuration Files

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and aging information |
| `/etc/group` | Group information |
| `/etc/sudoers` | Sudo permissions configuration |

Commands:

```bash
cat /etc/passwd
sudo cat /etc/shadow
cat /etc/group
sudo visudo
```

**Security Note:** Never share password hashes or private system configuration with unauthorized users.

## 5. Nginx Web Server Management

Nginx is a web server used for hosting websites, reverse proxy and load balancing.

### Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
```

### Manage Nginx Service

```bash
sudo systemctl start nginx
sudo systemctl status nginx
sudo systemctl enable nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
```

### Test Nginx

```bash
curl http://localhost
```

### Check Port 80

```bash
ss -tuln | grep :80
```

## 6. Network Management

| Command | Description |
|---|---|
| `ifconfig` | Display network interfaces |
| `ip addr` | Display IP addresses |
| `ss -tuln` | Display listening ports |

## 7. Linux History

```bash
history
```

Displays previously executed Linux commands.

## 8. Skills Practiced

- User Administration
- Group Administration
- Password Management
- Linux Security
- Sudo Configuration
- Nginx Installation
- Service Management
- Network Troubleshooting

# Linux Administration – Level 4

This project contains my hands-on Linux practice focused on system monitoring, Nginx log analysis, disk health, process management and kernel troubleshooting.

## 1. Nginx Log Management

| Command | Description |
|---|---|
| `cd /var/log/nginx` | Navigate to Nginx log directory |
| `ls` | List files |
| `cat error.log` | Display Nginx error log |
| `grep -i error error.log` | Search error messages |
| `tail -f error.log` | Monitor logs in real time |
| `systemctl status nginx` | Check Nginx service status |

## 2. System Performance Monitoring

| Command | Description |
|---|---|
| `vmstat` | Monitor virtual memory |
| `mpstat` | Monitor CPU utilization |
| `iostat` | Monitor disk input/output |
| `sar` | Report system activity |
| `free -h` | Check RAM usage |

Install monitoring tools:

```bash
sudo apt update
sudo apt install sysstat -y
```

## 3. Disk Management

| Command | Description |
|---|---|
| `df -h` | Check filesystem disk usage |
| `lsblk` | Display storage devices and partitions |
| `du -sh *` | Check file and directory sizes |

## 4. Disk Health Monitoring

Install SMART monitoring tools:

```bash
sudo apt install smartmontools
```

Check disk health information:

```bash
sudo smartctl -a /dev/nvme0n1
```

Note: Replace the device path with your actual disk.

## 5. Linux Log Management

| Command | Description |
|---|---|
| `cat /var/log/syslog` | Display system logs |
| `grep -i error /var/log/syslog` | Search error messages |
| `journalctl -p err -b` | Display current boot error-level logs |
| `dmesg` | Display kernel messages |
| `dmesg -T` | Display kernel messages with readable timestamps |

## 6. Process Management

| Command | Description |
|---|---|
| `ps aux` | Display running processes |
| `ps aux \| grep nginx` | Search Nginx processes |
| `pgrep -a nginx` | Find Nginx process IDs and commands |
| `kill PID` | Send termination signal |
| `kill -9 PID` | Forcefully terminate process |

**Important:** Prefer graceful termination before using `kill -9`.

## 7. Practical Troubleshooting Commands

```bash
# Check Nginx status
sudo systemctl status nginx

# Check Nginx error logs
sudo tail -20 /var/log/nginx/error.log

# Search for errors
sudo grep -i error /var/log/nginx/error.log

# Check running processes
ps aux | grep nginx

# Check CPU usage
mpstat

# Check memory
free -h

# Check disk space
df -h

# Check disk activity
iostat

# Check listening ports
ss -tuln

# Check kernel messages
dmesg -T | tail -20
```

## 8. Skills Practiced

- Nginx Log Analysis
- Linux System Monitoring
- CPU and RAM Monitoring
- Disk I/O Monitoring
- Storage Health Monitoring
- Process Management
- Kernel Troubleshooting
- Linux Error Investigation


## Learning Goal
My goal is to improve my Linux skills and build practical knowledge for Linux Administration, AWS and DevOps Engineering.
