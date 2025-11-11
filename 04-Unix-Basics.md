# 🐧 Unix/Linux พื้นฐาน - เริ่มต้นจากศูนย์

> **อัพเดทปี 2025**: ครอบคลุม 50+ คำสั่งพื้นฐาน + Modern Tools ใหม่ล่าสุด!

## 🎯 Unix/Linux คืออะไร?

Unix/Linux เป็นระบบปฏิบัติการที่เป็นพื้นฐานของ Internet, Servers, Supercomputers และแม้แต่ Android!

**ความจริงสั้นๆ**: ประมาณ 96.3% ของ Top 1 Million servers ใช้ Linux! 🌍

---

## 📦 Shell คืออะไร?

Shell คือโปรแกรมที่รับคำสั่งจากคุณและส่งให้ระบบปฏิบัติการทำงาน

### Shell ยอดนิยมใน 2025

- **Bash** (Bourne Again Shell) - มาตรฐาน, มีทุกที่
- **Zsh** (Z Shell) - ฟีเจอร์เยอะ, ปรับแต่งได้มาก ⭐
- **Fish** (Friendly Interactive Shell) - ใช้งานง่าย, auto-complete เจ๋ง
- **Dash** - เร็ว, เบา, ใช้ใน Scripts

```bash
# ดู Shell ปัจจุบัน
echo $SHELL

# ดู Shell ที่มีในระบบ
cat /etc/shells

# เปลี่ยน Shell (ถ้าติดตั้งแล้ว)
chsh -s /bin/zsh  # เปลี่ยนเป็น Zsh
```

---

## 🎨 คำสั่งพื้นฐานที่ต้องรู้

### 1. การ Navigate (เดินไปมา)

```bash
# pwd - Print Working Directory (ดูว่าอยู่ที่ไหน)
pwd
# Output: /home/username

# ls - List (ดูไฟล์และโฟลเดอร์)
ls
ls -l      # แสดงแบบละเอียด (long format)
ls -la     # แสดงไฟล์ซ่อนด้วย (all)
ls -lh     # แสดงขนาดแบบอ่านง่าย (human-readable)
ls -lt     # เรียงตามเวลา (time)
ls -lS     # เรียงตามขนาด (size)

# cd - Change Directory (เปลี่ยนโฟลเดอร์)
cd /home/username     # ไปที่ path เฉพาะ
cd ~                  # ไปที่ Home
cd -                  # กลับไปที่เดิม
cd ..                 # ขึ้นไป 1 ระดับ
cd ../..              # ขึ้นไป 2 ระดับ
cd /                  # ไปที่ Root
```

**มุกจำง่ายๆ**: `cd` ย่อมาจาก "Change Directory" ไม่ใช่ "Compact Disc" นะ! 😄

### 2. การจัดการไฟล์และโฟลเดอร์

```bash
# mkdir - Make Directory (สร้างโฟลเดอร์)
mkdir my_folder
mkdir -p projects/2025/january    # สร้างหลายระดับพร้อมกัน

# touch - สร้างไฟล์ว่างหรืออัพเดทเวลา
touch file.txt
touch file1.txt file2.txt file3.txt

# cp - Copy (คัดลอก)
cp source.txt destination.txt           # คัดลอกไฟล์
cp -r folder1 folder2                   # คัดลอกโฟลเดอร์ (recursive)
cp -v file.txt backup/                  # แสดงผล (verbose)
cp -i file.txt existing.txt             # ถามก่อนทับ (interactive)

# mv - Move/Rename (ย้าย/เปลี่ยนชื่อ)
mv old_name.txt new_name.txt           # เปลี่ยนชื่อ
mv file.txt /path/to/destination/      # ย้ายไฟล์
mv *.txt documents/                    # ย้ายหลายไฟล์

# rm - Remove (ลบ)
rm file.txt                            # ลบไฟล์
rm -r folder/                          # ลบโฟลเดอร์
rm -rf folder/                         # ลบแบบไม่ถาม (ระวัง!)
rm -i *.txt                            # ลบแบบถามทีละไฟล์
```

⚠️ **คำเตือน**: `rm -rf /` จะลบทุกอย่างในระบบ! อย่าทำเด็ดขาด!

### 3. การอ่านและดูไฟล์

```bash
# cat - แสดงเนื้อหาทั้งหมด
cat file.txt
cat file1.txt file2.txt               # แสดงหลายไฟล์
cat file1.txt file2.txt > combined.txt  # รวมไฟล์

# less - อ่านไฟล์แบบเลื่อนได้ (แนะนำสำหรับไฟล์ใหญ่)
less /var/log/syslog
# กด Space = เลื่อนลง, b = เลื่อนขึ้น, q = ออก, / = ค้นหา

# more - เหมือน less แต่เลื่อนได้แค่ลง
more file.txt

# head - แสดง 10 บรรทัดแรก
head file.txt
head -n 20 file.txt                  # แสดง 20 บรรทัดแรก

# tail - แสดง 10 บรรทัดสุดท้าย
tail file.txt
tail -n 50 file.txt                  # แสดง 50 บรรทัดสุดท้าย
tail -f /var/log/syslog              # ติดตามไฟล์แบบ real-time

# wc - Word Count (นับคำ)
wc file.txt                          # แสดงจำนวนบรรทัด คำ byte
wc -l file.txt                       # นับแค่บรรทัด (lines)
wc -w file.txt                       # นับแค่คำ (words)
```

### 4. การค้นหา

```bash
# find - หาไฟล์และโฟลเดอร์
find . -name "*.txt"                 # หาไฟล์ .txt ในโฟลเดอร์ปัจจุบัน
find /home -name "config.json"       # หาไฟล์เฉพาะ
find . -type f -name "*.log"         # หาเฉพาะไฟล์
find . -type d -name "temp"          # หาเฉพาะโฟลเดอร์
find . -size +10M                    # หาไฟล์ใหญ่กว่า 10MB
find . -mtime -7                     # หาไฟล์แก้ไขใน 7 วันที่ผ่านมา
find . -name "*.tmp" -delete         # หาและลบ

# grep - ค้นหาข้อความในไฟล์
grep "error" logfile.txt             # หาคำว่า error
grep -i "error" logfile.txt          # หาแบบไม่สน case (case-insensitive)
grep -r "TODO" .                     # หาใน recursive ทุกไฟล์
grep -n "function" script.sh         # แสดงเลขบรรทัด (line number)
grep -v "debug" log.txt              # แสดงบรรทัดที่ไม่มีคำว่า debug (invert)
grep -c "error" log.txt              # นับจำนวนบรรทัดที่พบ (count)

# which - หาตำแหน่งของคำสั่ง
which python
which bash
```

### 5. การจัดการ Permissions

```bash
# ls -l จะแสดง permissions แบบนี้:
# -rw-r--r-- 1 user group 1234 Jan 15 10:30 file.txt
#  │││││││││
#  │└┴┴┴┴┴┴┴┴── Permissions
#  └────────────- Type (- = file, d = directory, l = link)

# chmod - เปลี่ยน permissions
chmod 755 script.sh                  # rwxr-xr-x (owner: rwx, group: r-x, others: r-x)
chmod +x script.sh                   # เพิ่มสิทธิ์ execute
chmod -w file.txt                    # ลบสิทธิ์ write
chmod u+x script.sh                  # เพิ่ม execute สำหรับ user
chmod g-w file.txt                   # ลบ write สำหรับ group
chmod o+r file.txt                   # เพิ่ม read สำหรับ others

# เข้าใจ Numbers:
# 4 = read (r)
# 2 = write (w)
# 1 = execute (x)
# 755 = 4+2+1, 4+1, 4+1 = rwx, r-x, r-x

# chown - เปลี่ยน owner
sudo chown username file.txt         # เปลี่ยน owner
sudo chown username:groupname file.txt  # เปลี่ยน owner และ group
sudo chown -R username folder/       # เปลี่ยนทั้งโฟลเดอร์
```

**Permission Chart**:
```
Number  Binary  Permission
0       000     ---
1       001     --x
2       010     -w-
3       011     -wx
4       100     r--
5       101     r-x
6       110     rw-
7       111     rwx
```

---

## 🔗 Pipeline และ Redirection

### Pipe (|) - ส่งผลลัพธ์ไปให้คำสั่งอื่น

```bash
# ตัวอย่างพื้นฐาน
ls -l | grep ".txt"                  # ดูไฟล์ .txt
cat file.txt | sort                  # เรียงข้อความ
ps aux | grep python                 # หา process ของ Python

# ตัวอย่างขั้นสูง
cat /var/log/syslog | grep "error" | wc -l     # นับจำนวน error
ls -l | awk '{print $5, $9}' | sort -n         # แสดงขนาดและชื่อไฟล์ เรียงตามขนาด
history | tail -20 | head -10                   # ดูคำสั่งที่ 11-20 ล่าสุด
```

### Redirection - นำผลลัพธ์ไปที่อื่น

```bash
# > (เขียนทับ)
echo "Hello World" > file.txt        # เขียนลงไฟล์ (ทับเดิม)
ls -l > files.txt

# >> (เพิ่มต่อท้าย)
echo "New line" >> file.txt          # เพิ่มต่อท้าย
date >> log.txt

# < (อ่านจากไฟล์)
sort < unsorted.txt                  # อ่านไฟล์มาเรียง
wc -l < file.txt                     # นับบรรทัด

# 2> (redirect error)
ls /nonexistent 2> error.log         # เก็บ error ลงไฟล์

# &> (redirect ทั้ง output และ error)
command &> output.log

# /dev/null (ทิ้งผลลัพธ์)
command > /dev/null 2>&1             # ไม่แสดงอะไรเลย
```

---

## 💻 Process Management

```bash
# ps - ดู processes
ps                                   # ดู process ของ current terminal
ps aux                              # ดูทุก process
ps aux | grep python                # หา process เฉพาะ

# top - ดู process แบบ real-time
top
# กด q เพื่อออก, M เรียงตาม memory, P เรียงตาม CPU

# htop - top แบบสวยกว่า (ต้องติดตั้ง)
htop

# kill - หยุด process
kill 1234                           # หยุด process ID 1234
kill -9 1234                        # บังคับหยุด (force kill)
killall firefox                     # หยุดทุก process ที่ชื่อ firefox

# jobs - ดู background jobs
jobs
# bg %1 - ส่ง job 1 ไป background
# fg %1 - เอา job 1 มา foreground

# & - รันคำสั่ง background
sleep 100 &
./long_running_script.sh &

# nohup - รันแม้ logout
nohup ./script.sh &
```

---

## 📝 Text Processing Tools

### sed - Stream Editor

```bash
# แทนที่ข้อความ
sed 's/old/new/' file.txt           # แทนที่ครั้งแรกในแต่ละบรรทัด
sed 's/old/new/g' file.txt          # แทนที่ทุกครั้ง (global)
sed 's/old/new/gi' file.txt         # แทนที่แบบไม่สน case

# ลบบรรทัด
sed '5d' file.txt                   # ลบบรรทัดที่ 5
sed '/pattern/d' file.txt           # ลบบรรทัดที่มี pattern

# แสดงบรรทัดเฉพาะ
sed -n '1,10p' file.txt             # แสดงบรรทัด 1-10

# แก้ไขไฟล์จริง
sed -i 's/old/new/g' file.txt       # แก้ไขไฟล์เลย (in-place)
```

### awk - Pattern Scanning

```bash
# แสดงคอลัมน์เฉพาะ
ls -l | awk '{print $5, $9}'        # แสดงขนาดและชื่อไฟล์
ps aux | awk '{print $2, $11}'      # แสดง PID และชื่อ process

# คำนวณ
ls -l | awk '{sum += $5} END {print sum}'  # รวมขนาดไฟล์

# กรองข้อมูล
awk '$3 > 100' data.txt             # แสดงบรรทัดที่คอลัมน์ 3 > 100

# ใช้ delimiter อื่น
awk -F: '{print $1}' /etc/passwd    # ใช้ : เป็น delimiter
```

### cut - ตัดคอลัมน์

```bash
# ตัดตามตำแหน่ง
cut -c 1-10 file.txt                # ตัด character ที่ 1-10
cut -f 1,3 -d ',' data.csv          # ตัด field 1 และ 3 (delimiter: comma)
```

### sort - เรียงลำดับ

```bash
sort file.txt                       # เรียง alphabetically
sort -r file.txt                    # เรียงย้อนกลับ (reverse)
sort -n numbers.txt                 # เรียงตัวเลข (numeric)
sort -u file.txt                    # เรียงและลบซ้ำ (unique)
sort -k 2 file.txt                  # เรียงตามคอลัมน์ที่ 2
```

### uniq - ลบข้อมูลซ้ำ

```bash
sort file.txt | uniq                # ลบบรรทัดซ้ำ
sort file.txt | uniq -c             # นับจำนวนที่ซ้ำ
sort file.txt | uniq -d             # แสดงเฉพาะที่ซ้ำ
```

---

## 🎯 ตัวอย่างใช้งานจริงสนุกๆ

### 1. หา Log Errors

```bash
#!/bin/bash
# หา Error ใน Log และนับจำนวน

LOG_FILE="/var/log/syslog"

echo "=== ตรวจสอบ Error Log ==="
echo "วันที่: $(date)"
echo

# นับ Error แต่ละประเภท
echo "จำนวน Errors:"
grep -i "error" "$LOG_FILE" | wc -l

echo -e "\nจำนวน Warnings:"
grep -i "warning" "$LOG_FILE" | wc -l

echo -e "\nTop 10 Error Messages:"
grep -i "error" "$LOG_FILE" | \
    sed 's/.*ERROR:*/ERROR:/' | \
    sort | uniq -c | sort -rn | head -10
```

### 2. Disk Space Monitor

```bash
#!/bin/bash
# ตรวจสอบพื้นที่ Disk

echo "=== การใช้งาน Disk ==="
df -h | grep -E '^/dev/' | \
    awk '{print $1 "\t" $5 "\t" $6}' | \
    column -t

echo -e "\n=== Top 10 โฟลเดอร์ที่ใหญ่ที่สุด ==="
du -sh /* 2>/dev/null | sort -rh | head -10
```

### 3. Quick Backup Script

```bash
#!/bin/bash
# Backup โฟลเดอร์แบบง่าย

SOURCE="/home/user/documents"
DEST="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_NAME="backup_$DATE.tar.gz"

echo "🔄 เริ่ม Backup..."
echo "จาก: $SOURCE"
echo "ไป: $DEST/$BACKUP_NAME"

tar -czf "$DEST/$BACKUP_NAME" "$SOURCE" 2>/dev/null

if [ $? -eq 0 ]; then
    SIZE=$(du -sh "$DEST/$BACKUP_NAME" | cut -f1)
    echo "✅ Backup สำเร็จ! ขนาด: $SIZE"
else
    echo "❌ Backup ล้มเหลว!"
    exit 1
fi

# ลบ backup เก่ากว่า 7 วัน
echo "🧹 ลบ backup เก่า (>7 วัน)..."
find "$DEST" -name "backup_*.tar.gz" -mtime +7 -delete
echo "✨ เสร็จสิ้น!"
```

### 4. System Info Script

```bash
#!/bin/bash
# แสดงข้อมูลระบบแบบสวยๆ

echo "╔════════════════════════════════════╗"
echo "║       ข้อมูลระบบ                  ║"
echo "╚════════════════════════════════════╝"

echo -e "\n💻 Hostname:"
hostname

echo -e "\n🐧 OS:"
cat /etc/os-release | grep "PRETTY_NAME" | cut -d'"' -f2

echo -e "\n⚙️  Kernel:"
uname -r

echo -e "\n📊 CPU:"
lscpu | grep "Model name" | cut -d':' -f2 | xargs

echo -e "\n🧠 Memory:"
free -h | awk '/^Mem:/ {print "Total: " $2 ", Used: " $3 ", Free: " $4}'

echo -e "\n💾 Disk:"
df -h / | awk 'NR==2 {print "Total: " $2 ", Used: " $3 " (" $5 ")"}'

echo -e "\n📡 Network:"
ip -4 addr show | grep inet | grep -v "127.0.0.1" | awk '{print $2}'

echo -e "\n⏱️  Uptime:"
uptime -p
```

---

## 🔧 Environment Variables

```bash
# ดู Environment Variables
env                                 # ดูทั้งหมด
printenv                            # อีกวิธีหนึ่ง
echo $HOME                          # แสดงค่าของตัวแปร
echo $PATH                          # แสดง PATH

# ตั้งค่า Environment Variable
export MY_VAR="Hello"               # ตั้งค่าชั่วคราว
echo $MY_VAR                        # ดูค่า

# ตั้งค่าถาวร (เพิ่มใน ~/.bashrc หรือ ~/.zshrc)
echo 'export MY_VAR="Hello"' >> ~/.bashrc
source ~/.bashrc                    # โหลดใหม่

# Variable สำคัญ
$HOME       # โฟลเดอร์ home
$USER       # username
$SHELL      # shell ปัจจุบัน
$PATH       # path ของคำสั่ง
$PWD        # โฟลเดอร์ปัจจุบัน
$EDITOR     # text editor เริ่มต้น
```

---

## 💡 เคล็ดลับและทริค

### 1. Tab Completion

กดปุ่ม `Tab` เพื่อ auto-complete!
```bash
cd Doc[Tab]      # → cd Documents/
cat my_lo[Tab]   # → cat my_long_filename.txt
```

### 2. Command History

```bash
history                             # ดูประวัติคำสั่ง
!100                                # รันคำสั่งที่ 100
!!                                  # รันคำสั่งล่าสุด
!grep                               # รันคำสั่ง grep ล่าสุด
ctrl+r                              # ค้นหาคำสั่งในประวัติ (พิมพ์เพื่อค้น)
```

### 3. Keyboard Shortcuts

```
Ctrl+A      # ไปต้นบรรทัด
Ctrl+E      # ไปท้ายบรรทัด
Ctrl+U      # ลบจากตำแหน่งปัจจุบันถึงต้นบรรทัด
Ctrl+K      # ลบจากตำแหน่งปัจจุบันถึงท้ายบรรทัด
Ctrl+L      # Clear หน้าจอ (เหมือน clear)
Ctrl+C      # หยุดคำสั่งที่กำลังรัน
Ctrl+Z      # พักคำสั่ง (suspend)
Ctrl+D      # Logout/Exit
```

### 4. Aliases

```bash
# ดู Aliases
alias

# สร้าง Alias
alias ll='ls -lah'
alias ..='cd ..'
alias grep='grep --color=auto'
alias update='sudo apt update && sudo apt upgrade'

# ตั้ง Alias ถาวร (เพิ่มใน ~/.bashrc)
echo "alias ll='ls -lah'" >> ~/.bashrc
source ~/.bashrc
```

### 5. One-Liners ที่มีประโยชน์

```bash
# หา 10 ไฟล์ที่ใหญ่ที่สุด
find . -type f -exec du -h {} + | sort -rh | head -10

# ดูพอร์ตที่เปิดอยู่
sudo netstat -tulpn | grep LISTEN

# หา IP Address
ip addr show | grep inet | grep -v "127.0.0.1"

# Clear RAM Cache (ต้อง sudo)
sudo sync; echo 3 | sudo tee /proc/sys/vm/drop_caches

# นับจำนวนไฟล์ในโฟลเดอร์
find . -type f | wc -l

# สุ่มเลือกบรรทัดจากไฟล์
shuf -n 1 file.txt
```

---

## 🎓 สรุป

ในบทนี้เราได้เรียนรู้:

✅ Shell คืออะไรและแบบไหนนิยมใน 2025
✅ คำสั่งพื้นฐาน 50+ คำสั่ง
✅ การจัดการไฟล์และโฟลเดอร์
✅ Permissions และ Ownership
✅ Pipeline และ Redirection
✅ Process Management
✅ Text Processing (sed, awk, grep)
✅ ตัวอย่างการใช้งานจริง
✅ เคล็ดลับและทริคมากมาย

---

## 🚀 ท้าทายตัวเอง!

**โจทย์**: สร้าง Script ที่ตรวจสอบว่ามีไฟล์ .log ที่มีคำว่า ERROR และแสดงผลแบบสวยงาม

```bash
#!/bin/bash

echo "🔍 กำลังค้นหา Log Files ที่มี ERROR..."

# หาไฟล์ .log
find . -name "*.log" -type f | while read logfile; do
    error_count=$(grep -c "ERROR" "$logfile" 2>/dev/null)

    if [ $error_count -gt 0 ]; then
        echo "📄 $logfile: พบ $error_count errors"

        # แสดง 3 error แรก
        echo "  Top 3 errors:"
        grep "ERROR" "$logfile" | head -3 | sed 's/^/    /'
        echo
    fi
done

echo "✅ เสร็จสิ้น!"
```

---

**ต่อไป**: [Unix ระดับกลาง →](05-Unix-Intermediate.md)

---

*Happy Shell Scripting! 🐚*
