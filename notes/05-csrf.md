# CSRF (Cross-site request forgery)

## ที่มา
- [PortSwigger](https://portswigger.net) 

## Definition
- allows attacker to induce users to do what they do not intend to do

## How does it work ?
### ต้องมี 3 อย่างนี้
- a relevant action : สิ่งที่จะให้เหยื่อทำ
- cookie-based session handling : เว็บใช้ แค่ session cookie ในการ identify user (ไม่มี token อื่น) -> เบราว์เซอร์แนบ cookie อัตโนมัติทุก request แม้มาจากเว็บ attacker
- no unpredictable request parameters : ทุก parameter ที่เกี่ยวข้องเป็นสิ่งที่ attacker สามารถคาดเดาความหมายได้
````
POST /email/change HTTP/1.1
Host: vulnerable-website.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 30
Cookie: session=yvthwsztyeQkAPzeQ5gHgTvlyxHfsAfE

email=wiener@normal-user.com
````
เช่น HTTP request เป็นแบบนี้ (มีทั้ง 3 อย่าง)
```html
<html>
    <body>
        <form action="https://vulnerable-website.com/email/change" method="POST">
            <input type="hidden" name="email" value="pwned@evil-user.net" />
        </form>
        <script>
            document.forms[0].submit();
        </script>
    </body>
</html>
```
ถ้าเหยื่อกดเว็บนี้ ก็จะสามารถ trigger HTTP request ในเว็บเดิม และถ้า user log in เว็บนั้นอยู่ ก็จะได้ session cookie มา เหมือนเหยื่อจะเปลี่ยน email address แล้วเปลี่ยนเลย

## How to deliver a CSRF exploit
- เหมือนกับ reflected XSS คือใส่ HTML ไว้ในเว็บแล้วให้กดลิงก์ หรือใส่ไว้ในเว็บที่มีอยู่แล้ว

## Common defences against CSRF
### CSRF tokens : 
```html
<form action="/email/change" method="POST">
  <input type="hidden" name="csrf" value="a0b1c2d3e4f5g6h7i8j9">
  <input type="email" name="email">
</form>
```
ทำให้จากเดิม email=wiener@normal-user.com 
เป็น csrf=a0b1c2d3e4f5g6h7i8j9&email=wiener@normal-user.com
(attacker และเว็บที่สร้างขึ้น ไม่สามารถอ่าน token ของเหยื่อได้ จะเห็นแค่ session ของตัวเอง ทำให้ต้องเดาให้ถูกหมด)
bypassing : ถ้าเช็คแค่ POST ไม่เช็ค GET ก็สามารถใช้ GET ในการ bypass ได้
#### generating 
CSPRNG ตัวสุ่มเลขที่ปลอดภัยระดับ crypto และ เอา output มาผสมกับข้อมูลเฉพาะของ user แล้ว hash ทั้งก้อน 
#### transmitting
```html
<input type="hidden" name="csrf-token" value="CIwNZNlR4Xbis...">
```
ใส่ใน hidden field ของ form แล้ว submit แบบ POST
ส่งผ่าน custom header เพราะ browser ไม่ให้ส่งข้ามโดเมน แต่ต้องใช้ XHR/fetch แทนฟอร์ม HTML
#### validating
เช็คทุก method ไม่ควรเช็คแค่ POST, ผูก session

### SameSite cookies :
browser security mechanism กำหนดว่า cookie จะถูกส่งไปด้วยไหม เมื่อ request มาจากเว็บอื่น พอ cookie ไม่ได้ถูกส่งไปอัตโนมัติ ก็จะทำอะไรไม่ได้
| ค่า | description |
|----|-------------|
| Strict | ไม่แนบ cookie เลย |
| Lax | แนบแค่เฉพาะการคลิกลิงก์ปกติ (GET) ไม่แนบตอน POST ข้ามเว็บ |
| None | แนบหมด |

origin : ทั้งเว็บ (scheme + domain + port)
site : ประกอบด้วย 
- scheme -> http/https
- site ดูที่ registrable domain (เช่น example.com) ไม่สน subdomain/port -> a.example.com กับ b.example.com = same site แต่ไม่ same origin

### Referer-based validation :
เช็ค Referer header ว่า request มาจากโดเมนตัวเอง ถ้ามาจากเว็บอื่นจะปฏิเสธ 
bypassing :
- เว็บดูแค่ขึ้นต้นด้วย domain ตัวเอง http://vulnerableweb.com.attackerweb.com/attack ใส่ subdomain เข้าไปได้
- เว็บดูแค่มี domain ตัวเองอยู่ในนั้น http://attackerweb.com/attack?vulnerableweb.com

## XSS vs CSRF
- XSS : two way -> รัน JavaScript ใน browser เหยื่อได้ เลยทำได้ทั้งส่ง request และอ่าน response เพราะ script รันในหน้าเว็บของเหยื่อ (same origin)
- csrf : one way -> ทำได้แค่ให้เหยื่อส่ง request แต่อ่าน response ไม่ได้ เพราะ response ส่งไป browser เหยื่อตาม same origin policy (ห้ามเว็บ origin หนึ่งอ่าน response ของอีก origin) **อ่านได้แค่ response ของเว็บที่เขียนเอง แต่อ่าน response จากเว็บหลัก ในเว็บที่เขียนเองไม่ได้** 

## CSRF Labs

### 1. No defenses
No CSRF token at all.
→ Build an auto-submit form pointing to the email-change endpoint, host on exploit server, deliver to victim.

### 2. Token validation depends on request method
Token checked on POST, not on GET.
→ Change method to GET and drop the token; use a form/URL that fires a GET request.

### 3. Token validation depends on token being present
Wrong token rejected, but missing token accepted.
→ Remove the csrf field entirely from the exploit form, then deliver.

### Labs
- [x] CSRF vulnerability with no defenses
- [x] CSRF where token validation depends on request method
- [x] CSRF where token validation depends on token being present
