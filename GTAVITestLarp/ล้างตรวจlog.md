---
ข้อมูลตำแหน่งขยะ
---
ตำแหน่ง ประเภทไฟล์
%LOCALAPPDATA%\larp\cache Cache ของ Runtime
%LOCALAPPDATA%\larp\data ข้อมูลเกม / Settings
%APPDATA%\app.skuza.vodka\cache Shader / Pipeline Cache
%APPDATA%\app.skuza.vodka\data Save / Settings
%LOCALAPPDATA%\Temp ไฟล์ชั่วคราว Windows
%LOCALAPPDATA%\Microsoft\VisualStudio Cache ของ VS2022
%LOCALAPPDATA%\NuGet Package Cache


```
#ล้างเฉพราะขยะ
# VODKA + Windows cleanup
# ปิด Vodka และเกมก่อนใช้งาน

$ErrorActionPreference = "SilentlyContinue"

$targets = @(
    "$env:LOCALAPPDATA\larp\cache",
    "$env:APPDATA\app.skuza.vodka\cache",
    "$env:LOCALAPPDATA\Temp"
)

Write-Host "`n=== ตรวจสอบพื้นที่ก่อนลบ ===" -ForegroundColor Cyan

foreach ($path in $targets) {
    if (Test-Path $path) {
        $size = (Get-ChildItem $path -Recurse -File |
            Measure-Object Length -Sum).Sum / 1GB

        Write-Host ("{0:N2} GB : {1}" -f $size,$path)
    }
}

$confirm = Read-Host "`nพิมพ์ CLEAN เพื่อยืนยันการลบ"

if ($confirm -eq "CLEAN") {
    foreach ($path in $targets) {
        if (Test-Path $path) {
            Get-ChildItem $path -Force |
                Remove-Item -Recurse -Force
            Write-Host "เคลียร์แล้ว: $path" -ForegroundColor Green
        }
    }
}

Write-Host "`nเสร็จสิ้น"



#ล้างโฟร์เดอร์ใหญ่


$paths = @(
    "$env:LOCALAPPDATA\larp",
    "$env:LOCALAPPDATA\VODKA",
    "$env:APPDATA\app.skuza.vodka",
    "$env:LOCALAPPDATA\Microsoft\VisualStudio",
    "$env:LOCALAPPDATA\NuGet",
    "$env:LOCALAPPDATA\Temp"
)

foreach ($p in $paths) {
    if (Test-Path $p) {
        $bytes = (Get-ChildItem $p -Recurse -File |
            Measure-Object Length -Sum).Sum

        [PSCustomObject]@{
            Folder = $p
            SizeGB = [math]::Round($bytes / 1GB, 2)
        }
    }
} | Format-Table -AutoSize

```


---
Protoshop Lib
---

```.md

โฟลเดอร์ที่ต้องตรวจสอบหลังถอน
ตำแหน่ง การจัดการ
C:\Program Files\Adobe ตรวจสอบและลบส่วนที่เหลือหลังถอน
C:\Program Files\Common Files\Adobe อย่าลบจนกว่า Cleaner จะจัดการ
C:\Program Files (x86)\Common Files\Adobe ตรวจสอบส่วนที่เหลือ
C:\ProgramData\Adobe ตรวจสอบหลังถอน
%AppData%\Adobe สำรองค่าตั้งค่าก่อน
%LocalAppData%\Adobe ตรวจสอบแคชและไฟล์ค้าง


สำหรับงานของคุณที่ต้องการเอาภาพถ่ายมาเปลี่ยนเป็น เอกสารสแกนขาวดำ ขนาด A4 ใน Photoshop 2026 ผมแนะนำให้หาเครื่องมือที่ทำได้ครบ 5 อย่าง:

* แก้ภาพเอียงและปรับมุมกระดาษให้ตรง (Perspective Correction)

* ลบเงาและพื้นหลังสีเทา

* เพิ่มความคมชัดตัวอักษร

* แปลงเป็นขาวดำแบบเอกสารสแกน โดยไม่ทำให้ตัวหนังสือหาย

* ปรับขนาดและจัดวางให้เต็ม A4 พร้อมทำหลายหน้าเป็นชุด

ผมหาตัวที่ตรงกับงานเอกสารมาแล้วครับ มีทั้งปลั๊กอิน Photoshop และโปรแกรมเสริมที่ทำงานเฉพาะทางกว่า

### ตัวที่แนะนำ

![document-scanner-sdk · PyPI](https://images.openai.com/static-rsc-4/Cr3DP5-VkbdjyuMW8-7oIJDQYpokSgMvbxCCC5zWZPFxsILPK34VnhUCrykaU2jtyLP6cxqcksWI4eFlISLdDJn10L6ttlrNLPONtb42qUeewce_Ki-oUXBs71d-yD8sJ_WyetHabbiMU1HQVIZoBm8JRLTEMPUlZc9Rm9JUWiw-GqXsG8-w_0r3vNm3dz0Y?purpose=fullsize)

1\. Perspec

แนะนำให้ลองก่อน

* ตรวจจับขอบกระดาษอัตโนมัติ

* แก้ภาพถ่ายเอียงและมุมเบี้ยว

* รองรับเอกสารหลายภาพและรวม PDF

[GitHub ดาวน์โหลดและซอร์สโค้ด](https://github.com/ad-si/Perspec?utm_source=chatgpt.com)

![How To Improve The Quality Of A Scanned Image](https://images.openai.com/static-rsc-4/qvo7UvUc0A-hgW1NTuyzqwBTHgFuN5InKXP6bdgYeGFkn7Yy9_KQjUOPrAJ_YIrytIhZLYEJlqlEF_Zu3rFLELnWAGawQ0E6hdjZfLaPMoB3C1zObOA9zNkFDSnXcoGJJiQFxsGZ0Bi9YPHZtXyGpTBT5z2PRts4SBUDHtVEldM0r2ZIMxNoI9U8OsdHRAig?purpose=fullsize)

2\. Photoshop Actions + Batch

ฟรี ไม่ต้องลงปลั๊กอิน

* ปรับ Levels และ Curves

* ลบพื้นหลังเทา

* ทำเอกสารขาวดำ

* ประมวลผลหลายไฟล์พร้อมกัน

[คู่มือ Adobe Batch Processing](https://helpx.adobe.com/ca/photoshop/desktop/automate-tasks/process-a-batch-of-files/batch-process-files.html?utm_source=chatgpt.com)

![How To Import, Edit & Save a PDF In Photoshop (3 Easy Steps)](https://images.openai.com/static-rsc-4/4Iy3TmTAkNDXxTPtI6-D_uaek8y4-fuVKujBEsJrIVXUavH2hYenBflZMGBuvGWFyAd7prdRAmOOimWf-CauwzyWBXxFLW2F0gLcfytJZ5-f7Q-VmYHKv0lvFOq6ZxKGUbOYEQOdzFdpAx-Prh94j8xFwTY-jNDuu-9JG_5Jf3l4feHcASndJW-PjmDlzXkP?purpose=fullsize)

3\. PDF20

* นำเข้า PDF เป็นภาพหรือหลายเลเยอร์

* เลือก DPI และขนาดหน้า

* ส่งออก PDF กลับได้

[ดาวน์โหลด PDF20 Plugin](https://www.pdf20.com/adobe-plugin?utm_source=chatgpt.com)

![Mars Premedia | Images To PDF](https://images.openai.com/static-rsc-4/e3RdPMhFZtfTPXoEUTLYU6m019qsuN7T0CNYZHxCk1Nb4azK_THimgWmtvYPCsLbu8xR6axDzY5G6R49_oGl8XoeVL_DLV_uHg6kWTBlqCpXAOv5XDK7VpXyQMSRA5PbNKMh3srUDSp6wRqCQq8eVoLdnGeZcHFQb74c9xU7pXosUbBATFfIK0DKik_iZfn8?purpose=fullsize)

4\. Mars Premedia Photoshop Scripts

* Images to PDF

* เพิ่มความละเอียดภาพ

* Crop และจัดการภาพหลายไฟล์

[ดาวน์โหลด Photoshop Scripts](https://www.marspremedia.com/software/photoshop/?utm_source=chatgpt.com)

### Workflow ที่ผมแนะนำ

* Perspec

    ตัดขอบกระดาษและแก้ภาพเอียง

* Photoshop 2026

    ลดเงา ปรับความคมชัด และแก้ภาพเบลอ

* Levels / Threshold

    ทำพื้นกระดาษขาวและตัวหนังสือดำ

* A4 300 DPI

    จัดหน้าให้ได้ขนาดพิมพ์จริง

* PDF Export

    รวมเอกสารหลายหน้าเป็น PDF

### ขอเน้นอีกเรื่อง

ภาพเอกสารของคุณมีทั้งตัวหนังสือไทย ลายเซ็น และรายละเอียดเล็ก ๆ ผมไม่แนะนำให้ใช้ Threshold แบบตัดขาวดำทันที เพราะตัวอักษรจางและเส้นลายเซ็นอาจหายได้

อยากให้ผมทำชุด Photoshop Action สำหรับ Photoshop 2026 ให้ด้วยไหม?

จะทำเป็นชุดกดครั้งเดียว ประกอบด้วยแก้เงา → เพิ่มความคม → ขาวดำ → จัด A4 → บันทึก TIFF/PDF โดยเก็บต้นฉบับไว้ด้วยครับ

```


---
Vram or Ram 
---

```.md
ประมวลผล 7s

เข้าใจแล้ว ประเด็นของคุณมีอยู่ 2 เรื่องที่ต้องแยกแก้ครับ และผมไม่แนะนำให้ลง Windows ใหม่ทันที เพราะอาจไม่ได้แก้ต้นเหตุ

* RAM 32 GB เหลือใช้ได้ประมาณ 28 GB และ RTX 4050 มี VRAM 6 GB แต่แสดงพื้นที่ใช้ได้ประมาณ 5.8 GB

* Disk Management มีพาร์ทิชันสงวนสิทธิ์หลายอัน บางอันกดจัดการแล้วขึ้น Error จึงกลายเป็นสร้างพาร์ทิชันใหม่ทับปัญหาเดิมแทนที่จะจัดการของเก่า

### 1\. เรื่อง RAM / VRAM

จากฮาร์ดแวร์ที่เคยแจ้งไว้ เครื่องมี RTX 4050 Laptop และ AMD Radeon 780M

* RTX 4050 มี VRAM จริง 6 GB ไม่ควรไปแบ่งหรือจอง VRAM เพิ่มด้วยคำสั่ง Windows

* Radeon 780M ใช้ RAM เครื่องร่วมกับ GPU ได้

* NPU ไม่ใช่สาเหตุที่ควรสันนิษฐานว่าทำให้ RAM หายไป 4 GB

* RAM 32 GB แต่ Windows ใช้ได้ 28 GB อาจเกิดจาก Hardware Reserved, BIOS หรือการตั้งค่า Memory Remap

อย่าเพิ่งใช้คำสั่งปรับ Registry เพื่อบังคับคืน RAM เพราะต้องรู้ก่อนว่า Windows จองไปให้ฮาร์ดแวร์จริงหรือไม่

### 2\. เรื่องพาร์ทิชัน System Reserved / Recovery

สิ่งที่คุณเห็นใน Disk Management น่าจะเป็นพาร์ทิชันประเภท EFI, MSR หรือ Windows Recovery ซึ่งเป็นพื้นที่ระบบที่ Windows ซ่อนไว้ ไม่ใช่ขยะทั้งหมด

ตามมาตรฐาน Windows 11 แบบ GPT จะมีโครงสร้างหลักดังนี้:

| ประเภท       | ขนาดโดยทั่วไป                  | หน้าที่                      |
| ------------ | ------------------------------ | ---------------------------- |
| EFI System   | 100–300 MB หรือมากกว่า         | ไฟล์บูต Windows              |
| MSR          | 16 MB                          | พื้นที่สงวนสำหรับจัดการดิสก์ |
| Windows (C:) | ตามที่แบ่งไว้                  | ระบบและโปรแกรม               |
| Recovery     | ประมาณ 500 MB–1 GB หรือมากกว่า | ซ่อมแซม Windows              |

การติดตั้ง Windows ซ้ำอาจทำให้มี Recovery Partition เพิ่มได้ หากพื้นที่เก่าไม่สามารถนำกลับมาใช้ได้ แต่ไม่ควรลบโดยดูจากชื่ออย่างเดียว Microsoft Learn +1

สิ่งที่คุณต้องการจริง ๆ น่าจะเป็นระบบ Windows ที่สามารถบูตจาก USB เพื่อซ่อมแซมหรือกู้คืนเครื่องได้ โดยไม่ต้องสร้างพาร์ทิชันสำรองซ้ำ ๆ

ทำได้ครับ และไม่จำเป็นต้องสร้าง Recovery Partition ใหม่ทุกครั้ง

### 3\. คำสั่งตรวจสอบทั้ง RAM และพาร์ทิชัน (ไม่แก้ไขอะไร)

เปิด PowerShell แบบ Administrator แล้วรันชุดนี้ได้เลย

```powershell

Write-Host "`n========== RAM ==========" -ForegroundColor Cyan

$cs = Get-CimInstance Win32_ComputerSystem
$os = Get-CimInstance Win32_OperatingSystem

[PSCustomObject]@{
    InstalledRAM_GB = [math]::Round($cs.TotalPhysicalMemory / 1GB, 2)
    WindowsUsable_GB = [math]::Round($os.TotalVisibleMemorySize / 1MB, 2)
}

Write-Host "`n========== GPU ==========" -ForegroundColor Cyan

Get-CimInstance Win32_VideoController |
Select-Object Name, AdapterRAM, DriverVersion, VideoModeDescription |
Format-List

Write-Host "`n========== DISKS ==========" -ForegroundColor Cyan

Get-Disk |
Format-Table Number, FriendlyName, PartitionStyle, Size, IsBoot, IsSystem

Write-Host "`n========== PARTITIONS ==========" -ForegroundColor Cyan

Get-Partition |
Select-Object DiskNumber, PartitionNumber, DriveLetter,
@{N="SizeGB";E={[math]::Round($_.Size / 1GB,3)}},
Type, GptType, IsHidden, IsSystem, IsBoot |
Format-Table -AutoSize

Write-Host "`n========== WINDOWS RECOVERY ==========" -ForegroundColor Cyan

reagentc /info

Write-Host "`n========== BOOT CONFIG ==========" -ForegroundColor Cyan

bcdedit /enum "{current}"
```

ชุดนี้เป็นการอ่านข้อมูลเท่านั้น ไม่ลบ ไม่ฟอร์แมต ไม่แบ่งพาร์ทิชัน และไม่เปลี่ยนค่าระบบ

### 4\. ตรวจสอบอีกจุดที่สำคัญ

กด `Win + R` พิมพ์ `msconfig`

ไปที่:

* การเริ่มระบบ (Boot)

* ตัวเลือกขั้นสูง (Advanced options)

* ดูช่อง หน่วยความจำสูงสุด (Maximum memory)

ให้เอาเครื่องหมายถูกออก หากมีการติ๊กไว้โดยไม่ตั้งใจ แล้วรีสตาร์ตเครื่อง

ส่วน BIOS ให้ตรวจสอบการตั้งค่า UMA Frame Buffer ของ Radeon 780M ด้วย แต่ยังไม่ต้องเปลี่ยนค่า

### 5\. ผมอยากจัดระบบ USB กู้คืนให้คุณแบบไม่ต้องสร้างพาร์ทิชันซ้ำ

แนวทางที่เหมาะคือ USB 32 GB ของคุณเก็บเครื่องมือเหล่านี้:

* Windows 10 ISO

* Windows 11 ISO

* Windows Recovery / Startup Repair

* เครื่องมือตรวจสอบดิสก์และซ่อม Boot

โดยให้ข้อมูลสำรองอยู่บน USB หรือไดรฟ์ E: แทนการกินพื้นที่ C:

ขอข้อมูลเพิ่มเพียงอย่างเดียวก่อน: ส่งผลลัพธ์ PowerShell ด้านบนมาให้ผม โดยเฉพาะส่วน `PARTITIONS` และ `WINDOWS RECOVERY`

ผมจะช่วยแยกให้ว่า:

* พาร์ทิชันไหนเป็นของเดิม

* พาร์ทิชันไหนเป็นของ Windows ที่ติดตั้งซ้ำ

* พาร์ทิชันไหนเป็น EFI / MSR / Recovery ที่ต้องเก็บ

* มีตัวไหนสามารถรวมพื้นที่กลับเข้า C: ได้อย่างปลอดภัย

เป้าหมายคือจัดการของเก่าให้เรียบร้อย ไม่ใช่สร้างพื้นที่สงวนเพิ่มไปเรื่อย ๆ และไม่เสี่ยงทำให้เครื่องบูตไม่ได้ครับ


```


---
USB แฟสร์ไดรฟ์ แบ่งพาราชั้นใช้
---


```.md

ได้ครับ แบ่งแฟลชไดรฟ์ 32GB เป็น 4 พาร์ติชันตามขนาดที่กำหนดได้เลย โดยใช้ PowerShell + DiskPart และตั้งชื่อแต่ละไดรฟ์แยกกัน

ผมเข้าใจคำว่า `Ro` ที่คุณหมายถึงว่าน่าจะเป็นไฟล์ ISO ที่มีไฟล์บูตติดมาด้วย เช่น `boot.wim`, `install.wim` หรือ `install.esd`

มีจุดสำคัญคือ การแบ่งพาร์ติชันและคัดลอกไฟล์ ISO ลงไป ไม่ได้ทำให้แต่ละพาร์ติชันบูตติดตั้ง Windows ได้เองโดยอัตโนมัติ ต้องมีไฟล์บูตและการตั้งค่า Bootloader ที่รองรับด้วย

### ผังแบ่งพาร์ติชัน

USB 32GB — GPT

4 Partitions

WIN10 — 10 GB

WIN11 — 10 GB

EFI — 256 MB FAT32

DATA — พื้นที่ที่เหลือ

สัดส่วนภาพเป็นเพียงภาพประกอบ ขนาดจริงขึ้นกับความจุที่ USB รายงาน

| ลำดับ | Label | ขนาด     | ระบบไฟล์ |
| ----- | ----- | -------- | -------- |
| 1     | WIN10 | 10 GB    | NTFS     |
| 2     | WIN11 | 10 GB    | NTFS     |
| 3     | EFI   | 256 MB   | FAT32    |
| 4     | DATA  | ที่เหลือ | exFAT    |

### PowerShell สร้าง 4 พาร์ติชันอัตโนมัติ

สคริปต์นี้จะล้าง USB F: แล้วสร้างพาร์ติชันใหม่ทั้งหมดตามขนาดที่คุณระบุ

ลบข้อมูลใน USB ทั้งหมด

```powershell

# ==========================================
# USB 32GB - GPT 4 PARTITIONS
# Target: F:
# Run as Administrator
# ==========================================

$ErrorActionPreference = "Stop"

$Drive = "F"

# Find USB disk from drive F:
$Partition = Get-Partition -DriveLetter $Drive
$Disk = Get-Disk -Number $Partition.DiskNumber

Write-Host "`n===== USB DETECTED =====" -ForegroundColor Cyan
$Disk | Format-Table Number,FriendlyName,BusType,
    PartitionStyle,Size,IsBoot,IsSystem

# Safety checks
if ($Disk.IsBoot -or $Disk.IsSystem) {
    throw "STOP: This is a Windows system disk!"
}

if ($Disk.BusType -ne "USB") {
    throw "STOP: Detected disk is not USB!"
}

$DiskNumber = $Disk.Number

Write-Host "Target Disk: $DiskNumber"
Write-Host "This operation will ERASE ALL DATA!" -ForegroundColor Red

$Confirm = Read-Host "Type ERASE F DISK $DiskNumber to continue"

if ($Confirm -ne "ERASE F DISK $DiskNumber") {
    Write-Host "Cancelled."
    exit
}

# Remove existing partitions
Set-Disk -Number $DiskNumber -IsOffline $false
Set-Disk -Number $DiskNumber -IsReadOnly $false

Clear-Disk -Number $DiskNumber -RemoveData -RemoveOEM -Confirm:$false

# Initialize GPT
Initialize-Disk -Number $DiskNumber -PartitionStyle GPT

# 1. WINDOWS 10 - 10 GB NTFS
$P1 = New-Partition -DiskNumber $DiskNumber `
    -Size 10GB -AssignDriveLetter

Format-Volume -Partition $P1 `
    -FileSystem NTFS -NewFileSystemLabel "WIN10" -Confirm:$false

# 2. WINDOWS 11 - 10 GB NTFS
$P2 = New-Partition -DiskNumber $DiskNumber `
    -Size 10GB -AssignDriveLetter

Format-Volume -Partition $P2 `
    -FileSystem NTFS -NewFileSystemLabel "WIN11" -Confirm:$false

# 3. EFI - 256 MB FAT32
$P3 = New-Partition -DiskNumber $DiskNumber `
    -Size 256MB -AssignDriveLetter `
    -GptType "{c12a7328-f81f-11d2-ba4b-00a0c93ec93b}"

Format-Volume -Partition $P3 `
    -FileSystem FAT32 -NewFileSystemLabel "EFI" -Confirm:$false

# 4. DATA - Remaining space exFAT
$P4 = New-Partition -DiskNumber $DiskNumber `
    -UseMaximumSize -AssignDriveLetter

Format-Volume -Partition $P4 `
    -FileSystem exFAT -NewFileSystemLabel "DATA" -Confirm:$false

# Display results
Write-Host "`n===== PARTITION CREATED =====" -ForegroundColor Green

Get-Partition -DiskNumber $DiskNumber |
    Get-Volume |
    Format-Table DriveLetter,FileSystemLabel,
        FileSystem,@{N="SizeGB";E={[math]::Round($_.Size/1GB,2)}}

Write-Host "`nUSB GPT PARTITIONING COMPLETE!" -ForegroundColor Green
```

### หลังแบ่งเสร็จจะได้อะไรบ้าง

* WIN10: สำหรับไฟล์ติดตั้ง Windows 10

* WIN11: สำหรับไฟล์ติดตั้ง Windows 11

* EFI: สำหรับ Bootloader ส่วนตัว

* DATA: สำหรับไดรเวอร์ โปรแกรม Portable และไฟล์อื่น ๆ

เรื่องการบูตที่ต้องระวัง: สคริปต์ข้างต้นสร้างพาร์ติชันและฟอร์แมตเท่านั้น ยังไม่ได้ติดตั้ง Windows Boot Manager หรือสร้างเมนูเลือก Windows 10/11 ให้ EFI ต้องมี Bootloader ที่รองรับการอ่าน NTFS และเรียก Windows Setup จากพาร์ติชันทั้งสองด้วย ไม่ใช่แค่เอา ISO ไปวางแล้วบูตได้ทันที

### ขั้นต่อไป

ผมอยากตรวจสอบไฟล์ ISO ของคุณก่อนทำระบบบูตให้สมบูรณ์

ขอถามอย่างเดียว: คุณมีไฟล์ ISO Windows 10 และ Windows 11 อยู่แล้วใช่ไหม และต้องการให้เปิด USB แล้วมีเมนูเลือก Windows 10 / Windows 11 / EFI Boot ส่วนตัว โดยไม่ต้องเข้า BIOS เลือกพาร์ติชันเองใช่ไหม?

ถ้าใช่ ผมจะจัดขั้นตอนทำเมนู Multi-Boot ให้ตรงกับ 4 พาร์ติชันนี้ครับ

```