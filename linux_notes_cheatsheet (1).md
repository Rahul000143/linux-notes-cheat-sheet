# Linux Notes and Cheat Sheet

## Introduction to Linux
Linux is an open-source operating system based on Unix. It is widely used in servers, cloud computing, cybersecurity, embedded systems, and software development.

### Features of Linux
- Open-source and free
- Multiuser operating system
- Multitasking support
- Secure and stable
- Portable across hardware platforms
- Powerful command-line interface

---

# Linux File System Structure

| Directory | Purpose |
|---|---|
| / | Root directory |
| /home | User home directories |
| /bin | Essential user commands |
| /etc | Configuration files |
| /var | Variable files and logs |
| /tmp | Temporary files |
| /usr | User applications and libraries |

---

# Basic Linux Commands

## File and Directory Commands

| Command | Description |
|---|---|
| pwd | Show current directory |
| ls | List files and directories |
| ls -l | Detailed listing |
| ls -a | Show hidden files |
| cd directory | Change directory |
| mkdir name | Create directory |
| touch file.txt | Create empty file |
| cp file1 file2 | Copy file |
| mv file1 file2 | Move or rename file |
| rm file.txt | Delete file |

### Example

```bash
mkdir project
cd project
touch notes.txt
ls
```

---

# File Permissions

| Symbol | Meaning |
|---|---|
| r | Read |
| w | Write |
| x | Execute |

### chmod Example

```bash
chmod 755 file.sh
```

---

# User Management Commands

| Command | Description |
|---|---|
| whoami | Current user |
| passwd | Change password |
| sudo command | Execute as administrator |
| adduser username | Add new user |

---

# Process Management

| Command | Description |
|---|---|
| ps | Show running processes |
| top | Real-time process monitoring |
| kill PID | Kill process |

---

# Networking Commands

| Command | Description |
|---|---|
| ping google.com | Check connectivity |
| ifconfig | Network interface info |
| ssh user@host | Remote login |
| wget URL | Download file |

---

# Package Management

## Debian/Ubuntu

```bash
sudo apt update
sudo apt upgrade
sudo apt install package
```

---

# Compression Commands

```bash
tar -cvf file.tar folder
tar -xvf file.tar
gzip file
gunzip file.gz
```

---

# Search Commands

```bash
find / -name file.txt
grep word file.txt
```

---

# Shell Scripting

```bash
#!/bin/bash

echo "Hello Linux"
```

### Execute Script

```bash
chmod +x script.sh
./script.sh
```

---

# Input and Output Redirection

| Symbol | Function |
|---|---|
| > | Redirect output |
| >> | Append output |
| < | Redirect input |
| \| | Pipe output |

---

# Linux Cheat Sheet

## System Information

```bash
uname -a
hostname
uptime
whoami
```

## File Operations

```bash
ls
pwd
cd folder
mkdir test
rm file.txt
cp a.txt b.txt
mv a.txt b.txt
```

## Networking

```bash
ping google.com
ip a
ssh user@host
```

## Disk Usage

```bash
df -h
du -sh folder
free -m
```

---

# Frequently Used Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl + C | Stop running process |
| Ctrl + Z | Suspend process |
| Ctrl + D | Logout terminal |
| Ctrl + L | Clear screen |




