# 🔥 Unix/Linux ระดับกลาง - ก้าวสู่มืออาชีพ

> **2025 Edition**: รวม Modern Tools + Best Practices ล่าสุด!

## 📚 เนื้อหาในบทนี้

พร้อมก้าวขึ้นสู่ระดับมืออาชีพแล้วใช่มั้ย?

- Shell Scripting ขั้นสูง
- Regular Expressions (Regex) แบบละเอียด
- Package Management (apt, yum, dnf, pacman)
- Systemd และ Service Management
- Networking Tools
- User และ Group Management
- Modern Tools ใหม่ล่าสุดใน 2025

---

## 📜 Shell Scripting ขั้นสูง

### Variables และ Data Types

```bash
#!/bin/bash

# ตัวแปรพื้นฐาน
name="Somchai"
age=25
salary=50000.50

# String Operations
full_name="${name} Raksriaksorn"
echo "ชื่อเต็ม: $full_name"

# String Length
echo "ความยาว: ${#name} characters"

# Substring
echo "3 ตัวแรก: ${name:0:3}"

# Replace
text="Hello World"
echo ${text/World/Thailand}    # Hello Thailand

# Upper/Lower Case (Bash 4+)
echo ${name^^}    # SOMCHAI
echo ${name,,}    # somchai

# Default Value
echo ${undefined_var:-"ค่า default"}
echo ${undefined_var:="ตั้งค่าถ้ายังไม่มี"}
```

### Arrays

```bash
#!/bin/bash

# สร้าง Array
fruits=("apple" "banana" "orange" "grape")

# เข้าถึงสมาชิก
echo ${fruits[0]}           # apple
echo ${fruits[@]}           # ทั้งหมด
echo ${#fruits[@]}          # จำนวนสมาชิก

# เพิ่มสมาชิก
fruits+=("mango")

# วนลูป
for fruit in "${fruits[@]}"; do
    echo "ผลไม้: $fruit"
done

# วนลูปแบบมี index
for i in "${!fruits[@]}"; do
    echo "[$i] ${fruits[$i]}"
done

# Associative Arrays (Dictionary)
declare -A person
person[name]="Somchai"
person[age]=25
person[city]="Bangkok"

echo "${person[name]} อายุ ${person[age]} ปี อยู่ ${person[city]}"

# วนลูป Associative Array
for key in "${!person[@]}"; do
    echo "$key: ${person[$key]}"
done
```

### Functions

```bash
#!/bin/bash

# Function พื้นฐาน
greet() {
    echo "สวัสดี $1"
}

greet "สมชาย"

# Function with Return Value
add() {
    local result=$(( $1 + $2 ))
    echo $result
}

sum=$(add 10 20)
echo "ผลรวม: $sum"

# Function with Multiple Returns
divide() {
    local quotient=$(( $1 / $2 ))
    local remainder=$(( $1 % $2 ))
    echo "$quotient $remainder"
}

read -r q r <<< $(divide 17 5)
echo "17 / 5 = $q เหลือ $r"

# Function with Error Handling
safe_divide() {
    if [ $2 -eq 0 ]; then
        echo "Error: ห้ามหารด้วยศูนย์!" >&2
        return 1
    fi
    echo $(( $1 / $2 ))
    return 0
}

if result=$(safe_divide 10 2); then
    echo "ผลลัพธ์: $result"
else
    echo "เกิดข้อผิดพลาด"
fi
```

### Control Flow ขั้นสูง

```bash
#!/bin/bash

# Case Statement
case "$1" in
    start)
        echo "เริ่มต้น service..."
        ;;
    stop)
        echo "หยุด service..."
        ;;
    restart)
        echo "รีสตาร์ท service..."
        ;;
    *)
        echo "Usage: $0 {start|stop|restart}"
        exit 1
        ;;
esac

# Select Menu
echo "เลือกภาษา:"
select lang in "ไทย" "English" "日本語" "Quit"; do
    case $lang in
        "ไทย")
            echo "คุณเลือกภาษาไทย"
            break
            ;;
        "English")
            echo "You selected English"
            break
            ;;
        "日本語")
            echo "日本語を選びました"
            break
            ;;
        "Quit")
            break
            ;;
        *)
            echo "เลือกไม่ถูกต้อง"
            ;;
    esac
done

# While Loop with Read
while IFS=',' read -r name age city; do
    echo "ชื่อ: $name, อายุ: $age, เมือง: $city"
done < data.csv

# Until Loop
counter=0
until [ $counter -gt 5 ]; do
    echo "Counter: $counter"
    ((counter++))
done
```

### Error Handling

```bash
#!/bin/bash

# Exit on Error
set -e    # หยุดเมื่อคำสั่งผิดพลาด
set -u    # หยุดเมื่อใช้ตัวแปรที่ไม่มี
set -o pipefail    # หยุดเมื่อ pipeline ผิดพลาด

# หรือใช้แบบนี้
set -euo pipefail

# Trap - จับ Signal และ Error
cleanup() {
    echo "กำลังทำความสะอาด..."
    rm -f /tmp/tempfile.*
}

trap cleanup EXIT
trap 'echo "ถูก interrupt!"; exit 1' INT TERM

# Logging Function
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*" | tee -a script.log
}

log "เริ่มต้น script"

# Error Function
error() {
    echo "ERROR: $*" >&2
    exit 1
}

[ -f "required_file.txt" ] || error "ไม่พบไฟล์ที่จำเป็น"
```

---

## 🔍 Regular Expressions (Regex) แบบละเอียด

### Regex พื้นฐาน

```bash
#!/bin/bash

# ใช้ =~ operator
text="My email is john@example.com"

if [[ $text =~ ([a-zA-Z0-9]+)@([a-zA-Z0-9]+)\.([a-z]+) ]]; then
    echo "พบ email: ${BASH_REMATCH[0]}"
    echo "Username: ${BASH_REMATCH[1]}"
    echo "Domain: ${BASH_REMATCH[2]}"
    echo "TLD: ${BASH_REMATCH[3]}"
fi

# Validate Input
validate_phone() {
    local phone=$1
    if [[ $phone =~ ^0[0-9]{1,2}-[0-9]{3}-[0-9]{4}$ ]]; then
        echo "เบอร์โทรศัพท์ถูกต้อง"
        return 0
    else
        echo "เบอร์โทรศัพท์ไม่ถูกต้อง"
        return 1
    fi
}

validate_phone "081-234-5678"
validate_phone "12-345-6789"  # ไม่ถูกต้อง
```

### ใช้ grep กับ Regex

```bash
# Basic Regex
grep 'error' file.txt               # หาคำว่า error
grep '^error' file.txt              # ขึ้นต้นด้วย error
grep 'error$' file.txt              # ลงท้ายด้วย error

# Extended Regex (-E)
grep -E '(error|warning)' file.txt  # หา error หรือ warning
grep -E '\b[0-9]{3}\b' file.txt     # หาตัวเลข 3 หลัก
grep -E '^[A-Z]' file.txt           # ขึ้นต้นด้วยตัวพิมพ์ใหญ่

# Perl Regex (-P)
grep -P '\d{3}-\d{3}-\d{4}' file.txt    # หาเบอร์โทร
grep -P '(?<=Price: )\d+' file.txt      # Lookbehind assertion

# ตัวอย่างจริง: หา IP Address
grep -oE '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' access.log

# หา Email
grep -oE '\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b' contacts.txt

# หา URL
grep -oE 'https?://[^ ]+' webpage.html
```

### sed กับ Regex

```bash
# แทนที่แบบ Pattern
sed 's/[0-9]\+/NUMBER/g' file.txt          # แทนตัวเลขด้วย NUMBER
sed 's/\b[A-Z]/*/g' file.txt                # แทนตัวพิมพ์ใหญ่ด้วย *
sed 's/^\s\+//g' file.txt                   # ลบช่องว่างหน้าบรรทัด
sed 's/\s\+$//g' file.txt                   # ลบช่องว่างท้ายบรรทัด

# Capture Groups
sed 's/\([0-9]\{3\}\)-\([0-9]\{3\}\)/(\1) \2-/' phone.txt
# แปลง 081-234-5678 เป็น (081) 234-5678

# Multiple Commands
sed -e 's/foo/bar/g' -e 's/hello/hi/g' file.txt
```

---

## 📦 Package Management

### APT (Debian/Ubuntu)

```bash
# อัพเดท Package List
sudo apt update

# อัพเกรด Packages
sudo apt upgrade
sudo apt full-upgrade    # อัพเกรดแบบจัดการ dependencies ให้

# ติดตั้ง Package
sudo apt install nginx
sudo apt install nginx mysql-server php

# ลบ Package
sudo apt remove nginx              # ลบแต่เก็บ config
sudo apt purge nginx               # ลบทั้งหมดรวม config
sudo apt autoremove                # ลบ dependencies ที่ไม่ใช้แล้ว

# ค้นหา Package
apt search nginx
apt list --installed              # ดูที่ติดตั้งแล้ว
apt show nginx                    # ดูรายละเอียด

# ล้าง Cache
sudo apt clean
sudo apt autoclean
```

### DNF/YUM (RHEL/Fedora/CentOS)

```bash
# อัพเดท
sudo dnf update
sudo dnf upgrade

# ติดตั้ง
sudo dnf install nginx
sudo dnf install -y nginx    # ไม่ถาม

# ลบ
sudo dnf remove nginx
sudo dnf autoremove

# ค้นหา
dnf search nginx
dnf list installed
dnf info nginx

# History
dnf history
dnf history undo last        # ยกเลิกการติดตั้งล่าสุด
```

### Snap (Universal Package)

```bash
# ติดตั้ง
sudo snap install code --classic
sudo snap install vlc

# ดูรายการ
snap list

# อัพเดท
sudo snap refresh
sudo snap refresh code

# ลบ
sudo snap remove code

# ค้นหา
snap find "text editor"
```

---

## ⚙️ Systemd และ Service Management

### systemctl - จัดการ Services

```bash
# ดูสถานะ Service
systemctl status nginx

# เริ่ม/หยุด/รีสตาร์ท
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx         # รีโหลด config โดยไม่หยุด

# Enable/Disable (เปิดตอน boot)
sudo systemctl enable nginx
sudo systemctl disable nginx
sudo systemctl is-enabled nginx

# ดู Services ทั้งหมด
systemctl list-units --type=service
systemctl list-units --type=service --state=running

# ดู Logs
sudo journalctl -u nginx
sudo journalctl -u nginx -f         # ติดตาม real-time
sudo journalctl -u nginx --since "1 hour ago"
sudo journalctl -u nginx --since "2025-01-15 10:00"
```

### สร้าง Service ของตัวเอง

```bash
# สร้างไฟล์ Service
sudo nano /etc/systemd/system/myapp.service

# เนื้อหา:
[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=myuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/start.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target

# โหลด Service ใหม่
sudo systemctl daemon-reload

# เปิดใช้งาน
sudo systemctl enable myapp
sudo systemctl start myapp
sudo systemctl status myapp
```

### Timer (ทดแทน Cron)

```bash
# สร้าง Timer
sudo nano /etc/systemd/system/backup.timer

[Unit]
Description=Backup Timer

[Timer]
OnCalendar=daily
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target

# สร้าง Service
sudo nano /etc/systemd/system/backup.service

[Unit]
Description=Backup Service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh

# เปิดใช้ Timer
sudo systemctl enable backup.timer
sudo systemctl start backup.timer
sudo systemctl list-timers
```

---

## 🌐 Networking Tools

### การดูข้อมูล Network

```bash
# IP Address
ip addr show
ip a                    # แบบสั้น
ip addr show eth0       # ดูเฉพาะ interface

# Routing Table
ip route show
ip route get 8.8.8.8   # ดู route ไป destination

# Network Statistics
netstat -tuln          # ดู listening ports
ss -tuln               # เหมือนกัน แต่เร็วกว่า (แนะนำ)
ss -tupn               # แสดง process ที่ใช้พอร์ต

# ดูการเชื่อมต่อ
ss -tan                # ดู TCP connections
ss -uan                # ดู UDP connections
```

### การทดสอบ Network

```bash
# Ping
ping google.com
ping -c 4 google.com           # 4 ครั้ง
ping -i 0.2 google.com         # ทุก 0.2 วินาที

# DNS Lookup
nslookup google.com
dig google.com
dig google.com +short
dig google.com MX              # ดู Mail server

# Trace Route
traceroute google.com
tracepath google.com

# Port Scan (ต้องติดตั้ง nmap)
nmap localhost
nmap -p 1-1000 192.168.1.1
nmap -sV 192.168.1.0/24        # Scan subnet

# Test Port
nc -zv google.com 80           # ทดสอบว่าพอร์ต 80 เปิดหรือไม่
telnet google.com 80

# Download Speed Test
curl -o /dev/null http://speedtest.tele2.net/10MB.zip
wget -O /dev/null http://speedtest.tele2.net/10MB.zip
```

### การใช้ curl และ wget

```bash
# curl - Download
curl https://example.com
curl -o file.html https://example.com
curl -O https://example.com/file.pdf       # ใช้ชื่อเดิม

# curl - API
curl https://api.github.com/users/octocat
curl -H "Authorization: Bearer TOKEN" https://api.example.com
curl -X POST -d '{"name":"test"}' -H "Content-Type: application/json" https://api.example.com

# curl - Upload
curl -F "file=@photo.jpg" https://example.com/upload

# wget - Download
wget https://example.com/file.pdf
wget -c https://example.com/bigfile.zip    # Resume download
wget -r -l 2 https://example.com           # Recursive download
```

---

## 👥 User และ Group Management

### จัดการ Users

```bash
# เพิ่ม User
sudo useradd -m -s /bin/bash john          # -m สร้าง home, -s กำหนด shell
sudo useradd -m -G sudo,docker john        # เพิ่มเข้า groups
sudo passwd john                            # ตั้งรหัสผ่าน

# แก้ไข User
sudo usermod -aG docker john               # เพิ่มเข้า docker group
sudo usermod -s /bin/zsh john              # เปลี่ยน shell
sudo usermod -L john                        # ล็อค account
sudo usermod -U john                        # ปลดล็อค account

# ลบ User
sudo userdel john                          # ลบแต่เก็บ home
sudo userdel -r john                       # ลบทั้งหมดรวม home

# ดู User Info
id john
finger john
cat /etc/passwd | grep john
```

### จัดการ Groups

```bash
# สร้าง Group
sudo groupadd developers

# เพิ่ม User เข้า Group
sudo usermod -aG developers john
sudo gpasswd -a john developers            # อีกวิธี

# ลบ User จาก Group
sudo gpasswd -d john developers

# ดู Groups
groups john
cat /etc/group | grep developers

# ลบ Group
sudo groupdel developers
```

### Sudo Configuration

```bash
# แก้ไข sudo config
sudo visudo

# เพิ่ม User ให้ใช้ sudo ได้
john ALL=(ALL:ALL) ALL

# อนุญาตโดยไม่ต้องใส่รหัสผ่าน
john ALL=(ALL) NOPASSWD: ALL

# อนุญาตเฉพาะคำสั่งบางตัว
john ALL=(ALL) NOPASSWD: /usr/bin/systemctl, /usr/bin/docker

# ดู sudo privileges
sudo -l
```

---

## 🚀 Modern Tools (2025)

### 1. fzf - Fuzzy Finder

```bash
# ติดตั้ง
sudo apt install fzf  # Ubuntu/Debian
brew install fzf      # macOS

# ใช้งานพื้นฐาน
fzf                   # หาไฟล์
cat file.txt | fzf    # หาในข้อความ

# ผสมกับคำสั่งอื่น
vim $(fzf)            # เปิดไฟล์ที่เลือก
cd $(find . -type d | fzf)    # cd ไปโฟลเดอร์ที่เลือก

# ค้นหาใน history
history | fzf

# ตั้ง Keybindings (เพิ่มใน ~/.bashrc)
[ -f ~/.fzf.bash ] && source ~/.fzf.bash
# Ctrl+R - history search
# Ctrl+T - file search
# Alt+C - cd to directory
```

### 2. ripgrep (rg) - Grep แบบเร็ว

```bash
# ติดตั้ง
sudo apt install ripgrep

# ใช้งาน
rg "pattern"
rg "error" /var/log
rg -i "error"                  # case-insensitive
rg -l "TODO"                   # แสดงเฉพาะชื่อไฟล์
rg --type py "def main"        # ค้นหาเฉพาะไฟล์ Python
rg -g "*.md" "documentation"   # ค้นหาเฉพาะ .md files
```

### 3. bat - cat แบบสวย

```bash
# ติดตั้ง
sudo apt install bat    # Ubuntu/Debian (คำสั่งอาจเป็น batcat)
brew install bat        # macOS

# ใช้งาน
bat file.txt
bat *.py                # แสดงหลายไฟล์
bat --style=numbers,changes file.txt
```

### 4. exa - ls สมัยใหม่

```bash
# ติดตั้ง
sudo apt install exa
brew install exa

# ใช้งาน
exa                     # เหมือน ls
exa -l                  # long format
exa -la                 # แสดงไฟล์ซ่อน
exa --tree              # แสดงแบบ tree
exa --icons             # แสดง icons (ต้องมี Nerd Font)
```

### 5. tldr - Man Pages แบบง่าย

```bash
# ติดตั้ง
sudo apt install tldr
npm install -g tldr

# ใช้งาน
tldr tar
tldr docker
tldr git-commit
```

---

## 🎯 ตัวอย่างโปรเจกต์จริง

### 1. System Monitor Script

```bash
#!/bin/bash

# System Monitor with Colors

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

echo -e "${GREEN}=== System Monitor ===${NC}"
echo "เวลา: $(date)"
echo

# CPU Usage
echo -e "${YELLOW}📊 CPU Usage:${NC}"
top -bn1 | grep "Cpu(s)" | awk '{print "  " $2 "%"}'

# Memory
echo -e "${YELLOW}🧠 Memory:${NC}"
free -h | awk '/^Mem:/ {printf "  Used: %s / %s (%.2f%%)\n", $3, $2, ($3/$2)*100}'

# Disk
echo -e "${YELLOW}💾 Disk:${NC}"
df -h / | awk 'NR==2 {printf "  Used: %s / %s (%s)\n", $3, $2, $5}'

# Load Average
echo -e "${YELLOW}⚡ Load Average:${NC}"
uptime | awk -F'load average:' '{print "  " $2}'

# Top Processes
echo -e "${YELLOW}🔥 Top 5 Processes (CPU):${NC}"
ps aux --sort=-%cpu | head -6 | tail -5 | awk '{printf "  %-20s %5s%%\n", $11, $3}'
```

### 2. Automated Backup with Rotation

```bash
#!/bin/bash

# Configuration
SOURCE="/home/user/important"
BACKUP_DIR="/backup"
MAX_BACKUPS=7
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup
echo "🔄 Starting backup..."
tar -czf "$BACKUP_DIR/backup_$DATE.tar.gz" "$SOURCE" 2>/dev/null

if [ $? -eq 0 ]; then
    echo "✅ Backup completed: backup_$DATE.tar.gz"

    # Cleanup old backups
    BACKUP_COUNT=$(ls -1 "$BACKUP_DIR"/backup_*.tar.gz | wc -l)

    if [ $BACKUP_COUNT -gt $MAX_BACKUPS ]; then
        REMOVE_COUNT=$((BACKUP_COUNT - MAX_BACKUPS))
        echo "🧹 Removing $REMOVE_COUNT old backups..."

        ls -1t "$BACKUP_DIR"/backup_*.tar.gz | tail -n $REMOVE_COUNT | xargs rm -f
    fi

    echo "📊 Total backups: $(ls -1 "$BACKUP_DIR"/backup_*.tar.gz | wc -l)"
else
    echo "❌ Backup failed!"
    exit 1
fi
```

---

## 🎓 สรุป

ในบทนี้เราได้เรียนรู้:

✅ Shell Scripting ขั้นสูง
✅ Regular Expressions แบบละเอียด
✅ Package Management
✅ Systemd และ Services
✅ Networking Tools
✅ User และ Group Management
✅ Modern Tools ใน 2025

---

**ก่อนหน้า**: [← Unix พื้นฐาน](04-Unix-Basics.md)
**ต่อไป**: [Unix ระดับสูง →](06-Unix-Advanced.md)

---

*Keep Learning! 🚀*
