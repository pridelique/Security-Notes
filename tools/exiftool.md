# exiftool

## What is it ?

- CLI tool อ่าน/แก้ metadata (EXIF) ของไฟล์ โดยเฉพาะรูป
- รูปทุกไฟล์พก metadata ซ่อน (กล้อง, วันที่, author, GPS, comment...) ที่ตาเปล่าไม่เห็น
- ใช้บ่อยใน CTF หมวด forensics (flag ชอบซ่อนใน field)

## Install (Windows)

- `winget install exiftool` (หรือโหลดจาก exiftool.org)
- ไม่อยากติดตั้ง -> ใช้ **online EXIF viewer** (onlineexifviewer.com) หรือ CyberChef **Extract EXIF** แทนได้

## Commands

| Command           | Use                          |
| ----------------- | ---------------------------- |
| `exiftool <file>` | โชว์ metadata ทั้งหมดของไฟล์ |

## Tips

- field ที่ CTF ชอบซ่อน flag: **Copyright, Artist, Comment, License, User Comment**
- ถ้าค่าใน field ดู "มั่ว ๆ เป็นตัวสุ่ม" -> อาจเป็น encode (เช่น base64) ลองถอดต่อ
- online viewer / CyberChef = ทางเลือกถ้า install ไม่ได้ (เน็ตมีปัญหา ฯลฯ)
