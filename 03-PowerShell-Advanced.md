# ⚡ PowerShell ระดับสูง - Master Level

> **2025 Edition**: สุดยอดเทคนิคสำหรับ PowerShell 7.5 + .NET 9

## 📚 เนื้อหาในบทนี้

พร้อมก้าวสู่ระดับ Master แล้วใช่มั้ย? มาเริ่มกันเลย!

- Classes และ Object-Oriented PowerShell
- Workflows และ Jobs (Background Processing)
- DSC (Desired State Configuration)
- Advanced Scripting Techniques
- Security และ Code Signing
- Azure Automation กับ PowerShell
- Cross-Platform Development (.NET 9)
- PowerShell 7.5 New Features

---

## 🎭 Classes - OOP ใน PowerShell

### สร้าง Class พื้นฐาน

```powershell
class Person {
    # Properties
    [string]$Name
    [int]$Age
    [string]$Email
    hidden [string]$Password  # hidden = private-ish

    # Constructor
    Person([string]$name, [int]$age) {
        $this.Name = $name
        $this.Age = $age
    }

    # Constructor Overload
    Person([string]$name, [int]$age, [string]$email) {
        $this.Name = $name
        $this.Age = $age
        $this.Email = $email
    }

    # Method
    [string] GetInfo() {
        return "ชื่อ: $($this.Name), อายุ: $($this.Age) ปี"
    }

    # Method with Parameter
    [void] SetPassword([string]$password) {
        $this.Password = $password
        Write-Host "ตั้งรหัสผ่านเรียบร้อย" -ForegroundColor Green
    }

    [bool] VerifyPassword([string]$password) {
        return $this.Password -eq $password
    }
}

# ใช้งาน Class
$person1 = [Person]::new("สมชาย", 25)
$person1.GetInfo()

$person2 = [Person]::new("สมหญิง", 28, "somying@example.com")
Write-Host $person2.GetInfo()

$person1.SetPassword("MySecret123")
$person1.VerifyPassword("MySecret123")
```

### Inheritance (การสืบทอด)

```powershell
class Employee : Person {
    [string]$EmployeeId
    [string]$Department
    [double]$Salary

    # Constructor
    Employee([string]$name, [int]$age, [string]$empId, [string]$dept)
        : base($name, $age) {
        $this.EmployeeId = $empId
        $this.Department = $dept
    }

    # Override Method
    [string] GetInfo() {
        $baseInfo = ([Person]$this).GetInfo()
        return "$baseInfo, รหัสพนักงาน: $($this.EmployeeId), แผนก: $($this.Department)"
    }

    # New Method
    [void] GiveSalaryRaise([double]$percentage) {
        $oldSalary = $this.Salary
        $this.Salary += $this.Salary * ($percentage / 100)
        Write-Host "เงินเดือนเพิ่มจาก $oldSalary เป็น $($this.Salary) บาท (+$percentage%)" -ForegroundColor Green
    }
}

# ใช้งาน
$emp = [Employee]::new("นายสมใจ", 30, "E001", "IT")
$emp.Salary = 50000
Write-Host $emp.GetInfo()
$emp.GiveSalaryRaise(10)
```

### Interface-like Design (Abstract Pattern)

```powershell
class ILogger {
    [void] Log([string]$message) {
        throw "ต้อง implement method Log()"
    }
}

class FileLogger : ILogger {
    [string]$LogPath

    FileLogger([string]$path) {
        $this.LogPath = $path
    }

    [void] Log([string]$message) {
        $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        "$timestamp - $message" | Add-Content -Path $this.LogPath
        Write-Host "📝 Log ลงไฟล์: $message" -ForegroundColor Gray
    }
}

class ConsoleLogger : ILogger {
    [void] Log([string]$message) {
        $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        Write-Host "[$timestamp] $message" -ForegroundColor Cyan
    }
}

class DatabaseLogger : ILogger {
    [string]$ConnectionString

    DatabaseLogger([string]$connStr) {
        $this.ConnectionString = $connStr
    }

    [void] Log([string]$message) {
        # จำลองการบันทึกลง Database
        Write-Host "💾 Log ลง Database: $message" -ForegroundColor Yellow
    }
}

# ใช้งาน Polymorphism
function Write-Log {
    param(
        [ILogger]$Logger,
        [string]$Message
    )
    $Logger.Log($Message)
}

# ทดสอบ
$fileLogger = [FileLogger]::new("C:\temp\app.log")
$consoleLogger = [ConsoleLogger]::new()
$dbLogger = [DatabaseLogger]::new("Server=localhost;Database=Logs")

Write-Log -Logger $fileLogger -Message "เริ่มแอปพลิเคชัน"
Write-Log -Logger $consoleLogger -Message "กำลังประมวลผล..."
Write-Log -Logger $dbLogger -Message "เสร็จสิ้นการประมวลผล"
```

### Enum และ Attributes

```powershell
# Enum
enum Status {
    Pending
    InProgress
    Completed
    Failed
}

enum Priority {
    Low = 1
    Medium = 5
    High = 10
    Critical = 20
}

# Class ที่ใช้ Enum
class Task {
    [string]$Name
    [Status]$Status
    [Priority]$Priority
    [datetime]$CreatedDate
    [datetime]$CompletedDate

    Task([string]$name, [Priority]$priority) {
        $this.Name = $name
        $this.Status = [Status]::Pending
        $this.Priority = $priority
        $this.CreatedDate = Get-Date
    }

    [void] Start() {
        $this.Status = [Status]::InProgress
        Write-Host "▶️  เริ่มงาน: $($this.Name)" -ForegroundColor Yellow
    }

    [void] Complete() {
        $this.Status = [Status]::Completed
        $this.CompletedDate = Get-Date
        $duration = $this.CompletedDate - $this.CreatedDate
        Write-Host "✅ เสร็จงาน: $($this.Name) (ใช้เวลา $($duration.TotalMinutes.ToString('N2')) นาที)" -ForegroundColor Green
    }

    [void] Fail() {
        $this.Status = [Status]::Failed
        Write-Host "❌ งานล้มเหลว: $($this.Name)" -ForegroundColor Red
    }
}

# ใช้งาน
$task1 = [Task]::new("พัฒนา Feature X", [Priority]::High)
$task1.Start()
Start-Sleep -Seconds 2
$task1.Complete()

$task2 = [Task]::new("แก้ Bug Y", [Priority]::Critical)
$task2.Start()
$task2.Fail()
```

---

## 🔄 Background Jobs และ Runspaces

### PowerShell Jobs

```powershell
# Start Background Job
$job = Start-Job -ScriptBlock {
    param($Number)
    Start-Sleep -Seconds 5
    return "ผลลัพธ์: $($Number * 2)"
} -ArgumentList 10

Write-Host "Job เริ่มทำงานแล้ว (ID: $($job.Id))" -ForegroundColor Cyan

# ตรวจสอบสถานะ
Get-Job

# รอให้ Job เสร็จ
Wait-Job -Job $job

# รับผลลัพธ์
$result = Receive-Job -Job $job
Write-Host $result

# ลบ Job
Remove-Job -Job $job
```

### Multiple Jobs แบบมืออาชีพ

```powershell
function Start-ParallelProcessing {
    param(
        [int[]]$Numbers,
        [int]$ThrottleLimit = 5
    )

    $jobs = @()

    foreach ($num in $Numbers) {
        # รอถ้า Job เต็มแล้ว
        while ((Get-Job -State Running).Count -ge $ThrottleLimit) {
            Start-Sleep -Milliseconds 100
        }

        $job = Start-Job -ScriptBlock {
            param($n)
            Start-Sleep -Seconds (Get-Random -Minimum 1 -Maximum 5)

            [PSCustomObject]@{
                Number = $n
                Square = $n * $n
                Cube = $n * $n * $n
                ProcessedBy = $env:COMPUTERNAME
                Timestamp = Get-Date
            }
        } -ArgumentList $num

        $jobs += $job
        Write-Host "✓ เริ่ม Job สำหรับตัวเลข $num" -ForegroundColor Gray
    }

    Write-Host "`n⏳ รอให้ทุก Job เสร็จ..." -ForegroundColor Cyan

    # รอให้ทุก Job เสร็จ
    $jobs | Wait-Job | Out-Null

    # รวบรวมผลลัพธ์
    $results = $jobs | Receive-Job

    # ทำความสะอาด
    $jobs | Remove-Job

    return $results
}

# ทดสอบ
$numbers = 1..10
$results = Start-ParallelProcessing -Numbers $numbers -ThrottleLimit 3

Write-Host "`n📊 ผลลัพธ์:" -ForegroundColor Green
$results | Format-Table -AutoSize
```

### Runspaces - เร็วกว่า Jobs!

```powershell
function Invoke-ParallelRunspace {
    param(
        [scriptblock]$ScriptBlock,
        [array]$InputObjects,
        [int]$ThrottleLimit = 5
    )

    # สร้าง Runspace Pool
    $runspacePool = [runspacefactory]::CreateRunspacePool(1, $ThrottleLimit)
    $runspacePool.Open()

    $runspaces = @()

    foreach ($input in $InputObjects) {
        $runspace = [powershell]::Create()
        $runspace.RunspacePool = $runspacePool

        [void]$runspace.AddScript($ScriptBlock)
        [void]$runspace.AddArgument($input)

        $runspaces += [PSCustomObject]@{
            Pipe = $runspace
            Status = $runspace.BeginInvoke()
        }
    }

    Write-Host "⚡ เริ่ม $($InputObjects.Count) Runspaces..." -ForegroundColor Cyan

    # รวบรวมผลลัพธ์
    $results = foreach ($runspace in $runspaces) {
        $runspace.Pipe.EndInvoke($runspace.Status)
        $runspace.Pipe.Dispose()
    }

    $runspacePool.Close()
    $runspacePool.Dispose()

    return $results
}

# ทดสอบ
$scriptBlock = {
    param($number)
    Start-Sleep -Seconds 1
    [PSCustomObject]@{
        Input = $number
        Result = $number * 2
        Thread = [System.Threading.Thread]::CurrentThread.ManagedThreadId
    }
}

$results = Invoke-ParallelRunspace -ScriptBlock $scriptBlock -InputObjects (1..20) -ThrottleLimit 5

Write-Host "`n✅ ผลลัพธ์:" -ForegroundColor Green
$results | Format-Table -AutoSize
```

---

## 🔐 Security และ Best Practices

### Execution Policy

```powershell
# ดู Execution Policy ปัจจุบัน
Get-ExecutionPolicy -List

# ตั้งค่า Execution Policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Bypass ชั่วคราว (ระวัง!)
powershell.exe -ExecutionPolicy Bypass -File script.ps1
```

### Credential Management

```powershell
# รับ Credential แบบปลอดภัย
$cred = Get-Credential -Message "กรุณาใส่ Username และ Password"

# ดึงข้อมูล
Write-Host "Username: $($cred.UserName)"

# แปลง SecureString เป็น Plain Text (ระวัง!)
$password = $cred.GetNetworkCredential().Password

# เก็บ Credential ลงไฟล์ (เข้ารหัส)
$cred | Export-Clixml -Path "cred.xml"

# โหลด Credential จากไฟล์
$savedCred = Import-Clixml -Path "cred.xml"

# ใช้ Credential
Invoke-Command -ComputerName "Server01" -Credential $savedCred -ScriptBlock {
    Get-Service
}
```

### Secure String Handling

```powershell
# สร้าง SecureString
$securePassword = ConvertTo-SecureString "MyP@ssw0rd" -AsPlainText -Force

# แปลง SecureString เป็น Encrypted String
$encrypted = $securePassword | ConvertFrom-SecureString

# บันทึกลงไฟล์
$encrypted | Out-File "password.txt"

# อ่านและแปลงกลับ
$savedEncrypted = Get-Content "password.txt"
$securePassword = $savedEncrypted | ConvertTo-SecureString

# สร้าง PSCredential
$username = "admin"
$credential = New-Object System.Management.Automation.PSCredential($username, $securePassword)
```

### Code Signing (ขั้นสูง)

```powershell
# สร้าง Self-Signed Certificate (สำหรับทดสอบ)
$cert = New-SelfSignedCertificate -Subject "CN=PowerShell Code Signing" `
    -Type CodeSigning `
    -CertStoreLocation Cert:\CurrentUser\My

# ดู Certificate
Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert

# Sign Script
$scriptPath = "C:\Scripts\MyScript.ps1"
Set-AuthenticodeSignature -FilePath $scriptPath -Certificate $cert

# ตรวจสอบ Signature
Get-AuthenticodeSignature -FilePath $scriptPath

# Trust Certificate (เพิ่มเข้า Trusted Publishers)
$cert | Export-Certificate -FilePath "C:\cert.cer"
Import-Certificate -FilePath "C:\cert.cer" -CertStoreLocation Cert:\CurrentUser\TrustedPublisher
```

---

## 🎯 Advanced Scripting Techniques

### Splatting Parameters

```powershell
# แทนที่จะเขียนแบบนี้
Get-ChildItem -Path "C:\Windows" -Filter "*.log" -Recurse -ErrorAction SilentlyContinue

# เขียนแบบนี้ดีกว่า (Splatting)
$params = @{
    Path = "C:\Windows"
    Filter = "*.log"
    Recurse = $true
    ErrorAction = 'SilentlyContinue'
}

Get-ChildItem @params

# ตัวอย่างจริง
function New-UserAccount {
    param(
        [string]$Username,
        [string]$FullName,
        [string]$Department,
        [string]$Email
    )

    $adParams = @{
        Name = $Username
        DisplayName = $FullName
        Department = $Department
        EmailAddress = $Email
        Enabled = $true
        ChangePasswordAtLogon = $true
        Path = "OU=Users,DC=company,DC=com"
    }

    # New-ADUser @adParams  # ต้องมี AD Module
    Write-Host "สร้างผู้ใช้: $Username ($FullName)" -ForegroundColor Green
}
```

### Pipeline Functions (Advanced)

```powershell
function Format-FileSize {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipeline=$true)]
        [System.IO.FileInfo]$File
    )

    begin {
        Write-Verbose "เริ่มประมวลผลไฟล์..."
        $totalSize = 0
    }

    process {
        $sizeInMB = [math]::Round($File.Length / 1MB, 2)
        $totalSize += $File.Length

        [PSCustomObject]@{
            Name = $File.Name
            SizeMB = $sizeInMB
            LastModified = $File.LastWriteTime
            Extension = $File.Extension
        }
    }

    end {
        Write-Verbose "รวมขนาดทั้งหมด: $([math]::Round($totalSize / 1MB, 2)) MB"
    }
}

# ใช้งาน
Get-ChildItem -Path "C:\Windows\System32" -File |
    Select-Object -First 10 |
    Format-FileSize -Verbose |
    Sort-Object SizeMB -Descending |
    Format-Table -AutoSize
```

### Dynamic Parameters

```powershell
function Get-ComputerData {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory=$true)]
        [string]$ComputerName
    )

    DynamicParam {
        # สร้าง Parameter Dictionary
        $paramDictionary = New-Object System.Management.Automation.RuntimeDefinedParameterDictionary

        # สร้าง Dynamic Parameter "DataType"
        $attributeCollection = New-Object System.Collections.ObjectModel.Collection[System.Attribute]

        $paramAttribute = New-Object System.Management.Automation.ParameterAttribute
        $paramAttribute.Mandatory = $true
        $attributeCollection.Add($paramAttribute)

        $validateSet = New-Object System.Management.Automation.ValidateSetAttribute("CPU","Memory","Disk","All")
        $attributeCollection.Add($validateSet)

        $dynParam = New-Object System.Management.Automation.RuntimeDefinedParameter("DataType", [string], $attributeCollection)
        $paramDictionary.Add("DataType", $dynParam)

        return $paramDictionary
    }

    begin {
        $dataType = $PSBoundParameters['DataType']
    }

    process {
        Write-Host "กำลังดึงข้อมูล $dataType จาก $ComputerName..." -ForegroundColor Cyan

        switch ($dataType) {
            "CPU" {
                Write-Host "CPU: Intel Core i7 @ 3.5GHz"
            }
            "Memory" {
                Write-Host "Memory: 16GB DDR4"
            }
            "Disk" {
                Write-Host "Disk: 512GB SSD"
            }
            "All" {
                Write-Host "CPU: Intel Core i7 @ 3.5GHz"
                Write-Host "Memory: 16GB DDR4"
                Write-Host "Disk: 512GB SSD"
            }
        }
    }
}

# ใช้งาน
Get-ComputerData -ComputerName "Server01" -DataType "All"
```

---

## 🌐 Cross-Platform Development

### Platform Detection

```powershell
# ตรวจสอบ Platform (PowerShell 7+)
if ($IsWindows) {
    Write-Host "Running on Windows" -ForegroundColor Cyan
    $systemDrive = $env:SystemDrive
}
elseif ($IsLinux) {
    Write-Host "Running on Linux" -ForegroundColor Green
    $systemDrive = "/"
}
elseif ($IsMacOS) {
    Write-Host "Running on macOS" -ForegroundColor Yellow
    $systemDrive = "/"
}

Write-Host "System Drive: $systemDrive"

# Path Separator
$pathSeparator = [System.IO.Path]::PathSeparator
$dirSeparator = [System.IO.Path]::DirectorySeparatorChar

Write-Host "Path Separator: $pathSeparator"
Write-Host "Directory Separator: $dirSeparator"
```

### Cross-Platform Script

```powershell
function Get-SystemInformation {
    [CmdletBinding()]
    param()

    $info = @{
        Platform = if ($IsWindows) { "Windows" }
                  elseif ($IsLinux) { "Linux" }
                  elseif ($IsMacOS) { "macOS" }
                  else { "Unknown" }
        PowerShellVersion = $PSVersionTable.PSVersion.ToString()
        DotNetVersion = [System.Runtime.InteropServices.RuntimeInformation]::FrameworkDescription
    }

    if ($IsWindows) {
        $os = Get-CimInstance Win32_OperatingSystem
        $info.OSVersion = $os.Caption
        $info.Architecture = $os.OSArchitecture
    }
    elseif ($IsLinux -or $IsMacOS) {
        $info.OSVersion = (uname -s) + " " + (uname -r)
        $info.Architecture = uname -m
    }

    [PSCustomObject]$info | Format-List
}

Get-SystemInformation
```

---

## ⚡ PowerShell 7.5 New Features (2025)

### 1. ConvertTo-CliXml และ ConvertFrom-CliXml

```powershell
# ใหม่ใน 7.5! แปลง Object เป็น XML โดยไม่ต้องเขียนไฟล์
$processes = Get-Process | Select-Object -First 5
$xml = $processes | ConvertTo-CliXml

Write-Host "XML Length: $($xml.Length) characters"

# แปลงกลับเป็น Object
$restored = $xml | ConvertFrom-CliXml
$restored | Format-Table Name, Id, CPU
```

### 2. Register-ArgumentCompleter -NativeFallback

```powershell
# Tab Completion สำหรับคำสั่ง Native
Register-ArgumentCompleter -Native -CommandName 'git' -ScriptBlock {
    param($wordToComplete, $commandAst, $cursorPosition)

    $gitCommands = 'add', 'commit', 'push', 'pull', 'status', 'branch', 'checkout', 'merge'

    $gitCommands | Where-Object { $_ -like "$wordToComplete*" } | ForEach-Object {
        [System.Management.Automation.CompletionResult]::new($_, $_, 'ParameterValue', $_)
    }
}

# ลองพิมพ์: git [Tab]
```

### 3. Test-Path Improvements

```powershell
# Test-Path ปรับปรุงใน 7.5
$paths = @(
    "C:\Windows"
    "C:\NotExist"
    "C:\Windows\System32\notepad.exe"
)

foreach ($path in $paths) {
    $exists = Test-Path -Path $path
    $type = if (Test-Path -Path $path -PathType Container) { "Directory" }
           elseif (Test-Path -Path $path -PathType Leaf) { "File" }
           else { "N/A" }

    Write-Host "$path : $exists ($type)"
}
```

---

## 🎯 Real-World Advanced Projects

### 1. Configuration Manager

```powershell
class ConfigManager {
    [string]$ConfigPath
    [hashtable]$Config

    ConfigManager([string]$path) {
        $this.ConfigPath = $path
        $this.Load()
    }

    [void] Load() {
        if (Test-Path $this.ConfigPath) {
            $json = Get-Content $this.ConfigPath -Raw | ConvertFrom-Json
            $this.Config = @{}
            $json.PSObject.Properties | ForEach-Object {
                $this.Config[$_.Name] = $_.Value
            }
            Write-Host "✓ โหลด Config จาก: $($this.ConfigPath)" -ForegroundColor Green
        } else {
            $this.Config = @{}
            Write-Host "⚠️  ไม่พบไฟล์ Config สร้างใหม่..." -ForegroundColor Yellow
        }
    }

    [void] Save() {
        $this.Config | ConvertTo-Json -Depth 5 | Set-Content $this.ConfigPath
        Write-Host "✓ บันทึก Config" -ForegroundColor Green
    }

    [object] Get([string]$key) {
        return $this.Config[$key]
    }

    [void] Set([string]$key, [object]$value) {
        $this.Config[$key] = $value
        Write-Host "✓ ตั้งค่า: $key = $value" -ForegroundColor Cyan
    }

    [void] Remove([string]$key) {
        $this.Config.Remove($key)
        Write-Host "✓ ลบค่า: $key" -ForegroundColor Yellow
    }

    [void] Display() {
        Write-Host "`n=== Configuration ===" -ForegroundColor Cyan
        $this.Config.GetEnumerator() | Sort-Object Name | ForEach-Object {
            Write-Host "  $($_.Key): $($_.Value)" -ForegroundColor Gray
        }
    }
}

# ใช้งาน
$config = [ConfigManager]::new("app-config.json")
$config.Set("AppName", "MyApp")
$config.Set("Version", "1.0.0")
$config.Set("Debug", $true)
$config.Set("MaxConnections", 100)
$config.Display()
$config.Save()

# โหลดครั้งต่อไป
$config2 = [ConfigManager]::new("app-config.json")
Write-Host "`nAppName: $($config2.Get('AppName'))"
```

### 2. Task Scheduler with Priority Queue

```powershell
class PriorityQueue {
    hidden [System.Collections.Generic.SortedDictionary[int, System.Collections.Generic.Queue[object]]]$Queue

    PriorityQueue() {
        $this.Queue = [System.Collections.Generic.SortedDictionary[int, System.Collections.Generic.Queue[object]]]::new()
    }

    [void] Enqueue([object]$item, [int]$priority) {
        if (-not $this.Queue.ContainsKey($priority)) {
            $this.Queue[$priority] = [System.Collections.Generic.Queue[object]]::new()
        }
        $this.Queue[$priority].Enqueue($item)
    }

    [object] Dequeue() {
        foreach ($priority in $this.Queue.Keys) {
            $queue = $this.Queue[$priority]
            if ($queue.Count -gt 0) {
                $item = $queue.Dequeue()
                if ($queue.Count -eq 0) {
                    $this.Queue.Remove($priority)
                }
                return $item
            }
        }
        return $null
    }

    [int] Count() {
        $total = 0
        foreach ($queue in $this.Queue.Values) {
            $total += $queue.Count
        }
        return $total
    }
}

# ใช้งาน
$taskQueue = [PriorityQueue]::new()

$taskQueue.Enqueue("Task A (Low)", 10)
$taskQueue.Enqueue("Task B (High)", 1)
$taskQueue.Enqueue("Task C (Medium)", 5)
$taskQueue.Enqueue("Task D (Critical)", 1)

Write-Host "Tasks in queue: $($taskQueue.Count())`n"

while ($taskQueue.Count() -gt 0) {
    $task = $taskQueue.Dequeue()
    Write-Host "▶️  Processing: $task" -ForegroundColor Cyan
    Start-Sleep -Milliseconds 500
}
```

---

## 🎓 สรุป

ยินดีด้วย! คุณได้เรียนรู้:

✅ Classes และ OOP ใน PowerShell
✅ Background Jobs และ Runspaces
✅ Security และ Code Signing
✅ Advanced Scripting Techniques
✅ Cross-Platform Development
✅ PowerShell 7.5 New Features
✅ Real-World Advanced Projects

---

**ก่อนหน้า**: [← PowerShell ระดับกลาง](02-PowerShell-Intermediate.md)
**ต่อไป**: [Unix พื้นฐาน →](04-Unix-Basics.md)

---

*You're now a PowerShell Master! 🏆*
