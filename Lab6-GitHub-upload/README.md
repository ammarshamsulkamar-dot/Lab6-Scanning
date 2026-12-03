# Lab 6 — Scanning

**Name:** Muhammad Ammar Yaasir Bin Shamsul Kamar
**Class:** <!-- fill in your class/section -->
**Subject:** Vulnerability Analysis (IKB21403)

**Tools used:** Kali Linux, Nmap 7.99, Python 3 `http.server`, Metasploit Framework v6.5.3, Wireshark, Nessus Essentials.

> All scanning was done against my own machine (`localhost`) and `scanme.nmap.org`, which the Nmap project provides for scan testing.

---

## Lab A — Nmap

### Steps 1–7: Set up a test web server

```bash
sudo apt update
mkdir lab && cd lab
mkdir http-server && cd http-server
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
python3 -m http.server 8000
```

The server started with `Serving HTTP on 0.0.0.0 port 8000`.

![Setup and HTTP server](images/labA-setup.png)

### Step 8: Basic scan — `nmap -p 8000 localhost`

![nmap -p 8000 localhost](images/labA-basic-scan.png)

**Output:** `8000/tcp open http-alt`. The host is up (0.000065s latency) and the scan took 0.09 seconds.

**Interpretation:** Nmap confirms port 8000 is open. The service name `http-alt` is only a guess based on the port number in Nmap's services list. Nmap has not checked what software is actually running.

### Step 9: Scanning with different features

![-sV, -v and -sT scans, with the server log on the left](images/labA-features.png)

| Command | Result | What is different |
|---|---|---|
| `nmap -p 8000 localhost` | 8000 open, `http-alt` | Baseline: the service name is guessed from the port number |
| `nmap -sV -p 8000 localhost` | 8000 open, `http`, **SimpleHTTPServer 0.6 (Python 3.14.7)** | Version detection sends probes to the service and identifies the real software and version. It is slower (6.38s) |
| `nmap -v -p 8000 localhost` | 8000 open, `http-alt` | Same result, but verbose output shows the scan type (**SYN Stealth Scan**), "Discovered open port 8000/tcp", and raw packet counts (1 sent / 2 received) |
| `sudo nmap -sT -p 8000 localhost` | 8000 open, `http-alt` | TCP connect scan: completes the full 3-way handshake, with no raw packets |

**Is there a difference with the output?** Yes. All four scans found port 8000 open, but they differ in:

1. **Amount of information:** `-sV` gave the actual service and version (SimpleHTTPServer 0.6 on Python 3.14.7). The other scans only guessed `http-alt`. `-v` added detail about how the scan ran.
2. **Scan technique and stealth:** the `-v` output shows Nmap's default here is a **SYN (half-open) scan**. It sends SYN, receives SYN-ACK, and never completes the handshake. `-sT` completes the full handshake, so the target's application is more likely to log the connection.
3. **Noise:** `-sV` was the noisiest. The Python server logged every probe Nmap sent (`GET /`, `POST /sdk`, `GET /nmaplowercheck…`, `GET /evox/about`, `GET /HNAP1`). This shows that version detection is easy for a defender to spot in web server logs. The `ConnectionResetError` in the server log is caused by Nmap resetting a probe connection. It is harmless, and the server kept running.

> Note: `nmap -v` ran a SYN scan even without `sudo`. On Kali, the nmap binary has raw-socket capabilities, so the SYN scan is the default.

### Step 12: Scanning another site — `scanme.nmap.org`

![Scans against scanme.nmap.org](images/labA-scanme.png)

| Command | Purpose |
|---|---|
| `nmap --top-ports 100 scanme.nmap.org` | Scan the 100 most common ports |
| `nmap -p 1-100 scanme.nmap.org` | Scan ports 1–100 |
| `nmap -p 1-1000 scanme.nmap.org` | Scan ports 1–1000 |

**Result for ports 1–100 (target 45.33.32.156):**

| Port | State | Service |
|---|---|---|
| 22/tcp | **open** | ssh |
| 80/tcp | **open** | http |
| 6, 21, 23, 53, 62, 76, 90/tcp | closed | — |
| 91 other ports | filtered | — |

**Interpretation:**
- **Open** (22, 80): a service is listening. SSH and a web server are the only exposed services in this range.
- **Closed:** the host replied with RST. It is reachable, but nothing is listening on that port.
- **Filtered:** no reply at all. A firewall is most likely dropping the probes, so Nmap cannot tell whether the port is open or closed.
- The 1–1000 scan took longer because it checks 10 times as many ports. <!-- add what it found -->

### Other features tested (`nmap --help`)

<!-- add a screenshot + one line each for anything extra you ran, e.g. -A, -O, -F, -T4 -->

---

## Lab B — Metasploit port scanning

### Steps

```
sudo msfconsole
search portscan
use auxiliary/scanner/portscan/syn
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
set INTERFACE lo
run
```

![msfconsole](images/labB-msfconsole.png)
![SYN module options](images/labB-syn-options.png)

### Result 1: SYN scan against localhost

![SYN scan localhost — no result](images/labB-syn-localhost.png)

The module finished (`Scanned 1 of 1 hosts (100% complete)`) but reported **no open ports**. A `PCAPRUB::Pcap` warning also appeared.

**Why:** I confirmed the web server was still running with `curl localhost:8000`, which returned the Welcome page. The empty result is therefore a limitation of the module, not a closed port. Metasploit's SYN scanner crafts raw packets and uses pcap to capture the SYN-ACK replies, and that capture does not work reliably on the loopback interface (`lo`).

### Result 2: TCP connect scan against localhost

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
run
```

![TCP scan localhost](images/labB-tcp-localhost.png)

**Output:** `127.0.0.1:8000 - TCP OPEN`

### Result 3: SYN scan against scanme.nmap.org

To test the SYN module through a real network interface, I scanned the same target and port range used in Lab A:

```
use auxiliary/scanner/portscan/syn
set RHOSTS 45.33.32.156
set PORTS 1-100
set THREADS 20
unset INTERFACE
run
```

![SYN scan scanme](images/labB-syn-scanme.png)

**Output:** `TCP OPEN 45.33.32.156:22` and `TCP OPEN 45.33.32.156:80`

### What is the result? Is it the same as Nmap?

**Yes, the open ports match Nmap for both targets:**

| Target | Nmap | Metasploit |
|---|---|---|
| localhost, port 8000 | open | open (TCP connect module) |
| scanme.nmap.org, ports 1–100 | 22, 80 open | 22, 80 open (SYN module) |

The **technique is the same**. Nmap's default SYN Stealth Scan and Metasploit's `portscan/syn` both send a SYN and mark the port open when a SYN-ACK comes back.

**Differences:**
- **Output detail:** Metasploit only lists open ports. Nmap also reports closed (7) and filtered (91) ports, and names each service.
- **No version detection:** Metasploit's port scanner has nothing equivalent to `nmap -sV`.
- **Loopback handling:** Nmap's SYN scan worked on localhost, but Metasploit's SYN module did not. Its TCP connect module was needed there.
- **Use case:** Nmap is the better reconnaissance tool. Scanning inside Metasploit is useful because results can feed straight into exploitation modules in the same framework.

---

## Lab C — File analysis (Network_Scan.nessus, packet1.pcap, packet2.pcap)

See [vuln-analysis-report/README.md](vuln-analysis-report/README.md).
