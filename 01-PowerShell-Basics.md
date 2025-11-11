# 🚀 PowerShell พื้นฐาน - เริ่มต้นจากศูนย์

> **อัพเดทปี 2025**: ใช้ PowerShell 7.5 (ล่าสุด!) บน .NET 9.0.1

## 🎯 PowerShell คืออะไร?

PowerShell เป็น Shell + Scripting Language ที่ Microsoft พัฒนาขึ้น โดยเจ๋งกว่า Command Prompt (cmd) เยอะมาก!

**ความจริงสั้นๆ**: PowerShell ทำงานกับ Objects ไม่ใช่ข้อความธรรมดา ซึ่งหมายความว่ามันฉลาดกว่ามากๆ! 🧠

---

## 📦 การติดตั้ง PowerShell 7.5

### Windows
```powershell
# ใช้ winget (Windows Package Manager)
winget install --id Microsoft.PowerShell --source winget

# หรือ ใช้ MSI installer จาก GitHub
# https://github.com/PowerShell/PowerShell/releases
```

### Linux (Ubuntu/Debian)
```bash
# ดาวน์โหลดและติดตั้ง
wget -q https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install -y powershell

# เริ่มใช้งาน
pwsh
```

### macOS
```bash
# ใช้ Homebrew
brew install --cask powershell

# เริ่มใช้งาน
pwsh
```

---

## 🎨 Cmdlets - หัวใจของ PowerShell

Cmdlets (อ่านว่า "command-lets") คือคำสั่งใน PowerShell ที่มีรูปแบบ **Verb-Noun**

**มุกจำง่ายๆ**: เหมือนบอก "กริยา-คำนาม" เช่น Get-Help, Set-Variable, Remove-Item 😄

### 🔥 Cmdlets พื้นฐานที่ต้องรู้

#### 1. Get-Help - เพื่อนรักมือใหม่
```powershell
# ดูวิธีใช้คำสั่ง
Get-Help Get-Process

# ดูตัวอย่างการใช้งาน (เจ๋งมาก!)
Get-Help Get-Process -Examples

# ดูแบบละเอียดยิบ
Get-Help Get-Process -Full

# อัพเดทเอกสาร Help (ทำครั้งแรก)
Update-Help
```

#### 2. Get-Command - หาคำสั่งที่ต้องการ
```powershell
# หาคำสั่งทั้งหมด
Get-Command

# หาคำสั่งที่เกี่ยวกับ Process
Get-Command *Process*

# หาคำสั่งที่เริ่มด้วย Get-
Get-Command Get-*

# หาคำสั่งใน Module ที่ระบุ
Get-Command -Module Microsoft.PowerShell.Management
```

#### 3. Get-Member - ดู Properties และ Methods
```powershell
# ดูว่า Object มีอะไรบ้าง
Get-Process | Get-Member

# ดูเฉพาะ Properties
Get-Process | Get-Member -MemberType Property

# ดูเฉพาะ Methods
Get-Process | Get-Member -MemberType Method
```

---

## 📁 การจัดการไฟล์และโฟลเดอร์

### สร้าง ลบ คัดลอก ย้าย

```powershell
# สร้างโฟลเดอร์
New-Item -ItemType Directory -Path "C:\MyFolder"

# สร้างไฟล์
New-Item -ItemType File -Path "C:\MyFolder\test.txt"

# เขียนข้อความลงไฟล์
Set-Content -Path "C:\MyFolder\test.txt" -Value "สวัสดี PowerShell 2025!"

# อ่านไฟล์
Get-Content -Path "C:\MyFolder\test.txt"

# คัดลอกไฟล์
Copy-Item -Path "C:\MyFolder\test.txt" -Destination "C:\MyFolder\test_backup.txt"

# ย้ายไฟล์
Move-Item -Path "C:\MyFolder\test_backup.txt" -Destination "C:\Temp\"

# ลบไฟล์
Remove-Item -Path "C:\Temp\test_backup.txt"

# ลบโฟลเดอร์พร้อมเนื้อหาทั้งหมด
Remove-Item -Path "C:\MyFolder" -Recurse -Force
```

### ตัวอย่างสนุกๆ: สร้างโครงสร้างโปรเจกต์

```powershell
# สร้างโครงสร้าง Project แบบมืออาชีพ
$projectPath = "C:\Projects\MyApp"
$folders = @("src", "tests", "docs", "bin", "config")

New-Item -ItemType Directory -Path $projectPath -Force

foreach ($folder in $folders) {
    $path = Join-Path $projectPath $folder
    New-Item -ItemType Directory -Path $path
    Write-Host "✓ สร้างโฟลเดอร์: $folder" -ForegroundColor Green
}

# สร้างไฟล์ README
$readme = @"
# MyApp Project

สร้างเมื่อ: $(Get-Date -Format "dd/MM/yyyy HH:mm")
ผู้สร้าง: $env:USERNAME

## โครงสร้างโปรเจกต์
- src/    : Source Code
- tests/  : Unit Tests
- docs/   : Documentation
- bin/    : Executables
- config/ : Configuration Files
"@

Set-Content -Path "$projectPath\README.md" -Value $readme
Write-Host "✓ สร้าง README.md เรียบร้อย!" -ForegroundColor Cyan
```

---

## 🔍 การค้นหาและกรองข้อมูล

### Pipeline - ส่งต่อข้อมูลแบบเทพ

```powershell
# ดู Process ที่กิน Memory มากกว่า 100MB
Get-Process | Where-Object { $_.WorkingSet64 -gt 100MB } |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name,
        @{Name="Memory (MB)";Expression={[math]::Round($_.WorkingSet64/1MB,2)}}

# หาไฟล์ที่ใหญ่กว่า 10MB
Get-ChildItem -Path "C:\Windows\System32" -Recurse -File -ErrorAction SilentlyContinue |
    Where-Object { $_.Length -gt 10MB } |
    Sort-Object Length -Descending |
    Select-Object -First 5 Name,
        @{Name="Size (MB)";Expression={[math]::Round($_.Length/1MB,2)}}
```

### Where-Object กับ Select-Object

```powershell
# Where-Object (กรองข้อมูล)
Get-Service | Where-Object { $_.Status -eq 'Running' }

# เขียนแบบสั้น (? คือ alias ของ Where-Object)
Get-Service | ? Status -eq 'Running'

# Select-Object (เลือก Properties)
Get-Process | Select-Object Name, Id, CPU

# เลือกแค่ 5 อันแรก
Get-Process | Select-Object -First 5 Name, Id

# เลือกแค่ 5 อันสุดท้าย
Get-Process | Select-Object -Last 5 Name, Id
```

---

## 📊 ตัวแปรและชนิดข้อมูล

### การประกาศตัวแปร

```powershell
# ตัวแปรใน PowerShell ขึ้นต้นด้วย $
$name = "สมชาย"
$age = 25
$salary = 50000.50
$isActive = $true
$hobbies = @("อ่านหนังสือ", "เล่นเกม", "เขียนโค้ด")

# แสดงผล
Write-Host "ชื่อ: $name"
Write-Host "อายุ: $age ปี"
Write-Host "เงินเดือน: $salary บาท"
Write-Host "สถานะ: $isActive"
Write-Host "งานอดิเรก: $($hobbies -join ', ')"
```

### Hashtable - Dictionary ของ PowerShell

```powershell
# สร้าง Hashtable
$person = @{
    Name = "สมศรี"
    Age = 28
    City = "กรุงเทพ"
    Skills = @("PowerShell", "Python", "Azure")
}

# เข้าถึงข้อมูล
Write-Host "ชื่อ: $($person.Name)"
Write-Host "อายุ: $($person.Age)"
Write-Host "เมือง: $($person['City'])"  # อีกวิธีหนึ่ง

# เพิ่ม/แก้ไขข้อมูล
$person.Email = "somsri@example.com"
$person.Age = 29

# แสดงทุก key-value
$person.GetEnumerator() | ForEach-Object {
    Write-Host "$($_.Key): $($_.Value)"
}
```

### Array Operations

```powershell
# สร้าง Array
$fruits = @("apple", "banana", "orange")

# เข้าถึงตำแหน่ง
Write-Host $fruits[0]  # apple
Write-Host $fruits[-1] # orange (ตัวสุดท้าย)

# เพิ่มข้อมูล
$fruits += "mango"

# ลบข้อมูล (สร้าง array ใหม่ที่ไม่มีตัวที่ต้องการลบ)
$fruits = $fruits | Where-Object { $_ -ne "banana" }

# วนลูป
foreach ($fruit in $fruits) {
    Write-Host "ผลไม้: $fruit"
}

# Loop แบบมี index
for ($i = 0; $i -lt $fruits.Count; $i++) {
    Write-Host "[$i] $($fruits[$i])"
}
```

---

## 🎮 Control Flow - การควบคุมการทำงาน

### If-Else

```powershell
$score = 85

if ($score -ge 80) {
    Write-Host "เกรด A - เก่งมาก!" -ForegroundColor Green
}
elseif ($score -ge 70) {
    Write-Host "เกรด B - ดีมาก!" -ForegroundColor Cyan
}
elseif ($score -ge 60) {
    Write-Host "เกรด C - ผ่านเกณฑ์" -ForegroundColor Yellow
}
else {
    Write-Host "เกรด F - ต้องปรับปรุง" -ForegroundColor Red
}
```

### Switch Statement

```powershell
$day = "จันทร์"

switch ($day) {
    "จันทร์" {
        Write-Host "วันจันทร์ เริ่มต้นสัปดาห์ใหม่!"
    }
    "ศุกร์" {
        Write-Host "วันศุกร์ ใกล้หมดสัปดาห์แล้ว!"
    }
    { $_ -in @("เสาร์", "อาทิตย์") } {
        Write-Host "วันหยุด พักผ่อนกันเถอะ!"
    }
    default {
        Write-Host "วันธรรมดา ทำงานกันต่อ!"
    }
}
```

### Loops

```powershell
# ForEach Loop
$numbers = 1..5
foreach ($num in $numbers) {
    Write-Host "ตัวเลข: $num"
}

# ForEach-Object (ใช้กับ Pipeline)
1..5 | ForEach-Object {
    Write-Host "กำลังประมวลผล: $_"
}

# While Loop
$counter = 1
while ($counter -le 5) {
    Write-Host "รอบที่: $counter"
    $counter++
}

# Do-While Loop
$input = ""
do {
    $input = Read-Host "พิมพ์ 'exit' เพื่อออก"
} while ($input -ne "exit")
```

---

## 🎯 ตัวอย่างใช้งานจริงสนุกๆ

### 1. เช็คสถานะระบบแบบมืออาชีพ

```powershell
function Get-SystemInfo {
    Write-Host "=== ข้อมูลระบบ ===" -ForegroundColor Cyan

    # OS Information
    $os = Get-CimInstance Win32_OperatingSystem
    Write-Host "`nระบบปฏิบัติการ: $($os.Caption)"
    Write-Host "เวอร์ชั่น: $($os.Version)"

    # CPU
    $cpu = Get-CimInstance Win32_Processor
    Write-Host "`nCPU: $($cpu.Name)"
    Write-Host "จำนวนคอร์: $($cpu.NumberOfCores)"

    # Memory
    $totalRAM = [math]::Round($os.TotalVisibleMemorySize/1MB, 2)
    $freeRAM = [math]::Round($os.FreePhysicalMemory/1MB, 2)
    $usedRAM = $totalRAM - $freeRAM

    Write-Host "`nRAM ทั้งหมด: $totalRAM GB"
    Write-Host "RAM ที่ใช้: $usedRAM GB"
    Write-Host "RAM ว่าง: $freeRAM GB"

    # Disk
    Write-Host "`nข้อมูล Disk:"
    Get-Volume | Where-Object { $_.DriveLetter } | ForEach-Object {
        $total = [math]::Round($_.Size/1GB, 2)
        $free = [math]::Round($_.SizeRemaining/1GB, 2)
        $used = $total - $free
        $percent = [math]::Round(($used/$total)*100, 2)

        Write-Host "  Drive $($_.DriveLetter): $used GB / $total GB ($percent%)"
    }
}

# เรียกใช้งาน
Get-SystemInfo
```

### 2. File Organizer - จัดระเบียบไฟล์อัตโนมัติ

```powershell
function Organize-Downloads {
    param(
        [string]$SourcePath = "$env:USERPROFILE\Downloads"
    )

    # สร้างโฟลเดอร์ตามประเภทไฟล์
    $categories = @{
        "รูปภาพ" = @(".jpg", ".jpeg", ".png", ".gif", ".bmp", ".svg")
        "เอกสาร" = @(".pdf", ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".txt")
        "โปรแกรม" = @(".exe", ".msi", ".dmg", ".pkg")
        "บีบอัด" = @(".zip", ".rar", ".7z", ".tar", ".gz")
        "วิดีโอ" = @(".mp4", ".avi", ".mkv", ".mov", ".wmv")
        "เสียง" = @(".mp3", ".wav", ".flac", ".aac")
    }

    Write-Host "🗂️  เริ่มจัดระเบียบไฟล์ใน $SourcePath" -ForegroundColor Cyan

    foreach ($category in $categories.Keys) {
        $categoryPath = Join-Path $SourcePath $category
        if (-not (Test-Path $categoryPath)) {
            New-Item -ItemType Directory -Path $categoryPath | Out-Null
            Write-Host "✓ สร้างโฟลเดอร์: $category" -ForegroundColor Green
        }
    }

    # ย้ายไฟล์
    $files = Get-ChildItem -Path $SourcePath -File
    $movedCount = 0

    foreach ($file in $files) {
        $extension = $file.Extension.ToLower()
        $moved = $false

        foreach ($category in $categories.Keys) {
            if ($categories[$category] -contains $extension) {
                $destination = Join-Path $SourcePath $category
                Move-Item -Path $file.FullName -Destination $destination -Force
                Write-Host "  📄 ย้าย: $($file.Name) → $category" -ForegroundColor Yellow
                $movedCount++
                $moved = $true
                break
            }
        }
    }

    Write-Host "`n✨ เสร็จสิ้น! ย้ายไฟล์ทั้งหมด $movedCount ไฟล์" -ForegroundColor Green
}

# เรียกใช้งาน
# Organize-Downloads
```

### 3. Process Monitor - ตรวจสอบ Process แบบเรียลไทม์

```powershell
function Watch-TopProcesses {
    param(
        [int]$Count = 10,
        [int]$RefreshSeconds = 2
    )

    while ($true) {
        Clear-Host
        Write-Host "=== Top $Count Processes (กด Ctrl+C เพื่อหยุด) ===" -ForegroundColor Cyan
        Write-Host "อัพเดทเมื่อ: $(Get-Date -Format 'HH:mm:ss')`n" -ForegroundColor Gray

        Get-Process |
            Sort-Object WorkingSet64 -Descending |
            Select-Object -First $Count |
            Format-Table -AutoSize `
                Name,
                Id,
                @{Name="CPU (%)";Expression={$_.CPU};FormatString="N2"},
                @{Name="Memory (MB)";Expression={[math]::Round($_.WorkingSet64/1MB,2)};FormatString="N2"},
                @{Name="Threads";Expression={$_.Threads.Count}}

        Start-Sleep -Seconds $RefreshSeconds
    }
}

# เรียกใช้งาน
# Watch-TopProcesses -Count 5 -RefreshSeconds 3
```

---

## 💡 เคล็ดลับและทริคเด็ด

### 1. Tab Completion - เพื่อนรักนักเขียนโค้ด

กดปุ่ม `Tab` เพื่อให้ PowerShell ช่วยเติมคำสั่งให้!

```powershell
# พิมพ์แล้วกด Tab
Get-Proc[Tab]      # → Get-Process
Get-Ch[Tab][Tab]   # → Get-ChildItem
```

**ใหม่ใน PowerShell 7.5**: Tab completion ฉลาดขึ้น! มี type inference ที่ดีกว่า 🎉

### 2. Aliases - พิมพ์น้อยลง

```powershell
# Aliases ที่ใช้บ่อย
ls    # → Get-ChildItem
cd    # → Set-Location
pwd   # → Get-Location
cat   # → Get-Content
cp    # → Copy-Item
mv    # → Move-Item
rm    # → Remove-Item

# ดู Aliases ทั้งหมด
Get-Alias

# สร้าง Alias ของตัวเอง
Set-Alias -Name ll -Value Get-ChildItem
```

**ใหม่ใน 7.5**: เพิ่ม `PSForEach` และ `PSWhere` เป็น aliases!

### 3. Command History

```powershell
# ดูประวัติคำสั่ง
Get-History

# รันคำสั่งจากประวัติ (ใส่เลข ID)
Invoke-History 5

# หาคำสั่งในประวัติ
Get-History | Where-Object CommandLine -like "*Process*"

# เคลียร์ประวัติ
Clear-History
```

### 4. Output Redirection

```powershell
# เขียนลงไฟล์ (เขียนทับ)
Get-Process > processes.txt

# เขียนลงไฟล์ (เพิ่มต่อท้าย)
Get-Date >> log.txt

# ส่งไปให้ Cmdlet อื่น
Get-ChildItem | Out-GridView   # แสดงใน GUI Table (Windows)
Get-Process | Out-File procs.txt
Get-Service | Export-Csv services.csv -NoTypeInformation
```

---

## 🎓 สรุป

ในบทนี้เราได้เรียนรู้:

✅ การติดตั้ง PowerShell 7.5 (2025)
✅ Cmdlets พื้นฐาน (Get-Help, Get-Command, Get-Member)
✅ การจัดการไฟล์และโฟลเดอร์
✅ Pipeline และการกรองข้อมูล
✅ ตัวแปร Arrays และ Hashtables
✅ Control Flow (If, Switch, Loops)
✅ ตัวอย่างการใช้งานจริง
✅ เคล็ดลับและทริค

---

## 🚀 ท้าทายตัวเอง!

ลองทำ Workshop ง่ายๆ นี้:

**โจทย์**: สร้าง Script ที่รายงานข้อมูลระบบและบันทึกลงไฟล์ที่มีชื่อตามวันเวลา

```powershell
# ตัวอย่างเฉลย
$date = Get-Date -Format "yyyy-MM-dd_HHmmss"
$filename = "SystemReport_$date.txt"

@"
=== รายงานระบบ ===
วันที่: $(Get-Date -Format "dd/MM/yyyy HH:mm:ss")
คอมพิวเตอร์: $env:COMPUTERNAME
ผู้ใช้: $env:USERNAME

=== Process ที่ใช้ Memory สูงสุด 5 อันดับ ===
$(Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 | Format-Table -AutoSize Name, @{Name="Memory (MB)";Expression={[math]::Round($_.WorkingSet64/1MB,2)}} | Out-String)

=== Service ที่กำลังทำงาน ===
$(Get-Service | Where-Object Status -eq 'Running' | Measure-Object | Select-Object -ExpandProperty Count) services

=== พื้นที่ Disk ===
$(Get-Volume | Where-Object DriveLetter | Format-Table -AutoSize DriveLetter, @{Name="Total (GB)";Expression={[math]::Round($_.Size/1GB,2)}}, @{Name="Free (GB)";Expression={[math]::Round($_.SizeRemaining/1GB,2)}} | Out-String)
"@ | Out-File $filename

Write-Host "✓ สร้างรายงานเรียบร้อย: $filename" -ForegroundColor Green
```

---

**ต่อไป**: [PowerShell ระดับกลาง →](02-PowerShell-Intermediate.md)

---

*สร้างด้วย ❤️ สำหรับผู้เรียนรู้ PowerShell ในปี 2025*
