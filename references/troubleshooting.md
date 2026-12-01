# Troubleshooting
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

### Voice not working
1. Check `stt.enabled: true` in config.yaml
2. Verify provider: `python -c "import pm; pm.sync_venv(['stt-whisper'], explicit=True)"` or set API key
3. In gateway: `/restart`. In CLI: exit and relaunch.

### Tool not available
1. `hermes tools` — check if toolset is enabled for your platform
2. Some tools need env vars (check `.env`)
3. `/reset` after enabling tools

### Model/provider issues
1. `hermes doctor` — check config and dependencies
2. `hermes auth` — re-authenticate OAuth providers (or `hermes auth add <provider>`)
3. Check `.env` has the right API key
4. **GitHub Copilot** (`copilot` / `copilot-acp`) lives in the `github-copilot` labs plugin (`hermes plugins install github-copilot`); sign in with `hermes auth add copilot` — `gh` CLI logins are not read.

### Changes not taking effect
- **Tools/skills:** `/reset` starts a new session with updated toolset
- **Config changes:** In gateway: `/restart`. In CLI: exit and relaunch.
- **Code changes:** Restart the CLI or gateway process

### web_extract shows a stale page (result caching)
`web_search`/`web_extract` cache results for 20 minutes (PR #94618) — a
repeat fetch of the same URL within the TTL is served from cache, which
can look like "my website changes aren't showing up."

Automatic carveouts (always fetched live, never cached):
- localhost / 127.0.0.1 / `*.local` / `*.localhost` / single-label LAN
  hostnames / private + link-local IP ranges (dev servers, hot-reload
  builds, chat-GUI artifact previews)
- URLs matched by `security.website_blocklist`
- failed responses and keyless-rescue-served responses

Developing a site tested over the PUBLIC internet (Vercel/Netlify
preview, ngrok/cloudflared tunnel, staging domain)? Public DNS isn't
auto-carved-out — list the host in config.yaml:

```yaml
web:
  cache_exempt_hosts:      # always fetched live; effective immediately
    - mysite.vercel.app
    - "*.ngrok-free.app"
    - mysite.dev           # suffix match: also covers preview.mysite.dev
```

Blunt instruments: `web.cache_ttl_minutes: 1` (min) or
`web.cache_enabled: false` disables both caches entirely.

### Skills not showing
1. `hermes skills list` — verify installed
2. `hermes skills config` — check platform enablement
3. Load explicitly: `hermes -s name` (or the skill's own `/<name>` slash command)

### Gateway issues
Check logs first: `read_file` the last page of `~/.hermes/logs/gateway.log` (offset from `total_lines`), or `search_files` it for `[Ff]ailed to send|[Ee]rror` (matches come back oldest first, 50 at a time: for the newest, repeat with `offset` 50, 100, … until a call returns fewer than 50).

Common gateway problems:
- **Gateway dies on SSH logout**: Enable linger: `sudo loginctl enable-linger $USER`
- **Gateway dies on WSL2 close**: WSL2 requires `systemd=true` in `/etc/wsl.conf` for systemd services to work. Without it, gateway falls back to `nohup` (dies when session closes).
- **Gateway crash loop**: Reset the failed state: `systemctl --user reset-failed hermes-gateway`

### Platform-specific issues
- **Discord bot silent**: Must enable **Message Content Intent** in Bot → Privileged Gateway Intents.
- **Slack bot only works in DMs**: Must subscribe to `message.channels` event. Without it, the bot ignores public channels.
- **Windows-specific issues** (`Alt+Enter` newline, WinError 10106, UTF-8 BOM config, line endings): see `references/windows-quirks.md`.

### Auxiliary models not working
If `auxiliary` tasks (vision, compression, session_search) fail silently, the `auto` provider can't find a backend. Either set `OPENROUTER_API_KEY` or `GOOGLE_API_KEY`, or explicitly configure each auxiliary task's provider:
```bash
hermes config set auxiliary.vision.provider <your_provider>
hermes config set auxiliary.vision.model <model_name>
```

### "Reset permissions" / auto-approving everything
See `references/security-privacy.md` — wipe the "Always allow" stores, don't touch yolo mode.

