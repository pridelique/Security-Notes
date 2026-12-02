# CyberChef

## What is it ?

- Web tool (gchq.github.io/CyberChef) — Swiss-army knife สำหรับแปลง/ถอดรหัสข้อมูล
- ลาก operation มาต่อกันเป็น "recipe" -> ข้อมูลไหลผ่านทีละ step
- ใช้บ่อยมากใน CTF หมวด crypto / encoding

## Operations

| Operation    | Use                                                         |
| ------------ | ----------------------------------------------------------- |
| From Base64  | ถอด base64                                                  |
| ROT13        | ถอด ROT13 (มี Amount slider ปรับ shift ได้ = ใช้กับ Caesar) |
| A1Z26 Decode | เลข 1-26 -> ตัวอักษร (A=1...Z=26)                           |
| From Hex     | hex -> text                                                 |
| Extract EXIF | ดึง metadata จากรูป                                         |
| Magic        | auto-detect ว่า encode แบบไหน (เทพ ลองก่อนถ้าไม่รู้)        |

## Tips

- ไม่รู้ว่าเป็น encode อะไร -> ใช้ **Magic** ก่อนเลย
- ต่อ operation เป็น chain ได้ (เช่น From Base64 -> ROT13 ในทีเดียว)
- ลากไฟล์ใส่ช่อง Input ได้ ไม่ต้อง copy-paste

## How to recognise encodings

- **Base64**: A-Z a-z 0-9, ยาวหาร 4 ลงตัว, บางทีจบด้วย `=` / `==`
- **Hex**: มีแค่ 0-9 a-f
- **ROT13 / Caesar**: มีช่องว่าง คงรูปคำ แค่ตัวอักษรขยับ
