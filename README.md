# 🚀 เอกสารการสอน PowerShell & Unix/Linux

> **ฉบับปี 2025**: เรียนรู้ทั้ง PowerShell 7.5 และ Unix/Linux จากพื้นฐานถึงขั้นสูง พร้อมมุกเล็กๆ และตัวอย่างสนุกๆ!

[![PowerShell Version](https://img.shields.io/badge/PowerShell-7.5-blue.svg)](https://github.com/PowerShell/PowerShell)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Year](https://img.shields.io/badge/year-2025-orange.svg)](2025)

---

## 📖 เกี่ยวกับเอกสารนี้

เอกสารชุดนี้สร้างขึ้นเพื่อสอน **PowerShell** และ **Unix/Linux** ให้กับผู้เริ่มต้นจนถึงผู้ที่ต้องการพัฒนาทักษะไปสู่ระดับมืออาชีพ โดยเนื้อหาทั้งหมดได้รับการอัพเดทตามข้อมูลล่าสุดในปี **2025**!

### ✨ จุดเด่น

- 🎯 **สอนตั้งแต่พื้นฐานจนถึงระดับสูง** - เริ่มจากศูนย์ไปจนถึง Master Level
- 😄 **อธิบายง่าย พร้อมมุกเล็กๆ** - เพราะการเรียนรู้ควรสนุก!
- 💻 **ตัวอย่างใช้งานจริง** - ไม่ใช่แค่ทฤษฎี แต่ใช้ได้จริง
- 🎮 **Workshops สุดมันส์** - ลงมือทำเพื่อเรียนรู้ได้จริง
- 🆕 **อัพเดทปี 2025** - PowerShell 7.5, Modern Unix Tools และ Best Practices ล่าสุด

---

## 📚 เนื้อหาในเอกสาร

### 🔷 PowerShell (Windows/Linux/macOS)

| บท | หัวข้อ | ระดับ | สิ่งที่จะได้เรียนรู้ |
|---|--------|-------|---------------------|
| 1 | [PowerShell พื้นฐาน](01-PowerShell-Basics.md) | ⭐ พื้นฐาน | Cmdlets, Pipeline, ตัวแปร, Control Flow, การจัดการไฟล์ |
| 2 | [PowerShell ระดับกลาง](02-PowerShell-Intermediate.md) | ⭐⭐ กลาง | Functions, Modules, Error Handling, Remote Management, APIs |
| 3 | [PowerShell ระดับสูง](03-PowerShell-Advanced.md) | ⭐⭐⭐ สูง | Classes, OOP, Jobs, Runspaces, Security, Cross-Platform |

**สิ่งที่ได้เรียนรู้:**
- PowerShell 7.5 features ใหม่ล่าสุด (ConvertTo-CliXml, PSResourceGet)
- การเขียน Scripts แบบมืออาชีพ
- Automation และ DevOps กับ PowerShell
- Cross-platform development

### 🐧 Unix/Linux

| บท | หัวข้อ | ระดับ | สิ่งที่จะได้เรียนรู้ |
|---|--------|-------|---------------------|
| 4 | [Unix พื้นฐาน](04-Unix-Basics.md) | ⭐ พื้นฐาน | 50+ คำสั่งพื้นฐาน, Pipeline, Permissions, Text Processing |
| 5 | [Unix ระดับกลาง](05-Unix-Intermediate.md) | ⭐⭐ กลาง | Shell Scripting, Regex, systemd, Networking, Package Management |
| 6 | [Unix ระดับสูง](06-Unix-Advanced.md) | ⭐⭐⭐ สูง | Docker, Security, Ansible, Kernel, Performance Tuning |

**สิ่งที่ได้เรียนรู้:**
- Classic Unix commands และ Modern tools (fzf, ripgrep, bat, exa)
- Shell Scripting patterns ขั้นสูง
- Container และ Orchestration
- Security hardening และ Automation

### 🎮 Workshops และตัวอย่างประยุกต์

| Workshop | เนื้อหา | เทคโนโลยี |
|----------|---------|-----------|
| [Workshops](07-Workshops.md) | System Monitor, Backup Automation, Log Analyzer | PowerShell & Bash |

---

## 🎯 เหมาะสำหรับใคร?

- 👨‍💻 **นักพัฒนา (Developers)** - เรียนรู้เครื่องมือที่ใช้ในการพัฒนาซอฟต์แวร์
- 🔧 **System Administrators** - จัดการ servers และระบบ
- 🚀 **DevOps Engineers** - Automation และ CI/CD
- 📊 **Data Engineers** - Data processing และ ETL
- 🎓 **นักเรียน / นักศึกษา** - เรียนรู้พื้นฐานที่สำคัญ
- 💡 **ผู้สนใจทั่วไป** - อยากเรียนรู้ Command Line และ Scripting

---

## 🚦 เริ่มต้นอย่างไร?

### 1. เลือกเส้นทางการเรียนรู้

```
🆕 มือใหม่หัดขับ
└─> PowerShell พื้นฐาน (บท 1) หรือ Unix พื้นฐาน (บท 4)
    └─> ระดับกลาง (บท 2 หรือ 5)
        └─> ระดับสูง (บท 3 หรือ 6)
            └─> Workshops (บท 7)

💪 มีพื้นฐานอยู่แล้ว
└─> ข้ามไปที่ระดับกลางหรือสูงเลย!

🎯 ต้องการเฉพาะเจาะจง
└─> เลือกอ่านเฉพาะหัวข้อที่สนใจได้เลย!
```

### 2. ติดตั้ง Tools

#### PowerShell 7.5

**Windows:**
```powershell
winget install Microsoft.PowerShell
```

**Linux (Ubuntu/Debian):**
```bash
wget -q https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install -y powershell
pwsh
```

**macOS:**
```bash
brew install --cask powershell
```

#### Modern Unix Tools (แนะนำ)

```bash
# Ubuntu/Debian
sudo apt install fzf ripgrep bat exa fd-find

# macOS
brew install fzf ripgrep bat exa fd

# Arch Linux
sudo pacman -S fzf ripgrep bat exa fd
```

### 3. เริ่มเรียนรู้!

เปิดเอกสารบทที่ 1 แล้วเริ่มเลย:
- [PowerShell พื้นฐาน →](01-PowerShell-Basics.md)
- [Unix พื้นฐาน →](04-Unix-Basics.md)

---

## 📖 วิธีใช้เอกสาร

### การอ่าน

- เอกสารเขียนเป็น Markdown อ่านง่าย
- มีตัวอย่าง code พร้อมคำอธิบาย
- ลอง run ตัวอย่างด้วยตัวเองเพื่อเข้าใจดีขึ้น

### การฝึกปฏิบัติ

1. **อ่านทฤษฎี** - เข้าใจหลักการก่อน
2. **ดูตัวอย่าง** - ศึกษา code ตัวอย่าง
3. **ลองเขียนเอง** - ฝึกเขียนตาม
4. **ทำ Workshop** - ประยุกต์ใช้จริง
5. **ทำโจทย์ท้าทาย** - พัฒนาทักษะต่อ

### เคล็ดลับ

💡 **ใช้ Tab Completion** - กด Tab เพื่อ auto-complete คำสั่ง
💡 **ใช้ History** - กด ↑↓ เพื่อดูคำสั่งที่เคยใช้
💡 **ใช้ Help** - `Get-Help <command>` หรือ `man <command>` หรือ `tldr <command>`
💡 **ทดลองเป็นสำคัญ** - อย่ากลัวผิด ลองไป!

---

## 🎓 สิ่งที่จะได้เรียนรู้

### PowerShell

- ✅ Cmdlets และ Pipeline
- ✅ Variables, Arrays, Hashtables
- ✅ Functions และ Modules
- ✅ Error Handling
- ✅ Remote Management (WinRM, SSH)
- ✅ Working with APIs และ JSON
- ✅ Classes และ OOP
- ✅ Background Jobs และ Runspaces
- ✅ Security และ Code Signing
- ✅ Cross-Platform Development
- ✅ PowerShell 7.5 New Features

### Unix/Linux

- ✅ 50+ คำสั่งพื้นฐาน
- ✅ Shell Scripting (Bash/Zsh)
- ✅ Text Processing (grep, sed, awk)
- ✅ Regular Expressions
- ✅ File Permissions และ Users
- ✅ Process Management
- ✅ Package Management (apt, dnf, pacman)
- ✅ systemd และ Service Management
- ✅ Networking Tools
- ✅ Docker และ Containers
- ✅ Security Hardening
- ✅ Automation (Ansible)
- ✅ Modern Tools (fzf, ripgrep, bat, exa)

---

## 🔥 Features ใหม่ล่าสุด (2025)

### PowerShell 7.5

- **ConvertTo-CliXml / ConvertFrom-CliXml** - แปลง objects เป็น XML โดยไม่ต้องเขียนไฟล์
- **PSResourceGet** - Module management ที่ดีกว่า
- **Tab Completion แบบฉลาด** - Type inference ที่ดีขึ้น
- **Test-Path Improvements** - ปรับปรุงการทำงาน
- **PSForEach และ PSWhere Aliases** - เขียนสั้นลงได้

### Modern Unix Tools

- **fzf** - Fuzzy finder สุดเจ๋ง
- **ripgrep (rg)** - grep แบบเร็วมาก
- **bat** - cat แบบสวยงาม
- **exa** - ls สมัยใหม่
- **fd** - find ที่ใช้ง่ายกว่า
- **tldr** - man pages แบบง่าย

---

## 📂 โครงสร้างเอกสาร

```
Powershell-Unix/
│
├── README.md                          # 📄 ไฟล์นี้
│
├── 01-PowerShell-Basics.md           # 🔷 PowerShell พื้นฐาน
├── 02-PowerShell-Intermediate.md     # 🔷 PowerShell ระดับกลาง
├── 03-PowerShell-Advanced.md         # 🔷 PowerShell ระดับสูง
│
├── 04-Unix-Basics.md                 # 🐧 Unix พื้นฐาน
├── 05-Unix-Intermediate.md           # 🐧 Unix ระดับกลาง
├── 06-Unix-Advanced.md               # 🐧 Unix ระดับสูง
│
└── 07-Workshops.md                   # 🎮 Workshops และตัวอย่าง
```

---

## 🤝 การมีส่วนร่วม

พบข้อผิดพลาดหรือมีข้อเสนอแนะ?
- เปิด Issue บน GitHub
- ส่ง Pull Request
- แชร์ประสบการณ์การเรียนรู้

---

## 📝 License

เอกสารนี้เผยแพร่ภายใต้ลิขสิทธิ์ MIT License - ใช้งานได้อย่างอิสระ

---

## 👨‍💻 ผู้เขียน

สร้างด้วย ❤️ สำหรับผู้เรียนรู้ PowerShell และ Unix/Linux ในปี 2025

---

## 🌟 ชอบเอกสารนี้?

- ⭐ Star repository นี้
- 📤 แชร์ให้เพื่อนๆ
- 💬 ให้ feedback

---

## 📞 ช่องทางติดต่อ

มีคำถามหรือต้องการความช่วยเหลือ?
- GitHub Issues: [เปิด Issue](https://github.com/yourusername/powershell-unix/issues)
- Discussions: [เข้าร่วมการสนทนา](https://github.com/yourusername/powershell-unix/discussions)

---

## 🗺️ Roadmap การเรียนรู้

```mermaid
graph TD
    A[เริ่มต้น] --> B{เลือกเส้นทาง}
    B --> C[PowerShell]
    B --> D[Unix/Linux]

    C --> C1[พื้นฐาน]
    C1 --> C2[ระดับกลาง]
    C2 --> C3[ระดับสูง]

    D --> D1[พื้นฐาน]
    D1 --> D2[ระดับกลาง]
    D2 --> D3[ระดับสูง]

    C3 --> E[Workshops]
    D3 --> E

    E --> F[Master Level!]
```

---

## 📚 แหล่งข้อมูลเพิ่มเติม

### PowerShell
- [Official PowerShell Documentation](https://docs.microsoft.com/powershell/)
- [PowerShell Gallery](https://www.powershellgallery.com/)
- [PowerShell GitHub](https://github.com/PowerShell/PowerShell)

### Unix/Linux
- [Linux Journey](https://linuxjourney.com/)
- [The Linux Command Line Book](http://linuxcommand.org/tlcl.php)
- [Bash Guide](https://mywiki.wooledge.org/BashGuide)

### Modern Tools
- [fzf](https://github.com/junegunn/fzf)
- [ripgrep](https://github.com/BurntSushi/ripgrep)
- [bat](https://github.com/sharkdp/bat)
- [exa](https://github.com/ogham/exa)

---

## 🎯 เป้าหมายหลังเรียนจบ

หลังจากเรียนจบเอกสารชุดนี้ คุณจะสามารถ:

✅ เขียน Scripts ทั้ง PowerShell และ Bash เพื่อ automate งานต่างๆ
✅ จัดการระบบ Windows และ Linux/Unix ได้อย่างมืออาชีพ
✅ ทำงาน DevOps และ SRE ได้
✅ Debug และแก้ไขปัญหาระบบได้
✅ สร้าง tools และ automation scripts
✅ ทำงานกับ cloud platforms (Azure, AWS, GCP)
✅ ประยุกต์ใช้ในงานจริงได้ทันที

---

## 🚀 เริ่มต้นเดี๋ยวนี้!

พร้อมแล้วใช่มั้ย? เลือกเส้นทางของคุณ:

<div align="center">

### [🔷 เริ่มเรียน PowerShell →](01-PowerShell-Basics.md)

### [🐧 เริ่มเรียน Unix/Linux →](04-Unix-Basics.md)

### [🎮 ดู Workshops →](07-Workshops.md)

</div>

---

<div align="center">

**Happy Learning! 🎉**

*"The command line is where the magic happens!"*

---

**สร้างเมื่อ**: มกราคม 2025
**เวอร์ชั่น**: 1.0.0
**สถานะ**: ✅ Complete

</div>
