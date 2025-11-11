# 🔥 PowerShell ระดับกลาง - ขั้นสู่มืออาชีพ

> **2025 Edition**: PowerShell 7.5 พร้อม .NET 9 Performance Boost!

## 📚 เนื้อหาในบทนี้

ถ้าคุณผ่าน [บทพื้นฐาน](01-PowerShell-Basics.md) มาแล้ว ตอนนี้เราจะก้าวขึ้นสู่ระดับมืออาชีพ!

- Functions และ Advanced Functions
- Error Handling แบบมือโปร
- Modules และ PSResourceGet (ใหม่ใน 7.5)
- Remote Management
- Working with APIs และ JSON
- Regular Expressions
- Performance Optimization

---

## 🎪 Functions - สร้างคำสั่งของตัวเอง

### Basic Functions

```powershell
# Function แบบง่าย
function Say-Hello {
    Write-Host "สวัสดีครับ!"
}

# เรียกใช้
Say-Hello

# Function with Parameters
function Say-HelloTo {
    param(
        [string]$Name
    )
    Write-Host "สวัสดีครับ คุณ $Name!"
}

Say-HelloTo -Name "สมชาย"
Say-HelloTo "สมหญิง"  # ไม่ต้องระบุ -Name ก็ได้
```

### Advanced Functions (CmdletBinding)

```powershell
function Get-FileSize {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true, ValueFromPipeline=$true)]
        [string]$Path,

        [Parameter()]
        [ValidateSet("KB", "MB", "GB")]
        [string]$Unit = "MB",

        [Parameter()]
        [switch]$Recurse
    )

    begin {
        Write-Verbose "เริ่มคำนวณขนาดไฟล์..."
        $totalSize = 0
    }

    process {
        if (Test-Path $Path) {
            $files = if ($Recurse) {
                Get-ChildItem -Path $Path -File -Recurse
            } else {
                Get-ChildItem -Path $Path -File
            }

            foreach ($file in $files) {
                $totalSize += $file.Length
            }
        }
    }

    end {
        $result = switch ($Unit) {
            "KB" { $totalSize / 1KB }
            "MB" { $totalSize / 1MB }
            "GB" { $totalSize / 1GB }
        }

        Write-Verbose "คำนวณเสร็จสิ้น"

        [PSCustomObject]@{
            Path = $Path
            Size = [math]::Round($result, 2)
            Unit = $Unit
        }
    }
}

# ใช้งาน
Get-FileSize -Path "C:\Windows" -Unit "GB" -Verbose
Get-FileSize "C:\Program Files" -Recurse
```

### Parameter Validation

```powershell
function New-User {
    [CmdletBinding()]
    param(
        # ต้องระบุค่า
        [Parameter(Mandatory=$true)]
        [string]$Username,

        # ห้ามเป็นค่าว่าง
        [Parameter(Mandatory=$true)]
        [ValidateNotNullOrEmpty()]
        [string]$Email,

        # ต้องอยู่ในช่วง 18-100
        [Parameter()]
        [ValidateRange(18, 100)]
        [int]$Age = 18,

        # ต้องเป็นค่าที่กำหนดไว้เท่านั้น
        [Parameter()]
        [ValidateSet("Admin", "User", "Guest")]
        [string]$Role = "User",

        # ต้องตรงกับ Pattern
        [Parameter()]
        [ValidatePattern("^[0-9]{10}$")]
        [string]$PhoneNumber,

        # ไฟล์ต้องมีอยู่จริง
        [Parameter()]
        [ValidateScript({ Test-Path $_ })]
        [string]$ConfigFile
    )

    Write-Host "สร้างผู้ใช้: $Username ($Role)"
    Write-Host "อีเมล: $Email"
    Write-Host "อายุ: $Age ปี"

    if ($PhoneNumber) {
        Write-Host "เบอร์โทร: $PhoneNumber"
    }
}

# ใช้งาน
New-User -Username "somsri" -Email "somsri@example.com" -Age 25 -Role "Admin"

# จะ Error เพราะอายุไม่ถูกต้อง
# New-User -Username "test" -Email "test@example.com" -Age 150
```

### Default Parameters (ใหม่ใน 7.5)

```powershell
# กำหนดค่า Default สำหรับ Parameters
$PSDefaultParameterValues = @{
    "Get-ChildItem:Force" = $true
    "Send-MailMessage:SmtpServer" = "smtp.example.com"
    "*:Verbose" = $false
}

# ดู Default Parameters
$PSDefaultParameterValues

# ลบ Default Parameter
$PSDefaultParameterValues.Remove("Get-ChildItem:Force")
```

---

## 🚨 Error Handling - จัดการข้อผิดพลาดอย่างมืออาชีพ

### Try-Catch-Finally

```powershell
function Get-SafeContent {
    param(
        [string]$Path
    )

    try {
        Write-Host "กำลังอ่านไฟล์: $Path" -ForegroundColor Cyan

        if (-not (Test-Path $Path)) {
            throw "ไฟล์ไม่พบ: $Path"
        }

        $content = Get-Content -Path $Path -ErrorAction Stop
        return $content
    }
    catch [System.IO.FileNotFoundException] {
        Write-Host "❌ ไม่พบไฟล์!" -ForegroundColor Red
        Write-Host "รายละเอียด: $($_.Exception.Message)" -ForegroundColor Yellow
    }
    catch [System.UnauthorizedAccessException] {
        Write-Host "❌ ไม่มีสิทธิ์เข้าถึงไฟล์!" -ForegroundColor Red
    }
    catch {
        Write-Host "❌ เกิดข้อผิดพลาด: $($_.Exception.Message)" -ForegroundColor Red
        Write-Host "ประเภทข้อผิดพลาด: $($_.Exception.GetType().FullName)" -ForegroundColor Yellow
    }
    finally {
        Write-Host "เสร็จสิ้นการประมวลผล" -ForegroundColor Gray
    }
}

# ทดสอบ
Get-SafeContent -Path "C:\notexist.txt"
```

### ErrorAction และ ErrorVariable

```powershell
# ErrorAction: Stop, Continue, SilentlyContinue, Ignore, Inquire
Get-Item "C:\notexist.txt" -ErrorAction SilentlyContinue

# เก็บ Error ลงตัวแปร
Get-Item "C:\notexist.txt" -ErrorAction SilentlyContinue -ErrorVariable myError

if ($myError) {
    Write-Host "เกิด Error: $($myError[0].Exception.Message)"
}

# ตรวจสอบ Error ล่าสุด
$Error[0]

# ล้าง Error History
$Error.Clear()
```

### Custom Error Messages

```powershell
function Divide-Number {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [double]$Numerator,

        [Parameter(Mandatory=$true)]
        [ValidateScript({
            if ($_ -eq 0) {
                throw "ห้ามหารด้วยศูนย์! เรียนคณิตศาสตร์มาไหม? 😄"
            }
            return $true
        })]
        [double]$Denominator
    )

    return $Numerator / $Denominator
}

# ทดสอบ
Divide-Number -Numerator 10 -Denominator 2
# Divide-Number -Numerator 10 -Denominator 0  # จะเกิด Error
```

---

## 📦 Modules และ PSResourceGet

### PSResourceGet - ใหม่ใน PowerShell 7.5!

```powershell
# ค้นหา Module ใน PowerShell Gallery
Find-PSResource -Name "*Azure*" -Type Module

# ติดตั้ง Module
Install-PSResource -Name Az -Scope CurrentUser

# อัพเดท Module
Update-PSResource -Name Az

# ถอนการติดตั้ง
Uninstall-PSResource -Name Az

# ดู Module ที่ติดตั้งแล้ว
Get-InstalledPSResource

# ดูข้อมูล Module
Get-PSResource -Name Az
```

### สร้าง Module ของตัวเอง

```powershell
# สร้างโฟลเดอร์ Module
$modulePath = "$HOME\Documents\PowerShell\Modules\MyTools"
New-Item -ItemType Directory -Path $modulePath -Force

# สร้างไฟล์ .psm1
$moduleContent = @'
function Get-Greeting {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$Name,

        [Parameter()]
        [ValidateSet("ไทย", "English")]
        [string]$Language = "ไทย"
    )

    $greetings = @{
        "ไทย" = "สวัสดีครับ คุณ {0}!"
        "English" = "Hello, {0}!"
    }

    Write-Output ($greetings[$Language] -f $Name)
}

function Get-SystemUptime {
    $os = Get-CimInstance Win32_OperatingSystem
    $uptime = (Get-Date) - $os.LastBootUpTime

    [PSCustomObject]@{
        Days = $uptime.Days
        Hours = $uptime.Hours
        Minutes = $uptime.Minutes
        TotalHours = [math]::Round($uptime.TotalHours, 2)
    }
}

# Export Functions
Export-ModuleMember -Function Get-Greeting, Get-SystemUptime
'@

Set-Content -Path "$modulePath\MyTools.psm1" -Value $moduleContent

# สร้าง Module Manifest
$manifestParams = @{
    Path = "$modulePath\MyTools.psd1"
    RootModule = "MyTools.psm1"
    ModuleVersion = "1.0.0"
    Author = "Your Name"
    Description = "My custom PowerShell tools"
    PowerShellVersion = "7.5"
    FunctionsToExport = @("Get-Greeting", "Get-SystemUptime")
}

New-ModuleManifest @manifestParams

Write-Host "✓ สร้าง Module เรียบร้อย!" -ForegroundColor Green
Write-Host "Import ด้วยคำสั่ง: Import-Module MyTools" -ForegroundColor Cyan
```

### ใช้งาน Module

```powershell
# Import Module
Import-Module MyTools

# ใช้งาน Functions
Get-Greeting -Name "สมชาย" -Language "ไทย"
Get-SystemUptime

# ดูคำสั่งใน Module
Get-Command -Module MyTools

# ดูรายละเอียด Module
Get-Module MyTools | Select-Object Name, Version, ExportedCommands

# Unload Module
Remove-Module MyTools
```

---

## 🌐 Remote Management - จัดการเครื่องไกลๆ

### WinRM Setup

```powershell
# เปิดใช้งาน PowerShell Remoting (ทำบนเครื่อง Server)
Enable-PSRemoting -Force

# ตรวจสอบการตั้งค่า
Get-PSSessionConfiguration

# เพิ่ม Trusted Hosts (ถ้าไม่อยู่ใน Domain)
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "192.168.1.100" -Force
```

### Remote Sessions

```powershell
# สร้าง Session
$session = New-PSSession -ComputerName "Server01" -Credential (Get-Credential)

# รันคำสั่งบน Remote Machine
Invoke-Command -Session $session -ScriptBlock {
    Get-Service | Where-Object Status -eq 'Running' | Select-Object -First 5
}

# รันคำสั่งหลายเครื่อง
$computers = "Server01", "Server02", "Server03"
Invoke-Command -ComputerName $computers -ScriptBlock {
    Get-Process | Sort-Object CPU -Descending | Select-Object -First 3
}

# เข้าโหมด Interactive
Enter-PSSession -Session $session

# ออกจาก Session
Exit-PSSession

# ปิด Session
Remove-PSSession -Session $session
```

### Copy Files ระหว่างเครื่อง

```powershell
# สร้าง Session
$session = New-PSSession -ComputerName "Server01"

# คัดลอกไปยังเครื่อง Remote
Copy-Item -Path "C:\local\file.txt" -Destination "C:\remote\" -ToSession $session

# คัดลอกจากเครื่อง Remote มายังเครื่องเรา
Copy-Item -Path "C:\remote\file.txt" -Destination "C:\local\" -FromSession $session

# คัดลอกโฟลเดอร์
Copy-Item -Path "C:\local\folder" -Destination "C:\remote\" -ToSession $session -Recurse

Remove-PSSession -Session $session
```

---

## 🌍 Working with APIs และ JSON

### REST API Calls

```powershell
# GET Request
$response = Invoke-RestMethod -Uri "https://api.github.com/users/powershell" -Method Get

Write-Host "Username: $($response.login)"
Write-Host "Name: $($response.name)"
Write-Host "Public Repos: $($response.public_repos)"
Write-Host "Followers: $($response.followers)"

# POST Request with JSON
$body = @{
    title = "Test Task"
    completed = $false
} | ConvertTo-Json

$response = Invoke-RestMethod -Uri "https://jsonplaceholder.typicode.com/todos" `
    -Method Post `
    -Body $body `
    -ContentType "application/json"

Write-Host "สร้าง Todo ID: $($response.id)"

# Custom Headers
$headers = @{
    "Authorization" = "Bearer YOUR_TOKEN"
    "Accept" = "application/json"
}

$response = Invoke-RestMethod -Uri "https://api.example.com/data" `
    -Headers $headers `
    -Method Get
```

### Working with JSON

```powershell
# สร้าง Object และแปลงเป็น JSON
$user = @{
    name = "สมชาย"
    age = 30
    email = "somchai@example.com"
    skills = @("PowerShell", "Python", "Azure")
    address = @{
        city = "กรุงเทพ"
        country = "ไทย"
    }
}

$json = $user | ConvertTo-Json -Depth 5
Write-Host $json

# บันทึก JSON ลงไฟล์
$json | Out-File "user.json"

# อ่าน JSON จากไฟล์
$loadedJson = Get-Content "user.json" -Raw | ConvertFrom-Json

Write-Host "ชื่อ: $($loadedJson.name)"
Write-Host "อายุ: $($loadedJson.age)"
Write-Host "เมือง: $($loadedJson.address.city)"
Write-Host "ทักษะ: $($loadedJson.skills -join ', ')"

# ConvertTo-CliXml และ ConvertFrom-CliXml (ใหม่ใน 7.5!)
$data = Get-Process | Select-Object -First 5
$xml = $data | ConvertTo-CliXml
Write-Host $xml

# แปลงกลับเป็น Object
$restored = $xml | ConvertFrom-CliXml
$restored | Format-Table
```

---

## 🔍 Regular Expressions - Pattern Matching

### พื้นฐาน Regex

```powershell
# -match operator
$text = "หมายเลขโทรศัพท์: 081-234-5678"

if ($text -match '\d{3}-\d{3}-\d{4}') {
    Write-Host "พบเบอร์โทรศัพท์: $($Matches[0])"
}

# Capture Groups
$email = "user@example.com"
if ($email -match '(.+)@(.+)\.(.+)') {
    Write-Host "Username: $($Matches[1])"
    Write-Host "Domain: $($Matches[2])"
    Write-Host "TLD: $($Matches[3])"
}

# Replace with Regex
$text = "วันที่: 2025-01-15"
$newText = $text -replace '\d{4}-\d{2}-\d{2}', '15/01/2025'
Write-Host $newText

# Split with Regex
$data = "apple,banana;orange:grape"
$fruits = $data -split '[,;:]'
$fruits | ForEach-Object { Write-Host "- $_" }
```

### Select-String - Grep for PowerShell

```powershell
# หาคำใน File
Select-String -Path "C:\logs\*.txt" -Pattern "ERROR"

# แสดงบริบทรอบๆ
Select-String -Path "log.txt" -Pattern "ERROR" -Context 2,3

# หาหลาย Pattern
Select-String -Path "*.ps1" -Pattern "function","param" -AllMatches

# หาใน Pipeline
Get-Content "log.txt" | Select-String -Pattern "WARNING|ERROR"

# ตัวอย่างจริง: หา IP Address
$logFile = @"
2025-01-15 10:23:45 Connection from 192.168.1.100
2025-01-15 10:24:12 Connection from 10.0.0.50
2025-01-15 10:25:33 Connection from 172.16.0.1
"@

$logFile | Select-String -Pattern '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}' -AllMatches |
    ForEach-Object {
        $_.Matches | ForEach-Object {
            Write-Host "พบ IP: $($_.Value)"
        }
    }
```

### Validation แบบต่างๆ

```powershell
function Test-Input {
    param([string]$Input, [string]$Type)

    $patterns = @{
        Email = '^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$'
        Phone = '^\d{3}-?\d{3}-?\d{4}$'
        URL = '^https?://(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b'
        ThaiID = '^\d{13}$'
        ZipCode = '^\d{5}$'
    }

    if ($Input -match $patterns[$Type]) {
        Write-Host "✓ $Type ถูกต้อง" -ForegroundColor Green
        return $true
    } else {
        Write-Host "✗ $Type ไม่ถูกต้อง" -ForegroundColor Red
        return $false
    }
}

# ทดสอบ
Test-Input -Input "test@example.com" -Type "Email"
Test-Input -Input "081-234-5678" -Type "Phone"
Test-Input -Input "https://www.example.com" -Type "URL"
Test-Input -Input "1234567890123" -Type "ThaiID"
Test-Input -Input "10110" -Type "ZipCode"
```

---

## ⚡ Performance Optimization

### Measure Execution Time

```powershell
# Measure-Command
$time = Measure-Command {
    Get-ChildItem -Path "C:\Windows" -Recurse -ErrorAction SilentlyContinue
}

Write-Host "ใช้เวลา: $($time.TotalSeconds) วินาที"

# Stopwatch (แม่นยำกว่า)
$stopwatch = [System.Diagnostics.Stopwatch]::StartNew()

# Code ที่ต้องการวัด
1..1000 | ForEach-Object { $_ * 2 }

$stopwatch.Stop()
Write-Host "ใช้เวลา: $($stopwatch.ElapsedMilliseconds) ms"
```

### เปรียบเทียบ Performance

```powershell
# วิธีที่ 1: ForEach-Object
$time1 = Measure-Command {
    1..10000 | ForEach-Object { $_ * 2 }
}

# วิธีที่ 2: foreach loop
$time2 = Measure-Command {
    $results = foreach ($i in 1..10000) { $i * 2 }
}

# วิธีที่ 3: .NET Method
$time3 = Measure-Command {
    $array = 1..10000
    [Array]::ForEach($array, [Func[int,int]]{ param($x) $x * 2 })
}

Write-Host "ForEach-Object: $($time1.TotalMilliseconds) ms"
Write-Host "foreach loop: $($time2.TotalMilliseconds) ms"
Write-Host ".NET Method: $($time3.TotalMilliseconds) ms"
```

### Best Practices สำหรับ Performance

```powershell
# ❌ ช้า - เรียก Get-Process หลายครั้ง
for ($i = 0; $i -lt 5; $i++) {
    $process = Get-Process | Where-Object Name -eq "pwsh"
}

# ✓ เร็ว - เรียก Get-Process ครั้งเดียว
$processes = Get-Process
for ($i = 0; $i -lt 5; $i++) {
    $process = $processes | Where-Object Name -eq "pwsh"
}

# ❌ ช้า - สร้าง Array ด้วย +=
$array = @()
1..1000 | ForEach-Object {
    $array += $_
}

# ✓ เร็ว - ใช้ ArrayList หรือ List
$list = [System.Collections.Generic.List[int]]::new()
1..1000 | ForEach-Object {
    $list.Add($_)
}

# ✓ เร็วที่สุด - ใช้ foreach กับ pipeline output
$array = foreach ($i in 1..1000) { $i }
```

---

## 🎯 ตัวอย่างโปรเจกต์จริง

### 1. Log Analyzer

```powershell
function Analyze-Logs {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$LogPath,

        [Parameter()]
        [ValidateSet("ERROR", "WARNING", "INFO", "ALL")]
        [string]$Level = "ALL",

        [Parameter()]
        [int]$Last = 100
    )

    try {
        if (-not (Test-Path $LogPath)) {
            throw "ไม่พบไฟล์ Log: $LogPath"
        }

        Write-Host "🔍 กำลังวิเคราะห์ Log: $LogPath" -ForegroundColor Cyan

        # อ่าน Log
        $logs = Get-Content -Path $LogPath -Tail $Last

        # กรอง Level
        if ($Level -ne "ALL") {
            $logs = $logs | Where-Object { $_ -match $Level }
        }

        # วิเคราะห์
        $analysis = @{
            TotalLines = $logs.Count
            Errors = ($logs | Where-Object { $_ -match "ERROR" }).Count
            Warnings = ($logs | Where-Object { $_ -match "WARNING" }).Count
            Info = ($logs | Where-Object { $_ -match "INFO" }).Count
        }

        # สรุปผล
        Write-Host "`n📊 สรุปผลการวิเคราะห์:" -ForegroundColor Green
        Write-Host "  บรรทัดทั้งหมด: $($analysis.TotalLines)"
        Write-Host "  Errors: $($analysis.Errors)" -ForegroundColor Red
        Write-Host "  Warnings: $($analysis.Warnings)" -ForegroundColor Yellow
        Write-Host "  Info: $($analysis.Info)" -ForegroundColor Cyan

        # แสดง Top Errors
        $errors = $logs | Where-Object { $_ -match "ERROR" } | Select-Object -First 5

        if ($errors) {
            Write-Host "`n❌ Top 5 Errors:" -ForegroundColor Red
            $errors | ForEach-Object { Write-Host "  $_" -ForegroundColor Gray }
        }

        return $analysis
    }
    catch {
        Write-Error "เกิดข้อผิดพลาด: $_"
    }
}

# ตัวอย่างการใช้งาน
# Analyze-Logs -LogPath "C:\logs\app.log" -Level "ERROR" -Last 50
```

### 2. Backup Manager

```powershell
function Start-SmartBackup {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$SourcePath,

        [Parameter(Mandatory=$true)]
        [string]$DestinationPath,

        [Parameter()]
        [int]$RetentionDays = 7,

        [Parameter()]
        [switch]$Compress
    )

    try {
        $timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
        $backupName = "Backup_$timestamp"
        $backupPath = Join-Path $DestinationPath $backupName

        Write-Host "🔄 เริ่มสำรองข้อมูล..." -ForegroundColor Cyan
        Write-Host "  จาก: $SourcePath"
        Write-Host "  ไป: $backupPath"

        # สร้างโฟลเดอร์ปลายทาง
        New-Item -ItemType Directory -Path $backupPath -Force | Out-Null

        # คัดลอกไฟล์
        $files = Get-ChildItem -Path $SourcePath -Recurse -File

        $progress = 0
        $total = $files.Count

        foreach ($file in $files) {
            $progress++
            $percentComplete = ($progress / $total) * 100

            Write-Progress -Activity "กำลังสำรองข้อมูล" `
                -Status "กำลังคัดลอก: $($file.Name)" `
                -PercentComplete $percentComplete

            $relativePath = $file.FullName.Substring($SourcePath.Length)
            $destFile = Join-Path $backupPath $relativePath
            $destDir = Split-Path $destFile -Parent

            if (-not (Test-Path $destDir)) {
                New-Item -ItemType Directory -Path $destDir -Force | Out-Null
            }

            Copy-Item -Path $file.FullName -Destination $destFile -Force
        }

        Write-Progress -Activity "กำลังสำรองข้อมูล" -Completed

        # บีบอัด (ถ้าต้องการ)
        if ($Compress) {
            Write-Host "📦 กำลังบีบอัดไฟล์..." -ForegroundColor Yellow

            $zipPath = "$backupPath.zip"
            Compress-Archive -Path $backupPath -DestinationPath $zipPath -Force

            Remove-Item -Path $backupPath -Recurse -Force
            Write-Host "✓ บีบอัดเรียบร้อย: $zipPath" -ForegroundColor Green
        }

        # ลบ Backup เก่า
        Write-Host "🧹 กำลังทำความสะอาด Backup เก่า..." -ForegroundColor Gray

        $oldBackups = Get-ChildItem -Path $DestinationPath |
            Where-Object {
                $_.Name -match "Backup_\d{8}_\d{6}" -and
                $_.CreationTime -lt (Get-Date).AddDays(-$RetentionDays)
            }

        foreach ($old in $oldBackups) {
            Remove-Item -Path $old.FullName -Recurse -Force
            Write-Host "  ✓ ลบ: $($old.Name)" -ForegroundColor Gray
        }

        Write-Host "`n✨ สำรองข้อมูลเสร็จสิ้น!" -ForegroundColor Green
        Write-Host "  ไฟล์ทั้งหมด: $total"
        Write-Host "  ขนาด: $([math]::Round(($files | Measure-Object -Property Length -Sum).Sum / 1MB, 2)) MB"

    }
    catch {
        Write-Error "เกิดข้อผิดพลาด: $_"
    }
}

# ตัวอย่างการใช้งาน
# Start-SmartBackup -SourcePath "C:\ImportantData" -DestinationPath "D:\Backups" -RetentionDays 14 -Compress
```

---

## 🎓 สรุป

ในบทนี้เราได้เรียนรู้:

✅ Advanced Functions กับ CmdletBinding
✅ Error Handling แบบมืออาชีพ
✅ Modules และ PSResourceGet (ใหม่!)
✅ Remote Management ด้วย PSRemoting
✅ การทำงานกับ APIs และ JSON
✅ Regular Expressions
✅ Performance Optimization
✅ โปรเจกต์ตัวอย่างจริง

---

**ก่อนหน้า**: [← PowerShell พื้นฐาน](01-PowerShell-Basics.md)
**ต่อไป**: [PowerShell ระดับสูง →](03-PowerShell-Advanced.md)

---

*Keep PowerShelling! 💪*
