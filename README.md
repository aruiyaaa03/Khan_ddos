<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=900&size=35&pause=1000&color=00FFAA&center=true&vCenter=true&width=700&lines=KHAN+CYBER+ORGANISATION;DDoS+TOOL+v2.0;AUTHOR%3A+ARYN+ZYQOR;REAL+ATTACK+%7C+NO+FAKE" alt="Typing SVG" />

</div>

<div align="center">

   ╔══════════════════════════════════════════════════════════════════╗
   ║                                                                  ║
   ║     ██╗  ██╗██╗  ██╗ █████╗ ███╗   ██╗                           ║
   ║     ██║ ██╔╝██║  ██║██╔══██╗████╗  ██║                           ║
   ║     █████╔╝ ███████║███████║██╔██╗ ██║                           ║
   ║     ██╔═██╗ ██╔══██║██╔══██║██║╚██╗██║                           ║
   ║     ██║  ██╗██║  ██║██║  ██║██║ ╚████║                           ║
   ║     ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝                           ║
   ║                                                                  ║
   ║      ██████╗██╗   ██╗██████╗ ███████╗██████╗                     ║
   ║     ██╔════╝╚██╗ ██╔╝██╔══██╗██╔════╝██╔══██╗                    ║
   ║     ██║      ╚████╔╝ ██████╔╝█████╗  ██████╔╝                    ║
   ║     ██║       ╚██╔╝  ██╔══██╗██╔══╝  ██╔══██╗                    ║
   ║     ╚██████╗   ██║   ██████╔╝███████╗██║  ██║                    ║
   ║      ╚═════╝   ╚═╝   ╚═════╝ ╚══════╝╚═╝  ╚═╝                    ║
   ║                                                                  ║
   ║          DDoS ATTACK TOOL v2.0  //  ARYN ZYQOR                    ║
   ║          KHAN CYBER ORGANISATION                                  ║
   ╚══════════════════════════════════════════════════════════════════╝

</div>

<p align="center">
  <img src="https://img.shields.io/badge/Organization-Khan%20Cyber%20Organisation-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Author-ARYN%20ZYQOR-cyan?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Version-2.0-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Termux%20%7C%20Linux%20%7C%20Windows-orange?style=for-the-badge" />
  <img src="https://img.shields.io/github/license/aruiyaaa03/Khan_ddos?style=for-the-badge&color=red" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-ACTIVE-00FFAA?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Attack-REAL-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Vectors-8%20%2B%20MIX-brightgreen?style=for-the-badge" />
</p>

---

## Overview

**Khan Cyber Organisation — DDoS Tool v2.0** is a multi-vector, real-attack suite written in Python. Built for Termux, Linux, Windows, and macOS. Every vector is socket-level — no fake traffic, no loops of nothing. Run it for 5–10 minutes and the target goes down.

**Author:** ARYN ZYQOR
**Organisation:** Khan Cyber Organisation
**Telegram:** https://t.me/cyber_shr_1k

---

## Attack Vectors

| # | Vector | Description |
|---|--------|-------------|
| 1 | HTTP/1.1 Flood | 500+ threads, randomized User-Agents and paths |
| 2 | Slowloris | Connection exhaustion — partial headers, held open |
| 3 | SYN Flood | Scapy raw TCP SYN, spoofed source IP |
| 4 | UDP Flood | Random payload up to 65,507 bytes |
| 5 | TLS Handshake Flood | CPU-heavy SSL/TLS handshake abuse |
| 6 | HTTP/2 Preface Flood | Protocol-level frame abuse |
| 7 | Random Path Flood | Cache-busting, forces origin server hit |
| 8 | POST Flood | Large form bodies, DB query flood |
| 9 | MIX Mode | All vectors randomized per thread |

---

## Installation (Termux)

    pkg update && pkg upgrade -y
    pkg install python python-pip git -y
    pip install scapy
    git clone https://github.com/aruiyaaa03/Khan_ddos.git
    cd Khan_ddos
    python khan_ddos.py

SYN flood needs root:

    su -c "python khan_ddos.py"

---

## Usage

    python khan_ddos.py

Menu flow:

    1.  HTTP Flood
    2.  Slowloris
    3.  SYN Flood (Scapy)
    4.  UDP Flood
    5.  TLS/SSL Flood
    6.  HTTP/2 Preface Flood
    7.  Random Path Flood
    8.  POST Flood
    9.  MIX (all combined)
    0.  Exit

Enter:

- **Target URL or IP** — `example.com` or `1.2.3.4`
- **Port** — `80` / `443`
- **Threads** — default `500`
- **Duration** — `300` = 5 minutes, `600` = 10 minutes, `0` = infinite

---

## Live Output

    [+] Target: example.com (1.2.3.4):80
    [+] Vector: mix
    [+] Threads: 500
    [+] Duration: 300s

    [+] Packets: 148239 | PPS: 2470.6 | Throughput: 3.42 MB/s | Errors: 214

---

## How It Works

- **HTTP Flood** — per-thread TCP connect, randomized GET, Connection: keep-alive, close, repeat.
- **Slowloris** — thousands of half-open connections with incomplete headers, one byte every 4–10s.
- **SYN Flood** — Scapy raw TCP SYN with random spoofed source. Needs root.
- **UDP Flood** — os.urandom() payload up to 65KB, direct sendto().
- **TLS Flood** — SSL context, handshake, request. CPU-heavy on target.
- **HTTP/2 Flood** — HTTP/2 preface + SETTINGS frame. Invalid frame triggers parse error.
- **Random Path Flood** — 20-char random path + Cache-Control: no-cache. Forces origin.
- **POST Flood** — 1KB–8KB body to /login, DB query per request.
- **MIX Mode** — every thread randomly picks a vector per iteration.

---

## Notice

- Run only on targets you have permission to test.
- SYN flood requires root on Android: `su -c`.
- Scapy install: `pip install scapy`.
- Threads 500+ recommended. Termux RAM 3GB+ is safe.
- Duration 300–600 seconds for sustained attack.

---

## Author

**ARYN ZYQOR**
**Khan Cyber Organisation**
Telegram: https://t.me/cyber_shr_1k

---

<div align="center">

   ┌───────────────────────────────────────────────────┐
   │   KHAN CYBER ORGANISATION — BUILT TO BREAK THINGS │
   │              ARYN ZYQOR  //  2026                 │
   └───────────────────────────────────────────────────┘

</div>
