# Burp Suite

## What is it ?
- It acts as the medium between browser and website.
- From sending requests directly to the server, browser now has to do it via Burp.
- When using, we can see what request browser sends, edit request before sending, and resending requests while editing some variables at the same time.

## Tools
| Tool | Description |
|------|-----------|
| Proxy | HTTP history (request history, ใช้หาว่าเว็บเรียก API ตััวไหนและส่ง parameter อะไรไปบ้าง) and Intercept (ถ้าเปิด request จะถูกหยุด ทำให้เว็บค้าง ปกติจะปิดไว้) |
| Repeater | Send to Repeater, แก้ค่าอะไรก็ได้ |
| Intruder | automatically resend requests (เปลี่ยนค่าตาม list ที่เตรียมไว้ ใช้ใน Authentication) |
| Decoder | แปลงข้อมูลไปมาระหว่าง encoding |
| Comparer | เทียบ response สองอัน

## Workflow

## Shortcuts
- `Ctrl + R` = Send to Repeater
- `Ctrl + U` = Change to URL

## Tips