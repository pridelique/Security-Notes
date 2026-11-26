# File upload vulnerabilities

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition
- allows attcker to upload files to its filesystem without sufficient validation

## How do web servers handle requests for static files
-  สมัยก่อนเป็น static file เกือบหมด (path ใน URL ตรงกับโครงสร้างไฟล์ในเครื่อง) ตอนนี้เป็น dynamic (path ใน URL ไม่เกี่ยวอะไรเลย) แต่server ยังมี static file บ้าง ex. รูป/css
- server ดู นามสกุลไฟล์ ใน path แล้วเทียบกับตาราง mapping (นามสกุล → MIME type) เพื่อรู้ว่าไฟล์ชนิดอะไร 
| file type | server action |
| --------- | ------------- |
| unexecutable file (รูป, html) | ส่งเนื้อหาไฟล์กลับไปเฉยๆ |
| executable file + server ตั้งให้ run (.php) | รันโค้ด แล้วส่งผลลัพธ์กลับ เป็นจุดที่ web shell ทำงาน |
| executable file + server ไม่ได้ตั้งให้ run | ปกติ error แต่บางทีส่งโค้ดกลับเป็น text -> source code หลุด |

## Exploiting unrestricted file uploads to deploy a web shell
### Web shell
malicious script that enables an attacker to execute arbitrary commands on a remote web server simply by sending HTTP requests to the right endpoint
- กรณีที่เป็น executable file + server ให้ run
```php
<?php echo file_get_contents('/path/to/target/file'); ?>
```
-- used to read arbitrary files from the server's filesystem -> ส่งกลับใน response
```php
<?php echo system($_GET['command']); ?>
```
-- enables passing an arbitrary system command via a query parameter เช่น
```php
GET /example/exploit.php?command=id HTTP/1.1
```

## Exploiting flawed validation of file uploads
### Flawed file type validation
- ฟอร์มธรรมดา (ชื่อ, ที่อยู่) ส่งแบบ application/x-www-form-urlencoded 
- ไฟล์ binary (รูป, PDF) ต้องใช้ multipart/form-data : body ถูกแบ่งเป็น ส่วนย่อยๆ คั่นด้วย boundary แต่ละ input 1 ส่วน
````
--boundary--
Content-Disposition: form-data; name="image"; filename="example.jpg"
Content-Type: image/jpeg -> MIME type ของไฟล์นี้
[...binary ของรูป...]
--boundary--
Content-Disposition: form-data; name="description"
This is a description.
--boundary--
Content-Disposition: form-data; name="username"
wiener
--boundary----
````
ส่วนที่เป็น file มี Content-Type ของตัวเอง
บางเว็บดูแค่ Content-Type header ของส่วนนั้นว่าตรงกับที่ต้องการไหม โดยไม่ดูเนื้อหาไฟล์จริง สามารถแก้ header ได้

### Preventing file execution in user-accessible directories
- run เฉพาะไฟล์ชนิดที่ระบุ ถ้าไม่ใช่ จะส่งเนื้อหากลับเป็น text
Content-Type: text/plain
```php
<?php echo system($_GET['command']); ?>
```
web shell ใช้ไม่ได้ แต่ source code หลุด 
- อาจตั้ง configuration หลวมใน folder ที่ไม่ใช่ upload ทำให้ attacker สามารถ upload ไปใส่ folder อื่น ๆ ex.
filename="../shell.php"
filename="../../scripts/shell.php"

### Insufficient blacklisting of dangerous file types
- block ไม่หมด เช่น block .php แต่มี .php5
#### Overriding the server configuration
upload config file เพื่อหลอกให้ server run ให้
#### Obfuscating file extensions
หลอกให้ validate เห็นนามสกุลนึง แต่ server รันอีกนามสกุล
| เทคนิค | payload |
|---|---|
| case sensitivity | exploit.pHp |
| หลายนามสกุล | exploit.php.jpg |
| ต่อท้าย | exploit.php. |
| URL encode | exploit%2Ephp |
| null byte/semicolon | exploit.asp%00.jpg |
| nested (ลบรอบเดียว) | exploit.p.phphp → เหลือ .php |

ป้องกันโดย ใช้ allowlist ไม่ใช่ blacklist, validate หลัง decode/normalize แล้ว, ลบ dangerous ext แบบ recursive

### Flawed validation of the file's contents
server จะดูว่าเนื้อหาไฟล์จริงๆ ตรงกับชนิดที่อ้างไหม แทนที่จะเชื่อ Content-Type header (ที่ client แก้ได้)
- เช็ก property รูป (dimensions) — PHP ไม่มีขนาด
- เช็ก magic bytes — JPEG ขึ้นต้น FF D8 FF เสมอ
bypassing : Polyglot file (เป็นทั้ง JPEG และมี code ซ่อนใน metadata ใช้ ExifTool ยัดโค้ด)

### File upload race condition
framework ดี: upload ไป temp (hash/สุ่มชื่อ) -> validate -> ค่อยย้ายไปปลายทาง (ปลอดภัย)
บางเว็บ: อัปไปปลายทางจริงเลย -> เช็กทีหลัง -> ไม่ผ่านค่อยลบ
- ช่วงก่อนลบ (ไม่กี่ ms) ไฟล์มีอยู่จริง ยิง request เปิด shell.php ให้ทันช่วงนั้น จะรันได้
race condition = ช่องโหว่จากจังหวะเวลา

### Race conditions in URL-based file uploads
อัปผ่าน URL -> server fetch เอง -> validate เอง
- ไฟล์ temp อยู่โฟลเดอร์สุ่มชื่อ -> ควรปลอดภัย
- แต่ถ้าสุ่มด้วย uniqid() (อิงเวลา เดาได้) -> brute-force ชื่อได้
อัปไฟล์ใหญ่ -> server process นานขึ้น → ไฟล์อยู่นานขึ้น → brute-force ทัน
**ตัวสุ่มต้องเป็น CSPRNG (เหมือน CSRF token)**

## Exploiting file upload vulnerabilities without remote code execution
### Uploading malicious client-side scripts 
upload html/svg ที่มี <script> แล้วไปแสดงหน้าที่ user เปิด -> stored xss
### Exploiting vulnerabilities in the parsing of uploaded files
เจาะ parser ของไฟล์
- ไฟล์ office (.doc/.xls) = แตกไฟล์มาเป็น XML หลายอัน 
- server ต้องอ่าน/parse XML ข้างใน โดยไม่ได้รันเป็นโค้ด (ไม่ใช่ Web shell) แต่ตอนอ่าน XML สามารถโจมตีถ้า parser ของ server ไม่ปลอดภัย
เรียกว่า XXE (XML External Entity) injection

## Uploading files using PUT
PUT : วางไฟล์ไว้ที่ path ที่ระบุ
บาง server เปิดรับ PUT -> attacker ใช้ PUT วาง web shell ขึ้น server ได้เลย โดยไม่ต้องมี upload feature
bypassing : ส่ง OPTIONS request -> ดู response header Allow:
มี PUT = ลองได้

## Prevention
1. allowlist นามสกุล
2. เช็กชื่อไฟล์ไม่มี ../ (กัน path traversal)
3. เปลี่ยนชื่อไฟล์เอง (uuid) กัน overwrite + path control
4. validate ที่ temp ก่อน ค่อยย้ายลง fs จริง (กัน race)
5. ใช้ framework อย่าเขียน validate เอง

## Labs
- [x] Remote code execution via web shell upload