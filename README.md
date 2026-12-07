# Security Notes

My study notes on web application security, binary exploitation and the tools I
use. I write them while I learn, in my own words, so I can come back and review a
topic quickly.

## Language

The notes mix **Thai and English**. Technical terms, payloads and commands stay in
English, because that is how they appear in tools and documentation. Explanations
are often in Thai, because that is the fastest way for me to understand and
remember them.

## Contents

### Web vulnerabilities

| # | Topic | What it is about | Source |
| - | ----- | ---------------- | ------ |
| 01 | [SQL injection](notes/01-sql-injection.md) | Changing a database query through user input | PortSwigger Web Security Academy |
| 02 | [Cross-site scripting (XSS)](notes/02-xss.md) | Making a website run the attacker's script in another user's browser | PortSwigger Web Security Academy |
| 03 | [Authentication](notes/03-authentication.md) | Weak login, password and session logic | PortSwigger Web Security Academy |
| 04 | [Access control](notes/04-access-control.md) | Reaching data or functions that should be blocked | PortSwigger Web Security Academy |
| 05 | [CSRF](notes/05-csrf.md) | Tricking a logged-in user's browser into sending a request | PortSwigger Web Security Academy |
| 06 | [Path traversal](notes/06-path-traversal.md) | Reading files outside the intended folder with `../` | PortSwigger Web Security Academy |
| 07 | [File upload](notes/07-file-upload.md) | Uploading a dangerous file that the server accepts | PortSwigger Web Security Academy |
| 08 | [SSRF](notes/08-ssrf.md) | Making the server send requests to places the attacker cannot reach | PortSwigger Web Security Academy |

### Binaries

| # | Topic | What it is about | Source |
| - | ----- | ---------------- | ------ |
| 09 | [Binary exploitation](notes/09-binary-exploitation.md) | Attacking compiled programs, for example with buffer overflows | picoCTF Primer |
| 10 | [Reverse engineering](notes/10-reverse-engineering.md) | Reading a program's logic without its source code, plus basic assembly | picoCTF Primer |

### Fundamentals

| Topic | What it is about | Source |
| ----- | ---------------- | ------ |
| [SQL basics](notes/fundamentals/sql-basics.md) | The SQL needed before learning SQL injection | SQLBolt |

### Tools

| Tool | What it does |
| ---- | ------------ |
| [Burp Suite](tools/burp-suite.md) | Catches and changes web traffic between the browser and the server |
| [CyberChef](tools/cyberchef.md) | Encodes, decodes and converts data in the browser |
| [exiftool](tools/exiftool.md) | Reads hidden information (metadata) inside files and images |
| [gitleaks](tools/gitleaks.md) | Scans the git history for leaked passwords and API keys |

## How a note is organized

Each note starts with its source and a short **definition** of the topic. The
rest depends on the topic. It can include how to detect the problem, example
payloads (the input an attacker sends), and how developers prevent it.

## How this connects to my other work

I learn a topic here, practice it in CTF challenges, and then use it when I
audit real applications.

- [CTF-writeups](https://github.com/pridelique/CTF-writeups) - solutions to CTF
  competitions and practice labs.
- [Security-Assessments](https://github.com/pridelique/Security-Assessments) -
  security audits of real web applications.

## Sources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [picoCTF Primer](https://primer.picoctf.org)
- [SQLBolt](https://sqlbolt.com)

## Disclaimer

These notes are for learning. Only test systems that you own or have permission
to test.
