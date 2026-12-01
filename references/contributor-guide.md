# Contributor Quick Reference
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

For occasional contributors and PR authors. Full developer docs: https://hermes-agent.nousresearch.com/docs/developer-guide/

### Project Layout

```
hermes-agent/
├── run_agent.py          # AIAgent — core conversation loop
├── model_tools.py        # Tool discovery and dispatch
├── toolsets.py           # Toolset definitions
├── cli.py                # Interactive CLI (HermesCLI)
├── persistence/          # Session storage contracts; persistence/sqlite/ is the SQLite store
├── persistence_assembly.py # open_persistence(): opens a profile's store
├── agent/                # Prompt builder, context compression, memory, model routing, credential pooling, skill dispatch
├── hermes_cli/           # CLI subcommands, config, setup, commands
│   ├── commands.py       # Slash command registry (CommandDef)
│   ├── config.py         # DEFAULT_CONFIG, env var definitions
│   └── main.py           # CLI entry point and argparse
├── tools/                # One file per tool
│   └── registry.py       # Central tool registry
├── gateway/              # Messaging gateway
│   └── platforms/        # Platform adapters (telegram, discord, etc.)
├── cron/                 # Job scheduler
├── tests/                # Extensive pytest suite (run via scripts/run_tests.sh)
└── website/              # Docusaurus docs site
```

Config: `~/.hermes/config.yaml` (settings), `~/.hermes/.env` (API keys) — both under `$HERMES_HOME` when it is set.

### Adding a Tool

Three edits. Discovery imports the modules listed in
`tools/registry.py::_TOOL_MODULES`, and a tool is only *exposed* to an agent
once its name appears in a toolset.

**1. Create `tools/your_tool.py`:**
```python
import json, os
from tools.registry import registry

def check_requirements() -> bool:
    return bool(os.getenv("EXAMPLE_API_KEY"))

def example_tool(param: str, task_id: str = None) -> str:
    return json.dumps({"success": True, "data": "..."})

registry.register(
    name="example_tool",
    toolset="example",
    schema={"name": "example_tool", "description": "...", "parameters": {...}},
    handler=lambda args, **kw: example_tool(
        param=args.get("param", ""), task_id=kw.get("task_id")),
    check_fn=check_requirements,
    requires_env=["EXAMPLE_API_KEY"],
)
```

**2. Add `"tools.your_tool"` to `_TOOL_MODULES` in `tools/registry.py`.**
`just check` fails when a tool file is missing from it.

**3. Wire it into a toolset in `toolsets.py`** — add the name to
`_HERMES_CORE_TOOLS` (every platform) or to a specific toolset.

All handlers must return JSON strings. Use `get_hermes_home()` for paths,
never hardcode `~/.hermes`. For custom/local-only tools, write a plugin in
`~/.hermes/plugins/` instead of editing core — see the developer docs.

### Adding a Slash Command

1. Add `CommandDef` to `COMMAND_REGISTRY` in `hermes_cli/commands.py`
2. Add handler in `cli.py` → `process_command()`
3. (Optional) Add gateway handler in `gateway/run.py`

All consumers (help text, autocomplete, Telegram menu, Slack mapping) derive from the central registry automatically.

### Agent Loop (High Level)

```
run_conversation():
  1. Build system prompt
  2. Loop while iterations < max:
     a. Call LLM (OpenAI-format messages + tool schemas)
     b. If tool_calls → dispatch each via handle_function_call() → append results → continue
     c. If text response → return
  3. Context compression triggers automatically near token limit
```

### Testing

Use `scripts/run_tests.sh` for CI parity. It clears credentials, sets
`TZ=UTC`, and runs each test file in a separate subprocess through
`scripts/run_tests_parallel.py` on every platform. It does not use xdist.

```bash
scripts/run_tests.sh                          # full suite
scripts/run_tests.sh tests/tools/             # one directory
scripts/run_tests.sh tests/tools/test_x.py    # one file
scripts/run_tests.sh -v --tb=long             # pass-through pytest flags
```

- Tests auto-redirect `HERMES_HOME` to temp dirs — never touch real `~/.hermes/`.
- Prepare Python through the PM developer workflow before building a test environment.
- Run `python -m pm.build_env --source . --out .venv --group dev --group test`.
  The output must not exist. Stop its processes and intentionally remove only
  that disposable environment before regeneration.
- The runner probes repository `.venv`, `venv`, and the standard source-install
  venv before falling back to `HERMES_PYTHON`. Each candidate must contain pytest.
- **Windows:** run the same wrapper through Git Bash. See `references/windows-quirks.md`.
- After editing `pyproject.toml`, run `hermes pm lock`, re-source `./activate`, and
  commit `pyproject.toml` with `uv.lock`.
  Do not mutate Hermes environments with raw pip or uv commands.

Host-specific tests run on the real host. Use one `@pytest.mark.platforms(...)`
marker per test, such as `@pytest.mark.platforms("windows", arch="arm64")`.
Do not fake the host by patching `sys.platform` or platform probes.

### System prompt's execution-environment block

Factual host/backend guidance (OS, `$HOME`, cwd, terminal backend, shell)
is emitted by `agent/prompt_builder.py::build_environment_hints()`. The key
invariant for prompt authors: with a **remote** terminal backend
(`docker, modal, daytona, ssh, managed_modal`, plus plugin backends declaring `is_remote`), host info is
suppressed and *every* file tool runs inside the backend container — the
prompt must never describe the host the agent can't touch.

### Commit Conventions

```
type: concise subject line

Optional body.
```

Types: `fix:`, `feat:`, `refactor:`, `docs:`, `chore:`

### Key Rules

- **Never break prompt caching** — don't change context, tools, or system prompt mid-conversation
- **Message role alternation** — never two assistant or two user messages in a row
- Use `get_hermes_home()` from `hermes_constants` for all paths (profile-safe)
- Config values go in `config.yaml`, secrets go in `.env`
- New tools need a `check_fn` so they only appear when requirements are met
