# Native MCP Client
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

Hermes Agent has a built-in MCP client that connects to MCP servers at startup, discovers their tools, and makes them available as first-class tools the agent can call directly. No bridge CLI needed -- tools from MCP servers appear alongside built-in tools like `terminal`, `read_file`, etc.

## When to Use

Use this whenever you want to:
- Connect to MCP servers and use their tools from within Hermes Agent
- Add external capabilities (filesystem access, GitHub, databases, APIs) via MCP
- Run local stdio-based MCP servers (npx, uvx, or any command)
- Connect to remote HTTP/StreamableHTTP MCP servers
- Have MCP tools auto-discovered and available in every conversation

For ad-hoc, one-off MCP tool calls from the terminal without configuring anything, see the `mcporter` skill instead.

## Prerequisites

- **MCP Python dependencies** — included in the standard PM install through the `all` extra. Use PM to add the `mcp` extra.
- **Node.js** -- required for `npx`-based MCP servers (most community servers)
- **uv** -- required for `uvx`-based MCP servers (Python-based servers)

Install the MCP SDK:

```bash
python -c "import pm; pm.sync_venv(['mcp'], explicit=True)"
```

## Quick Start

Add MCP servers to `~/.hermes/config.yaml` under the `mcp_servers` key:

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]
```

Restart Hermes Agent. On startup it will:
1. Connect to the server
2. Discover available tools
3. Register them with the prefix `mcp_time_*`
4. Inject them into all platform toolsets

You can then use the tools naturally -- just ask the agent to get the current time.

## Configuration Reference

Each entry under `mcp_servers` is a server name mapped to its config. There are two transport types: **stdio** (command-based) and **HTTP** (url-based).

### Stdio Transport (command + args)

```yaml
mcp_servers:
  server_name:
    command: "npx"             # (required) executable to run
    args: ["-y", "pkg-name"]   # (optional) command arguments, default: []
    env:                       # (optional) environment variables for the subprocess
      SOME_API_KEY: "value"
    timeout: 120               # (optional) per-tool-call timeout in seconds, default: 120
    connect_timeout: 60        # (optional) initial connection timeout in seconds, default: 60
```

### HTTP Transport (url)

```yaml
mcp_servers:
  server_name:
    url: "https://my-server.example.com/mcp"   # (required) server URL
    headers:                                     # (optional) HTTP headers
      Authorization: "Bearer sk-..."
    timeout: 180               # (optional) per-tool-call timeout in seconds, default: 120
    connect_timeout: 60        # (optional) initial connection timeout in seconds, default: 60
```

### All Config Options

| Option            | Type   | Default | Description                                       |
|-------------------|--------|---------|---------------------------------------------------|
| `command`         | string | --      | Executable to run (stdio transport, required)     |
| `args`            | list   | `[]`    | Arguments passed to the command                   |
| `env`             | dict   | `{}`    | Extra environment variables for the subprocess    |
| `url`             | string | --      | Server URL (HTTP transport, required)             |
| `headers`         | dict   | `{}`    | HTTP headers sent with every request              |
| `timeout`         | int    | `120`   | Per-tool-call timeout in seconds                  |
| `connect_timeout` | int    | `60`    | Timeout for initial connection and discovery      |

Note: A server config must have either `command` (stdio) or `url` (HTTP), not both.

## How It Works

### Startup Discovery

When Hermes Agent starts, `discover_mcp_tools()` is called during tool initialization:

1. Reads `mcp_servers` from `~/.hermes/config.yaml`
2. For each server, spawns a connection in a dedicated background event loop
3. Initializes the MCP session and calls `list_tools()` to discover available tools
4. Registers each tool in the Hermes tool registry

### Tool Naming Convention

MCP tools are registered with the naming pattern:

```
mcp_{server_name}_{tool_name}
```

Hyphens and dots in names are replaced with underscores for LLM API compatibility.

Examples:
- Server `filesystem`, tool `read_file` → `mcp_filesystem_read_file`
- Server `github`, tool `list-issues` → `mcp_github_list_issues`
- Server `my-api`, tool `fetch.data` → `mcp_my_api_fetch_data`

### Auto-Injection

After discovery, MCP tools are automatically injected into all `hermes-*` platform toolsets (CLI, Discord, Telegram, etc.). This means MCP tools are available in every conversation without any additional configuration.

### Connection Lifecycle

- Each server runs as a long-lived asyncio Task in a background daemon thread
- Connections persist for the lifetime of the agent process
- If a connection drops, automatic reconnection with exponential backoff kicks in (up to 5 retries, max 60s backoff)
- On agent shutdown, all connections are gracefully closed

### Idempotency

`discover_mcp_tools()` is idempotent -- calling it multiple times only connects to servers that aren't already connected. Failed servers are retried on subsequent calls.

## Transport Types

### Stdio Transport

The most common transport. Hermes launches the MCP server as a subprocess and communicates over stdin/stdout.

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
```

The subprocess inherits a **filtered** environment (see Security section below) plus any variables you specify in `env`.

### HTTP / StreamableHTTP Transport

For remote or shared MCP servers. Requires the `mcp` package to include HTTP client support (`mcp.client.streamable_http`).

```yaml
mcp_servers:
  remote_api:
    url: "https://mcp.example.com/mcp"
    headers:
      Authorization: "Bearer sk-..."
```

If HTTP support is not available in your installed `mcp` version, the server will fail with an ImportError and other servers will continue normally.

## Security

### Environment Variable Filtering

For stdio servers, Hermes does NOT pass your full shell environment to MCP subprocesses. Only safe baseline variables are inherited:

- `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TERM`, `SHELL`, `TMPDIR`
- Any `XDG_*` variables

All other environment variables (API keys, tokens, secrets) are excluded unless you explicitly add them via the `env` config key. This prevents accidental credential leakage to untrusted MCP servers.

```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      # Only this token is passed to the subprocess
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_..."
```

### Credential Stripping in Error Messages

If an MCP tool call fails, any credential-like patterns in the error message are automatically redacted before being shown to the LLM. This covers:

- GitHub PATs (`ghp_...`)
- OpenAI-style keys (`sk-...`)
- Bearer tokens
- Generic `token=`, `key=`, `API_KEY=`, `password=`, `secret=` patterns

## Troubleshooting

### "MCP SDK not available -- skipping MCP tool discovery"

The `mcp` Python package is not installed. Install it:

```bash
python -c "import pm; pm.sync_venv(['mcp'], explicit=True)"
```

### "No MCP servers configured"

No `mcp_servers` key in `~/.hermes/config.yaml`, or it's empty. Add at least one server.

### "Failed to connect to MCP server 'X'"

Common causes:
- **Command not found**: The `command` binary isn't on PATH. Ensure `npx`, `uvx`, or the relevant command is installed.
- **Package not found**: For npx servers, the npm package may not exist or may need `-y` in args to auto-install.
- **Timeout**: The server took too long to start. Increase `connect_timeout`.
- **Port conflict**: For HTTP servers, the URL may be unreachable.

### "MCP server 'X' requires HTTP transport but mcp.client.streamable_http is not available"

The parenthesized cause, when present, is the import's own error. A transient failure (two
threads importing the SDK at once, or a dependency mid-swap during an update) is retried on the
next connect attempt, so it recovers without a restart. If the error persists, the MCP
dependencies are damaged; rebuild the recorded environment through PM:

```bash
hermes pm repair
```

### Tools not appearing

- Check that the server is listed under `mcp_servers` (not `mcp` or `servers`)
- Ensure the YAML indentation is correct
- Look at Hermes Agent startup logs for connection messages
- Tool names are prefixed with `mcp_{server}_{tool}` -- look for that pattern

### Connection keeps dropping

The client retries up to 5 times with exponential backoff (1s, 2s, 4s, 8s, 16s, capped at 60s). If the server is fundamentally unreachable, it gives up after 5 attempts. Check the server process and network connectivity.

## Examples

### Time Server (uvx)

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]
```

Registers tools like `mcp_time_get_current_time`.

### Filesystem Server (npx)

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/documents"]
    timeout: 30
```

Registers tools like `mcp_filesystem_read_file`, `mcp_filesystem_write_file`, `mcp_filesystem_list_directory`.

### GitHub Server with Authentication

```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_xxxxxxxxxxxxxxxxxxxx"
    timeout: 60
```

Registers tools like `mcp_github_list_issues`, `mcp_github_create_pull_request`, etc.

### Remote HTTP Server

```yaml
mcp_servers:
  company_api:
    url: "https://mcp.mycompany.com/v1/mcp"
    headers:
      Authorization: "Bearer sk-xxxxxxxxxxxxxxxxxxxx"
      X-Team-Id: "engineering"
    timeout: 180
    connect_timeout: 30
```

### Multiple Servers

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]

  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]

  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_xxxxxxxxxxxxxxxxxxxx"

  company_api:
    url: "https://mcp.internal.company.com/mcp"
    headers:
      Authorization: "Bearer sk-xxxxxxxxxxxxxxxxxxxx"
    timeout: 300
```

All tools from all servers are registered and available simultaneously. Each server's tools are prefixed with its name to avoid collisions.

## Sampling (Server-Initiated LLM Requests)

Hermes supports MCP's `sampling/createMessage` capability — MCP servers can request LLM completions through the agent during tool execution. This enables agent-in-the-loop workflows (data analysis, content generation, decision-making).

Sampling is **enabled by default**. Configure per server:

```yaml
mcp_servers:
  my_server:
    command: "npx"
    args: ["-y", "my-mcp-server"]
    sampling:
      enabled: true           # default: true
      model: "gemini-3-flash" # model override (optional)
      max_tokens_cap: 4096    # max tokens per request
      timeout: 30             # LLM call timeout (seconds)
      max_rpm: 10             # max requests per minute
      allowed_models: []      # model whitelist (empty = all)
      max_tool_rounds: 5      # tool loop limit (0 = disable)
      expose_client_tools: false # advertise extended sampling.tools capability
      log_level: "info"       # audit verbosity
```

Servers can also include `tools` in sampling requests for multi-turn tool-augmented workflows. The `max_tool_rounds` config prevents infinite tool loops. Hermes does not advertise the extended `sampling.tools` client capability unless `expose_client_tools: true` is set, because some strict MCP servers reject unknown sampling sub-capabilities during initialization. Most servers only need normal sampling; enable `expose_client_tools` only for servers that explicitly support sampling tool callbacks. Per-server audit metrics (requests, errors, tokens, tool use count) are tracked via `get_mcp_status()`.

Disable sampling for untrusted servers with `sampling: { enabled: false }`.

## Notes

- MCP tools are called synchronously from the agent's perspective but run asynchronously on a dedicated background event loop
- Tool results are returned as JSON with either `{"result": "..."}` or `{"error": "..."}`
- The native MCP client is independent of `mcporter` -- you can use both simultaneously
- Server connections are persistent and shared across all conversations in the same agent process
- Adding or removing servers requires restarting the agent (no hot-reload currently)
