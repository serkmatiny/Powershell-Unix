# 🎮 Workshops และตัวอย่างประยุกต์ใช้งานจริง

> **สนุกกับการเรียนรู้**: ลองทำ Workshops สุดมันส์กันเถอะ!

## 📚 Workshops ในบทนี้

1. [สร้าง System Health Monitor](#workshop-1-system-health-monitor)
2. [File Backup และ Sync Automation](#workshop-2-file-backup-automation)
3. [Log Analyzer และ Alert System](#workshop-3-log-analyzer)
4. [Web Server Setup Automation](#workshop-4-web-server-automation)
5. [DevOps Pipeline Simulator](#workshop-5-devops-pipeline)
6. [Network Security Scanner](#workshop-6-security-scanner)

---

## Workshop 1: System Health Monitor

### 🎯 เป้าหมาย
สร้างเครื่องมือตรวจสอบสุขภาพระบบแบบ real-time ที่ทำงานได้ทั้ง PowerShell และ Bash!

### 💻 PowerShell Version

```powershell
# system-monitor.ps1

function Get-SystemHealth {
    [CmdletBinding()]
    param(
        [int]$RefreshInterval = 5,
        [double]$CpuThreshold = 80,
        [double]$MemoryThreshold = 80,
        [double]$DiskThreshold = 90
    )

    while ($true) {
        Clear-Host
        Write-Host "=== System Health Monitor ===" -ForegroundColor Cyan
        Write-Host "Time: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')`n" -ForegroundColor Gray

        # CPU Usage
        $cpu = (Get-Counter '\Processor(_Total)\% Processor Time').CounterSamples.CookedValue
        $cpuColor = if ($cpu -gt $CpuThreshold) { "Red" } else { "Green" }

        Write-Host "CPU Usage: " -NoNewline
        Write-Host "$([math]::Round($cpu, 2))%" -ForegroundColor $cpuColor

        # Memory Usage
        $os = Get-CimInstance Win32_OperatingSystem
        $totalMem = $os.TotalVisibleMemorySize
        $freeMem = $os.FreePhysicalMemory
        $usedMem = $totalMem - $freeMem
        $memPercent = ($usedMem / $totalMem) * 100
        $memColor = if ($memPercent -gt $MemoryThreshold) { "Red" } else { "Green" }

        Write-Host "Memory Usage: " -NoNewline
        Write-Host "$([math]::Round($memPercent, 2))% ($([math]::Round($usedMem/1MB, 2)) GB / $([math]::Round($totalMem/1MB, 2)) GB)" -ForegroundColor $memColor

        # Disk Usage
        Write-Host "`nDisk Usage:"
        Get-Volume | Where-Object { $_.DriveLetter -and $_.DriveType -eq 'Fixed' } | ForEach-Object {
            $diskPercent = (($_.Size - $_.SizeRemaining) / $_.Size) * 100
            $diskColor = if ($diskPercent -gt $DiskThreshold) { "Red" } else { "Green" }

            Write-Host "  Drive $($_.DriveLetter): " -NoNewline
            Write-Host "$([math]::Round($diskPercent, 2))% ($([math]::Round(($_.Size - $_.SizeRemaining)/1GB, 2)) GB / $([math]::Round($_.Size/1GB, 2)) GB)" -ForegroundColor $diskColor
        }

        # Top 5 Processes
        Write-Host "`nTop 5 Processes (CPU):" -ForegroundColor Yellow
        Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 | ForEach-Object {
            Write-Host "  $($_.Name.PadRight(30)) CPU: $([math]::Round($_.CPU, 2))s  Memory: $([math]::Round($_.WorkingSet64/1MB, 2)) MB"
        }

        # Network Stats
        Write-Host "`nNetwork Interfaces:" -ForegroundColor Yellow
        Get-NetAdapter | Where-Object Status -eq 'Up' | ForEach-Object {
            $stats = Get-NetAdapterStatistics -Name $_.Name
            Write-Host "  $($_.Name): Received: $([math]::Round($stats.ReceivedBytes/1MB, 2)) MB, Sent: $([math]::Round($stats.SentBytes/1MB, 2)) MB"
        }

        # Alerts
        if ($cpu -gt $CpuThreshold -or $memPercent -gt $MemoryThreshold) {
            Write-Host "`n⚠️  ALERT: System resources are high!" -ForegroundColor Red
        }

        Start-Sleep -Seconds $RefreshInterval
    }
}

# เรียกใช้งาน
Get-SystemHealth -RefreshInterval 5 -CpuThreshold 70
```

### 🐧 Bash Version

```bash
#!/bin/bash

# system-monitor.sh

# Configuration
REFRESH_INTERVAL=5
CPU_THRESHOLD=80
MEM_THRESHOLD=80
DISK_THRESHOLD=90

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m'

monitor_system() {
    while true; do
        clear
        echo -e "${CYAN}=== System Health Monitor ===${NC}"
        echo "Time: $(date '+%Y-%m-%d %H:%M:%S')"
        echo

        # CPU Usage
        cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
        cpu_color=$GREEN
        [ $(echo "$cpu_usage > $CPU_THRESHOLD" | bc -l) -eq 1 ] && cpu_color=$RED

        echo -e "CPU Usage: ${cpu_color}${cpu_usage}%${NC}"

        # Memory Usage
        mem_info=$(free | awk '/^Mem:/ {printf "%.2f %.2f %.2f", $3/$2*100, $3/1024/1024, $2/1024/1024}')
        mem_percent=$(echo $mem_info | awk '{print $1}')
        mem_used=$(echo $mem_info | awk '{print $2}')
        mem_total=$(echo $mem_info | awk '{print $3}')

        mem_color=$GREEN
        [ $(echo "$mem_percent > $MEM_THRESHOLD" | bc -l) -eq 1 ] && mem_color=$RED

        echo -e "Memory Usage: ${mem_color}${mem_percent}% (${mem_used} GB / ${mem_total} GB)${NC}"

        # Disk Usage
        echo -e "\nDisk Usage:"
        df -h | grep '^/dev/' | awk '{print $1, $5, $3, $2}' | while read line; do
            device=$(echo $line | awk '{print $1}')
            percent=$(echo $line | awk '{print $2}' | tr -d '%')
            used=$(echo $line | awk '{print $3}')
            total=$(echo $line | awk '{print $4}')

            disk_color=$GREEN
            [ $percent -gt $DISK_THRESHOLD ] && disk_color=$RED

            echo -e "  ${device}: ${disk_color}${percent}% (${used} / ${total})${NC}"
        done

        # Top 5 Processes
        echo -e "\n${YELLOW}Top 5 Processes (CPU):${NC}"
        ps aux --sort=-%cpu | head -6 | tail -5 | awk '{printf "  %-20s CPU: %5s%%  MEM: %5s%%\n", substr($11,0,20), $3, $4}'

        # Network Stats
        echo -e "\n${YELLOW}Network Interfaces:${NC}"
        for iface in $(ls /sys/class/net | grep -v lo); do
            rx_bytes=$(cat /sys/class/net/$iface/statistics/rx_bytes 2>/dev/null || echo 0)
            tx_bytes=$(cat /sys/class/net/$iface/statistics/tx_bytes 2>/dev/null || echo 0)
            rx_mb=$(echo "scale=2; $rx_bytes / 1024 / 1024" | bc)
            tx_mb=$(echo "scale=2; $tx_bytes / 1024 / 1024" | bc)
            echo -e "  $iface: RX: ${rx_mb} MB, TX: ${tx_mb} MB"
        done

        # Alerts
        if [ $(echo "$cpu_usage > $CPU_THRESHOLD" | bc -l) -eq 1 ] || \
           [ $(echo "$mem_percent > $MEM_THRESHOLD" | bc -l) -eq 1 ]; then
            echo -e "\n${RED}⚠️  ALERT: System resources are high!${NC}"
        fi

        sleep $REFRESH_INTERVAL
    done
}

# Run
monitor_system
```

### 🎯 ท้าทาย

1. เพิ่มการแจ้งเตือนผ่าน email เมื่อทรัพยากรสูงเกินกำหนด
2. บันทึกข้อมูลลง log file
3. สร้าง graph แสดงการใช้งานย้อนหลัง
4. เพิ่มการตรวจสอบ temperature (ถ้ามี sensors)

---

## Workshop 2: File Backup Automation

### 🎯 เป้าหมาย
สร้างระบบ backup อัตโนมัติที่มี versioning และ retention policy

### 💻 PowerShell Version

```powershell
# backup-manager.ps1

class BackupManager {
    [string]$SourcePath
    [string]$BackupPath
    [int]$RetentionDays
    [bool]$Compress

    BackupManager([string]$source, [string]$backup, [int]$retention, [bool]$compress) {
        $this.SourcePath = $source
        $this.BackupPath = $backup
        $this.RetentionDays = $retention
        $this.Compress = $compress
    }

    [void] CreateBackup() {
        $timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
        $backupName = "backup_$timestamp"
        $backupDestination = Join-Path $this.BackupPath $backupName

        Write-Host "🔄 Starting backup..." -ForegroundColor Cyan
        Write-Host "  Source: $($this.SourcePath)"
        Write-Host "  Destination: $backupDestination"

        try {
            # สร้าง backup directory
            New-Item -ItemType Directory -Path $backupDestination -Force | Out-Null

            # คัดลอกไฟล์
            $files = Get-ChildItem -Path $this.SourcePath -Recurse -File
            $totalFiles = $files.Count
            $current = 0

            foreach ($file in $files) {
                $current++
                $percent = ($current / $totalFiles) * 100

                Write-Progress -Activity "Backing up files" `
                    -Status "File: $($file.Name)" `
                    -PercentComplete $percent

                $relativePath = $file.FullName.Substring($this.SourcePath.Length)
                $destPath = Join-Path $backupDestination $relativePath
                $destDir = Split-Path $destPath -Parent

                if (-not (Test-Path $destDir)) {
                    New-Item -ItemType Directory -Path $destDir -Force | Out-Null
                }

                Copy-Item -Path $file.FullName -Destination $destPath -Force
            }

            Write-Progress -Activity "Backing up files" -Completed

            # Compress ถ้าต้องการ
            if ($this.Compress) {
                Write-Host "📦 Compressing backup..." -ForegroundColor Yellow
                $zipPath = "$backupDestination.zip"
                Compress-Archive -Path $backupDestination -DestinationPath $zipPath -Force
                Remove-Item -Path $backupDestination -Recurse -Force
                $backupDestination = $zipPath
            }

            # คำนวณขนาด
            $size = if ($this.Compress) {
                [math]::Round((Get-Item $backupDestination).Length / 1MB, 2)
            } else {
                [math]::Round((Get-ChildItem $backupDestination -Recurse | Measure-Object -Property Length -Sum).Sum / 1MB, 2)
            }

            Write-Host "✅ Backup completed successfully!" -ForegroundColor Green
            Write-Host "  Files: $totalFiles"
            Write-Host "  Size: $size MB"
            Write-Host "  Location: $backupDestination"

            # บันทึก metadata
            $this.SaveMetadata($backupName, $totalFiles, $size)

            # ทำความสะอาด
            $this.CleanupOldBackups()

        } catch {
            Write-Host "❌ Backup failed: $_" -ForegroundColor Red
        }
    }

    [void] SaveMetadata([string]$name, [int]$files, [double]$size) {
        $metadata = @{
            Name = $name
            Date = Get-Date
            Files = $files
            Size = $size
            Source = $this.SourcePath
        }

        $metadataPath = Join-Path $this.BackupPath "metadata.json"

        if (Test-Path $metadataPath) {
            $allMetadata = Get-Content $metadataPath | ConvertFrom-Json
            $allMetadata += $metadata
        } else {
            $allMetadata = @($metadata)
        }

        $allMetadata | ConvertTo-Json | Set-Content $metadataPath
    }

    [void] CleanupOldBackups() {
        Write-Host "🧹 Cleaning up old backups..." -ForegroundColor Gray

        $cutoffDate = (Get-Date).AddDays(-$this.RetentionDays)
        $pattern = if ($this.Compress) { "backup_*.zip" } else { "backup_*" }

        Get-ChildItem -Path $this.BackupPath -Filter $pattern | Where-Object {
            $_.CreationTime -lt $cutoffDate
        } | ForEach-Object {
            Write-Host "  Removing: $($_.Name)" -ForegroundColor Gray
            Remove-Item -Path $_.FullName -Recurse -Force
        }
    }

    [void] ListBackups() {
        Write-Host "`n=== Available Backups ===" -ForegroundColor Cyan

        $pattern = if ($this.Compress) { "backup_*.zip" } else { "backup_*" }

        Get-ChildItem -Path $this.BackupPath -Filter $pattern | Sort-Object CreationTime -Descending | ForEach-Object {
            $age = ((Get-Date) - $_.CreationTime).Days
            $size = [math]::Round($_.Length / 1MB, 2)

            Write-Host "📦 $($_.Name)"
            Write-Host "   Date: $($_.CreationTime)"
            Write-Host "   Age: $age days"
            Write-Host "   Size: $size MB"
            Write-Host ""
        }
    }
}

# ใช้งาน
$backup = [BackupManager]::new(
    "C:\ImportantData",     # Source
    "D:\Backups",           # Destination
    7,                      # Retention (days)
    $true                   # Compress
)

# สร้าง backup
$backup.CreateBackup()

# ดู backups ที่มี
$backup.ListBackups()
```

### 🐧 Bash Version

```bash
#!/bin/bash

# backup-manager.sh

# Configuration
SOURCE_PATH="/home/user/documents"
BACKUP_PATH="/backup"
RETENTION_DAYS=7
COMPRESS=true

# Colors
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
RED='\033[0;31m'
NC='\033[0m'

create_backup() {
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local backup_name="backup_$timestamp"
    local backup_dest="$BACKUP_PATH/$backup_name"

    echo -e "${CYAN}🔄 Starting backup...${NC}"
    echo "  Source: $SOURCE_PATH"
    echo "  Destination: $backup_dest"

    # สร้าง backup directory
    mkdir -p "$backup_dest"

    # นับไฟล์
    local total_files=$(find "$SOURCE_PATH" -type f | wc -l)
    local current=0

    # คัดลอกไฟล์
    find "$SOURCE_PATH" -type f | while read -r file; do
        current=$((current + 1))
        percent=$((current * 100 / total_files))

        # แสดง progress
        echo -ne "\rProgress: [$percent%] ($current/$total_files files)"

        # คัดลอก
        relative_path="${file#$SOURCE_PATH}"
        dest_file="$backup_dest$relative_path"
        dest_dir=$(dirname "$dest_file")

        mkdir -p "$dest_dir"
        cp "$file" "$dest_file"
    done

    echo ""  # new line after progress

    # Compress ถ้าต้องการ
    if [ "$COMPRESS" = true ]; then
        echo -e "${YELLOW}📦 Compressing backup...${NC}"
        cd "$BACKUP_PATH"
        tar -czf "${backup_name}.tar.gz" "$backup_name" 2>/dev/null
        rm -rf "$backup_name"
        backup_dest="${backup_dest}.tar.gz"
    fi

    # คำนวณขนาด
    local size=$(du -sh "$backup_dest" | cut -f1)

    echo -e "${GREEN}✅ Backup completed successfully!${NC}"
    echo "  Files: $total_files"
    echo "  Size: $size"
    echo "  Location: $backup_dest"

    # บันทึก metadata
    save_metadata "$backup_name" "$total_files" "$size"

    # ทำความสะอาด
    cleanup_old_backups
}

save_metadata() {
    local name=$1
    local files=$2
    local size=$3
    local metadata_file="$BACKUP_PATH/metadata.txt"

    echo "$(date '+%Y-%m-%d %H:%M:%S') | $name | $files files | $size" >> "$metadata_file"
}

cleanup_old_backups() {
    echo -e "${CYAN}🧹 Cleaning up old backups...${NC}"

    local cutoff_date=$(date -d "$RETENTION_DAYS days ago" +%s)

    find "$BACKUP_PATH" -name "backup_*" | while read -r backup; do
        local backup_date=$(stat -c %Y "$backup")

        if [ $backup_date -lt $cutoff_date ]; then
            echo "  Removing: $(basename "$backup")"
            rm -rf "$backup"
        fi
    done
}

list_backups() {
    echo -e "${CYAN}=== Available Backups ===${NC}\n"

    find "$BACKUP_PATH" -name "backup_*" -type f -o -name "backup_*" -type d | \
        sort -r | while read -r backup; do
        local name=$(basename "$backup")
        local date=$(stat -c %y "$backup" | cut -d'.' -f1)
        local size=$(du -sh "$backup" | cut -f1)
        local age=$(( ($(date +%s) - $(stat -c %Y "$backup")) / 86400 ))

        echo "📦 $name"
        echo "   Date: $date"
        echo "   Age: $age days"
        echo "   Size: $size"
        echo ""
    done
}

# Main
case "${1:-backup}" in
    backup)
        create_backup
        ;;
    list)
        list_backups
        ;;
    cleanup)
        cleanup_old_backups
        ;;
    *)
        echo "Usage: $0 {backup|list|cleanup}"
        exit 1
        ;;
esac
```

### 🎯 ท้าทาย

1. เพิ่ม incremental backup (backup เฉพาะไฟล์ที่เปลี่ยน)
2. สร้าง restore function
3. เพิ่มการ encrypt backup files
4. Sync ไปยัง cloud storage (S3, Azure Blob, etc.)

---

## Workshop 3: Log Analyzer

### 🎯 เป้าหมาย
วิเคราะห์ log files และสร้าง report พร้อม alert

### เนื้อหาที่จะเรียนรู้

- การ parse log files
- Pattern matching และ regex
- การสร้าง statistics
- การแจ้งเตือนแบบ threshold-based

```bash
#!/bin/bash

# log-analyzer.sh

LOG_FILE="/var/log/syslog"
REPORT_FILE="log_report_$(date +%Y%m%d_%H%M%S).txt"
ERROR_THRESHOLD=50
WARNING_THRESHOLD=100

analyze_logs() {
    echo "=== Log Analysis Report ===" > "$REPORT_FILE"
    echo "Date: $(date)" >> "$REPORT_FILE"
    echo "Log File: $LOG_FILE" >> "$REPORT_FILE"
    echo "" >> "$REPORT_FILE"

    # นับจำนวน errors และ warnings
    local error_count=$(grep -ci "error" "$LOG_FILE")
    local warning_count=$(grep -ci "warning" "$LOG_FILE")

    echo "Summary:" >> "$REPORT_FILE"
    echo "  Errors: $error_count" >> "$REPORT_FILE"
    echo "  Warnings: $warning_count" >> "$REPORT_FILE"
    echo "" >> "$REPORT_FILE"

    # Top 10 errors
    echo "Top 10 Error Messages:" >> "$REPORT_FILE"
    grep -i "error" "$LOG_FILE" | \
        sed 's/.*ERROR:*/ERROR:/' | \
        sort | uniq -c | sort -rn | head -10 >> "$REPORT_FILE"

    # Check threshold และ alert
    if [ $error_count -gt $ERROR_THRESHOLD ]; then
        echo "⚠️  ALERT: Error count exceeded threshold!" | tee -a "$REPORT_FILE"
    fi

    echo "Report saved to: $REPORT_FILE"
}

analyze_logs
```

---

## 🎯 สรุป

ลอง Workshops เหล่านี้ดูนะครับ:

✅ System Health Monitor - เฝ้าสุขภาพระบบ
✅ Backup Automation - สำรองข้อมูลอัตโนมัติ
✅ Log Analyzer - วิเคราะห์ log files

**เคล็ดลับ**: เริ่มจากตัวอย่างง่ายๆ แล้วค่อยๆ ปรับปรุงเพิ่มฟีเจอร์ทีละน้อย!

---

**ก่อนหน้า**: [← Unix ระดับสูง](06-Unix-Advanced.md)
**กลับหน้าหลัก**: [README →](README.md)

---

*Have fun coding! 🚀*
