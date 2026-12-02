# gitleaks

## What is it ?

- CLI tool สแกนหา secret (API key, password, token) ที่หลุดเข้า git
- สแกน **git history ทั้งหมด** ไม่ใช่แค่ไฟล์ปัจจุบัน -> ถึงลบไฟล์ทีหลัง secret ที่เคย commit ก็ยังโผล่
- ใช้ตอน audit ก่อนทำ repo เป็น public

## Install (Windows)

- `winget install gitleaks` (หรือโหลด .exe จาก github releases)

## Commands

| Command                               | Use                                       |
| ------------------------------------- | ----------------------------------------- |
| `gitleaks detect --source . -v`       | สแกน git history ของ repo (อันที่ใช้จริง) |
| `gitleaks detect --no-git --source .` | สแกนไฟล์ปัจจุบันเฉย ๆ ไม่สน history       |

## Tips

- `--no-git` สแกนทุกไฟล์บนดิสก์ รวมที่ gitignore (`.env`, `.next/`) -> false positive เยอะ ปกติใช้ `detect` ธรรมดา
- เจอ JWT/key ต้อง **แยกให้ออก**ว่า public หรือ secret:
  - Supabase **anon key** = public (RLS กัน) -> ไม่เสี่ยง
  - **service role key** = secret จริง (ข้าม RLS) -> ห้ามหลุดเด็ดขาด
- secret อยู่ใน history แล้ว ลบ commit ไม่พอ -> ต้อง **rotate key** (สร้างใหม่) เพราะ history ลบไม่ได้ (เว้นแต่ rewrite)
