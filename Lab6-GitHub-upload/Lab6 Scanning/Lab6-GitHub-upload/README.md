# Vulnerability Analysis Lab — Scanning & File Analysis (Lab 6, Week 6–7)

**Name:** Muhammad Ammar Yaasir Bin Shamsul Kamar
**Class:** <!-- fill in your class/section -->
**Subject:** Vulnerability Analysis (IKB21004 & IKB21403)

**Tools used:** Kali Linux, Nmap 7.99, Python 3 `http.server`, Metasploit Framework v6.5.3, Wireshark, Nessus Essentials, Kali terminal (`base64`, `strings`), Firefox.

> All live scanning (Labs A and B) was done against my own machine (`localhost`) and `scanme.nmap.org`, which the Nmap project provides for scan testing. Lab C analyses capture and scan files provided for the lab.

## Contents

- [Lab A — Nmap](#lab-a--nmap)
- [Lab B — Metasploit port scanning](#lab-b--metasploit-port-scanning)
- [Lab C — File analysis](#lab-c--file-analysis-network_scannessus-packet1pcap-packet2pcap)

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

This part documents my analysis of two packet captures, an Nmap output, OS fingerprinting from TTL values, and a Nessus scan. The two captures and the Nessus scan all point at the same lab host (`192.168.232.139`, a Metasploitable 2 box), and the goal for each task was either to recover a hidden flag or to interpret a scanning result.

### Question 1 — Analyse `packet1.pcap` and find the flag

#### Method

The capture is only 41 packets and every single one is an ICMP echo (ping) between `172.24.20.31` and `171.64.20.62`. At first glance it just looks like a normal ping sweep, but ICMP is a classic place to smuggle data because the echo payload can be anything you want.

![ICMP overview in Wireshark](images/q1-icmp-overview.png)

All the normal pings are 98 bytes long and carry the usual Linux padding (`!"#$%&'()*+,-./01234567`). So I looked for the odd one out. **Frame 37** stands out immediately — it is only 70 bytes, has a different ICMP identifier (`id=0x0001` instead of `0x7a93`), and instead of the standard padding its 28-byte data field holds readable Base64.

![Frame 37 data field](images/q1-frame37-data.png)

Reading the Data field as text gives `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`, which is Base64 (it uses only the Base64 character set A–Z, a–z, 0–9, and its length is a multiple of 4). I decoded it in the terminal:

```bash
echo 'U1VDVEYyMDIze2FpX2lzX2Nvb2x9' | base64 -d
```

![Base64 decode to the flag](images/q1-flag-decode.png)

#### Answer

```
Flag: SUCTF2023{ai_is_cool}
```

The technique here is **data exfiltration hidden inside an ICMP payload** (ICMP tunnelling) — the attacker buries one crafted ping among normal ones so it blends into the traffic.

---

### Question 2 — Analyse `packet2.pcap` and find the flag

#### Method

This capture is bigger (794 packets). Most of it is 668 ICMP pings, but those are just noise to pad the capture out. Filtering with `tcp` shows what actually matters. There are a few short TCP "chats" on odd ports (4444, 8888, 9999…) that spell out dialogue from the movie *WarGames* — those are a distraction.

The real payload is an **FTP session**:

- Anonymous login with a blank password
- `RETR global_thermonuclear_war.gamerules.txt`

I followed the FTP-DATA stream (Follow → TCP Stream). The downloaded file contains a single line — a shortened link `https://tinyurl.com/yr5zprz4`. Opening it redirects to a Google Doc titled **"Club Tux"**.

![FTP data stream showing the TinyURL and the Club Tux doc](images/q2-ftp-clubtux.png)

The Google Doc displays the text in a Wingdings-style symbol font, but the underlying document is a list of `char()` codes:

```
char(69) char(88) char(77) char(65) char(67) char(72) char(73) char(78) char(65) char(65) char(86) char(65)
```

Converting those decimal values to ASCII (69=E, 88=X, 77=M …) spells it out.

#### Answer

```
Flag: EXMACHINAAVA   (i.e. "Ex Machina, Ava")
```

This ties back to the AI theme of Question 1. The chain was: **ICMP noise → FTP file → URL shortener → Google Doc → decode char() codes.**

> Note: depending on the required format, this may be submitted as `SUCTF2023{EXMACHINAAVA}` — confirm with the lecturer.

---

### Question 3 — Interpret an Nmap output

```
PORT     STATE SERVICE      VERSION
21/tcp   open  ftp          vsftpd 2.3.4
22/tcp   open  ssh          OpenSSH 5.3p1
80/tcp   open  http         Apache 2.2.8
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds Windows 7 Professional 7601 Service Pack 1
```

#### 1. What an attacker can do with each port

| Port | Service | What an attacker can do |
|------|---------|--------------------------|
| 21 | vsftpd 2.3.4 | Log in / pull files, and trigger the known backdoor |
| 22 | OpenSSH 5.3p1 | Brute-force credentials, enumerate valid usernames |
| 80 | Apache 2.2.8 | Map the web app, run directory & vuln scanners, look for web flaws |
| 139 | NetBIOS-ssn | Enumerate shares, users, null sessions (`enum4linux`) |
| 445 | microsoft-ds (Win7 SP1) | SMB attacks — the big one, remote code execution |

#### 2. Likely vulnerabilities based on version

- **vsftpd 2.3.4** → famous backdoor **CVE-2011-2523**. A username ending in `:)` opens a root shell on port 6200.
- **OpenSSH 5.3p1** → outdated; username enumeration (CVE-2018-15473), weak to brute force.
- **Apache 2.2.8** → end-of-life; Range-header DoS "Apache Killer" (CVE-2011-3192) and other 2.2.x issues.
- **NetBIOS 139** → information disclosure via SMB enumeration.
- **Windows 7 SP1 / SMB 445** → **MS17-010 "EternalBlue" (CVE-2017-0144)** — unauthenticated remote code execution as SYSTEM.

#### 3. Highest risk and why

**Port 445 (MS17-010 / EternalBlue)** is the highest risk. It needs no credentials, gives full SYSTEM-level access, is wormable (this is what WannaCry used to spread), and has a ready-made Metasploit module. The vsftpd 2.3.4 backdoor is a close second because it hands over a root shell just as easily.

#### 4. Attack path that can be built from this

1. Confirm the flaw: `nmap -p445 --script smb-vuln-ms17-010 <target>`
2. Exploit: `exploit/windows/smb/ms17_010_eternalblue` in Metasploit
3. Get a SYSTEM shell
4. Dump credentials (`hashdump` / mimikatz)
5. Pass-the-hash / pivot to other machines on the network

Alternative route: `exploit/unix/ftp/vsftpd_234_backdoor` → instant root shell.

#### 5. Remediation

- Patch **MS17-010**, or better, migrate off Windows 7 (end-of-life, no more security updates).
- **Disable SMBv1** and block ports 139/445 at the perimeter firewall.
- Upgrade **vsftpd, OpenSSH, and Apache** to current supported versions.
- **Disable anonymous FTP.**
- Enforce SSH key authentication and deploy `fail2ban` against brute force.

> Observation: a single host can't realistically run Linux services (21/22) *and* be Windows 7 (445) at the same time, so this is best treated as a sample/combined port list for the exercise.

---

### Question 4 — OS fingerprinting from TTL

Different operating systems set a different **default initial TTL**, so the TTL value in a ping reply is a quick way to guess the OS.

| Default TTL | Operating System |
|-------------|------------------|
| 64 | Linux / Unix |
| 128 | Windows |
| 255 | Network device (Cisco router / *nix appliance) |

![TTL 64 — Linux](images/q4-ttl64-linux.png)

![TTL 128 — Windows](images/q4-ttl128-windows.png)

![TTL 255 — network device](images/q4-ttl255-router.png)

The screenshots above show a reply with each TTL value. A TTL a little below one of these defaults (for example 63 or 127) means the packet passed through routers, because each hop subtracts 1. The OS is the nearest default above the observed value.

---

### Question 5 — Analyse the Nessus file (Ghostcat)

I imported `Network_Scan.nessus` into Nessus Essentials. The scan has one host, `192.168.232.139` (Ubuntu 8.04 / Metasploitable 2), with multiple critical and high findings. Auth shows **Fail** (unauthenticated scan), so these are all remote findings.

![Nessus host summary](images/q5-nessus-host.png)

![Critical/High vulnerabilities](images/q5-nessus-vulns.png)

The **Remediations** tab lists Ghostcat directly:

![Remediations tab](images/q5-remediations.png)

Opening the Ghostcat plugin (ID **134862**) gives the full detail — description, solution, CVE, VPR, and the proof that Nessus exploited it:

![Ghostcat plugin detail](images/q5-ghostcat-detail.png)

![Ghostcat output — port 8009 / ajp13](images/q5-ghostcat-output.png)

#### Answers

**1. Affected port number:** `8009` (shown in the Output panel as `8009 / tcp / ajp13`)

**2. Affected protocol:** **AJP13** — the Apache JServ Protocol connector, running over TCP.

**3. CVSS score:** **CVSS v3 base = 9.8 (Critical)**. Supporting values: CVSSv3 Impact Score 5.9, CVSS v2 base 7.5, VPR 9.6.

**4. Exploit available?** **Yes.** Nessus marks Exploit Code Maturity = **PoC** and actually exploited it during the scan (see the raw AJP request in the Output panel). Public exploits:
- Metasploit: `auxiliary/admin/http/tomcat_ghostcat`
- Exploit-DB: **48143** (`searchsploit ghostcat`)

**5. CVE:** **CVE-2020-1938** (primary), with related **CVE-2020-1745**.

#### Why it matters

Ghostcat is a file read / inclusion flaw in the AJP connector. A remote, unauthenticated attacker can read web application files (e.g. `WEB-INF/web.xml`), and if the server also allows file uploads, it escalates to **remote code execution** via a malicious JSP.

**Fix:** upgrade Tomcat to 7.0.100 / 8.5.51 / 9.0.31 or later, and if the AJP connector isn't needed, disable it or bind it to localhost and require a `secret`.

---

### Summary of flags

| Task | Flag |
|------|------|
| packet1.pcap | `SUCTF2023{ai_is_cool}` |
| packet2.pcap | `EXMACHINAAVA` |
