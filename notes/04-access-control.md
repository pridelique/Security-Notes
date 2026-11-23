# Access control vulnerabilities and privilege escalation

## ที่มา
- [PortSwigger](https://portswigger.net)

## Definition of access control
- การควบคุมว่า user ไหนทำอะไรได้ไม่ได้
- depends on authentication, session management ( identifies which HTTP requests are being made by that same user), access control (determines if the user is allowed to perform some actions)

### Vertical access controls
different roles have access to different app functions

### Horizontal access controls
different roles have access to a subset of resources of the same function

### context-dependent access controls
restrict access to functions and resources 

## Broken access controls
### Vertical privilege escalation
user gain access to functions they are not allowed to
#### Unprotected functionality
- แก้ไข URL เช่น /admin หรือ /robots.txt
- แก้โดยไม่ใช้ predictable URL และไม่ leak ให้ user เห็นผ่าน UI
#### Parameter-based access control methods
- ไม่ควรเก็บ access right หรือ role ในที่ที่สามารถแก้ได้ ex. hidden field, cookie, preset query string parameter, URL
#### Broken access control resulting from platform misconfiguration
- ใช้การปฏิเสธสิทธิ์แทน เช่น
````
DENY: POST, /admin/deleteUser, managers
````
ซึ่งเป็นการปฏิเสธโดยการใช้ frontend กัน method/path ไว้ แต่ backend ยอมรับ method อื่น (POST->GET) หรือ header พิเศษ (X-Original-URL) -> ข้าม rule frontend

#### Broken access control resulting from URL-matching discrepancies
**แล้วแต่การถอดรหัส**
- case insensitive
- useSuffuxPatternMatch ex. /admin/deleteUser.anything เหมือน /admin/deleteUser
- มี/ไม่มี / ถือเป็น endpoint ต่างกัน

### Horizontal privilege escalation
user can access resources belonging to another user
- เปลี่ยนจาก URL
- ใช้ GUIDs ทำให้เดา id ของ user อื่นไม่ได้

#### Insecure direct object references (IDORs)
arises when app uses user-supplied input to access objects directly
- IDOR vulnerability with direct reference to database objects : parameter ใน URL เรียกข้อมูลจาก database โดยตรง
- IDOR vulnerability with direct reference to static files : URL path เรียกดูไฟล์โดยตรง

#### Access control vulnerabilities in multi-step processes
ต้องตรวจให้ดีว่าถ้าไม่ผ่าน step ก่อนหน้าจะยังเข้าถึง URL step หลังจากนั้นไม่ได้

#### Referer-based access control
- ดูแค่ถ้าเข้า referer ได้จะเข้า children ของมันได้ ex. เข้า /admin ได้ = เข้า /admin/deleteUser ได้ 
- ถ้าโดนแฮก -> โดนทุกหน้า

## Labs
- [x] Unprotected admin functionality
- [x] User role controlled by request parameter
- [x] User ID controlled by request parameter




