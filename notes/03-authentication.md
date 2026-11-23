# Authentication vulnerabilities

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition
- allows attacker to access sensitive data and functionality

## Authentication
- process of verifying the identity of user
1. knowledge factor : something you know ex. password
2. possession factor : something you own physically ex. phone
3. inherence factor : something you are/do ex. patterns of behavior

authentication -> verify that a user is who they claim to be
authorization -> verify that a user is allowed to do something

## Vulnerabilities in authentication mechanisms
### in password-based login
#### brute-force attack
- brute forcing usernames : ถ้า username เหมือนชื่อที่แสดงให้คนอื่นเห็น เอาไปใช้ได้เลย -> ดู HTTP response ว่าเปิดเผยข้อมูลส่วนไหนบ้าง
- brute forcing passwords : website ควรบังคับ high-entropy password
- username enumeration : ผิดทั้งคู่ กับผิดแค่ password ตอบต่างกัน -> status code, error message, response time

#### flawed brute-force protection
- account locking : เจอ attempt น่าสงสัย -> lock (แก้โดยไม่ใส่รหัสผิดเกินกำหนด / ใช้ Burp Intruder) แต่กัน credential stuffing ไม่ได้ (ใช้ dict ของ username:password หลายคู่) เพราะแต่ละ attempt เป็นคนละ username
- user rate limit : block IP ถ้ามี login request เยอะเกินในเวลาสั้น

### in multi-factor authentication
2FA -> something you know + something you have

#### Bypassing 2FA
- บางเว็บเข้าสู่ login state ตั้งแต่ผ่านด่านแรก -> ข้ามหน้า 2FA ไป URL ถัดไปตรงๆ ได้

#### Flawed 2FA verification logic
- หลังผ่าน step 1 (username+password) ตอน step 2 (ใส่ code) เว็บไม่เช็คว่าเป็น user คนเดิม -> แก้ cookie เป็น user คนอื่นตอนส่ง code ได้
```
POST /login-steps/second
Cookie: account=victim-user     <- แก้เป็นเหยื่อ
verification-code=123456
```

### in other authentication mechanisms
#### keeping users logged in
- "remember me" เก็บ token เป็น cookie -> ถ้ารู้สูตร hashing ก็ brute-force cookie นี้ได้

#### resetting user passwords
- ส่ง password ทาง email : ไม่ควร เพราะ email ไม่ secure
- reset ผ่าน URL : ถ้าข้างหลังเป็น user=X แก้เป็น username ไหนก็ได้ -> ควรเป็น token= ที่สุ่มยาวและเดาไม่ได้

#### changing user passwords
- ต้องให้กรอก password เดิมก่อน

## Labs
- [x] Username enumeration via different responses
- [x] 2FA simple bypass
- [x] Password reset broken logic