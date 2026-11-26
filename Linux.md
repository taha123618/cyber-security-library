# Linux Commands for Cybersecurity Engineers

This guide summarizes commonly used Linux commands for system administration,
security operations, incident response, network troubleshooting, and
authorized security assessments.

> [!IMPORTANT]
> Only inspect systems and collect data where you are authorized. Obtain
> approval before scanning, monitoring, changing services, or modifying
> evidence. Prefer read-only commands during investigations and document every
> command that may affect system state or an evidence timeline.

## Table of contents

1. [System and shell information](#1-system-and-shell-information)
2. [Files and directories](#2-files-and-directories)
3. [Permissions and ownership](#3-permissions-and-ownership)
4. [Processes and services](#4-processes-and-services)
5. [Network information](#5-network-information)
6. [Network testing and traffic](#6-network-testing-and-traffic)
7. [Logs and evidence](#7-logs-and-evidence)
8. [Filesystem and storage](#8-filesystem-and-storage)
9. [Packages and software](#9-packages-and-software)
10. [Users and authentication](#10-users-and-authentication)
11. [Archives and file integrity](#11-archives-and-file-integrity)
12. [Searching and text processing](#12-searching-and-text-processing)
13. [Shell shortcuts](#13-shell-shortcuts)
14. [Firewall and host hardening](#14-firewall-and-host-hardening)
15. [Security auditing](#15-security-auditing)
16. [Containers and virtualization](#16-containers-and-virtualization)
17. [File encryption and secure transfer](#17-file-encryption-and-secure-transfer)
18. [Resource and disk troubleshooting](#18-resource-and-disk-troubleshooting)
19. [Boot and kernel integrity](#19-boot-and-kernel-integrity)
20. [Persistence and startup review](#20-persistence-and-startup-review)
21. [Binary and malware triage](#21-binary-and-malware-triage)
22. [Memory and disk acquisition](#22-memory-and-disk-acquisition)
23. [Process and network forensics](#23-process-and-network-forensics)
24. [BPF and advanced tracing](#24-bpf-and-advanced-tracing)
25. [Rapid incident collection](#25-rapid-incident-collection)
26. [Quick incident-response checklist](#26-quick-incident-response-checklist)
27. [Web and API security testing](#27-web-and-api-security-testing)
28. [DNS and certificate investigation](#28-dns-and-certificate-investigation)
29. [Wireless security assessment](#29-wireless-security-assessment)
30. [Cloud and identity investigation](#30-cloud-and-identity-investigation)
31. [SIEM and log pipelines](#31-siem-and-log-pipelines)
32. [Threat hunting](#32-threat-hunting)
33. [Vulnerability management](#33-vulnerability-management)
34. [Defensive automation and reporting](#34-defensive-automation-and-reporting)

---

## 1. System and shell information

```bash
whoami                  # Current user
id                      # UID, GID, and group memberships
hostnamectl             # Hostname and operating-system information
uname -a                # Kernel and architecture
cat /etc/os-release     # Linux distribution details
uptime                  # Uptime and system load
date                    # Current date and time
timedatectl             # Time, timezone, and synchronization state
echo "$SHELL"           # Default shell
$SHELL --version        # Shell version
history                 # Commands entered in the current shell
env                     # Environment variables
which bash              # Location of a command
type nmap               # Command type and resolution
```

## 2. Files and directories

```bash
pwd                     # Print the current directory
ls -la                  # List all files, including hidden files
ls -l /var/log          # List files with permissions and timestamps
cd /etc                 # Change directory
cd -                    # Return to the previous directory
mkdir evidence          # Create a directory
mkdir -p case/logs      # Create nested directories
touch notes.txt         # Create an empty file
cp source.txt backup.txt
cp -a evidence evidence-copy
mv old.txt new.txt
rm unused.txt
readlink -f suspicious.bin
stat file.txt           # Detailed file metadata
file suspicious.bin     # Identify file type
```

Use `ls -l` or `stat` for timestamps and ownership, and `file` to identify a
binary or archive format. Avoid deleting files during active incident response
unless the preservation procedure explicitly authorizes cleanup.

## 3. Permissions and ownership

```bash
ls -l                   # Display permissions
chmod 600 secrets.txt   # Read/write for owner only
chmod 755 script.sh     # Owner read/write/execute; others read/execute
chmod u+x script.sh     # Add execute permission for the owner
chmod -R u=rwX,g=rX,o= dir/
chown analyst:team file.txt
sudo chown -R root:root /opt/tool/
getfacl file.txt        # List POSIX ACL entries
setfacl -m u:analyst:r file.txt
namei -l /path/to/file  # Check permissions through each path component
```

Review symbolic mode strings from `ls -l` as:
`rwx` for owner, `rwx` for group, and `rwx` for others. Set the least privilege
needed for the task.

## 4. Processes and services

```bash
ps aux                  # All processes
ps -ef --forest         # Process tree
top                     # Live process view
htop                    # Interactive process view, if installed
pgrep -a sshd           # Find process IDs and commands by name
pidof sshd
lsof -i :22             # Files and processes using port 22
lsof -p 1234            # Open files and sockets for PID 1234
sudo systemctl status ssh
sudo systemctl list-units --type=service --state=running
sudo systemctl is-enabled ssh
journalctl -u ssh --no-pager
journalctl -k --since "2026-11-26" --no-pager
sudo strace -f -p 1234  # Trace process system calls
sudo strace -f -e trace=network ./binary
kill 1234               # Terminate a process
kill -STOP 1234         # Pause a process
kill -CONT 1234         # Resume a process
```

Use `strace` and `lsof` carefully; they can expose sensitive process or file
data and may require elevated privileges.

## 5. Network information

On modern distributions, `ip` replaces many uses of `ifconfig` and `route`.

```bash
ip address              # Network interfaces and addresses
ip route                # Routing table
ip neigh                # Neighbor/ARP table
ip link                 # Link state and interface details
ip -s link              # Interface counters
ss -tulpn               # Listening TCP/UDP sockets
ss -tnap                # Established TCP connections
ss -uap                 # UDP sockets
ethtool eth0            # Interface and link information
resolvectl status       # DNS resolver configuration
cat /etc/resolv.conf
cat /proc/net/route
```

Interpret results in context: an exposed listening socket may be an approved
service, and `ss` output does not by itself prove malicious activity.

## 6. Network testing and traffic

Run active tests only against systems covered by written authorization.

```bash
ping -c 4 192.0.2.10
traceroute 192.0.2.10
tracepath 192.0.2.10
dig example.com
dig +short example.com
dig @1.1.1.1 example.com
nslookup example.com
curl -I https://example.com
curl -v https://example.com
curl -k https://example.com
wget https://example.com/file
openssl s_client -connect example.com:443 -servername example.com
openssl s_client -starttls smtp -connect mail.example.com:25
sudo tcpdump -i eth0
sudo tcpdump -i eth0 -nn
sudo tcpdump -i eth0 -nn 'tcp port 80 or tcp port 443'
sudo tcpdump -i eth0 -nn -w capture.pcap
sudo tcpdump -nn -r capture.pcap
sudo tshark -i eth0
tshark -r capture.pcap
nc -vz 192.0.2.10 22
nc -vzu 192.0.2.10 53
```

Packet captures can contain credentials and personal data. Secure capture
files, limit collection, and retain only data necessary for the investigation.

## 7. Logs and evidence

Common log locations vary by distribution:

```bash
sudo tail -n 100 /var/log/auth.log
sudo tail -n 100 /var/log/syslog
sudo tail -n 100 /var/log/messages
sudo journalctl --no-pager
sudo journalctl -b --no-pager
sudo journalctl --since "1 hour ago" --no-pager
sudo journalctl --since "2026-11-26 00:00:00" --no-pager
sudo journalctl -u nginx --no-pager
sudo dmesg -T
```

Preserve audit evidence with reliable metadata:

```bash
mkdir -p evidence
sudo cp --preserve=all /var/log/auth.log evidence/
sha256sum evidence/auth.log
file evidence/auth.log
stat evidence/auth.log
```

If a system may be evidence, follow organizational chain-of-custody
requirements. Use an isolated analyst workstation for active review when
possible.

## 8. Filesystem and storage

```bash
df -h                   # Disk usage
df -i                   # Inode usage
du -h --max-depth=1 .   # Directory sizes
lsblk                   # Block devices and partitions
blkid                   # Filesystem and partition metadata
mount                   # Mounted filesystems
findmnt                 # Mount information
sudo fdisk -l           # Partition layout
sudo smartctl -a /dev/sda
sudo umount /mnt/evidence
```

Do not mount suspected media with write support during acquisition. Prefer
read-only, forensically suitable procedures documented by your organization.

## 9. Packages and software

Debian/Ubuntu package manager:

```bash
sudo apt update
sudo apt upgrade
apt list --installed
apt-cache policy openssh-server
dpkg -l
dpkg -V
dpkg -L openssh-server
```

RHEL-family package manager:

```bash
sudo dnf update
sudo dnf list installed
sudo dnf info openssh-server
rpm -qa
rpm -V openssh
rpm -ql openssh
```

### Installing common cybersecurity tools

Package names and repository availability differ by distribution and release.
Search your distribution's repositories before installing. Install only the
firewall manager your system is configured to use; do not enable a new firewall
over a remote session until its rules allow your management access.

Debian/Ubuntu tool installation:

```bash
sudo apt install nmap tcpdump tshark netcat-openbsd dnsutils traceroute
sudo apt install iproute2 ethtool lsof strace sysstat procps psmisc
sudo apt install auditd audispd-plugins apparmor-utils acl
sudo apt install openssh-client rsync curl jq gpg
sudo apt install clamav yara sleuthkit testdisk smartmontools
sudo apt install bpftrace bpftool linux-perf
```

RHEL-family tool installation:

```bash
sudo dnf install nmap tcpdump wireshark-cli nmap-ncat bind-utils traceroute
sudo dnf install iproute ethtool lsof strace sysstat procps-ng psmisc
sudo dnf install audit policycoreutils-python-utils setroubleshoot-server acl
sudo dnf install openssh-clients rsync curl jq gnupg2
sudo dnf install clamav clamav-update yara sleuthkit testdisk smartmontools
sudo dnf install bpftrace bpftool perf
```

Arch Linux:

```bash
sudo pacman -Syu
sudo pacman -S nmap tcpdump wireshark-cli openbsd-netcat bind traceroute
sudo pacman -S iproute2 ethtool lsof strace sysstat procps-ng psmisc
sudo pacman -S audit apparmor acl openssh rsync curl jq gnupg
sudo pacman -S clamav yara sleuthkit testdisk smartmontools
sudo pacman -S bpftrace bpftool perf
```

openSUSE:

```bash
sudo zypper refresh
sudo zypper install nmap tcpdump wireshark bind-utils netcat-openbsd traceroute
sudo zypper install iproute2 ethtool lsof strace sysstat procps psmisc
sudo zypper install audit apparmor-parser acl openssh rsync curl jq gpg2
sudo zypper install clamav yara sleuthkit testdisk smartmontools
sudo zypper install bpftrace bpftool perf
```

Kali Linux:

Kali is Debian-based and uses `apt`. Refresh package indexes as shown in the
Debian/Ubuntu package-manager example above; review the proposed changes before
confirming upgrades. For standard tools, use the Debian/Ubuntu install commands
above. Kali's additional assessment tools can be installed from its repositories:

```bash
sudo apt full-upgrade
sudo apt install ffuf gobuster feroxbuster nikto sqlmap aircrack-ng mitmproxy
```

Kali may provide curated tool collections as metapackages. These can install
many packages and use substantial disk space; inspect their package lists
before choosing one:

```bash
apt-cache show kali-tools-top10
apt-cache show kali-linux-default
sudo apt install kali-tools-top10
```

### Firewall installation and activation

Installing a firewall package does not necessarily enable or configure it.
Before activating a firewall, confirm out-of-band access is available, review
the current rules, and allow required management traffic. Do not run multiple
firewall managers concurrently.

Install nftables:

```bash
# Debian/Ubuntu
sudo apt install nftables

# Fedora/RHEL family
sudo dnf install nftables

# Arch Linux
sudo pacman -S nftables

# openSUSE
sudo zypper install nftables
```

Install firewalld:

```bash
# Debian/Ubuntu
sudo apt install firewalld

# Fedora/RHEL family
sudo dnf install firewalld

# Arch Linux
sudo pacman -S firewalld

# openSUSE
sudo zypper install firewalld
```

UFW (commonly used on Debian-based distributions):

```bash
# Debian/Ubuntu/Kali Linux
sudo apt install ufw
```

Kali uses the same Debian/Ubuntu install commands above. Check service status
and rules with the inspection commands in section 14. Enable or start only the
firewall manager selected for the host, after configuring and reviewing its
rules:

```bash
# Choose ONE service only; do not enable all three.
sudo systemctl enable --now firewalld
# Alternatively, use nftables or ufw when that is the host's chosen manager.
```

In the example, replace `firewalld` with `nftables` or `ufw` only when that is
the manager selected and configured for the host. Verify service availability:

```bash
systemctl list-unit-files | grep -E 'nftables|firewalld|ufw'
```

Enabling a firewall without a valid ruleset can interrupt connectivity or
leave the host unprotected.

### Optional assessment and analysis tools

These are not always included in base distribution repositories. Prefer
official distribution repositories or vendor installation instructions, and
verify signatures and checksums. Avoid piping an unreviewed download directly
to a shell.

```bash
# Debian/Ubuntu package availability checks
apt-cache policy osquery lynis clamav yara
apt-cache search plaso

# Fedora/RHEL package availability checks
dnf info osquery lynis clamav yara
dnf search plaso

# Arch Linux package availability checks
pacman -Ss osquery lynis clamav yara plaso

# openSUSE package availability checks
zypper search osquery lynis clamav yara plaso
```

Verify downloaded tools and packages before execution:

```bash
sha256sum downloaded-tool
gpg --verify archive.asc archive.tar.gz
```

## 10. Users and authentication

```bash
who                     # Logged-in users
w                       # Logged-in users and activity
last                    # Recent login history
lastb                   # Failed login history, if accessible
getent passwd
getent group sudo
sudo cat /etc/passwd
sudo cat /etc/shadow
sudo vipw
sudo vigr
sudo passwd -S username
sudo chage -l username
sudo useradd -m analyst
sudo usermod -aG sudo analyst
sudo passwd analyst
sudo su - analyst
sudo -l
sudo -u analyst whoami
```

Protect password hashes, shadow files, login records, and identity data. Use
approved account-management procedures and avoid testing passwords or accounts
without authorization.

## 11. Archives and file integrity

```bash
tar -tf evidence.tar
tar -czvf evidence.tar.gz evidence/
tar -xzvf evidence.tar.gz
unzip archive.zip
zip -r evidence.zip evidence/
gzip -t evidence.gz
sha256sum file
sha256sum -c checksums.sha256
md5sum file
openssl dgst -sha256 file
```

For evidence records, prefer a strong hash such as SHA-256 and store the
checksum separately. Multiple cryptographic hashes can help but do not replace
chain-of-custody controls.

## 12. Searching and text processing

```bash
grep -R "Failed password" /var/log
grep -RIn "192\.0\.2\.10" /var/log
grep -E "sshd|sudo" /var/log/auth.log
find / -xdev -type f -perm -4000 2>/dev/null
find /var -type f -mtime -1
find /tmp -type f -newermt "2026-11-26"
locate suspicious.bin
which curl
sort file.txt
uniq file.txt
cut -d: -f1 /etc/passwd
awk '{print $1, $5}' access.log
sed -n '1,20p' file.txt
xargs -n1 sha256sum
rg "secret|password|token" /opt/application
wc -l file.txt
head -n 20 file.txt
tail -n 20 file.txt
```

For incident response, search from the narrowest relevant scope first:
hostname, user account, service, time window, and affected directory.

## 13. Shell shortcuts

```bash
!!                      # Repeat the previous command
!ssh                    # Repeat the most recent command beginning with ssh
history | grep ssh
Ctrl+C                  # Cancel the running foreground command
Ctrl+Z                  # Suspend the running foreground command
Ctrl+R                  # Search command history interactively
Tab                     # Complete a command or path
Ctrl+A                  # Move to the beginning of the line
Ctrl+E                  # Move to the end of the line
```

Useful redirection and pipelines:

```bash
command > output.txt    # Redirect stdout, replacing the file
command >> output.txt   # Append stdout
command 2> error.txt    # Redirect stderr
command 2>&1 | tee log.txt
command 2>/dev/null
command1 | command2
command1 && command2    # Run command2 only if command1 succeeds
command1 || command2    # Run command2 only if command1 fails
```

Quote special characters when passing log patterns or shell arguments:

```bash
grep -F 'Failed password for invalid user' /var/log/auth.log
find /tmp -name '*.sh'
```

## 14. Firewall and host hardening

Review firewall state before making changes. Follow a documented change
process when modifying rules.

Inspect nftables rules:

```bash
sudo nft list ruleset
sudo nft list tables
sudo nft list table inet filter
sudo nft monitor
```

iptables legacy or distributions using the iptables frontend:

```bash
sudo iptables -L -n -v
sudo iptables -S
sudo iptables -t nat -L -n -v
sudo iptables-save
sudo ip6tables -L -n -v
```

Inspect firewalld rules:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --list-all-zones
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
```

Inspect UFW rules:

```bash
sudo ufw status verbose
sudo ufw status numbered
sudo ufw show raw
```

Review network exposure and kernel hardening settings:

```bash
sudo sysctl -a
sudo sysctl net.ipv4.conf.all.rp_filter
sudo sysctl net.ipv4.conf.all.accept_redirects
sudo sysctl net.ipv6.conf.all.accept_redirects
sudo ausearch -m AVC,USER_AUTH,USER_CMD --start today
sudo aa-status
sudo sestatus
```

## 15. Security auditing

Review installed software, enabled services, capabilities, and special
permissions. For cron, login hooks, SSH settings, and startup persistence, see
section 20.

```bash
sudo getcap -r / 2>/dev/null
sudo find / -xdev -type f -perm -4000 -ls 2>/dev/null
sudo find / -xdev -type f -perm -2000 -ls 2>/dev/null
sudo find /tmp /var/tmp /dev/shm -xdev -type f -ls
```

Audit packages and file integrity:

```bash
sudo debsums -c                    # Debian package file verification
sudo rpm -Va                       # RHEL package file verification
sudo aide --check                  # AIDE integrity check, if configured
sudo lynis audit system            # Local security audit, if installed
sudo rkhunter --check --skipped --nocolors
```

Check Linux security modules and audit logs:

```bash
sudo auditctl -l
sudo aureport --summary
sudo aureport --auth --failed
sudo ausearch -ts today -k privileged
```

## 16. Containers and virtualization

Use Docker and Podman commands to inspect running workloads and validate
container isolation. Do not expose a Docker socket to untrusted users or
workloads.

```bash
docker ps
docker ps -a
docker images
docker inspect container_name
docker logs --timestamps container_name
docker top container_name
docker port container_name
docker exec -it container_name /bin/sh
docker inspect --format '{{json .State}}' container_name
docker system df
podman ps
podman ps -a
podman images
podman inspect container_name
podman logs container_name
podman top container_name
kubectl get pods -A
kubectl get nodes -o wide
kubectl get services -A
kubectl get roles,clusterroles -A
kubectl auth can-i --list
kubectl get pods -A -o yaml
kubectl logs pod_name -n namespace
kubectl describe pod pod_name -n namespace
```

Inspect container security settings and mounts:

```bash
docker inspect --format '{{.HostConfig.Privileged}}' container_name
docker inspect --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}' container_name
podman inspect --format '{{.HostConfig.Privileged}}' container_name
mount | grep -E 'docker|containers|overlay'
```

## 17. File encryption and secure transfer

Use approved key-management practices. Never place private keys or passwords
in shell history or shared command logs.

```bash
gpg --list-keys
gpg --list-secret-keys
gpg --full-generate-key
gpg --encrypt --recipient analyst@example.com evidence.tar.gz
gpg --decrypt evidence.tar.gz.gpg
gpg --detach-sign evidence.tar.gz
gpg --verify evidence.tar.gz.asc evidence.tar.gz
gpg --symmetric --cipher-algo AES256 evidence.tar.gz
openssl rand -hex 32
openssl enc -aes-256-cbc -salt -pbkdf2 -in evidence.txt -out evidence.txt.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in evidence.txt.enc -out evidence.txt
```

Secure copy and remote administration:

```bash
scp evidence.tar.gz analyst@host:/approved/evidence/
rsync -avz --progress evidence/ analyst@host:/approved/evidence/
sftp analyst@host
ssh -v analyst@host
ssh -i ~/.ssh/approved_key analyst@host
ssh-keygen -t ed25519 -C "analyst@example.com"
ssh-keygen -l -f ~/.ssh/id_ed25519.pub
ssh-keygen -F host.example.com
```

Check certificates and TLS configuration:

```bash
openssl x509 -in certificate.pem -noout -subject -issuer -dates -serial
openssl verify -CAfile ca.pem certificate.pem
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com |
  openssl x509 -noout -dates -subject -issuer
curl --fail --show-error --location https://example.com
```

## 18. Resource and disk troubleshooting

```bash
free -h
vmstat 1
vmstat -s
sar -u 1 10
sar -r 1 10
iostat -xz 1 5
mpstat -P ALL 1 5
pidstat -dru 1
watch -n 1 free -h
watch -n 1 'df -h'
sudo dmesg -T | grep -iE 'oom|out of memory|segfault|I/O error|ext[234]|xfs'
sudo journalctl -k -b --no-pager
sudo lsof +L1
sudo lsof /mnt/data
sudo find /proc/*/fd -lname '*deleted*' 2>/dev/null
sudo du -x -h /var 2>/dev/null | sort -h | tail -n 30
df -hT
```

Check open file limits and memory pressure:

```bash
ulimit -a
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
cat /proc/meminfo
cat /proc/slabinfo
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.current
```

## 19. Boot and kernel integrity

Review boot configuration and loaded kernel components without modifying them:

```bash
sudo systemctl is-system-running
sudo systemctl --failed --all
systemctl get-default
cat /proc/cmdline
uname -r
uname -m
sudo journalctl -b -1 --no-pager
cat /sys/kernel/security/lsm
cat /proc/sys/kernel/kptr_restrict
cat /proc/sys/kernel/dmesg_restrict
cat /proc/sys/kernel/yama/ptrace_scope
```

Examine boot records and kernel modules:

```bash
sudo efivar -l
sudo efibootmgr -v
ls -l /boot
ls -l /boot/efi
sudo lsinitramfs /boot/initrd.img-* 2>/dev/null
lsmod
cat /proc/modules
modinfo module_name
sudo find /lib/modules/$(uname -r) -type f -mmin -1440
sudo find /dev/shm /tmp /var/tmp -xdev -type f -ls
sudo ls -la /boot /boot/efi/EFI
```

Verify kernel and boot integrity on systems that use Secure Boot or IMA:

```bash
sudo mokutil --sb-state
sudo bootctl status
sudo cat /sys/kernel/security/ima/policy 2>/dev/null
sudo cat /sys/kernel/security/ima/ascii_runtime_measurements 2>/dev/null
sudo cat /sys/kernel/security/evm 2>/dev/null
```

Do not disable Secure Boot, IMA, SELinux, or AppArmor while investigating
unless the approved incident procedure requires evidence-preserving changes.

## 20. Persistence and startup review

Inspect common service, scheduler, login, shell, library, and kernel startup
mechanisms:

```bash
sudo systemctl list-unit-files --type=service --state=enabled
sudo systemctl cat suspicious.service
sudo systemctl status suspicious.service
sudo systemctl show suspicious.service
sudo find /etc/systemd/system /run/systemd/system /usr/lib/systemd/system \
  -type f -printf '%TY-%Tm-%Td %TT %p\n' 2>/dev/null | sort
sudo crontab -l
sudo crontab -l -u username
sudo ls -la /var/spool/cron/
sudo cat /etc/crontab
sudo find /etc/cron* -type f -maxdepth 2 -ls
sudo atq
sudo ls -la /var/spool/at/
```

Inspect shell and library startup mechanisms:

```bash
sudo cat /etc/profile
sudo ls -la /etc/profile.d
sudo cat /etc/bash.bashrc
sudo ls -la /root/.bashrc /root/.profile
sudo ls -la /home/*/.bashrc /home/*/.profile /home/*/.bash_logout
sudo find /etc/profile.d /root /home -type f \
  -name '*bash*' -o -name '.profile' -o -name '.zshenv' -ls 2>/dev/null
cat /etc/ld.so.preload 2>/dev/null
cat /etc/ld.so.conf
sudo ldconfig -p
sudo find /etc/ld.so.conf.d -type f -exec cat {} +
```

Inspect user login hooks and remote-access configuration:

```bash
sudo cat /etc/pam.d/common-auth
sudo cat /etc/pam.d/sshd
sudo ls -la /etc/pam.d
sudo cat /etc/ssh/sshd_config
sudo sshd -T
sudo ls -la /root/.ssh /home/*/.ssh
sudo find /root/.ssh /home/*/.ssh -type f -exec stat {} +
```

For any suspicious item, capture its full path, package ownership, hash,
timestamps, contents, parent process, network connection, and account context
before quarantine or removal.

## 21. Binary and malware triage

Use detached or isolated systems for potentially malicious files. Do not
execute samples unless a controlled lab and cleanup plan are approved.

```bash
file suspicious
stat suspicious
sha256sum suspicious
sha1sum suspicious
md5sum suspicious
exiftool suspicious
xxd suspicious | head
strings -a suspicious
strings -a -el suspicious
strings -a suspicious | sort -u
readelf -h suspicious
readelf -l suspicious
readelf -d suspicious
readelf -n suspicious
readelf -S suspicious
readelf -s suspicious | sort
objdump -d suspicious
objdump -p suspicious
nm -D suspicious
ldd suspicious
checksec --file=suspicious
```

Compare a binary or script with package metadata:

```bash
dpkg-query -S /usr/bin/tool
dpkg -V package-name
rpm -qf /usr/bin/tool
rpm -V package-name
sudo debsums package-name
sha256sum /usr/bin/tool
```

Scan files with locally approved engines:

```bash
sudo clamscan --infected --recursive --log=clam.log suspicious/
sudo freshclam
sudo yara --recurse /ruleset suspicious
sudo yara -r /ruleset suspicious
```

For scripts and archives:

```bash
head -n 30 suspicious.sh
tail -n 30 suspicious.sh
bash -n suspicious.sh
python3 -m py_compile suspicious.py
tar -tvf suspicious.tar
unzip -l suspicious.zip
unrar l suspicious.rar
7z l suspicious.7z
binwalk suspicious.bin
```

## 22. Memory and disk acquisition

Follow your legal, organizational, and evidence-handling procedures. These
examples document acquisition concepts; use approved tools and verify storage
capacity and write rates before collection.

Volatile memory:

```bash
sudo uname -a
cat /proc/kallsyms
sudo cat /proc/iomem
sudo cat /proc/swaps
sudo avml evidence-memory.lime
sudo lime-tool memory evidence-memory.lime
sudo insmod lime.ko
```

If a separate memory capture tool is not approved, do not fall back to ad hoc
`/dev/mem` access or untested kernel modules.

Live disk and volume identification:

```bash
lsblk -e7 -o NAME,SIZE,FSTYPE,FSMOUNTPOINTS,MODEL,SERIAL
sudo lsblk -bio NAME,RO,SIZE,TYPE,MOUNTPOINT
sudo fdisk -l
sudo parted -l
sudo sfdisk --dump /dev/sda
findmnt
sudo cryptsetup status encrypted-volume
sudo dmsetup ls --tree
```

Read-only acquisition with `dc3dd`:

```bash
sudo dc3dd if=/dev/sdX of=/approved/evidence/disk.img \
  hash=sha256 log=/approved/evidence/disk-acquisition.log
```

Use `ddrescue` for a failing disk only in an authorized forensic workflow:

```bash
sudo ddrescue -b 512 -v /dev/sdX disk.img disk.map
sha256sum disk.img
```

Collect filesystem metadata where write-freezing is not possible:

```bash
sudo findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo debugfs -R 'stats' /dev/sdX
sudo dumpe2fs -h /dev/sdX
sudo tune2fs -l /dev/sdX
sudo xfs_info /dev/mapper/volume
sudo btrfs filesystem usage /mnt/evidence
```

Never run destructive filesystem utilities, mount data with write access, or
execute a sample found during acquisition on the acquisition host.

## 23. Process and network forensics

Capture a process snapshot and correlate it with executable, command line,
open files, network sockets, and ancestry:

```bash
ps auxww
ps -eo user,pid,ppid,lstart,%cpu,%mem,args
ps -eo pid,ppid,user,stat,etimes,cmd --sort=pid
pstree -ap
pgrep -a -u root
sudo lsof -nP
sudo lsof -nP -i
sudo lsof -nP -p 1234
sudo lsof -nP /path/to/file
sudo lsof -nP +D /var/www
sudo ls -l /proc/1234/exe
sudo tr '\0' ' ' </proc/1234/cmdline
sudo cat /proc/1234/status
sudo cat /proc/1234/environ
sudo ls -la /proc/1234/fd
sudo readlink -f /proc/1234/cwd
sudo readlink -f /proc/1234/root
sudo cat /proc/1234/maps
sudo cat /proc/1234/mountinfo
sudo cat /proc/net/tcp
sudo cat /proc/net/udp
```

Correlate network connections with process IDs:

```bash
sudo ss -peanut
sudo ss -tnp
sudo ss -unp
sudo ss -tp dst 192.0.2.10
sudo netstat -apeen
sudo nethogs eth0
sudo iftop -i eth0
sudo bpftrace -e 'tracepoint:tcp:tcp_retransmit_skb { printf("%s\n", comm); }'
```

Use `/proc` and socket output as volatile observations; process names can be
changed or hidden by privileged malware.

## 24. BPF and advanced tracing

Use kernel tracing tools on controlled systems and minimize collection scope.
Some tools require privileged access and may affect performance.

```bash
sudo trace-cmd list
sudo trace-cmd record -p function_graph ping -c 1 192.0.2.10
sudo trace-cmd report
sudo perf top
sudo perf stat -a -- sleep 10
sudo perf record -a -g -- sleep 10
sudo perf report
sudo perf probe -x /usr/bin/tool -a suspicious_function
sudo perf probe -l
sudo perf trace
sudo perf trace -p 1234
sudo bpftrace -l 'tracepoint:syscalls:sys_enter_*'
sudo bpftool prog list
sudo bpftool map list
sudo bpftool net
sudo bpftool perf list
```

Examples of narrow bpftrace checks:

```bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_execve { join(args.argv); }'
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args.filename)); }'
sudo bpftrace -e 'kprobe:vfs_read { @bytes = hist(arg2); }'
```

Review and unload tracing resources after collection:

```bash
sudo bpftool prog show
sudo bpftool prog detach pinned /sys/fs/bpf/prog
sudo bpftool prog pin id 123 /sys/fs/bpf/prog
sudo bpftool prog unpin pinned /sys/fs/bpf/prog
```

## 25. Rapid incident collection

Use a case-specific script or approved evidence tool instead of ad hoc manual
collection when consistency and provenance matter. Keep the output outside the
affected system when policy permits.

```bash
mkdir -p incident-$(date -u +%Y%m%dT%H%M%SZ)
cd incident-*
mkdir -p metadata
date -u | tee metadata/time.txt
hostname | tee metadata/hostname.txt
uname -a | tee metadata/kernel.txt
uptime | tee metadata/uptime.txt
id | tee metadata/id.txt
ip address | tee metadata/addresses.txt
ip route | tee metadata/routes.txt
ss -peanut | tee metadata/sockets.txt
ps auxww | tee metadata/processes.txt
lsmod | tee metadata/modules.txt
systemctl --failed --all | tee metadata/failed-services.txt
sudo journalctl --no-pager | tee metadata/journal.txt
sudo lsof -nP | tee metadata/open-files.txt
sudo find /tmp /var/tmp /dev/shm -xdev -type f -ls |
  tee metadata/suspicious-temporary-files.txt
find / -xdev -type f -perm -4000 -ls 2>/dev/null |
  tee metadata/setuid-files.txt
sha256sum metadata/* > metadata/sha256.txt
tar -czvf ../incident-collection.tar.gz .
sha256sum ../incident-collection.tar.gz
```

The collection above writes files on the host and may alert running malware.
On a production incident, first validate the procedure with the incident
command and preservation lead.

## 26. Quick incident-response checklist

1. Record the UTC or configured-system time and confirm its source.
2. Record the analyst, case identifier, authorization, and scope.
3. Preserve volatile data before reboot or shutdown where policy requires it.
4. Capture running processes, network connections, users, mounts, and logs.
5. Hash evidence files and maintain a chain-of-custody record.
6. Avoid changes that overwrite, modify, or delete evidence.
7. Correlate host, network, identity, application, and cloud telemetry.
8. Document commands, timestamps, and observations without applying fixes until
   containment and evidence requirements are satisfied.

Example read-only information snapshot:

```bash
date -u
hostname
uname -a
id
uptime
ss -tulpn
ip address
ip route
last -n 20
sudo journalctl --since "2 hours ago" --no-pager
```

## 27. Web and API security testing

Run web and API tests only within an explicit authorization, rate limit, and
scope. Passive HTTP inspection is safer than brute force or destructive input
testing.

```bash
curl -L -D headers.txt -o response.html https://example.com
curl --request OPTIONS https://api.example.com
curl --header "Accept: application/json" https://api.example.com/v1
curl --header "Authorization: Bearer <approved-token>" \
  https://api.example.com/v1/users
curl --user-agent "Authorized-Assessment" https://example.com
curl --fail-with-body --show-error https://api.example.com/v1/status
curl -X POST https://api.example.com/v1/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"test","password":"<test-only>"}'
curl --cert client.pem --key client-key.pem https://example.com
wget --spider --server-response https://example.com
```

Browser-independent proxy capture and traffic review:

```bash
mitmproxy
mitmproxy --mode regular
mitmweb
wireshark
tshark -r authorized-capture.pcap
tshark -Y 'http.request or http.response' -r authorized-capture.pcap
tcpdump -A -s0 -i eth0 'tcp port 80'
tcpdump -nn -i eth0 'tcp port 443'
```

Directory, virtual-host, API, and parameter discovery:

```bash
ffuf -u https://example.com/FUZZ -w /usr/share/wordlists/common.txt
ffuf -u https://example.com -H 'Host: FUZZ.example.com' \
  -w /usr/share/wordlists/subdomains.txt
ffuf -u https://api.example.com/FUZZ -w endpoints.txt \
  -H 'Authorization: Bearer <approved-token>'
gobuster dir -u https://example.com -w /usr/share/wordlists/common.txt
gobuster dns -d example.com -w subdomains.txt
gobuster vhost -u https://example.com -w subdomains.txt
feroxbuster -u https://example.com
nikto -h https://example.com
testssl.sh example.com:443
nuclei -u https://example.com -tags exposure,misconfig
sqlmap -u 'https://example.com/item?id=1' --batch --risk=1 --level=1
```

Inspect JSON and API schemas safely:

```bash
jq '.' response.json
jq -r '.items[].id' response.json
jq 'keys' openapi.json
jq '.paths | keys' openapi.json
swagger-cli validate openapi.yaml
vacuum lint openapi.yaml
schemathesis run http://127.0.0.1/openapi.json
```

Stop testing if rate limits, outages, or unexpected data exposure occur.
Record the HTTP method, path, authorization, test time, request ID, and result.

## 28. DNS and certificate investigation

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com CNAME
dig example.com SOA
dig @8.8.8.8 example.com ANY
dig +trace example.com
dig +short NS example.com
dig +short TXT example.com
dig axfr example.com @ns1.example.com
host example.com
whois example.com
resolvectl query example.com
nmcli dev show
getent ahostsv4 example.com
getent ahostsv6 example.com
```

Certificate and TLS metadata:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null |
  openssl x509 -noout -text -subject -issuer -serial -dates \
    -fingerprint -sha256
openssl s_client -showcerts -connect example.com:443 \
  -servername example.com </dev/null
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt certificate.pem
certspotter -v
```

Zone transfers must be attempted only with the zone owner's written
authorization. Public DNS enumeration should respect provider limits and
organization policy.

## 29. Wireless security assessment

Use wireless tools only on networks you own or are explicitly authorized to
assess. Avoid denial-of-service, forced deauthentication, or credential
capture on third-party networks.

```bash
iw dev
iw dev wlan0 info
iw dev wlan0 link
iw dev wlan0 scan
iwlist wlan0 scan
nmcli device wifi list
nmcli -f SSID,BSSID,SECURITY,SIGNAL,CHAN,FREQ device wifi list
rfkill list
rfkill unblock wlan
airmon-ng
airmon-ng check
airmon-ng start wlan0
iwconfig
airodump-ng wlan0mon
airodump-ng --bssid <authorized-bssid> --channel 6 wlan0mon
wash -i wlan0mon
aireplay-ng --test wlan0mon
```

When a capture is authorized, preserve metadata and WPS/handshake evidence
without interfering with real users:

```bash
tshark -i wlan0mon -f 'wlan'
tcpdump -i wlan0mon -nn -w authorized-wireless.pcap
capinfos authorized-wireless.pcap
```

## 30. Cloud and identity investigation

Install and use each provider CLI only for approved accounts and regions.
Prefer read-only credential modes and short-lived sessions.

AWS:

```bash
aws sts get-caller-identity
aws configure list
aws iam list-users
aws iam list-roles
aws iam get-account-summary
aws iam generate-credential-report
aws iam get-credential-report
aws ec2 describe-instances
aws ec2 describe-security-groups
aws ec2 describe-network-acls
aws cloudtrail lookup-events
aws cloudtrail list-trails
aws s3 ls
aws s3api list-buckets
aws s3api get-public-access-block --bucket <approved-bucket>
aws guardduty list-detectors
aws organizations list-accounts
```

Microsoft Azure:

```bash
az login
az account show
az account list
az group list
az resource list
az vm list
az network nsg list
az network nsg rule list
az ad signed-in-user show
az ad user list
az ad group list
az role assignment list
az monitor activity-log list
az security alert list
```

Google Cloud:

```bash
gcloud auth list
gcloud config list
gcloud config get-value project
gcloud projects list
gcloud iam roles list
gcloud iam service-accounts list
gcloud compute instances list
gcloud compute firewall-rules list
gcloud logging read 'severity>=WARNING' --limit=100
gcloud asset search-all-resources
```

Identity providers and web identity controls:

```bash
oidc-cli
kubelogin
vault status
vault auth list
vault policy list
vault secrets list
```

Never print, upload, or commit access keys, session tokens, cookies, or
service-account credentials. Store provider audit output as sensitive evidence.

## 31. SIEM and log pipelines

Use command-line clients to verify collection, parsing, indexes, routing,
ingest health, and alert context.

```bash
splunk search 'index=* earliest=-1h | stats count by sourcetype'
splunk list index
splunk list cluster
splunk cmd btool inputs list --debug
elasticdump --input=http://localhost:9200/index --output=$
curl -s -u elastic:'<approved>' http://localhost:9200/_cluster/health?pretty
curl -s -u elastic:'<approved>' http://localhost:9200/_cat/indices?v
curl -s -u elastic:'<approved>' http://localhost:9200/_cat/aliases?v
curl -s http://localhost:9090/api/v1/status/config
curl -s http://localhost:9090/api/v1/targets
```

OpenTelemetry and log collectors:

```bash
otelcol --config=otel-config.yaml
sudo systemctl status filebeat
sudo filebeat test config
sudo filebeat test output
sudo filebeat modules list
sudo filebeat modules enable auditd
sudo systemctl status fluent-bit
sudo fluent-bit -c /etc/fluent-bit/fluent-bit.conf --dry-run
sudo journalctl -u filebeat --no-pager
sudo journalctl -u fluent-bit --no-pager
```

Validate local log parsing:

```bash
log2timeline.py --status-file timeline.status evidence/
log2timeline.py -o evidence.plaso evidence/
psort.py -o l2tcsv evidence.plaso -w timeline.csv
evtx_dump -o json security.evtx
usnjrnl2csv \$LogFile
```

## 32. Threat hunting

Start with a hypothesis, affected scope, time window, and baseline. Compare
answers across endpoint, network, identity, and application telemetry.

```bash
osqueryi
osqueryi 'SELECT * FROM processes;'
osqueryi 'SELECT pid,name,path,cmdline FROM processes;'
osqueryi 'SELECT * FROM listening_ports;'
osqueryi 'SELECT * FROM logged_in_users;'
osqueryi 'SELECT * FROM last;'
osqueryi 'SELECT * FROM suid_bin;'
osqueryi 'SELECT * FROM crontab;'
osqueryi 'SELECT * FROM systemd_units WHERE active_state="active";'
osqueryi 'SELECT * FROM shell_history;'
osqueryi 'SELECT * FROM browser_history;'
osqueryi 'SELECT * FROM yara;'
```

Use EDR, SIEM, or Zeek data with approved queries:

```bash
zeek -r authorized-capture.pcap
zeek-cut uid id.orig_h id.resp_h id.resp_p service < conn.log
cat conn.log | zeek-cut ts id.orig_h id.resp_h id.resp_p
cat dns.log | zeek-cut ts id.orig_h query answers
cat ssl.log | zeek-cut ts id.orig_h id.resp_h server_name
suricata -r authorized-capture.pcap -l suricata-output
suricata -T -c /etc/suricata/suricata.yaml
sudo suricata -r authorized-capture.pcap -S approved.rules
```

Search DNS and web indicators while preserving original evidence:

```bash
rg -i 'powershell|invoke-webrequest|certutil|mimikatz|encodedcommand' \
  authorized-log-directory
rg -i 'passwd|shadow|authorized_keys|/bin/sh|bash -c' authorized-log-directory
grep -RInE 'curl|wget|nc |socat|python.*socket' /var/log
sudo journalctl -k --since '-24 hours' --no-pager
sudo journalctl _COMM=ssh --since '-24 hours' --no-pager
```

## 33. Vulnerability management

Limit scanner targets to approved assets and maintenance windows. Use
authenticated scans where policy permits.

```bash
nmap -sT -Pn -T2 -p- -oA approved-scan 192.0.2.0/24
nmap -sV --script 'safe and default' -oA detailed-scan 192.0.2.10
nmap -sU -T2 --top-ports 100 -oA udp-scan 192.0.2.10
nmap --script ssl-cert,ssl-enum-ciphers -p 443 192.0.2.10
openvas-cli
gvm-cli socket --xml '<get_version/>'
greenbone-cli
nessuscli
trivy fs --security-checks vuln,secret,config .
trivy image vulnerable/image:tag
trivy k8s --report summary cluster
grype dir:.
grype image:vulnerable-tag
syft dir:. -o cyclonedx-json
lynis audit system
```

Package and dependency auditing:

```bash
npm audit
npm audit --omit=dev
pip-audit
pip-audit -r requirements.txt
bundle audit
composer audit
dotnet list package --vulnerable
cargo audit
govulncheck ./...
```

Infrastructure-as-code and secret scanning:

```bash
checkov -d .
tfsec .
terrascan scan -d .
ansible-lint .
kube-bench run
kubesec scan pod.yaml
gitleaks detect --source .
gitleaks git --log-opts="--all"
trufflehog filesystem .
trufflehog git https://github.com/example/repository
semgrep --config=auto .
bandit -r .
```

Do not publish vulnerability details or credentials found in source or
deployed systems without the organization's disclosure process.

## 34. Defensive automation and reporting

Use shell or Python automation only after testing against approved test data.
Fail safely, preserve evidence, and avoid destructive defaults.

```bash
python3 -m compileall .
python3 -m pip check
python3 -m pytest
python3 script.py --authorized-only
ruff check .
mypy .
shellcheck script.sh
yq '.' configuration.yaml
yamllint .
jq -r '.findings[] | [.id,.severity,.asset] | @tsv' findings.json
csvkit -n findings.csv
csvcut -c severity,asset findings.csv
column -t
bat -n evidence.txt
fzf
```

Generate a concise report and checksums:

```bash
mkdir -p report
date -u > report/collection-time.txt
uname -a >> report/collection-time.txt
sha256sum report/* > report/report-checksums.sha256
tar -czvf report.tar.gz report/
sha256sum report.tar.gz
```

Monitoring and scheduled controls:

```bash
watch -n 5 'sudo ss -peanut'
watch -n 10 'systemctl --failed --all'
watch -n 30 'df -h'
systemd-analyze security suspicious.service
systemd-analyze blame
systemd-analyze critical-chain
systemctl cat suspicious.service
```

Store scripts under version control, use least-privilege service accounts,
validate output before action, and require human approval for containment or
remediation that affects availability.
