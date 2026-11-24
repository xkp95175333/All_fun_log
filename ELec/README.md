---
IC ชาร์จแบตเตอรี่
---

```.md

          ┌─────── U ───────┐
  TEMP  1 │                 │ 8  CE
  PROG  2 │   4086H /       │ 7  CHRG (ไฟกำลังชาร์จ)
   GND  3 │     TP4056      │ 6  STDBY (ไฟชาร์จเต็ม)
   VCC  4 │                 │ 5  BAT (ขั้วบวกแบต 4.2V)
          └─────────────────┘
          * แผ่นโลหะใต้ท้อง = GND

```

---
B12v20ah webpdf

---

```.md
<src="https://xkp95175333.github.io/All_fun_log/ELec/Battery12VD20Ah_6_DZF_20DataWebPdf.html"/>


```

---
AI ออกแบบทั้งหมด
---



<img width="1402" height="1122" alt="1000009391" src="https://github.com/user-attachments/assets/64faf79c-85a1-45ef-804c-82e63e535b05" />
<img width="1536" height="1024" alt="Copilot_20260914_033949" src="https://github.com/user-attachments/assets/9d6400da-d18b-42ea-85e9-6be921d067a4" />



<div align="center">

# ⚡ RvA Calculator

<a href="https://xkp95175333.github.io/All_fun_log/ELec/RvA.html">

<img width="900" alt="RvA Calculator"
src="https://github.com/user-attachments/assets/961c3088-792f-40c2-a081-2a449a3b1849" />

</a>

<br><br>

<a href="[https://github.com/xkp95175333/All_fun_log/blob/e2d09d899e7511478bc63ff70ab9e0a9f9edac30/ELec](https://github.com/xkp95175333/All_fun_log/blob/e2d09d899e7511478bc63ff70ab9e0a9f9edac30/ELec/RvA.html)">

<img
src="https://img.shields.io/badge/OPEN-LIVE_APP-00ff88?style=for-the-badge">

</a>

</div>





https://github.com/xkp95175333/All_fun_log/blob/xkp95175333/main_sell_hide/ELec/index.html



---
ตารางสีพวก type c 24|16 ขา  || usb 2.0/ usb 3.2 
---


<img width="660" height="384" alt="1000009382" src="https://github.com/user-attachments/assets/47a0b899-cb2a-42e8-9687-fe6d36280190" />
<img width="472" height="384" alt="1000009384" src="https://github.com/user-attachments/assets/dfb74122-0487-4af3-8d41-f93fa0c4ac30" />
<img width="564" height="384" alt="1000009374" src="https://github.com/user-attachments/assets/d27554c5-2ec0-4dd4-b1c8-04e40778c727" />
<img width="860" height="349" alt="1000009368" src="https://github.com/user-attachments/assets/346f6de0-e454-4eb9-8559-8d419bcc7fae" />
<img width="366" height="384" alt="1000009380" src="https://github.com/user-attachments/assets/a32491af-981a-42cf-b044-e29a4d3a7fff" />
<img width="656" height="384" alt="1000009386" src="https://github.com/user-attachments/assets/667cd41a-53ff-4bbf-b77a-8c63ac361dc8" />you 
<img width="495" height="384" alt="1000009370" src="https://github.com/user-attachments/assets/f2578e66-519f-4278-963b-965d46fa75f2" />





```md
ภาพรวมก่อน — Type-C มีหลายแบบมาก

ที่คนเรียกกันว่า “24 ขา” จริง ๆ คือหัว USB Type‑C แบบเต็มมาตรฐาน
ส่วน “16 ขา” ที่เห็นเว้นกลาง 2-6-2 ส่วนมากคือหัว Type-C แบบลดขา ใช้แค่ USB2.0 + ชาร์จไฟ ไม่มีเส้นความเร็วสูงครบทุกเส้น

หน้าตาหัวแบบต่าง ๆ

Type-C 24 ขา (12 บน + 12 ล่าง)

Type-C 16 ขา (8 บน + 8 ล่าง)

USB รุ่นเก่า


---

1) Type-C 24 ขา ไล่ขาแบบละเอียด

ด้านบน (A side)

ขา	ชื่อ	หน้าที่

A1	GND	ลบ / กราวด์
A2	TX1+	ส่งข้อมูลความเร็วสูง
A3	TX1-	ส่งข้อมูลความเร็วสูง
A4	VBUS	+5V ถึง +20V
A5	CC1	ตรวจสาย / PD / กลับด้าน
A6	D+	USB2.0
A7	D-	USB2.0
A8	SBU1	สัญญาณพิเศษ
A9	VBUS	ไฟบวก
A10	RX2-	รับข้อมูลความเร็วสูง
A11	RX2+	รับข้อมูลความเร็วสูง
A12	GND	กราวด์



---

ด้านล่าง (B side)

ขา	ชื่อ	หน้าที่

B1	GND	กราวด์
B2	TX2+	ส่งข้อมูล
B3	TX2-	ส่งข้อมูล
B4	VBUS	ไฟบวก
B5	CC2	ตรวจกลับด้าน
B6	D+	USB2.0
B7	D-	USB2.0
B8	SBU2	สัญญาณพิเศษ
B9	VBUS	ไฟบวก
B10	RX1-	รับข้อมูล
B11	RX1+	รับข้อมูล
B12	GND	กราวด์



---

2) ขาที่ “จำเป็น” ถ้าจะทำแค่ชาร์จ + USB2

จริง ๆ ใช้แค่:

ใช้	ขา

ไฟบวก	VBUS
กราวด์	GND
Data+	D+
Data-	D-
PD/ตรวจสาย	CC1 / CC2


ดังนั้นหัว 16 ขาเลย “ตัด” ขาความเร็วสูงออกได้


---

3) Type-C 16 ขา (2-6-2)

แบบนี้นิยมใน:

บอร์ดชาร์จ

โมดูล DIY

หัวแปลงถูก ๆ

USB2 เท่านั้น


โครงสร้าง

ด้านบน:

GND 2 ขา

กลาง 6 ขา

VBUS 2 ขา


ด้านล่างเหมือนกัน


---

ปกติขากลาง 6 ขาจะเป็น

ขา	หน้าที่

CC1	
D+	
D-	
CC2	
SBU1	
SBU2	


หรือบางรุ่นตัด SBU ออกอีก


---

4) สีสาย USB มาตรฐาน

USB2.0

สี	ความหมาย

แดง	+5V
ดำ	GND
เขียว	D+
ขาว	D-



---

USB3.0 / สายสีฟ้า

เพิ่มอีกหลายเส้น:

สีทั่วไป	หน้าที่

น้ำเงิน	TX/RX
เหลือง	TX/RX
ม่วง	TX/RX
ดำเพิ่ม	GND


แต่ “สีไม่ตายตัว” โดยเฉพาะสายจีน


---

5) Type-C กับสาย USB สีต่าง ๆ ต่อยังไง

ถ้าจะทำ USB2.0 ธรรมดา

USB เดิม	Type-C

แดง	VBUS
ดำ	GND
เขียว	D+
ขาว	D-


แล้วต้องมี:

ตัวต้านทาน 5.1k ที่ CC



---

6) ทำไม Type-C ต้องมี CC ?

เพราะ Type-C ไม่เหมือน Micro USB

มันใช้ CC เพื่อ:

เช็กเสียบด้านไหน

เช็กจ่ายไฟเท่าไร

เช็ก PD

เช็ก Fast Charge



---

7) ถ้าจะ “รับไฟ 5V ธรรมดา”

ต้องใส่:

CC1 → R 5.1k → GND

CC2 → R 5.1k → GND


ถ้าไม่ใส่:

บางสาย “ไม่จ่ายไฟ”



---

8) แล้ว 65W ต้องใช้อะไร ?

65W = ไม่ใช่แค่ต่อ + กับ -

ต้องมี:

USB PD

ชิป Trigger PD

สาย E-Marker (บางกรณี)



---

9) USB PD ทำงานยังไง

หัวชาร์จจะ “คุย” ผ่าน CC ว่า:

> ขอ 20V 3.25A ได้ไหม ?



ถ้าได้:

ค่อยปล่อย 65W



---

10) 65W ต้องใช้สายแบบไหน

ขั้นต่ำ

อย่าง	ต้องมี

หัว Type-C	แบบ PD
สาย	รองรับ 5A
ชิป	PD Trigger
ขา	CC ต้องครบ



---

ถ้าใช้สายถูก

จะได้แค่:

5V

9V

หรือชาร์จช้า



---

11) สาย 65W ต้องมี E-Marker ไหม ?

ส่วนใหญ่

กำลัง	E-Marker

ต่ำกว่า 60W	ไม่จำเป็น
65W+	ควรมี
100W	แทบจำเป็น



---

12) ถ้าจะ DIY ใช้เอง

แค่ไฟ 5V

ใช้:

Type-C 16 ขา ก็พอ


จะเอา PD 65W

ควรใช้:

Type-C 24 ขา

หรือบอร์ด Trigger PD สำเร็จ



---

13) แบบง่ายสุดที่นิยม DIY

เอา 20V จากหัวชาร์จ PD

ใช้บอร์ด:

PD Trigger 20V

ZY12PDN

IP2721

HUSB238


พวกนี้จะ:

คุย PD ให้เอง

ดึง 9V/12V/15V/20V ได้



---

14) สรุปสั้น ๆ

แบบ	ใช้อะไร

ชาร์จธรรมดา	16 ขาได้
USB2	16 ขาได้
USB3	ต้อง 24 ขา
65W PD	ต้องมี CC + PD
100W	ต้องสายดี + E-Marker



---


```
<img width="716" height="424" alt="1000009304" src="https://github.com/user-attachments/assets/77c4b0ec-5d38-43e0-8b6f-726afcc936cf" />



<img width="716" height="508" alt="1000009320" src="https://github.com/user-attachments/assets/521f0a1d-4d51-4dc4-aaaa-de9c45eb5ce3" />



---
สเต็ปอัพMini Dc
---
![1000009260](https://github.com/user-attachments/assets/2578167f-bec0-4191-98da-7b125155c38b)

![1000009261](https://github.com/user-attachments/assets/21090ac3-dc83-4141-aa52-f78f39ba533d)


<img width="1402" height="1122" alt="1000009259" src="https://github.com/user-attachments/assets/961c3088-792f-40c2-a081-2a449a3b1849" />

---
ชาร์จไร้สาย
---
![1000009262](https://github.com/user-attachments/assets/597c65da-1b3a-40b3-8c12-9c5c7c7994fe)

---
spot Welder
---

<img width="1536" height="1024" alt="1000009257" src="https://github.com/user-attachments/assets/865979e5-7dd2-4454-8a24-bee356d7ccfa" />
<img width="1402" height="1122" alt="1000009264" src="https://github.com/user-attachments/assets/2bfc09ff-835c-4779-9c67-8764f3169747" />

'Pc Power supply '
<img width="1536" height="1024" alt="1000009267" src="https://github.com/user-attachments/assets/11fc30ec-3351-4bf2-836c-f1ef6f837619" />
<img width="1331" height="1181" alt="1000009266" src="https://github.com/user-attachments/assets/a56347c0-b25f-48d9-8914-9b300cf327b0" />


```c
/*
 DIY SPOT WELDER
 Arduino UNO + IR2110 + MOSFET
 PSU 12V 800W

 D9  -> Gate Q1
 D10 -> Gate Q2
 D11 -> Gate Q3
 D12 -> Gate Q4

 D2 -> Fire Button
 A0 -> Potentiometer

 LCD I2C 16x2
*/

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27,16,2);

#define Q1 9
#define Q2 10
#define Q3 11
#define Q4 12

#define FIRE_BTN 2
#define POT A0

int weldTime = 10;

void setup()
{
  pinMode(Q1, OUTPUT);
  pinMode(Q2, OUTPUT);
  pinMode(Q3, OUTPUT);
  pinMode(Q4, OUTPUT);

  pinMode(FIRE_BTN, INPUT_PULLUP);

  digitalWrite(Q1, LOW);
  digitalWrite(Q2, LOW);
  digitalWrite(Q3, LOW);
  digitalWrite(Q4, LOW);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0,0);
  lcd.print("SPOT WELDER");
  delay(1000);
}

void loop()
{
  int pot = analogRead(POT);

  // ปรับเวลา 1-100ms
  weldTime = map(pot,0,1023,1,100);

  lcd.setCursor(0,0);
  lcd.print("TIME:");
  lcd.print(weldTime);
  lcd.print("ms   ");

  lcd.setCursor(0,1);
  lcd.print("READY        ");

  if(digitalRead(FIRE_BTN)==LOW)
  {
    firePulse();

    lcd.setCursor(0,1);
    lcd.print("WELDING...   ");

    delay(500);
  }
}

void firePulse()
{
  // เปิด MOSFET
  digitalWrite(Q1,HIGH);
  digitalWrite(Q2,HIGH);
  digitalWrite(Q3,HIGH);
  digitalWrite(Q4,HIGH);

  delay(weldTime);

  // ปิด MOSFET
  digitalWrite(Q1,LOW);
  digitalWrite(Q2,LOW);
  digitalWrite(Q3,LOW);
  digitalWrite(Q4,LOW);

  delay(100);
}

```

---
HW-586 Lib เสริม Unload BP
---

<img width="465" height="495" alt="1000009308" src="https://github.com/user-attachments/assets/e3219b8c-24ca-4cb9-900e-7d695d567628" />

<img width="1536" height="1024" alt="1000009325" src="https://github.com/user-attachments/assets/b3b8584d-7a43-4e5c-ba71-83ef8437465d" />


<img width="1402" height="1122" alt="1000009265" src="https://github.com/user-attachments/assets/5075c769-010a-40cd-9301-0a55bdf4e061" />




<img width="1536" height="1024" alt="1000009258" src="https://github.com/user-attachments/assets/a497bc15-48c6-4f0b-8bfb-cf5288f6b8dc" />



---
จุดด้วยหม้อแปลงไมโครเวฟ
---

<img width="465" height="284" alt="1000009314" src="https://github.com/user-attachments/assets/c8a6855c-1229-43c4-a75f-0bae776e8e83" />
<img width="465" height="260" alt="1000009316" src="https://github.com/user-attachments/assets/8504a4f0-e4ad-47a4-8e23-d38a1a5831dd" />


---
ลืม
---
<img width="1536" height="1024" alt="1000009353" src="https://github.com/user-attachments/assets/7ef0f67e-0140-4de3-90a9-35a51f580289" />

<img width="1536" height="1024" alt="ChatGPT Image 14 ก ย  2569 02_07_23" src="https://github.com/user-attachments/assets/c434ad99-3317-47e0-baa0-c88a6af91ce8" />

<img width="1536" height="1024" alt="Copilot_20260914_033132" src="https://github.com/user-attachments/assets/f6812aed-c0d7-4232-a06f-37db31d3b817" />
<img width="1536" height="1024" alt="Copilot_20260914_033437" src="https://github.com/user-attachments/assets/f92a7b1b-fb9b-4eef-8e92-5f781988ed96" />
