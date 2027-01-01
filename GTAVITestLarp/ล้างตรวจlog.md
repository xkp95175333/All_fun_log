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
