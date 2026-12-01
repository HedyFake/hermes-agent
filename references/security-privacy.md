# Security & Privacy Toggles
# BlackArch & Kali Linux — Referensi Tools & Cara Pakai

> Referensi terorganisir untuk BlackArch Linux (2800+ tools) dan Kali Linux.
> Dipakai untuk **lab sendiri / pentest yang berizin**. Jalankan tools ini hanya
> pada sistem yang kamu miliki atau punya izin tertulis untuk diuji.

---

## Daftar Isi
1. eksekusi
2.[Cara Menjalankan Tools per Kategori (perintah dasar)](#2-cara-menjalankan-tools)
3. [Kategori Tools](#3-kategori-tools)
   - Information Gathering (Pengumpulan Info)
   - Vulnerability Analysis
   - Web Application Analysis
   - Database Assessment
   - Password Attacks
   - Wireless Attacks
   - Reverse Engineering
   - Exploitation
   - Sniffing & Spoofing
   - Post Exploitation
   - Forensics
   - Reporting
   - Social Engineering
   - Crypto / Steganografi
   - Mobile / Android
4. [Cara Cari Tool Sendiri di 2800+ List](#4-cara-mencari-tool-sendiri)
5. [Catatan Legal](#5-catatan-legal)

---



## 1








































> **Grup BlackArch** (dipakai di `pacman -Sg blackarch-<grup>`):
> `blackarch-scanner`, `blackarch-webapp`, `blackarch-cracker`,
> `blackarch-wireless`, `blackarch-exploitation`, `blackarch-forensic`,
> `blackarch-recon`, `blackarch-sniffer`, `blackarch-spoof`,
> `blackarch-social`, `blackarch-crypto`, `blackarch-reversing`,
> `blackarch-fuzzer`, `blackarch-dos`, `blackarch-mobile`, dll.

---

## 2. Cara Menjalankan Tools

Pola umum di terminal:
```bash
<nama-tool> [opsi] <target>
<nama-tool> -h          # hampir semua tool punya bantuan
<nama-tool> --help
man <nama-tool>         # manual lengkap bila tersedia
```

Contoh cepat:
```bash
nmap -sV 192.168.1.10           # scan port + versi service
nikto -h http://target.lab      # scan web server
hydra -l admin -P wordlist.txt ssh://192.168.1.10
```

---

## 3. Kategori Tools

> Tiap kategori berisi tool paling umum dari daftar BlackArch beserta contoh pemakaian.
> Daftar penuh ada di bagian 4.

### 🔍 Information Gathering (Recon)
Mengumpulkan data target: domain, subdomain, IP, email, metadata.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `nmap` | Port/service/OS scanning | `nmap -sC -sV target` |
| `amass` | Enumerasi subdomain | `amass enum -d target.com` |
| `subfinder` | Cari subdomain cepat | `subfinder -d target.com` |
| `theharvester` | Kumpul email/host dari sumber publik | `theHarvester -d target.com -b all` |
| `dnsrecon` | Enumerasi DNS | `dnsrecon -d target.com` |
| `dmitry` | Info gathering all-in-one | `dmitry -winse target.com` |
| `maltego` | Visual link analysis (GUI) | buka via menu |
| `spiderfoot` | OSINT otomatis | `spiderfoot -l 127.0.0.1:5001` |
| `recon-ng` | Framework recon modular | `recon-ng` |
| `assetfinder` | Cari domain/subdomain terkait | `assetfinder target.com` |

### 🛡️ Vulnerability Analysis
Mendeteksi celah keamanan pada sistem/service.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `nuclei` | Scanner berbasis template | `nuclei -u https://target` |
| `openvas` / `gvm` | Vuln scanner enterprise | via web UI |
| `nikto` | Scanner web server | `nikto -h http://target` |
| `legion` | Framework recon+vuln (GUI) | buka via menu |
| `sfuzz` | Simple fuzzer | `sfuzz -S host -p 80 ...` |
| `bed` | Fuzz protokol (FTP/HTTP/SMTP) | `bed -s HTTP -t target` |
| `lynis` | Audit hardening sistem | `lynis audit system` |

### 🌐 Web Application Analysis
Uji keamanan aplikasi web (SQLi, XSS, dll).

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `sqlmap` | Deteksi & eksploit SQL injection | `sqlmap -u "http://t/?id=1" --batch` |
| `burpsuite` | Proxy intercept (GUI) | buka via menu |
| `wpscan` | Scanner WordPress | `wpscan --url http://target` |
| `nikto` | Scan konfigurasi web | `nikto -h http://target` |
| `ffuf` | Fuzz direktori/parameter | `ffuf -u http://t/FUZZ -w list.txt` |
| `dirb` / `gobuster` | Brute direktori | `gobuster dir -u http://t -w list.txt` |
| `wapiti` | Scanner vuln web | `wapiti -u http://target` |
| `whatweb` | Fingerprint teknologi web | `whatweb target.com` |
| `zaproxy` (OWASP ZAP) | Scanner web (GUI/CLI) | `zaproxy` |
| `dalfox` | Scanner XSS | `dalfox url http://t/?q=1` |

### 🗄️ Database Assessment
Uji keamanan database.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `sqlmap` | SQLi otomatis | `sqlmap -u URL --dbs` |
| `sqlninja` | Eksploit MS-SQL | `sqlninja -m test` |
| `oscanner` | Audit Oracle | `oscanner -s target` |
| `bbqsql` | Blind SQLi framework | `bbqsql` |
| `jsql-injection` | SQLi GUI | buka via menu |

### 🔑 Password Attacks
Crack hash & brute-force kredensial.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `hashcat` | Crack hash pakai GPU | `hashcat -m 0 hash.txt wordlist.txt` |
| `john` (John the Ripper) | Crack hash CPU | `john --wordlist=rockyou.txt hash.txt` |
| `hydra` | Brute login online | `hydra -l user -P list ssh://target` |
| `medusa` | Brute login paralel | `medusa -h target -u user -P list -M ssh` |
| `crunch` | Generator wordlist | `crunch 6 8 -o list.txt` |
| `cewl` | Wordlist dari website | `cewl http://target -w list.txt` |
| `cupp` | Wordlist dari profil target | `cupp -i` |
| `crackmapexec` / `netexec` | Pentest jaringan AD/SMB | `nxc smb target -u u -p p` |

### 📡 Wireless Attacks
Audit Wi-Fi & perangkat nirkabel.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `aircrack-ng` | Suite audit Wi-Fi | `aircrack-ng capture.cap` |
| `airodump-ng` | Capture paket Wi-Fi | `airodump-ng wlan0mon` |
| `wifite` | Otomatisasi serangan Wi-Fi | `wifite` |
| `fern-wifi-cracker` | GUI cracking Wi-Fi | buka via menu |
| `kismet` | Detektor/sniffer wireless | `kismet` |
| `reaver` | Serangan WPS | `reaver -i wlan0mon -b BSSID` |
| `bettercap` | MITM + Wi-Fi/BLE | `bettercap -iface wlan0` |

### 🔧 Reverse Engineering
Analisis & bongkar binary/aplikasi.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `ghidra` | RE suite NSA (GUI) | buka via menu |
| `radare2` / `rizin` | Disassembler/debugger CLI | `r2 binary` |
| `gdb` | Debugger | `gdb ./binary` |
| `ollydbg` | Debugger Windows | via menu |
| `android-apktool` | Bongkar APK | `apktool d app.apk` |
| `jd-gui` | Decompile Java | buka via menu |
| `flasm` | Disassemble Flash/SWF | `flasm file.swf` |
| `binwalk` | Analisis firmware | `binwalk -e firmware.bin` |

### 💥 Exploitation
Eksploitasi celah & buat payload.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `metasploit` | Framework eksploitasi | `msfconsole` |
| `searchsploit` | Cari exploit lokal (Exploit-DB) | `searchsploit apache 2.4` |
| `exploitdb` | Database exploit | `searchsploit -m <id>` |
| `armitage` | GUI Metasploit | `armitage` |
| `beef` (BeEF XSS) | Framework browser exploit | `beef-xss` |
| `sliver` / `empire` | C2 framework | `sliver-server` |
| `msfvenom` | Generator payload | `msfvenom -p ... -f exe > p.exe` |

### 🕵️ Sniffing & Spoofing
Intersepsi & manipulasi trafik jaringan.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `wireshark` | Analisis paket (GUI) | buka via menu |
| `tcpdump` | Capture paket CLI | `tcpdump -i eth0` |
| `ettercap` | MITM | `ettercap -T -i eth0` |
| `bettercap` | MITM modern | `bettercap -iface eth0` |
| `responder` | Poisoning LLMNR/NBT-NS | `responder -I eth0` |
| `macchanger` | Ganti MAC address | `macchanger -r eth0` |
| `mitm6` | Serangan IPv6/DNS | `mitm6 -d target.local` |

### 🚪 Post Exploitation
Pertahankan akses & privilege escalation.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `mimikatz` | Dump kredensial Windows | via sesi |
| `powersploit` | Modul PowerShell offensive | import modul |
| `empire` | C2 post-exploit | `powershell-empire` |
| `linux-exploit-suggester` | Saran privesc Linux | `les.sh` |
| `windows-exploit-suggester` | Saran privesc Windows | `wes.py` |
| `peass` (linpeas/winpeas) | Audit privesc otomatis | `./linpeas.sh` |
| `evil-winrm` | Shell WinRM | `evil-winrm -i IP -u u -p p` |

### 🔬 Forensics
Pemulihan & analisis bukti digital.

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `autopsy` | Platform forensik (GUI) | `autopsy` |
| `volatility` | Analisis memori RAM | `vol.py -f dump.mem ...` |
| `binwalk` | Analisis/ekstrak firmware | `binwalk -e file.bin` |
| `foremost` | Recovery file (carving) | `foremost -i image.dd` |
| `hashdeep` | Hashing & verifikasi | `hashdeep -r folder/` |
| `dc3dd` / `dcfldd` | Imaging disk | `dc3dd if=/dev/sdb of=img.dd` |
| `galleta` | Analisis cookie IE | `galleta cookie.txt` |

### 📊 Reporting
Dokumentasi & laporan hasil pentest.

| Tool | Fungsi |
|------|--------|
| `dradis` | Platform kolaborasi laporan |
| `faradaysec` | IDE pentest + laporan |
| `pipal` | Analisis statistik password |
| `magictree` | Manajemen data pentest |
| `metagoofil` | Ekstrak metadata dokumen |

### 🎭 Social Engineering
Simulasi phishing & manipulasi (untuk pelatihan berizin).

| Tool | Fungsi | Contoh |
|------|--------|--------|
| `set` (SET) | Social-Engineer Toolkit | `setoolkit` |
| `gophish` | Platform simulasi phishing | `gophish` |
| `ghost-phisher` | Phishing + fake AP (GUI) | via menu |
| `zphisher` / `blackeye` | Template halaman phishing | `bash zphisher.sh` |
| `evilginx` | Proxy phishing (MITM) | `evilginx` |
| `king-phisher` | Kampanye phishing | via menu |

### 🔐 Crypto / Steganografi
| Tool | Fungsi | Contoh |
|------|--------|--------|
| `steghide` | Sembunyi data di gambar | `steghide embed -cf img.jpg -ef data.txt` |
| `stegseek` | Crack steghide cepat | `stegseek img.jpg list.txt` |
| `zsteg` | Deteksi stego di PNG/BMP | `zsteg img.png` |
| `openstego` | Steganografi (GUI) | via menu |
| `hashid` / `hash-identifier` | Identifikasi jenis hash | `hashid <hash>` |
| `rsactftool` | Serangan RSA (CTF) | `rsatool ...` |

### 📱 Mobile / Android
| Tool | Fungsi | Contoh |
|------|--------|--------|
| `mobsf` | Analisis keamanan mobile | `mobsf` |
| `android-apktool` | Bongkar/rebuild APK | `apktool d app.apk` |
| `apkleaks` | Cari secret di APK | `apkleaks -f app.apk` |
| `drozer` | Framework pentest Android | `drozer console connect` |
| `objection` | Runtime mobile exploration | `objection -g pkg explore` |
| `dex2jar` | Konversi DEX ke JAR | `d2j-dex2jar app.apk` |

---

## 4. Cara Mencari Tool Sendiri

Daftar lengkap BlackArch ada **2868 tool** — terlalu banyak untuk dihafal. Cara cepat cari:

```bash
# Cari tool di repo
sudo pacman -Ss <kata-kunci>          # contoh: pacman -Ss dns

# Lihat semua tool dalam grup
sudo pacman -Sg blackarch-<grup>

# Info detail satu tool
pacman -Si <nama-tool>

# Setelah terinstall, lihat bantuan
<nama-tool> -h
```

Atau cek situs resmi: daftar lengkap + link ada di
`blackarch.org/tools.html` dan `tools.kali.org`.

---

## 5. Catatan Legal

- Tools ini **dual-use**: alat yang sama dipakai defender maupun attacker.
- Gunakan **hanya** pada sistem milik sendiri, lab terisolasi (VM), atau target
  dengan **izin tertulis** (scope/rules of engagement).
- Menyerang sistem tanpa izin = pidana (di Indonesia: UU ITE Pasal 30–33).
- Untuk belajar aman: pakai lab seperti **DVWA, Metasploitable, HackTheBox,
  TryHackMe, VulnHub** — sudah legal untuk diserang.

---

*Disusun dari daftar resmi BlackArch Linux (2868 tools) & kategorisasi Kali Linux.*

Common "why is Hermes doing X to my output / tool calls / commands?" toggles — and the exact commands to change them. Most of these need a fresh session (`/reset` in chat, or start a new `hermes` invocation) because they're read once at startup.

### Secret redaction in tool output

Secret redaction is **on by default** — tool output (terminal stdout, `read_file`, web content, subagent summaries, etc.) is scanned for strings that look like API keys, tokens, and secrets before it enters the conversation context and logs. Leave it enabled for normal use:

```bash
hermes config set security.redact_secrets true       # keep enabled globally
```

**Restart required.** `security.redact_secrets` is snapshotted at import time — toggling it mid-session (e.g. via `export HERMES_REDACT_SECRETS=false` from a tool call) will NOT take effect for the running process. Tell the user to change it in config from a terminal, then start a new session. This is deliberate — it prevents an LLM from flipping the toggle on itself mid-task.

Disable only when you deliberately need raw credential-like strings for debugging or redactor development:
```bash
hermes config set security.redact_secrets false
```

### PII redaction in gateway messages

Separate from secret redaction. When enabled, the gateway hashes user IDs and strips phone numbers from the session context before it reaches the model:

```bash
hermes config set privacy.redact_pii true    # enable
hermes config set privacy.redact_pii false   # disable (default)
```

### Command approval prompts

By default (`approvals.mode: smart`), Hermes asks an auxiliary LLM to assess shell commands flagged as destructive (`rm -rf`, `git reset --hard`, etc.). The modes are:

- `smart` — auto-approve a low-risk command once, deny high-risk commands, and prompt when uncertain (default)
- `manual` — always prompt
- `off` — skip all approval prompts (equivalent to `--yolo`)

```bash
hermes config set approvals.mode smart       # recommended middle ground
hermes config set approvals.mode off         # bypass everything (not recommended)
```

Per-invocation bypass without changing config:
- `hermes --yolo …`
- `export HERMES_YOLO_MODE=1`

Note: YOLO / `approvals.mode: off` does NOT turn off secret redaction. They are independent.

### "Reset permissions" / "make Hermes ask again"

The user usually means: wipe the accumulated "Always allow" state — NOT yolo
mode, and NOT a per-edit diff prompt (which doesn't exist; file writes never
go through the approval prompt, only shell commands do). Two stores hold it:

1. Shell-command allowlist: `hermes config set command_allowlist '[]'`
2. Shell-hook consent (only if present): `rm -f ~/.hermes/shell-hooks-allowlist.json`

Then sanity-check `hermes config get approvals.mode` (should not be `off`)
and confirm `--yolo` isn't baked into their launch alias or systemd unit.

### Shell hooks allowlist

Some shell-hook integrations require explicit allowlisting before they fire. Managed via `~/.hermes/shell-hooks-allowlist.json` — prompted interactively the first time a hook wants to run.

### Disabling the web/browser/image-gen tools

To keep the model away from network or media tools entirely, open `hermes tools` and toggle per-platform. Takes effect on next session (`/reset`). See `references/configuration.md` for the toolset list.

