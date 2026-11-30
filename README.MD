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

## Learning Goal
My goal is to improve my Linux skills and build practical knowledge for Linux Administration, AWS and DevOps Engineering.
