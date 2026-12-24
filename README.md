🔑 HY License Key Generator

<p align="center">
<b>ระบบสร้าง License Key สำหรับเซิร์ฟเวอร์</b><br>
ใช้งานง่าย ดีไซน์สวย รองรับการบันทึกข้อมูลผ่าน Google Apps Script
</p>

✨ Features
🔑 License Key Generator — สร้าง License Key อัตโนมัติ
🌐 Public IP Validation — ตรวจสอบรูปแบบ IP Address
🚫 IP Protection — ป้องกันการใช้ Localhost และ Private IP บางช่วง
🖥️ Server Name — กำหนดชื่อเซิร์ฟเวอร์ได้
📋 One-Click Copy — คัดลอก License Key ได้ทันที
☁️ Google Sheets Integration — ส่งข้อมูลไปยัง Google Apps Script
🟡 Pending Status — สถานะเริ่มต้นเป็น PENDING รอแอดมินเปิดใช้งาน
📱 Responsive Design — รองรับทั้ง PC และมือถือ
🌙 Dark UI — ธีมสีเข้ม ดีไซน์ทันสมัย
🖼️ Preview

<p align="center">
<img src="https://placehold.co/520x650/1d2226/63b3b8?text=HY+License+Key+Generator&font=roboto" width="350" alt="HY License Key Generator Preview"/>
</p>

🛠️ Technologies
Technology	Description
HTML5	โครงสร้างหน้าเว็บไซต์
CSS3	ตกแต่ง UI และ Responsive
JavaScript	ตรวจสอบข้อมูลและสร้างคำขอ
Google Apps Script	API สำหรับรับข้อมูล
Google Sheets	จัดเก็บข้อมูล License
📂 Installation

1. Clone Repository

bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git


2. เข้าไปยังโฟลเดอร์โปรเจกต์

bash
cd YOUR_REPOSITORY


3. เปิดไฟล์

เปิดไฟล์ index.html ผ่าน Browser ได้ทันที หรืออัปโหลดไปยัง Web Hosting ที่รองรับ Static Website

⚙️ Configuration

เปิดไฟล์ index.html แล้วค้นหาส่วนนี้

javascript
const URL_SHEET = 'YOUR_GOOGLE_APPS_SCRIPT_URL';


เปลี่ยน URL ให้เป็น Web App URL ของ Google Apps Script ที่คุณ Deploy ไว้

javascript
const URL_SHEET = 'https://script.google.com/macros/s/YOUR_SCRIPT_ID/exec';


หมายเหตุ: ต้องตั้งค่า Google Apps Script ให้รองรับ HTTP POST และส่งข้อมูลกลับมาในรูปแบบ JSON

ตัวอย่าง Response ที่ระบบคาดหวัง:

json
{
  "result": "ok",
  "licenseKey": "HY-XXXX-XXXX-XXXX"
}

🚀 How to Use
เปิดหน้าเว็บไซต์ HY License Key Generator
กรอก Public IP ของเซิร์ฟเวอร์
กรอกชื่อเซิร์ฟเวอร์
กดปุ่ม สร้าง License Key
รอระบบประมวลผลและบันทึกข้อมูล
คัดลอก License Key ที่ได้รับ
นำไปใส่ในไฟล์ config.lua

ตัวอย่าง:

lua
Config.LicenseKey = "HY-XXXX-XXXX-XXXX"

แจ้งแอดมินเพื่อเปิดใช้งาน License จาก PENDING เป็น ACTIVE
📌 License Status
Status	Description
🟡 PENDING	สร้างคีย์แล้ว รอแอดมินอนุมัติ
🟢 ACTIVE	License เปิดใช้งานแล้ว
🔴 INACTIVE	License ถูกปิดใช้งาน

หมายเหตุ: สถานะเหล่านี้เป็นแนวทางการจัดการ License โดยระบบหน้าเว็บที่ให้มาตั้งค่าเริ่มต้นเป็น PENDING ส่วนการเปลี่ยนสถานะต้องจัดการในระบบหลังบ้าน

📁 Project Structure
text
HY-License-Generator/
│
├── index.html       # หน้าเว็บสร้าง License Key
└── README.md        # เอกสารโปรเจกต์

🔒 Security Notes
ไม่ควรเปิดเผย URL หรือข้อมูลสำคัญของระบบหลังบ้านโดยไม่จำเป็น
ควรตรวจสอบข้อมูล IP และชื่อเซิร์ฟเวอร์ซ้ำที่ฝั่ง Backend
ไม่ควรใช้ JavaScript ฝั่ง Client เป็นระบบยืนยัน License เพียงอย่างเดียว
ควรให้ระบบตรวจสอบ License จาก Backend ก่อนอนุญาตให้ใช้งานจริง
การตรวจสอบ Public IP ในหน้าเว็บเป็นเพียงการตรวจสอบรูปแบบและปฏิเสธ IP บางช่วง ไม่ใช่การยืนยันตัวตนของเซิร์ฟเวอร์
❤️ Credits

Developed by HY

<p align="center">
<img src="https://img.shields.io/badge/MADE%20WITH-LOVE-ff6b81?style=for-the-badge" />
</p>

<p align="center">
⭐ หากโปรเจกต์นี้มีประโยชน์ อย่าลืมกด Star ให้ด้วยนะครับ!
</p>

<p align="center">
<b>HY License Key Generator © 2026</b>
</p>
