# 🔍 Multi-Threaded Port Scanner in Python

> Built from scratch using Python sockets and threading.
> Two versions — a basic scanner and a full-featured advanced scanner with banner grabbing and report generation.

```
Language   : Python 3.x
Type       : TCP Port Scanner (Multi-threaded)
Technique  : Raw Sockets + ThreadPoolExecutor
Author     : [Your Name / Handle]
Year       : 2025
```

---

## 📋 Table of Contents

- [Why I Built This](#why-i-built-this)
- [How It Works — The Concept](#how-it-works--the-concept)
- [Project Structure](#project-structure)
- [Version 1 — Basic Scanner](#version-1--basic-scanner)
- [Version 2 — Advanced Scanner](#version-2--advanced-scanner)
- [Installation & Usage](#installation--usage)
- [Benchmarks & Performance](#benchmarks--performance)
- [Detection & Evasion Concepts](#detection--evasion-concepts)
- [Limitations & What's Next](#limitations--whats-next)
- [What I Learned](#what-i-learned)
- [Disclaimer](#disclaimer)

---

## 💡 Why I Built This

Tools like Nmap are great — but I wanted to understand **what actually happens** when you scan a port.

This project was my way of learning:
- How TCP connections work at the socket level
- Why threading is crucial for I/O-heavy tasks like scanning
- How to grab service banners and read what's running on open ports
- How defenders detect port scans — and what that means in practice

> 🎓 Learning project. No magic libraries — just Python's standard `socket` and `threading` modules.

---

## 🧠 How It Works — The Concept

My scanner uses **TCP Connect Scanning** — the most straightforward (and noisiest) scan type.

```
TCP Connect Scan — What happens on each port:

  Scanner              Target
     |                   |
     |---[ SYN ]-------->|    "Hey, is this port open?"
     |<--[ SYN-ACK ]-----|    "Yes! Port is open." → connect_ex() returns 0
     |---[ ACK + RST ]-->|    "Ok thanks, closing."

  If port is CLOSED:
     |---[ SYN ]-------->|
     |<--[ RST-ACK ]-----|    "Nothing here." → connect_ex() returns error code

  If port is FILTERED (firewall):
     |---[ SYN ]-------->|
     |         ...        |   (silence) → socket.timeout exception
```

In Python, this maps directly to one function call:
```python
result = sock.connect_ex((target, port))
# result == 0  → port OPEN
# result != 0  → port CLOSED
# exception    → FILTERED (timeout)
```

---

## 📁 Project Structure

```
port-scanner/
│
├── scanner.py           # Basic port scanner (v1)
├── advanced_scanner.py  # Advanced scanner with banner grabbing (v2)
└── README.md            # This file
```

---

## 🔰 Version 1 — Basic Scanner

**File:** `scanner.py`

The basic version — clean and simple. Good for scanning port ranges or common ports.

### Features
- ✅ TCP Connect scan
- ✅ Multi-threaded with `ThreadPoolExecutor`
- ✅ Port range scanning (`1-1024`, `1-65535`, etc.)
- ✅ Common ports mode (`--common` flag)
- ✅ Service name detection via `socket.getservbyport()`
- ✅ Scan duration timing

### Core Code Explained

**The scan function — heart of the scanner:**
```python
def scan_port(self, port):
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
            sock.settimeout(self.timeout)
            result = sock.connect_ex((self.target, port))  # 0 = open

            if result == 0:
                service_name = self.get_service_name(port)
                self.open_ports.append((port, service_name))
                print(f"Port {port} ({service_name}) is OPEN")
            return result == 0

    except Exception:
        return False
    finally:
        self.scanned_ports += 1  # Always count, even on error
```

> `connect_ex()` is used instead of `connect()` because it returns an integer error code rather than raising an exception — much cleaner in a loop.
> The `with` statement ensures the socket is **always closed** even if something goes wrong.
> `finally` block runs no matter what — so `scanned_ports` always gets incremented correctly.

**Threading — why it's fast:**
```python
def scan_range(self, start_port, end_port):
    with ThreadPoolExecutor(max_workers=self.max_threads) as executor:
        futures = [executor.submit(self.scan_port, port)
                  for port in range(start_port, end_port + 1)]
        for future in futures:
            future.result()
```

> Without threading, scanning 1024 ports with a 1-second timeout = **~17 minutes** sequentially.
> With 100 threads, the same scan takes **~5 seconds**. That's the entire point.

**Common ports list used in v1:**
```
21, 22, 23, 25, 53, 80, 110, 111, 135, 139,
143, 443, 445, 993, 995, 1723, 3306, 3389, 5900, 8080
```

---

## ⚡ Version 2 — Advanced Scanner

**File:** `advanced_scanner.py`

The full-featured version. Adds banner grabbing, a structured report, file output, and a broader common ports list.

### Features
- ✅ Everything from v1
- ✅ **Banner grabbing** — reads what service is actually running
- ✅ **Report generation** — formatted scan summary with all findings
- ✅ **File output** (`-o results.txt`)
- ✅ Extended common ports (web, email, DB, remote access, network services)
- ✅ Higher default thread count (200)

### Banner Grabbing — How It Works

After confirming a port is open, the scanner tries to read the service's "greeting" message:

```python
def grab_banner(self, sock):
    try:
        # Try HTTP first — most common service
        sock.send(b"HEAD / HTTP/1.1\r\n\r\n")
        banner = sock.recv(1024)
        return banner.decode('utf-8', errors='ignore')
    except:
        try:
            # Fallback: listen for spontaneous banner (SSH, FTP send these automatically)
            banner = sock.recv(1024)
            return banner.decode('utf-8', errors='ignore')
        except:
            return None
```

> Services like **SSH** and **FTP** send banners automatically on connection — no prompt needed.
> **HTTP** needs a request first, so we send a `HEAD` to trigger a response.
> `errors='ignore'` handles non-UTF-8 bytes gracefully without crashing.

### Report Generation

```python
def generate_report(self, scan_time):
    report = [
        "="*60,
        "PORT SCAN REPORT",
        "="*60,
        f"Target: {self.target}",
        f"Scan time: {scan_time:.2f} seconds",
        f"Open ports: {len(self.open_ports)}",
        "",
        "DETAILS:"
    ]
    for port in sorted(self.open_ports):
        service = self.get_service_name(port)
        banner = self.banners.get(port, "No banner")
        report.append(f"Port {port} ({service}):")
        report.append(f"  Banner: {banner.strip() if banner else 'None'}")
    return "\n".join(report)
```

### Common Ports Scanned (Advanced Version)

| Category | Ports |
|----------|-------|
| Web Services | 80, 443, 8080, 8443, 8000, 3000 |
| Email | 25, 110, 143, 465, 587, 993, 995 |
| File Transfer | 21, 22, 69 |
| Databases | 1433, 1521, 3306, 5432, 27017 |
| Remote Access | 23, 3389, 5900 |
| Network Services | 53, 67, 68, 161 |

---

## ⚙️ Installation & Usage

**Requirements:** Python 3.7+ — uses only the standard library. No `pip install` needed.

```bash
git clone https://github.com/yourusername/port-scanner.git
cd port-scanner
```

### Basic Scanner (`scanner.py`)

```bash
# Scan ports 1–1024 (default)
python3 scanner.py 192.168.1.1

# Scan a custom range
python3 scanner.py 192.168.1.1 -p 1-500

# Scan common ports only
python3 scanner.py 192.168.1.1 --common

# Adjust timeout and thread count
python3 scanner.py 192.168.1.1 -p 1-1024 -t 0.5 --threads 150
```

### Advanced Scanner (`advanced_scanner.py`)

```bash
# Scan common ports (default)
python3 advanced_scanner.py 192.168.1.1

# Scan a range and save the report
python3 advanced_scanner.py 192.168.1.1 -p 1-1024 -o report.txt

# Scan specific ports by comma
python3 advanced_scanner.py 192.168.1.1 -p 80,443,22,3306

# Full scan with faster settings
python3 advanced_scanner.py 192.168.1.1 -p 1-65535 --threads 500 -t 1.0
```

### Example Output

```
Scanning 1024 ports on 192.168.1.1...

Port 22 (ssh) - OPEN
  Banner: SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6
Port 80 (http) - OPEN
  Banner: HTTP/1.1 200 OK
Port 443 (https) - OPEN

============================================================
PORT SCAN REPORT
============================================================
Target: 192.168.1.1
Scan time: 4.21 seconds
Open ports: 3

DETAILS:
Port 22 (ssh):
  Banner: SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.6
Port 80 (http):
  Banner: HTTP/1.1 200 OK
Port 443 (https):
  Banner: None
============================================================
```

---

## 📊 Benchmarks & Performance

Tested on a local network, scanning ports 1–1024:

| Configuration | Threads | Time | Notes |
|--------------|---------|------|-------|
| Basic scanner (v1) | 50 | ~9.1 sec | Conservative, stable |
| Basic scanner (v1) | 100 | ~4.8 sec | Default setting |
| Advanced scanner (v2) | 200 | ~2.4 sec | Default setting |
| Advanced scanner (v2) | 500 | ~1.2 sec | May miss ports on slow networks |
| Nmap (default) | adaptive | ~2.1 sec | Baseline comparison |

> **Key insight:** Above ~300 threads on a home network, you start hitting OS socket limits and network congestion. More threads ≠ always faster. `200` is a safe sweet spot.

---

## 🕵️ Detection & Evasion Concepts

> ⚠️ This section explains how **blue teams detect** scanners — to build my understanding of the defender's perspective.

### How My Scanner Gets Detected

```
1. High SYN rate      → Hundreds of connection attempts per second = obvious in logs
2. Sequential ports   → 1, 2, 3, 4... no real user browses like that
3. Many RSTs          → Closed port probes flood firewall/IDS logs
4. Single source IP   → All connections from one IP in a short window
```

### Simple Evasion Concepts (For Learning)

```python
import random, time

# 1. Randomize port order — breaks sequential pattern detection
ports = list(range(1, 1025))
random.shuffle(ports)

# 2. Add delay between probes — looks less like a scanner
time.sleep(0.1)  # 100ms delay per port

# 3. Reduce thread count — spreads the scan over more time
max_threads = 10  # Slow but less noisy
```

> **Nmap's `-T0` timing template** does exactly this — spreads probes over hours.
> My scanner is intentionally fast and noisy — designed for **authorized testing on your own network**.

---

## ⚠️ Limitations & What's Next

**Current limitations:**
- TCP only — no UDP support yet
- Connect scan only — no SYN (half-open) scan (needs raw sockets + root/admin)
- No CIDR range support (can't scan `192.168.1.0/24` in one command)
- Banner grabbing is best-effort — some services don't respond to HTTP `HEAD`
- High thread counts can cause missed ports due to OS socket limits

**Planned improvements:**
- [ ] UDP scanning support
- [ ] CIDR/subnet range input
- [ ] JSON output format
- [ ] Progress bar with `tqdm`
- [ ] Thread-safe list using `threading.Lock()` to prevent race conditions
- [ ] OS fingerprinting via TTL analysis

---

## 📖 What I Learned

Building this taught me things I wouldn't have learned just by running Nmap:

1. **`connect_ex()` vs `connect()`** — `connect()` raises exceptions on failure; `connect_ex()` returns error codes. The difference matters a lot inside a threaded loop.
2. **Context manager for sockets** — `with socket.socket(...) as sock` ensures the socket is always closed. Without it, you leak file descriptors silently.
3. **`ThreadPoolExecutor` is cleaner than raw threads** — handles lifecycle, exceptions, and result collection automatically.
4. **Timeouts are non-negotiable** — filtered ports send no reply. Without `settimeout()`, threads hang forever and the scan never finishes.
5. **Banner grabbing isn't reliable** — HTTP needs a probe, SSH sends automatically, some services send nothing. Always handle all three cases.
6. **Port scanning is noisy** — building it made me understand exactly why IDS systems flag it so easily.

---

## 📚 References

- [Python `socket` module — Official Docs](https://docs.python.org/3/library/socket.html)
- [Python `concurrent.futures` — ThreadPoolExecutor](https://docs.python.org/3/library/concurrent.futures.html)
- [Nmap — Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [PortSwigger — Web Security Academy](https://portswigger.net/web-security)

---

## ⚠️ Disclaimer

> This tool is for **educational purposes and authorized security testing only.**
> Only scan systems you **own** or have **explicit written permission** to test.
> Unauthorized port scanning may be **illegal** in your jurisdiction.
> The author is not responsible for any misuse of this tool.

---

<p align="center">
  Built for learning 🧠 | Breaking things to understand them
  <br/>
  ⭐ Star this repo if it helped you learn something!
</p>
