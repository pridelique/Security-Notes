# XSS (cross-site scripting)

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition
- allows attacker to masquerade as a victim user
- works by making the app return malicious JavaScript to the user, once it executes in the browser, attacker can compromise their interation with the app

## XSS detection
- inject a payload that causes your own browser to execute arbitrary JavaScript
### alert() or print()
```html
<script>alert(1)</script>
```
if alert = can run JavaScript = vulnerable

## XSS attack examples
### Reflected cross-site scripting
- เว็บรับ HTTP request แล้วแสดงใน response ทันทีแบบไม่ปลอดภัย -> payload ใน request ถูก reflect กลับมา
ปกติ:
```js
https://insecure-website.com/status?message=All+is+well.
<p>Status: All is well.</p>
```
ใส่ payload:
```js
https://insecure-website.com/status?message=<script>/* attack */</script>
<p>Status: <script>/*attack*/</script></p>
```
ถ้า user กดเข้า URL ที่สอง script จะถูกรันทำตามข้อความ attack ใน session ของเหยื่อ

### Stored cross-site scripting
- รับ data จาก untrusted source มาเก็บไว้ใน HTTP response

### DOM-based cross-site scripting
- JavaScript ฝั่ง client เอาข้อมูลจาก untrusted source ไปเขียนลง DOM 
- ต่างจากอีก 2 แบบเพราะเกิดที่ฝั่ง browser ไม่ใช่ server
```js
var search = document.getElementById('search').value;
var results = document.getElementById('results');
results.innerHTML = 'You searched for: ' + search;
```
เอา input ไปใส่ innerHTML ตรงๆ

ใส่ payload:
```html
You searched for: <img src=1 onerror='/* attck */'>
```
ไม่ใช้ <script> เพราะ innerHTML ที่ถูก reset จะไม่รัน <script> เลยใช้ event handler เช่น onerror ที่ยิงเองโดย user ไม่ได้ทำอะไร 

## Content security policy
- browser mechanism to mitigate impact of xss
- app CSP should contains XSS-like behavior

## Dangling markup injection
- technique that can be used to capture data cross-domain if full xss is prevented by other programs

## Prevention
- Filter input on arrival
- Encode data on output -> encode the output to prevent it from being active code/script
- Use appropriate response headers -> ใน HTTP response ที่ไม่จำเป็นต้องรัน html/js ก็ใส่ Content-Type ให้ถูกต้อง
- Content Security Policy (CSP)

# Labs
- [x] Reflected XSS into HTML context with nothing encoded
- [x] Stored XSS into HTML context with nothing encoded
- [x] DOM XSS in document.write sink using source location.search
- [x] DOM XSS in innerHTML sink

## case 1 (reflected XSS)
เอา <script>alert(1)</script> ใส่ในหน้า search ซึ่งถือเป็นการรันแค่รอบเดียว และคนที่โดนคือคนที่กดลิ้งค์นั้นเท่านั้น เก็บใน URL/request

## case 2 (stored xss)
เอา <script>alert(1)</script> ใส่ใน comment
ซึ่งจะรันทุกครั้งที่มีคนเปิดหน้านั้นเพราะ comment อยู่ตลอด ทุกคนโดน เก็บใน database

## case 3 (DOM XSS in document.write sink using source location.search)
เว็บนี้เอาสิ่งที่ search ไปใส่ใน attribute ของ img จึงลอง search ว่า
"><svg onload=alert(1)>
ดังนั้นทุกครั้งที่รูปนี้โหลดใหม่ จะรัน script นี้ แต่อยู่แค่  1 ครั้งเพราะเป็นหน้า search
trick : กด inspect/ตรวจสอบ

## case 4 (DOM XSS in innerHTML sink using source location.search)
เว็บนี้เอาสิ่งที่ search ไปใส่ใน div เป็น span ใหม่ขึ้นมา เลยใส่
<img src=1 onerror=alert(1)> 
อยู่แค่  1 ครั้งเพราะเป็นหน้า search แต่รันแน่ ๆ เพราะ src ไม่ถูกต้องทำให้เกิด error ทำให้ onerror เป็นจริง