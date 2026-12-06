# Reverse Engineering + Assembly basics

## ที่มา

- [picoPrimer](https://primer.picoctf.org) — Chapter 12 (Assembly) + GDB walkthrough

## Definition

- reverse engineering = อ่าน binary (ที่ compile แล้ว) ให้เข้าใจว่าโปรแกรมทำงานยังไง เพื่อหา logic / password / flag ที่ซ่อนอยู่
- ต้องอ่าน **assembly** (ภาษาที่ CPU รันจริง) ได้พอประมาณ

## Registers (x86-64)

register = memory เล็ก ๆ ที่เร็วมากใน CPU ใช้คุมการรันโปรแกรม
| register | หน้าที่ |
|---|---|
| RIP | instruction pointer -> address ของคำสั่งที่กำลังรัน (เปลี่ยนค่า = เปลี่ยนทางเดินโปรแกรม) |
| RSP | stack pointer -> ยอด (top) ของ stack ขยับเมื่อ push/จองที่ |
| RBP | base pointer -> ฐานของ stack frame ปัจจุบัน / local var อ้างเป็น offset เช่น `[rbp-0xc]` |
| RAX | accumulator -> มักเก็บค่า return ของฟังก์ชัน |
| RBX / RCX / RDX | base / counter / data (general purpose) |
| RDI / RSI | ใช้ส่ง argument + copy memory (เช่น destination ของ scanf) |

- ชื่อเปลี่ยนตามขนาด: RAX = 64-bit, EAX = 32-bit ล่าง, AX = 16-bit

## Common instructions

| instruction      | ทำอะไร                                                                |
| ---------------- | --------------------------------------------------------------------- |
| `mov dst, src`   | copy ค่า (Intel syntax: dst อยู่ซ้าย) / `[...]` = ค่าที่ address นั้น |
| `lea dst, [...]` | load **address** (ไม่ใช่ค่าข้างใน) ต่างจาก mov                        |
| `push`           | เก็บ register ลง stack + ขยับ RSP                                     |
| `pop`            | ดึงค่าจากยอด stack ออกมา                                              |
| `call`           | เรียกฟังก์ชัน -> push return address ลง stack                         |
| `ret`            | pop return address กลับเข้า RIP (กระโดดกลับ)                          |
| `leave`          | คืนค่า RBP เก่า (ปิด stack frame)                                     |
| `cmp a, b`       | เปรียบเทียบค่า -> ตั้ง flags                                          |
| `je / jle / jmp` | je=กระโดดถ้าเท่ากัน, jle=ถ้าน้อยกว่าหรือเท่า, jmp=กระโดดเสมอ          |
| `sub rsp, 0x10`  | จองที่บน stack 16 byte (local space)                                  |
| `xor eax, eax`   | ทำให้ EAX = 0                                                         |

## Assembly <-> C mapping

อ่าน disassembly แล้วเดากลับเป็น C:

- `int i` -> อยู่ที่ `[rbp-0xc]` (local var = offset จาก RBP)
- `scanf("%d", &i)` -> `lea` เอา address ของ i ใส่ RSI แล้ว `call`
- `if (i > 5)` -> `cmp eax, 0x5` ตามด้วย `jle`
- string ของ printf -> โหลดด้วย `lea rdi, [rip+...]`

## Function frame (จำ pattern นี้)

ต้นฟังก์ชันมักขึ้นด้วย:

```
push rbp
mov rbp, rsp
sub rsp, N      -> จองที่ให้ local variables N byte
```

-> เห็น pattern นี้ = รู้ว่าฟังก์ชันเริ่มตรงไหน + local space เท่าไหร่

## Little-endian

- เลขหลาย byte ใน memory เก็บ**กลับด้าน**จากที่เขียน
- เช่น address `0x08049182` ใน memory เรียงเป็น `82 91 04 08`
- ต้องกลับ byte ให้ถูกตอนอ่าน/เขียน payload

## Stack canary (protection)

- ค่าสุ่มที่วางไว้ `[rbp-0x8]` (มาจาก `fs:0x28`) เช็กก่อน `ret`
- ถ้าโดน overflow ทับ -> canary ไม่ตรง -> เรียก `__stack_chk_fail` (โปรแกรมหยุด)
- เป็นตัวกัน buffer overflow / primer ปิดด้วย `-fno-stack-protector` ตอนเรียน

## GDB commands

| command                        | ทำอะไร                                        |
| ------------------------------ | --------------------------------------------- |
| `gdb ./vuln1`                  | เปิด binary                                   |
| `b vuln` / `b *ADDRESS`        | ตั้ง breakpoint ที่ฟังก์ชัน/address           |
| `r` (run)                      | เริ่มรัน / `c` (continue) ไป breakpoint ถัดไป |
| `si`                           | step ทีละ 1 instruction                       |
| `x $rip` / `x $rsp`            | ดูค่าที่ address ใน register นั้น             |
| `x/16xw ADDRESS`               | dump 16 word เป็น hex (เรียง little-endian)   |
| `disas` / `disas /r`           | disassemble ฟังก์ชัน (/r = โชว์ raw bytes)    |
| `set disassembly-flavor intel` | เปลี่ยนเป็น Intel syntax                      |
| `print (char*) ADDRESS`        | โชว์ string ที่ address นั้น                  |
| `q`                            | ออก                                           |

## Beginner checklist (RE)

1. รู้หน้าที่ register: RIP=ตำแหน่ง, RSP/RBP=stack, RAX=return
2. จำ pattern เปิดฟังก์ชัน: `push rbp` / `mov rbp,rsp` / `sub rsp,N`
3. map offset จาก RBP กลับเป็น local var ของ C
4. ตาม branch: `cmp` + `jle/je` = if statement
5. ระวัง little-endian ตอนอ่านตัวเลขใน memory
6. ใช้ GDB ยืนยัน: break -> `si` ทีละ step -> `x` ส่อง memory
