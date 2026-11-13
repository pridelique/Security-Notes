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
- brute forcing usernames : ถ้า username เป็นอันเดียวกับชื่อที่แสดงให้คนอื่นเห็นจะเอาไปใช้ได้เลย, ดู HTTP response ว่าข้อมูลส่วนไหนให้คนอื่นเห็นบ้าง
- brute forcing passwords : website บังคับให้ใช้ high-entropy password
- username enumeration : ผิดทั้งคู่ กับผิดแค่ password จะต่างกัน -- status code, error message, response time

#### flaw brute-force protection
- account locking : found suspicious attempts -> lock it (แก้โดยไม่ใส่รหัสผ่านผิดเกินกำหนด, use Burp intruder), แก้ credential stuffing ไม่ได้ (ใช้ dict ของ username:password หลายอัน) เพราะแต่ละ attempt เป็นคนละ username กัน
- user rate limit : block IP address if too mant login request in short period of time

### in multi-factor authentication
2FA -- something you know and something you have

#### Bypassing two-factor authentication
- บางเว็บจะเข้าสู่ login state ได้ตั้งแต่ log in ด่านแรกแล้ว

#### Flawed two-factor verification logic
หลังผ่าน step 1 (username+password) แล้ว
ตอน step 2 (ใส่ code) เว็บไม่เช็คว่าเป็น user คนเดิมที่เพิ่งผ่าน step 1 จริงไหม จึงสามารถแก้ cookie เป็น user คนอื่นตอนส่ง verification code ได้
```
POST /login-steps/second
Cookie: account=victim-user     ← แก้จาก account เดิมเป็นเหยื่อ
verification-code=123456
```

### in other authentication mechanisms
#### keeping users logged in
- เวลาใช้ remember me จะมี token เก็บไว้เป็น cookie ซึ่งถ้ารู้สูตร hasing ก้สามารถ brute force a stay-logged-in cookie ได้

#### resetting user passwords
- sending passwords bt email : ไม่ควร เพราะ email ไม่ได้ secure
- resetting passwords using a URL : ส่งเป็นลิ้งค์ให้ไปแก้ password ซึ่งถ้าข้างหลังเป็น user= ก็สามารถแก้เป็น username ไหนก็ได้ จึงควรเป็น token= แล้วข้างหลังเป็น hashing ยาว ๆ

#### changing user passwords
- ต้องให้กรอก password เดิมก่อนด้วย

## Labs
- [x] Username enumeration via different responses
- [x] 2FA simple bypass
- [x] Password reset broken logic


