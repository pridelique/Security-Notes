# Path traversal

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition
- enables attacker to read arbitrary files on the server that is running the app
- อาจเข้าถึงไฟล์ที่เป็นความลับได้

## Relative path
../ หรือ ..\ step up one level
ใช้ไต่ขึ้นไปจนถึงชื่อไฟล์ที่รู้

## Absolute path
ใส่ full path จาก root ตรงๆ เช่น /etc/passwd (ไม่ต้องใช้ ../) -> ใช้ได้ตอนเว็บลบ ../ แต่ไม่ได้บล็อก absolute path
เว็บลบ ../ ออก แต่ absolute ผ่านสามารถใช้ได้

## Nested traversal
ใช้ ....// เพราะบางเว็บลบ ../ ออก 1 ครั้ง จะเหลือ ../ 

## URL encoding
web server ลบ ../ ก่อนเข้าเว็บ เลยเข้ารหัส ../ ให้มันมองไม่ออก แล้วถูกถอดรหัสกลับมาตอนเข้าเว็บ
| character | URL encode |
| --------- | ---------- |
| . | %2e |
| / | %2f |
| % | %25 |

Single encode: ../ -> %2e%2e%2f
Double encode: -> %252e%252e%252f (encode % ด้วย)

## base folder
เว็บเช็คแค่ขึ้นต้น path เป็นไฟล์ที่ถูกไหม -> ใส่ชื่อไฟล์ที่ถูกให้ครบค่อย ../

## null byte
เว็บบังคับให้ลงท้ายด้วยนามสกุลไฟล์ ex. ต้องลงท้ายด้วย .png
%00 : null character จบ string
สมมติใส่ filename=../../../etc/passwd%00.png
เว็บจะให้ผ่านเพราะลงท้ายด้วย .png แต่ตอนเปิดไฟล์จริงจะจบแค่ /passwd

## Prevention
avoid passing user-supplied input to filesystem APIs, or do it in safer way, by
- validate the user input before processing it (compare input to the whitelist, or verify if it contains only alphanumeric characters)
- append input to the base directory -> ให้ระบบคำนวณ path จริงหลังแก้ ../ ออกก่อน (canonicalize) -> แล้วเช็กว่า path จริงนั้นยังขึ้นต้นด้วย base directory ไหม ถ้าไม่ใช่ -> ปฏิเสธ
````
File file = new File(BASE_DIRECTORY, userInput);
if (file.getCanonicalPath().startsWith(BASE_DIRECTORY)) {
    // process file
}
````

## Labs
- [x] File path traversal, simple case






