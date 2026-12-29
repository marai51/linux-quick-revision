# Linux Quick Revision Guide

A single-file Linux terminal, administration, networking, text-processing, and troubleshooting reference built for fast revision and interview prep.

## Table of Contents
- [Navigation & Directory Operations](#1-navigation--directory-operations)
- [File Creation, Copy, Move, Delete & Links](#2-file-creation-copy-move-delete--links)
- [Viewing, Comparing & Text Processing](#3-viewing-comparing--text-processing)
- [Archives & Compression](#4-archives--compression)
- [Networking & Remote Access](#5-networking--remote-access)
- [Users, Permissions, Ownership & Firewall](#6-users-permissions-ownership--firewall)
- [Processes, Services, Disks & System Monitoring](#7-processes-services-disks--system-monitoring)
- [Shell Utilities, Environment & Package Managers](#8-shell-utilities-environment--package-managers)
- [Common Errors & Debugging](#9-common-errors--debugging)
- [Quick Check & FAQs](#10-quick-check--faqs)

---

## 1. Navigation & Directory Operations

### `pwd` (Print Working Directory)
Displays the absolute path of the current directory.
```bash
pwd
```

### `ls` (List Directory Contents)
Lists files and subdirectories in the target path.
```bash
ls
ls -la
```

### `cd` (Change Directory)
Switches working directories; no arguments or `~` returns to home.
```bash
cd /etc/
cd ~
```

### `mkdir` (Make Directory)
Creates new directories; use `-p` to create missing parent folders.
```bash
mkdir project_dir
mkdir -p app/src/logs
```

### `rmdir` (Remove Empty Directory)
Deletes an empty directory only.
```bash
rmdir empty_folder
```

---

## 2. File Creation, Copy, Move, Delete & Links

### `touch`
Creates an empty file or updates timestamps on an existing file.
```bash
touch notes.txt
```

### `cp`
Copies files or directories (`-r` for recursive, `-i` for interactive prompt).
```bash
cp file1.txt file2.txt
cp -r src/ backup/
cp -i file1.txt file2.txt
```

### `mv`
Moves files/directories or renames them within the same directory.
```bash
mv old.txt new.txt
mv report.txt /var/backups/
mv -f temp.txt target.txt
```

### `rm`
Removes files or directories permanently. Prefer `-ri` when removing directory trees.
```bash
rm demo.txt
rm -r folder_name
rm -ri mydir
```

### `ln` (Hard vs. Symbolic Links)
- **Symbolic / soft link (`-s`):** Pointer to original path; breaks if target is deleted.
- **Hard link (default):** Shares inode/data blocks; survives deletion of original path.
```bash
ln -s /etc/nginx/nginx.conf nginx.conf.link
ln file1.txt hardlink1.txt
```

---

## 3. Viewing, Comparing & Text Processing

- **`cat`:** Print full file contents or concatenate multiple files.
- **`head` / `tail`:** First/last 10 lines by default (`-n` for custom count, `tail -f` for live logs).
- **`less`:** Scrollable pager (`-S` chop long lines, `-N` line numbers).
- **`grep`:** Pattern search across files or piped output (`-i` case-insensitive, `-n` line numbers).
- **`diff` / `cmp` / `comm`:** Line differences, first differing byte, or sorted set comparison.
- **`sort`:** Sort text (`-n` numeric, `-k 2` by column 2, `-u` unique).
- **`cut` / `awk` / `sed`:** Field extraction, record processing, and stream substitution.
- **`wc`:** Count lines (`-l`), words (`-w`), bytes (`-c`), or characters (`-m`).

```bash
cat file1.txt file2.txt
head -n 20 app.log
tail -f /var/log/syslog
cat /boot/grub/grub.cfg | less -SN
grep -in "error" app.log
diff file1.txt file2.txt
cmp file1.bin file2.bin
comm sorted1.txt sorted2.txt
sort -n numbers.txt
sort -k 2 data.txt
cut -d":" -f1 /etc/passwd
awk "{print \$1}" access.log
sed "s/old/new/g" config.txt
wc -l access.log
wc -m notes.txt
```

---

## 4. Archives & Compression

```bash
tar -cvf archive.tar file1.txt file2.txt
tar -xvf archive.tar
zip archive.zip file1.txt file2.txt
unzip archive.zip
```

---

## 5. Networking & Remote Access

- **Connectivity & DNS:** `ping`, `traceroute`, `nslookup`.
- **Sockets & Interfaces:** `ip a` (modern) / `ifconfig` (legacy), `ss -tuln` (modern) / `netstat -tuln` (legacy).
- **Transfers & Packet Tools:** `ssh`, `scp`, `rsync`, `sftp`, `ftp`, `curl`, `wget`, `nc`, `tcpdump`.

```bash
ping google.com
traceroute example.com
nslookup example.com
ip a
ss -tuln
ssh user@remote-server
scp user@remote:/path/file.txt ./
rsync -avz ./src/ user@remote:/opt/app/
curl -O [https://example.com/file.zip](https://example.com/file.zip)
wget -c [https://example.com/file.zip](https://example.com/file.zip)
nc -zv 192.168.1.1 22
tcpdump -i eth0
```

---

## 6. Users, Permissions, Ownership & Firewall

```bash
sudo command_name
chmod +x script.sh
chmod 755 script.sh
chown user:group file.txt
useradd -m -d /home/appuser appuser
usermod -aG sudo,docker appuser
passwd appuser
chage -l appuser
id appuser
groups appuser
newgrp docker
ufw allow 80
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

---

## 7. Processes, Services, Disks & System Monitoring

```bash
ps aux
ps -ef
top -o MEM
top -n 1
htop
kill 1234
killall sleep
systemctl status ssh
journalctl -xe
service ssh status
free -h
df -h
du -sh /var/log
mount /dev/sdb1 /mnt
umount /mnt
uname -a
uptime
vmstat 1
iostat
lsof
dmesg
strace -p 1234
dd if=/dev/sdb of=/dev/sda
```

---

## 8. Shell Utilities, Environment & Package Managers

```bash
whoami
clear
cal
date
echo "Hello Linux"
env
export APP_ENV=prod
alias ll="ls -la"
unalias ll
history
sleep 5
time ls -la
watch -n 5 df -h
man ls
whatis sudo
whereis ls
locate demo.txt
compgen -c
```

| Distro Family | Package Manager Example |
| :--- | :--- |
| Debian / Ubuntu | `apt install <pkg>` / `apt-get install <pkg>` |
| Arch | `pacman -S <pkg>` |
| RHEL / CentOS / Fedora | `yum install <pkg>` (or `dnf` / `rpm`) |

---

## 9. Common Errors & Debugging

1. **`command not found`:** Verify binary via `which <cmd>`, check `PATH` (`export PATH=$PATH:/path/to/bin`), or install with your package manager.
2. **Permission denied:** Check `ls -l`, `id`, and ownership; run administrative tasks with `sudo` or fix `chmod`/`chown`.
3. **Merge / file conflicts:** Resolve via Git (`git merge <branch>`, edit, `git add <file>`, `git commit`) or use atomic moves / `flock -x <file> -c "<cmd>"`.
4. **Performance bottlenecks:** Inspect CPU/RAM/I/O with `top`, `htop`, `vmstat`, `iostat`, and logs with `tail -f /var/log/syslog`.

---

## 10. Quick Check & FAQs

- **List directory contents:** `ls` (Answer to the quiz: **B**).
- **List all available commands:** `compgen -c`.
- **Find a file by name:** `find /path -name "example.txt"`.
- **Kill a process:** Find PID with `ps` or `top`, then `kill <PID>`.
- **`cp` vs. `mv`:** `cp` duplicates; `mv` moves or renames.
- **Memory usage:** `free -h`.