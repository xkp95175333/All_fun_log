```.md

สำหรับการตั้งค่า LarpCity (LARP) 1.3.0 บนโน้ตบุ๊ก RTX 4050 (VRAM 6GB) ต้องแยกจัดการ 2 ส่วนหลัก คือการคุมการใช้งาน VRAM ไม่ให้เต็มจนเกมแครช และ การตั้งค่าไฟล์ controls.ini เพื่อกำหนดปุ่มคีย์บอร์ดและเมาส์

1. การตั้งค่าให้รันลื่นและไม่เด้งบน VRAM 6GB

• เลือกโปรไฟล์ Xbox Series S. รันตัวเกมผ่านไฟล์ series-s.cmd แทน Series X เพื่อลดภาระการกิน VRAM และ RAM ของระบบ
• ปรับภาพผ่านเมนู F10 ในเกม. กดปุ่ม F10 ขณะอยู่ในเกมเพื่อเปิดหน้าตั้งค่าของ LarpCity
• ตั้งค่าความละเอียดและตัวช่วยอัปสเกล. ใช้ความละเอียด 1080p ร่วมกับการเปิด DLSS และ Frame Generation (2x) เพื่อดันเฟรมเรตให้อยู่ในระดับที่เล่นได้ (เฉลี่ยราว 25–30 FPS ในพื้นที่เปิดโล่ง)
• ลดระดับ Texture Detail. ปรับรายละเอียดเท็กซ์เจอร์และคุณภาพภาพให้อยู่ในระดับต่ำถึงปานกลางในเมนู F10 เพื่อป้องกันอาการภาพไม่โหลดหรือเกมค้าง
• เฝ้าระวังแถบ VRAM ด้วยปุ่ม F9. กด F9 เพื่อเปิดดูแถบแสดงสถานะ FPS และปริมาณ VRAM หากตัวเลขเข้าใกล้ 6GB ให้รีบลดคุณภาพกราฟิกลงทันทีก่อนที่เกมจะแครช
• ปิดโปรแกรมเบื้องหลังทั้งหมด. ปิดเบราว์เซอร์ (เช่น Chrome), Discord หรือโปรแกรมซ้อนทับ (Overlay) ทุกชนิดก่อนเข้าเกมเพื่อคืนพื้นที่ VRAM ให้มากที่สุด
• รอ Compile Shaders ให้เสร็จในครั้งแรก. การเปิดเกมครั้งแรกจะใช้เวลาประมวลผล Shaders นานประมาณ 30–60 นาที ห้ามกดปิดเกมระหว่างรอและควรเหลือพื้นที่ว่างในไดรฟ์อย่างน้อย 5GB ขึ้นไปสำหรับไฟล์แคช [1] (https://www.reddit.com/r/pcmasterrace/comments/1ygk726/gta_6_rtx_3060_6_gb_vram_larpcity_v13_gameplay/?tl=th), [2] (https://www.reddit.com/r/FitGirlRepack/comments/1yhk6h5/gta_6_larpcity_130_crashing_after_1015_min_of/?tl=th), [3] (https://www.youtube.com/watch?v=bKM-HzBOOFM), [4] (https://www.youtube.com/watch?v=gdYiHF_45_g), [5] (https://www.reddit.com/r/pcmasterrace/comments/1ygk726/gta_6_rtx_3060_6_gb_vram_larpcity_v13_gameplay/), [6] (https://www.reddit.com/r/FitGirlRepack/comments/1yhhf11/gta_vi_on_a_6_gb_rtx_4050_laptop_its_actually/), [7] (https://libertycity.net/guides/gta-6/10964-gta-6-pc-controls-every-key-in-the-vodka-and-larp-cnf-ports-and-the-vise-loader-and-why-on-screen-prompts-dont-work.html), [8] (https://www.facebook.com/HR7Gamiing/videos/gta-6-pc-installation-vodka-build-rtx-4050-laptop-6gb-vram-3x-frame-generation-l/4847583732234865/)

2. วิธีสร้างและตั้งค่าไฟล์ controls.ini

ใน LarpCity 1.3.0 ไฟล์ตั้งค่าปุ่มจะชื่อ controls.ini (มีตัว s) ซึ่งต้องสร้างขึ้นมาจากไฟล์ต้นแบบของตัวโปรแกรม [1] (https://github.com/larpcity/larp/blob/main/docs/controls.example.ini), [2] (https://github.com/gabztoo/LumeGX-RDNA1)
1. คัดลอกไฟล์ต้นแบบ. เข้าไปที่โฟลเดอร์ docs ในโฟลเดอร์หลักของ Larp แล้วคัดลอกไฟล์ controls.example.ini มาวางไว้ที่โฟลเดอร์หลัก Larp\ (ระดับเดียวกับไฟล์ options.ini และ larp.exe)
2. เปลี่ยนชื่อไฟล์. เปลี่ยนชื่อไฟล์ที่คัดลอกมาเป็น controls.ini
3. เปิดแก้ไขด้วย Notepad. คลิกขวาเปิดไฟล์ controls.ini เพื่อกำหนดโปรไฟล์และปุ่มกดตามต้องการ (สามารถดูตัวอย่างโครงสร้างไฟล์เต็มได้จาก GitHub ของ larpcity): [1] (https://github.com/larpcity/larp/blob/main/docs/controls.example.ini), [2] (https://github.com/gabztoo/LumeGX-RDNA1)
ini
; เลือกรูปแบบปุ่มพื้นฐาน (classic, modern หรือ custom)
profile = classic

; ตัวอย่างการตั้งค่าปุ่มเดินเท้าและยานพาหนะ (ลบเครื่องหมาย ; ด้านหน้าออกหากต้องการบังคับใช้ค่านี้)
sprint = SPACE
jump = B
crouch = SHIFT
reload = CTRL
enter_vehicle = F, E
weapon_wheel = TAB
cover = Q, MOUSE3
handbrake = SPACE
ใช้โค้ดอย่างระมัดระวัง
4. ตั้งค่าเพิ่มเติมในเกม (หากปุ่มรวน). หากตั้งค่าใน controls.ini แล้วปุ่มเดินหรือเมาส์ทำงานผิดปกติ ให้กด F10 เลือกเมนู Controls หรือเข้าไปที่ตั้งค่า Controller ในตัวเกมแล้วเปลี่ยนรูปแบบการควบคุม (Controller Scheme) เป็นรูปแบบที่ 2 [1] (https://github.com/larpcity/larp/discussions/1320), [2] (https://github.com/larpcity/larp/blob/main/docs/controls.example.ini)
หากต้องการให้ช่วยจัดโค้ดในไฟล์ controls.ini แบบพร้อมใช้งาน คุณอยากได้:
ปุ่มมาตรฐานเกม PC ทั่วไป (เช่น กด Shift วิ่ง, Spacebar กระโดด, C นั่งยอง)การตั้งค่าเมาส์เพิ่มเติม (เช่น ความไวเมาส์, การกลับแกน Y หรือการบังคับรถด้วยคีย์บอร์ด)

```