# Server-side request forgery (SSRF)

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition
- allows attacker to cause the server-side app to make requests to an unintended location

## SSRF attacks
### SSRF attacks against the server
- causes app to make HTTP request back to the host server
- stockApi=http://localhost/admin ถ้าเข้า /admin ปกติจะต้องยืนยันตัวตนก่อน แต่เข้าใน localhost เลยมองว่าเข้าได้เลย (เข้าใน localhost ของ source จริง ๆ)

### SSRF attacks against ather back-end systems
- stockApi=http://192.168.0.68/admin (ใช้ IP address) เข้าได้เพราะเว็บอาจใช้ private IP address ในการเข้าถ้า back-end ที่ผู้ใช้เข้าถึงไม่ได้

## Circumventing common SSRF defences
### blacklist-based input filters
- use alternative IP representation ex. 127.0.0.1 -> 127.1
- use URL encoding/case variation
- change between http: and https:

### whitelist-based input filters
- use @ to embed credentials in URL before hostname : https://expected-host:fakepassword@evil-host
- use # to indicate URL fragment : https://evil-host#expected-host
- leverage DNS : https://expected-host.evil-host
### Bypassing SSRF filters via open redirection
- ใช้ URL ที่อนุญาต แต่สามารถส่ง HTTP request เพื่อ redirect ได้

## Blind SSRF vulnerabilitues
- ทำให้ server ยิง request ได้ แต่ไม่เห็น response ซึ่งยากกว่าเพราะต้องใช้วิธียืืนยันทางอ้อมว่า SSRF ทำงาน

 ## Finding hidden attack surface for SSRF vulnerabilities
### Partial URL
- parameter มีแค่บางส่วนของ path แต่ server เอาไปต่อเต็มเอง ex. host=stock.example.com -> server ต่อเป็น http://stock.example.com/api/check (server ลองต่อเพราะเห้น hostname) ควบคุมไม่ได้เพราะขึ้นอยู่กับ server ต่อ

### URL within data formats
- ถ้าอนุญาตให้ใส่ URL ที่ parser เช่น XML
- เว็บรับ XML แล้ว parse -> XML มีฟีเจอร์ (entity) ที่ใส่ URL ให้ parser ไปดึงได้ -> เกิด SSRF ผ่าน XXE

### SSRF via the referer header
- ถ้าเว็บมี analytics ที่ track ว่า visitor มาจากไหนโดยอ่าน referer header แล้วไปเปิดดู referer เอง
- ใส่ URL ที่จะไปข้างหลัง Referer :

## Labs
- [x] Basic SSRF against the local server
- [x] Basic SSRF against another back-end system




