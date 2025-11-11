# ⚡ Unix/Linux ระดับสูง - Master Level

> **2025 Edition**: เทคนิคขั้นสูงและ Performance Optimization

## 📚 เนื้อหาในบทนี้

พร้อมเป็น Unix Master แล้วใช่มั้ย? มาเริ่มกันเลย!

- Advanced Shell Scripting Patterns
- Performance Tuning และ Monitoring
- Container และ Docker
- Security Hardening
- Automation กับ Ansible
- Kernel และ System Internals
- Cloud CLI Tools

---

## 🎭 Advanced Shell Scripting Patterns

### Design Patterns

```bash
#!/bin/bash

# ====================================
# Singleton Pattern - Config Manager
# ====================================

CONFIG_FILE=""

load_config() {
    if [ -z "$CONFIG_FILE" ]; then
        CONFIG_FILE="/etc/myapp/config.conf"
        echo "Loading config from $CONFIG_FILE"
        # โหลด config...
    fi
    echo "$CONFIG_FILE"
}

# ====================================
# Observer Pattern - Event System
# ====================================

declare -A OBSERVERS

subscribe() {
    local event=$1
    local callback=$2
    OBSERVERS[$event]="${OBSERVERS[$event]} $callback"
}

notify() {
    local event=$1
    shift
    local callbacks="${OBSERVERS[$event]}"

    for callback in $callbacks; do
        $callback "$@"
    done
}

# ใช้งาน
on_file_created() {
    echo "File created: $1"
}

on_file_deleted() {
    echo "File deleted: $1"
}

subscribe "file_created" "on_file_created"
subscribe "file_deleted" "on_file_deleted"

notify "file_created" "/tmp/test.txt"
```

### Parallel Processing ขั้นสูง

```bash
#!/bin/bash

# ====================================
# Parallel Processing with GNU Parallel
# ====================================

# ติดตั้ง: sudo apt install parallel

# Basic
seq 1 10 | parallel echo "Processing {}"

# ประมวลผลไฟล์
find . -name "*.jpg" | parallel convert {} {.}.png

# จำกัดจำนวน Jobs
seq 1 100 | parallel -j 4 process_item {}

# ตัวอย่างจริง: Image Resizing
parallel_resize() {
    local input_dir=$1
    local output_dir=$2

    mkdir -p "$output_dir"

    find "$input_dir" -name "*.jpg" | \
        parallel -j 4 convert {} -resize 800x600 "$output_dir/{/}"

    echo "Resized $(find "$input_dir" -name "*.jpg" | wc -l) images"
}

# ====================================
# Custom Parallel Implementation
# ====================================

parallel_execute() {
    local max_jobs=$1
    shift
    local commands=("$@")

    for cmd in "${commands[@]}"; do
        while [ $(jobs -r | wc -l) -ge $max_jobs ]; do
            sleep 0.1
        done
        eval "$cmd" &
    done
    wait
}

# ใช้งาน
commands=(
    "echo 'Task 1'; sleep 2"
    "echo 'Task 2'; sleep 1"
    "echo 'Task 3'; sleep 3"
)

parallel_execute 2 "${commands[@]}"
```

### Named Pipes (FIFO)

```bash
#!/bin/bash

# สร้าง Named Pipe
PIPE="/tmp/mypipe"
mkfifo "$PIPE"

# Producer
producer() {
    for i in {1..10}; do
        echo "Data $i" > "$PIPE"
        sleep 1
    done
    echo "END" > "$PIPE"
}

# Consumer
consumer() {
    while IFS= read -r data; do
        if [ "$data" = "END" ]; then
            break
        fi
        echo "Received: $data"
    done < "$PIPE"
}

# รันทั้งคู่
producer &
consumer

# ทำความสะอาด
rm "$PIPE"
```

---

## 📊 Performance Tuning และ Monitoring

### System Performance Monitoring

```bash
#!/bin/bash

# ====================================
# Advanced Performance Monitor
# ====================================

monitor_system() {
    local interval=${1:-5}

    while true; do
        clear
        echo "=== System Performance Monitor ==="
        echo "Time: $(date)"
        echo

        # CPU
        echo "=== CPU ==="
        mpstat 1 1 | tail -1 | awk '{printf "User: %.1f%%, System: %.1f%%, Idle: %.1f%%\n", $4, $6, $13}'

        # Memory
        echo -e "\n=== Memory ==="
        free -h | awk '/^Mem:/ {printf "Used: %s / %s (%.1f%%)\n", $3, $2, ($3/$2)*100}'

        # Disk I/O
        echo -e "\n=== Disk I/O ==="
        iostat -x 1 2 | tail -n +4 | tail -1 | \
            awk '{printf "Device: %s, Read: %.2f MB/s, Write: %.2f MB/s\n", $1, $6/1024, $7/1024}'

        # Network
        echo -e "\n=== Network ==="
        RX1=$(cat /sys/class/net/eth0/statistics/rx_bytes 2>/dev/null || echo 0)
        TX1=$(cat /sys/class/net/eth0/statistics/tx_bytes 2>/dev/null || echo 0)
        sleep 1
        RX2=$(cat /sys/class/net/eth0/statistics/rx_bytes 2>/dev/null || echo 0)
        TX2=$(cat /sys/class/net/eth0/statistics/tx_bytes 2>/dev/null || echo 0)

        RX_SPEED=$(( (RX2 - RX1) / 1024 ))
        TX_SPEED=$(( (TX2 - TX1) / 1024 ))

        echo "eth0: RX ${RX_SPEED} KB/s, TX ${TX_SPEED} KB/s"

        # Top Processes
        echo -e "\n=== Top 5 Processes (CPU) ==="
        ps aux --sort=-%cpu | head -6 | tail -5 | \
            awk '{printf "%-20s %5s%% %8s\n", substr($11,0,20), $3, $4}'

        sleep $((interval - 1))
    done
}

# เรียกใช้งาน
# monitor_system 5
```

### Benchmark Scripts

```bash
#!/bin/bash

# ====================================
# CPU Benchmark
# ====================================

benchmark_cpu() {
    echo "=== CPU Benchmark ==="

    # Calculation benchmark
    echo "Running calculation test..."
    time echo "scale=5000; a(1)*4" | bc -l > /dev/null

    # Compression benchmark
    echo "Running compression test..."
    dd if=/dev/zero bs=1M count=100 2>/dev/null | \
        time gzip -9 > /dev/null
}

# ====================================
# Disk Benchmark
# ====================================

benchmark_disk() {
    local test_file="/tmp/disktest"

    echo "=== Disk Benchmark ==="

    # Write test
    echo "Write test..."
    dd if=/dev/zero of="$test_file" bs=1M count=1000 conv=fdatasync 2>&1 | \
        grep -oP '\d+(\.\d+)? MB/s'

    # Read test
    echo "Read test..."
    dd if="$test_file" of=/dev/null bs=1M 2>&1 | \
        grep -oP '\d+(\.\d+)? MB/s'

    rm "$test_file"
}

# ====================================
# Network Benchmark
# ====================================

benchmark_network() {
    echo "=== Network Benchmark ==="

    # ติดตั้ง: sudo apt install speedtest-cli
    if command -v speedtest-cli &> /dev/null; then
        speedtest-cli --simple
    else
        echo "speedtest-cli not installed"
    fi
}
```

---

## 🐳 Container และ Docker

### Docker Basics

```bash
# ดู Containers
docker ps                          # running containers
docker ps -a                       # ทั้งหมด

# รัน Container
docker run -d --name nginx -p 80:80 nginx
docker run -it ubuntu bash         # interactive

# จัดการ Container
docker start nginx
docker stop nginx
docker restart nginx
docker rm nginx

# ดู Logs
docker logs nginx
docker logs -f nginx               # follow

# Execute คำสั่งใน Container
docker exec nginx ls /etc
docker exec -it nginx bash         # interactive shell

# ดู Images
docker images
docker pull ubuntu:22.04
docker rmi image_name
```

### Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html
    networks:
      - webnet

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: myapp
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - webnet

volumes:
  db_data:

networks:
  webnet:
```

```bash
# ใช้งาน Docker Compose
docker-compose up -d
docker-compose ps
docker-compose logs -f
docker-compose down
docker-compose restart
```

### Dockerfile Best Practices

```dockerfile
# ====================================
# Multi-stage Build
# ====================================

# Build stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 appgroup && \
    adduser -D -u 1001 -G appgroup appuser

COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules

USER appuser
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s \
  CMD node healthcheck.js || exit 1

CMD ["node", "dist/server.js"]
```

---

## 🔐 Security Hardening

### SSH Hardening

```bash
# แก้ไข /etc/ssh/sshd_config

# ปิดการ login ด้วย root
PermitRootLogin no

# ใช้ SSH Key เท่านั้น
PasswordAuthentication no
PubkeyAuthentication yes

# เปลี่ยนพอร์ต default
Port 2222

# จำกัด Users
AllowUsers username1 username2

# Timeout
ClientAliveInterval 300
ClientAliveCountMax 2

# รีสตาร์ท SSH
sudo systemctl restart sshd
```

### Firewall Configuration (UFW)

```bash
# เปิดใช้งาน UFW
sudo ufw enable

# กฎพื้นฐาน
sudo ufw default deny incoming
sudo ufw default allow outgoing

# อนุญาตบริการ
sudo ufw allow 22/tcp           # SSH
sudo ufw allow 80/tcp           # HTTP
sudo ufw allow 443/tcp          # HTTPS
sudo ufw allow from 192.168.1.0/24 to any port 22  # SSH จาก subnet เฉพาะ

# ดูสถานะ
sudo ufw status verbose
sudo ufw status numbered

# ลบกฎ
sudo ufw delete 3               # ลบกฎเลขที่ 3
sudo ufw delete allow 80/tcp

# Log
sudo ufw logging on
tail -f /var/log/ufw.log
```

### Fail2Ban - Brute Force Protection

```bash
# ติดตั้ง
sudo apt install fail2ban

# สร้าง local config
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# แก้ไข jail.local
[sshd]
enabled = true
port = 22
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600

# รีสตาร์ท
sudo systemctl restart fail2ban

# ดูสถานะ
sudo fail2ban-client status
sudo fail2ban-client status sshd

# ปลด ban
sudo fail2ban-client set sshd unbanip 192.168.1.100
```

### Security Auditing

```bash
#!/bin/bash

# ====================================
# Security Audit Script
# ====================================

echo "=== Security Audit Report ==="
echo "Date: $(date)"
echo

# ตรวจสอบ Users ที่มี UID 0
echo "=== Users with UID 0 ==="
awk -F: '$3 == 0 {print $1}' /etc/passwd

# ตรวจสอบ Empty Passwords
echo -e "\n=== Users with Empty Passwords ==="
awk -F: '$2 == "" {print $1}' /etc/shadow 2>/dev/null || echo "Need root access"

# ตรวจสอบ SUID files
echo -e "\n=== SUID Files ==="
find / -perm -4000 -type f 2>/dev/null | head -10

# ตรวจสอบ Open Ports
echo -e "\n=== Open Ports ==="
ss -tuln | grep LISTEN

# ตรวจสอบ Failed Login Attempts
echo -e "\n=== Recent Failed Login Attempts ==="
grep "Failed password" /var/log/auth.log 2>/dev/null | tail -5 || echo "No access to auth.log"

# ตรวจสอบ Last Logins
echo -e "\n=== Last 5 Successful Logins ==="
last -5

# ตรวจสอบ Package Updates
echo -e "\n=== Available Security Updates ==="
apt list --upgradable 2>/dev/null | grep -i security | head -5 || echo "No updates or not Debian-based"
```

---

## 🤖 Automation กับ Ansible

### Ansible Basics

```bash
# ติดตั้ง Ansible
sudo apt install ansible

# Inventory File (hosts.ini)
cat > hosts.ini << EOF
[webservers]
web1.example.com
web2.example.com

[databases]
db1.example.com

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
EOF

# Ping ทุก hosts
ansible all -i hosts.ini -m ping

# รันคำสั่ง
ansible webservers -i hosts.ini -m shell -a "uptime"
ansible webservers -i hosts.ini -m apt -a "name=nginx state=present" --become
```

### Ansible Playbook

```yaml
# deploy-web.yml
---
- name: Deploy Web Application
  hosts: webservers
  become: yes
  vars:
    app_name: myapp
    app_port: 3000

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install dependencies
      apt:
        name:
          - nginx
          - nodejs
          - npm
        state: present

    - name: Create app directory
      file:
        path: "/opt/{{ app_name }}"
        state: directory
        owner: www-data
        group: www-data

    - name: Copy application files
      copy:
        src: ./app/
        dest: "/opt/{{ app_name }}/"
        owner: www-data
        group: www-data

    - name: Install npm packages
      npm:
        path: "/opt/{{ app_name }}"
        state: present

    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/{{ app_name }}
      notify: Reload nginx

    - name: Enable nginx site
      file:
        src: /etc/nginx/sites-available/{{ app_name }}
        dest: /etc/nginx/sites-enabled/{{ app_name }}
        state: link
      notify: Reload nginx

    - name: Start application
      systemd:
        name: "{{ app_name }}"
        state: started
        enabled: yes

  handlers:
    - name: Reload nginx
      systemd:
        name: nginx
        state: reloaded
```

```bash
# รัน Playbook
ansible-playbook -i hosts.ini deploy-web.yml

# ทดสอบโดยไม่ทำจริง (dry-run)
ansible-playbook -i hosts.ini deploy-web.yml --check

# รันเฉพาะ task บางอัน
ansible-playbook -i hosts.ini deploy-web.yml --tags "install"
```

---

## 🧠 Kernel และ System Internals

### Kernel Parameters (sysctl)

```bash
# ดู parameters
sysctl -a
sysctl net.ipv4.ip_forward

# ตั้งค่าชั่วคราว
sudo sysctl -w net.ipv4.ip_forward=1

# ตั้งค่าถาวร (แก้ไข /etc/sysctl.conf)
sudo nano /etc/sysctl.conf

# เพิ่มบรรทัดนี้:
net.ipv4.ip_forward = 1
net.ipv4.tcp_max_syn_backlog = 4096
vm.swappiness = 10
fs.file-max = 65535

# โหลดใหม่
sudo sysctl -p
```

### ดู System Calls

```bash
# strace - ติดตาม system calls
strace ls /tmp
strace -c ls /tmp              # สรุปจำนวนครั้ง
strace -p 1234                 # ติดตาม PID
strace -e open ls /tmp         # ติดตามเฉพาะ open()

# ltrace - ติดตาม library calls
ltrace ls /tmp

# lsof - ดูไฟล์ที่เปิดอยู่
lsof | head                    # ทั้งหมด
lsof -u username               # ของ user เฉพาะ
lsof -i :80                    # พอร์ต 80
lsof /var/log/syslog           # ใครเปิดไฟล์นี้
```

### Performance Profiling

```bash
# perf - Linux profiler
sudo apt install linux-tools-generic

# Profile CPU
sudo perf record -a -g sleep 10
sudo perf report

# Profile specific command
sudo perf record -g ./myapp
sudo perf report

# Top-like view
sudo perf top

# Flamegraph
sudo perf record -F 99 -a -g -- sleep 60
sudo perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > perf.svg
```

---

## ☁️ Cloud CLI Tools

### AWS CLI

```bash
# ติดตั้ง
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure
aws configure

# ใช้งาน
aws s3 ls
aws s3 cp file.txt s3://mybucket/
aws ec2 describe-instances
aws ec2 start-instances --instance-ids i-1234567890abcdef0
```

### Azure CLI

```bash
# ติดตั้ง
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login
az login

# ใช้งาน
az vm list
az vm start --name MyVM --resource-group MyResourceGroup
az storage blob upload --account-name mystorage --container mycontainer --file file.txt
```

### Google Cloud CLI

```bash
# ติดตั้ง
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Initialize
gcloud init

# ใช้งาน
gcloud compute instances list
gcloud compute instances start instance-1
gcloud storage cp file.txt gs://mybucket/
```

---

## 🎓 สรุป

ยินดีด้วย! คุณได้เรียนรู้:

✅ Advanced Shell Scripting Patterns
✅ Performance Tuning และ Monitoring
✅ Container และ Docker
✅ Security Hardening
✅ Automation กับ Ansible
✅ Kernel และ System Internals
✅ Cloud CLI Tools

---

**ก่อนหน้า**: [← Unix ระดับกลาง](05-Unix-Intermediate.md)
**ต่อไป**: [Workshops →](07-Workshops.md)

---

*You're now a Unix/Linux Master! 🎖️*
