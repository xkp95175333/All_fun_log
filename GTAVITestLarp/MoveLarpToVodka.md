ประมวลผล 34s

ผมตรวจสอบข้อมูลเวอร์ชัน VODKA ล่าสุด ณ วันที่ 23 ธันวาคม 2026 แล้ว และมีเรื่องสำคัญที่เปลี่ยนคำแนะนำของผมครับ

ถ้าจะเปลี่ยนจาก LARP 1.3.0 ผมเลือก VODKA 0.9.0 Stable เป็นตัวทดลอง ไม่เลือก RC เพราะเป็นรุ่นเสถียรล่าสุดที่มีการแก้ปัญหา Frame Pacing และอาการค้างขณะขับรถ รวมถึงปรับปรุงการอ่าน Texture เมื่อหน่วยความจำเหลือน้อย VODKA Git +1

แต่ต้องเน้นว่า RTX 4050 6GB ของคุณยังต่ำกว่าข้อกำหนดขั้นต่ำ 8GB ของ VODKA จึงไม่รับประกันว่าจะเล่นได้ดีขึ้นหรือไม่เด้ง

### 1\. เลือก VODKA เวอร์ชันไหนดี?

VODKA 0.9.0 Stable

ตัวเลือกสำหรับทดสอบ

### 0.9.0

Released 22 December 2026

* Smooth frame pacing

* ลดอาการ Freeze ขณะขับรถ

* ปรับปรุงการอ่าน Texture เมื่อหน่วยความจำต่ำ

* เก็บ Shader Cache เดิมได้เมื่ออัปเกรดจาก VODKA 0.8.1

    ข้อจำกัด: ขั้นต่ำ 8GB VRAM

    แหล่งดาวน์โหลดและตรวจสอบ

* [เว็บไซต์ทางการ VODKA](https://vodka.build/?utm_source=chatgpt.com)

* [รายการ Release และ SHA256](https://git.vodka.build/skuza/vodka/releases?utm_source=chatgpt.com)

* [Official Mirror](https://git.gtahub.st/github/skuza-oss--vodka/releases?q=&utm_source=chatgpt.com)

อย่าสับสนระหว่าง LoserWays 1.8.0 กับ VODKA 0.9.0

ผมตรวจ README ภายใน ZIP ของคุณแล้ว พบว่า LoserWays 1.8.0 ระบุว่าเป็นการดัดแปลงจาก VODKA 0.8.1 ไม่ใช่ 0.9.0 ตามที่ผมอธิบายคลาดเคลื่อนก่อนหน้านี้

อีกเรื่องคือวันที่ 22 ธันวาคม GitHub ได้ดำเนินการตามคำร้อง DMCA ที่เกี่ยวข้องกับ VODKA แล้ว และมีเว็บปลอมแพร่กระจายไฟล์อันตราย จึงควรระวังไฟล์ติดตั้งจากเว็บอื่นมากเป็นพิเศษ อินเวน โกลบอล +1

### 2\. โฟลเดอร์ที่ใช้พื้นที่จริงอยู่ตรงไหน?

ผมตรวจโครงสร้างของ LoserWays ที่คุณอัปโหลดแล้ว พบว่ามีตำแหน่งเก็บข้อมูลหลายแห่ง ไม่ใช่แค่โฟลเดอร์ Launcher

ตำแหน่งหลักที่ต้องตรวจสอบ

โฟลเดอร์โปรแกรม

ตัวอย่าง D:\\LARP หรือ C:\\LARP

มี EXE, Shader Replace, DLL และ Scripts

Data

โฟลเดอร์ data\\ ข้างโปรแกรมใน Portable Mode

เก็บ Save และข้อมูลการตั้งค่า

Cache

โฟลเดอร์ cache\\ ข้างโปรแกรมใน Portable Mode

เก็บ Shader Cache และข้อมูลที่สร้างขึ้นระหว่างเล่น

AppData

%LOCALAPPDATA%\\larp และ %APPDATA%

ข้อมูลติดตั้งแบบไม่ใช้ Portable Mode และการตั้งค่าของ Launcher

จาก README ของ VODKA มีคำสั่งตรวจสอบตำแหน่ง Data และ Cache โดยตรง:

```powershell
.\vodka.exe config
```

และสามารถกำหนดตำแหน่ง Data / Cache ออกไปยังไดรฟ์อื่นได้ด้วย `LARP_DATA_DIR` และ `LARP_CACHE_DIR`

ผมแนะนำให้ย้าย Cache ไป D: หรือ E: แทนการเก็บไว้ C: เพราะคุณมี RAM 32GB อยู่แล้ว ไม่จำเป็นต้องเสียพื้นที่ SSD ระบบให้กับ Cache ทั้งหมด

### 3\. อะไรควรบีบอัดเก็บ และอะไรลบได้?

| รายการ         | วิธีจัดการ                            |
| -------------- | ------------------------------------- |
| data           | บีบ ZIP เก็บก่อน                      |
| settings.ini   | สำรอง                                 |
| bindings.ini   | สำรอง                                 |
| mods           | สำรองเฉพาะที่ต้องการ                  |
| cache          | ย้ายไป D: หรือ ลบเมื่อยอมให้สร้างใหม่ |
| shader-replace | ไม่ต้องสำรองถ้ามี ZIP ต้นฉบับ         |
| D3D12          | ติดตั้งใหม่ผ่าน Runtime Manager ได้   |
| SDL3.dll       | ติดตั้งใหม่ผ่าน Runtime Manager ได้   |
| logs           | เก็บเฉพาะเมื่อกำลังแก้ปัญหา           |
| ไฟล์เกมต้นทาง  | ห้ามลบ                                |

ข้อควรระวัง: การเก็บ Cache เดิมไว้ระหว่างอัปเกรด VODKA 0.8.1 → 0.9.0 เป็นสิ่งที่ผู้พัฒนาแนะนำ แต่ไม่ได้รับประกันว่า Cache จาก LARP 1.3.0 จะเข้ากันได้กับ VODKA 0.9.0 ดังนั้นให้แยก Cache ใหม่ก่อน

### 4\. วิธีเปลี่ยน LARP → VODKA โดยไม่กินพื้นที่ C ซ้ำ

ผมแนะนำโครงสร้างนี้:

\*D:\\Gaming\*

`VODKA\`

โปรแกรมและ Runtime

vodka.exe / vodka-launcher.exe

vodka-portable.txt

shader-replace\\

`VODKA_DATA\`

`VODKA_CACHE\`

`LARP_BACKUP\`

ลำดับที่ผมแนะนำ:

* สำรอง Save และ Settings ของ LARP

* ตรวจสอบตำแหน่งเกมต้นทางก่อน ห้ามลบ

* ติดตั้ง VODKA ใน D: แบบแยกโฟลเดอร์ ไม่ทับ LARP

* สร้าง `vodka-portable.txt` ข้าง `vodka-launcher.exe` ก่อนเปิดครั้งแรก

* ตั้ง Game Folder ให้ชี้ไปยังโฟลเดอร์เกมเดิม

* ตั้ง Data / Settings / Shader Cache ไปยัง D:

* ติดตั้ง Runtime ที่จำเป็น

* ทดลองเปิดและปล่อยให้เตรียม Shader จนเสร็จ

* ทดสอบแล้วจึงค่อยลบ LARP เก่าและ Cache เก่าที่สำรองไว้

อย่าคัดลอก Cache เก่าไปทับ Cache ใหม่ และอย่าลบโฟลเดอร์เกมต้นทางเพียงเพราะเห็นว่า Launcher สองตัวใช้เกมเดียวกัน

### 5\. PowerShell ตรวจพื้นที่ก่อนลบ LARP

ผมทำสคริปต์ตรวจสอบให้ก่อน โดยยังไม่ลบไฟล์ใด ๆ เพื่อป้องกันการลบ Save หรือเกมต้นทางผิดพลาด

เปิด PowerShell แล้ววาง:

```powershell

# LARP / LoserWays / VODKA Storage Audit
$targets = @(
    "$env:LOCALAPPDATA\larp",
    "$env:LOCALAPPDATA\vodka",
    "$env:APPDATA\app.loserways.launcher",
    "$env:APPDATA\app.vodka.launcher",
    "C:\LARP",
    "C:\LoserWays",
    "C:\VODKA",
    "D:\LARP",
    "D:\LoserWays",
    "D:\VODKA",
    "E:\LARP",
    "E:\LoserWays",
    "E:\VODKA"
)

Write-Host "`n=== DRIVE FREE SPACE ===" -ForegroundColor Cyan
Get-PSDrive -PSProvider FileSystem |
    Select-Object Name,
    @{N="FreeGB";E={[math]::Round($_.Free/1GB,2)}},
    @{N="UsedGB";E={[math]::Round(($_.Used)/1GB,2)}} |
    Format-Table -AutoSize

Write-Host "`n=== PROGRAM / CACHE FOLDERS ===" -ForegroundColor Cyan

foreach ($path in $targets) {
    if (Test-Path -LiteralPath $path) {
        $item = Get-Item -LiteralPath $path
        $files = Get-ChildItem -LiteralPath $path -File -Recurse -Force -ErrorAction SilentlyContinue
        $size = ($files | Measure-Object Length -Sum).Sum

        [PSCustomObject]@{
            Folder = $path
            SizeGB = [math]::Round(($size / 1GB),2)
            Files = $files.Count
        }
    }
} | Format-Table -AutoSize

Write-Host "`n=== GAME / LAUNCHER CONFIG ===" -ForegroundColor Cyan
$configs = @(
    "$env:APPDATA\app.loserways.launcher\launcher-config.json",
    "$env:APPDATA\app.vodka.launcher\launcher-config.json"
)

foreach ($cfg in $configs) {
    if (Test-Path $cfg) {
        Write-Host "`n$cfg"
        Get-Content $cfg
    }
}
```

สคริปต์นี้เป็นการตรวจสอบเท่านั้น ไม่มีคำสั่ง Remove-Item และไม่ลบข้อมูล

### 6\. ขอข้อมูลอีกอย่างก่อนทำสคริปต์ล้างจริง

ผมอยากให้ส่งผลตรวจพื้นที่และตำแหน่งโฟลเดอร์กลับมา เพราะไม่อยากให้คุณเสียพื้นที่ C: เพิ่มจากการแตก ZIP ซ้ำสองรอบ

LARP 1.3.0 อยู่ไดรฟ์ไหน?

C:

D:

E:

ไฟล์เกมต้นทางอยู่ไดรฟ์ไหน?

C:

D:

E:

ไม่ทราบ

พื้นที่ว่าง C: ตอนนี้

ต้องการจัดการแบบไหน?

ย้าย Cache ไป D: แล้วลบ LARP เก่า

สำรอง Save และ Settings แล้วล้าง LARP ทั้งหมด

ย้ายทุกอย่างที่ย้ายได้ออกจาก C:

ส่งข้อมูลเพื่อจัดทำสคริปต์

เป้าหมายของผมคือให้ VODKA อยู่ D: ทั้งโปรแกรมและ Cache ไม่ต้องสร้างไฟล์ชั่วคราวซ้ำใน C: โดยไม่จำเป็น และเหลือ LARP เดิมไว้จนกว่าจะยืนยันว่า VODKA เปิดได้จริงครับ

