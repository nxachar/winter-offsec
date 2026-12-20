# Python Offsec 28-Day Curriculum

Winter Break 2026-2027. Learn Python from scratch through APT tooling.

## Priority Order
1. C2 / Implant dev
2. EDR evasion / adversary emulation
3. Exploitation / post-exploitation
4. Network attacks / protocol abuse
5. Recon

## WEEK 1 — Core Python through APT Tradecraft

| Day | Status | Concepts | Project |
|-----|--------|----------|---------|
| 1 | | variables, types, loops, conditionals, file I/O | XOR/rolling-XOR payload encoder |
| 2 | | strings, bytes, bitwise ops, encoding | Shellcode obfuscator — junk insertion, byte substitution |
| 3 | | functions, error handling | Sandbox/VM detection script |
| 4 | | generators, iterators | Polymorphic payload generator |
| 5 | | OOP — classes, inheritance | Chained encoder framework |
| 6 | | struct, binary parsing, context managers | Cobalt Strike beacon config extractor |
| 7 | | argparse, dataclasses, project layout | Implant builder CLI |

## WEEK 2 — Networking as C2 Comms

| Day | Status | Concepts | Project |
|-----|--------|----------|---------|
| 8 | | socket, TCP, send/recv | Encrypted reverse shell |
| 9 | | HTTP from raw sockets, headers | HTTP C2 beacon with jitter + malleable UA |
| 10 | | custom serialization, binary protocols | Custom C2 tasking protocol |
| 11 | | subprocess, select, pipes | C2 command handler |
| 12 | | UDP, DNS wire format, struct | DNS C2 channel (APT34 style) |
| 13 | | raw sockets, ARP, Layer 2 | ARP spoofer for lateral movement |
| 14 | | HTTP manipulation, traffic blending | Domain fronting + malleable C2 profiles |

## WEEK 3 — Concurrency + Evasion

| Day | Status | Concepts | Project |
|-----|--------|----------|---------|
| 15 | | threading, Queue, locks | Threaded internal recon scanner |
| 16 | | asyncio, semaphores | Async C2 server (50+ agents) |
| 17 | | ctypes, mmap, memory | In-memory shellcode loader |
| 18 | | cryptography, AES-CBC, RSA | Encrypted C2 with key rotation |
| 19 | | staged delivery, HTTP server | Encrypted staged dropper |
| 20 | | timing, environment checks | Anti-sandbox + anti-debug framework |
| 21 | | os, subprocess, platform | LOL execution framework |

## WEEK 4 — Full APT Toolchain

| Day | Status | Concepts | Project |
|-----|--------|----------|---------|
| 22 | | os, platform, structured output | Post-compromise enumerator |
| 23 | | OS-specific APIs, scheduling | Persistence framework |
| 24 | | sqlite3, PBKDF2, context managers | Encrypted exfil staging vault |
| 25 | | importlib, decorators, ABCs | C2 module system |
| 26 | | protocol design, covert channels | Custom covert C2 protocol |
| 27 | | full integration — agent | C2 implant (everything combined) |
| 28 | | full integration — operator | C2 operator console |
