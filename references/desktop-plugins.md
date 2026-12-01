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
# Desktop App Plugins — UI Panes, Commands, Widgets

Write plugins for the Hermes desktop app: statusbar items, layout panes,
command-palette commands, keybinds, routes, and themes. A plugin is a single
plain-JavaScript ESM file the app loads at runtime — no build step, no repo
changes. A plugin can also talk to its own Python backend namespace
(`ctx.rest`/`ctx.socket` → `/api/plugins/<id>`); the general Python plugin
system (`~/.hermes/plugins/`) is otherwise documented separately.

There are TWO on-disk doors, same contract and hot reload:

- `$HERMES_HOME/desktop-plugins/<id>/plugin.js` — standalone desktop plugin.
  Loads enabled by default.
- `$HERMES_HOME/plugins/<id>/desktop/plugin.js` — the desktop HALF of a
  unified agent-plugin package: the same folder that carries the Python
  plugin (`plugin.yaml`) and its `dashboard/plugin_api.py` backend ships its
  desktop UI beside them, so one feature installs/uninstalls as one folder.
  The Electron shell copies that half into `desktop-plugins/<id>/` (with a
  `.hermes-package.json` marker) — the ONLY root the renderer loads from — so
  the pane is app-level and does not come and go with the selected profile.
  This half is OPT-IN: it inventories in Capabilities → Plugins but stays off
  until the user toggles it (matching the Python half's `plugins.enabled`
  gate). Tell the user to flip it on after installing — don't debug a
  "plugin not appearing" report before checking that toggle.

Full human reference (every export, area payloads, backend, security):
`website/docs/developer-guide/desktop-plugin-sdk.md`.

## When to Use

- The user asks for a new desktop UI element (a pane, a statusbar widget, a
  dashboard, a command) without modifying the app itself.
- You want to surface data you compute (via gateway RPC) inside the app.

## Prerequisites

- The Hermes desktop app (it loads plugins; the CLI/gateway alone does not).
- Write access to `$HERMES_HOME/desktop-plugins/` (usually
  `~/.hermes/desktop-plugins/`).

## How to Run

1. Create `$HERMES_HOME/desktop-plugins/<name>/plugin.js` from
   `templates/plugin.js` (in this skill directory) — that's
   `~/.hermes/...` by default, or `~/.hermes/profiles/<profile>/...` under a
   named profile. Keep `<name>` equal to the plugin `id`.
2. The desktop app watches that directory: the plugin loads within a few
   seconds of the file landing, and every later save hot-reloads it in
   place. No reload step. (Fallback if it doesn't appear: ⌘K →
   **Reload desktop plugins**.)
3. If loading fails the app shows a toast naming the error — fix the file
   and save again.

## Quick Reference

The ONLY import surface is `@hermes/plugin-sdk` (plus `react` /
`react/jsx-runtime`, which resolve to the app's own React — write UI with
`jsx()` calls, not JSX syntax; the file is not compiled).

- `host.state.*` — readonly reactive atoms: `activeSessionId`, `busy`,
  `awaitingResponse`, `busyBySession`, `cwd`, `gateway` (socket state, not
  turn-busy), `model`, `profile`, `viewport`, plus the tile-aware focused
  session atoms: `focusedSessionId` (runtime id — key for `session.*` RPC),
  `focusedStoredSessionId` (durable id — navigation / list matching),
  `focusedSessionProfile` (owner profile of the focused chat — prefer over
  `profile` for per-bot/profile readouts; `profile` is the gateway socket's
  home, which does not move with tab focus), and
  `focusedUsage` (live streamed `UsageStats` of the focused session, no RPC
  needed). `busy` is true while the focused chat is working after a send
  (thinking and streaming). `awaitingResponse` is true until the first
  assistant payload. `busyBySession` maps runtime session id → mid-turn,
  for rosters that watch every session. Prefer the focused atoms for any
  readout that should follow the user between tiles. Read with `.get()`
  in handlers,
  `useValue(atom)` in components.
- `host.request(method, params)` — gateway JSON-RPC (sessions, config,
  skills, cron — everything the app uses).
- `host.onEvent(type, fn)` — live gateway events (`'*'` for all). Returns a
  disposer.
- `host.notify({ kind, message })`, `host.navigate(path)`, `host.logs(...)`,
  `host.status()`, `haptic('tap')`.
- `ctx.register({ id, area, order?, render?, data? })` — contribute UI.
  Key areas: `'statusBar.right'`/`'statusBar.left'` (chips),
  `'panes'` (layout zones — set `title` and
  `data: { placement, dock?, width?, height? }`; the pane auto-joins a
  matching zone), `PALETTE_AREA` (⌘K commands), `KEYBINDS_AREA` (rebindable
  actions), `THEMES_AREA` (`data` is a full `DesktopTheme`).
- THEMES: registering one only lists it in the picker. Select it with
  `useTheme().setTheme(name)` from a component, or `requestTheme(name)` from a
  callback with no component around it (a gateway event, a socket handler).
  `requestTheme` returns `false` for a name that doesn't resolve and leaves the
  appearance alone, so use it as the availability check instead of coercing the
  user back to the default skin.
- Pane placement: `placement: 'left'|'right'|'bottom'|'main'` is the
  semantic role — the pane stacks (tabs) with existing panes of that role.
  To land on a specific EDGE instead, add `dock: { pane, pos }` — the same
  gesture as dragging onto a pane's drop chip. `pane` is any pane id
  (`workspace` is the main thread; also `sessions`, `terminal`, `files`,
  `review`, `logs`), `pos` is `'top'|'bottom'|'left'|'right'|'center'`.
  E.g. "below the conversation" = `dock: { pane: 'workspace', pos: 'bottom' }`
  — declare a `height` (e.g. `'200px'`) so it doesn't take half the zone.
- Full PAGES: register `area: ROUTES_AREA` with `data: { path: '/my-page' }`
  and a `render` — the page mounts in the workspace (main) pane like any
  built-in view. Make it reachable with a sidebar nav row:
  `ctx.register({ id: 'nav', area: SIDEBAR_NAV_AREA, data: { path: '/my-page', label: 'My Page', codicon: 'project' } })`
  (renders below Artifacts, lights up at the route) — and/or a
  `PALETTE_AREA` command calling `host.navigate('/my-page')`.
- TRANSCRIPT directives: register `area: TRANSCRIPT_DIRECTIVE_AREA` with
  `data: { name: 'task', render: ({ attrs, streaming }) => jsx(...) }` and
  the assistant can render your component inline in a chat message by
  emitting `::task{id="BB-12"}` alone on its own line. Attrs are untrusted
  `key="value"` strings — validate them. Unclaimed/malformed directives fall
  back to plain text; core's own `::preview{file="…"}` is the reference.
  After registering one, TELL the model it exists (a bundled skill or the
  user's instructions) — it won't discover the name on its own.
- TOOL media: a unified package's desktop half can draw the `MEDIA:` files
  its OWN tools produced — `area: TOOL_MEDIA_RENDERER_AREA`,
  `data: { tools: ['my_tool'] /* or 'mcp__myserver__*' */, render: ({ file, toolName, args, result, sessionId, fallback }) => … }`.
  Ownership is checked against the backend's registry (claims on core or
  other plugins' tools are refused); return `fallback` for anything you
  don't draw; `file.resolveUrl()` works on remote backends. No skill
  instruction needed — the tool keeps emitting plain `MEDIA:` lines.
- `ctx.storage.get/set/remove` — persistence namespaced to your plugin.
- `ctx.files` — the only file door: the plugin's own data folder (`'data'`) and
  folders the user grants through `ctx.files.requestFolder()` (the app's
  picker; listed and revocable under Capabilities ▸ Plugins). Calls take a
  folder handle plus a RELATIVE path (`list`, `stat`, `readText`,
  `readDataUrl`, `writeText(…, { exclusive })`, `rename`, `trash`) and resolve
  `{ ok, … }` / `{ ok: false, error }`; `..`, absolute paths, escaping
  symlinks and Hermes' own data are refused by the main process. Never call
  `window.hermesDesktop` file methods from a plugin.
- `ctx.os` — the curated OS door, attributed to your plugin:
  `ctx.os.notify({ title, body?, silent?, icon?, activate?, onActivate?, actions? })`
  posts a native OS notification. Fires only while the user is away from Hermes
  (use `host.notify` for the in-app toast); gated by Settings ▸ Notifications ▸
  "Plugin notifications" and throttled per plugin — reserve it for genuinely
  notable events. `activate` accepts a plugin deep link
  (`hermes://index-network/intent/1`), a hash path (`/index-network/intent/1`),
  or `{ path, params }` — same resolver as OS deep links. Action buttons may
  set their own `activate` or an `onAction`
  callback (renderer-only; only the action id crosses IPC).
  `ctx.os.openExternal(url)`, `ctx.os.revealPath(path)`, and
  `ctx.os.writeClipboard(text)` resolve `false` (never throw) when the
  capability isn't available.
- `ctx.pet.say(text, { id?, tone?: 'info'|'wait'|'error', ttlMs? })` — a short
  plain-text line in the core pet's speech bubble (in-window and popped out),
  labelled with your plugin name; returns a disposer. 120-char cap, TTL default
  6 s (1–30 s), same `id` replaces, rate-limited, cleared on unload; core
  error/waiting states win; nothing shows without a visible pet
  (`ctx.pet.visible`). `ctx.pet.clear(id?)`. Never locate the pet canvas in
  the DOM or overlay it yourself.
- `ctx.runAction('view.showBrowser')` — run a built-in app action through the
  same handler as its shortcut/palette entry, so a rebound shortcut can't break
  it; returns `{ ok: true }` or `{ ok: false, reason: 'unknown'|'denied'|'unavailable', error }`
  (never throws). View/navigation actions only; `ctx.listActions()` lists them
  (`PluginAppActionId` / `PLUGIN_APP_ACTIONS`). Never dispatch a synthetic
  `KeyboardEvent` to trigger an app shortcut.
- `ctx.i18n.register({ en, ja, ... })` — ship your OWN locale bundles, scoped
  to your plugin (never edit core `en.ts`). Values are literal strings or
  interpolator functions; nested trees are addressed by dot-path. Read them
  reactively in components with `usePluginI18n(id)` returning `t('key', ...args)`
  (re-renders on a locale switch), or via `ctx.i18n.t` in handlers/stores.
  Resolution follows the app's active locale, then your `en`, then the raw key.
- `ctx.i18n.registerAppLocale('pl', { endonym: 'Polski', rtl?, translations })`
  — a LANGUAGE PACK: add or extend a language for the whole app. `translations`
  is a partial of the app catalog (nested, or flat dotted keys as in a
  `pl.desktop.yaml`); missing keys fall back to the bundled catalog then
  English; a string where English has a function takes positional `{0}`/`{1}`
  placeholders. Dropped on unload. Key set: `locales/_keys.desktop.json`
  (`pnpm run i18n:keys`). Registering never changes `display.language`.
  `host.i18n.registerAppLocale` is the ctx-less twin (returns the disposer);
  `host.i18n.languageOptions()` lists bundled ∪ registered ∪ backend languages.
- Data: `useQuery`/`useMutation`/`useQueryClient`/`queryClient` (the app's ONE
  React Query client — cache, dedupe, `refetchInterval`, invalidate like core;
  never hand-roll a poll loop), plus `atom`/`computed` for plugin-local state.
- Backend: if the plugin ships a Python `plugin_api.py` (under
  `~/.hermes/plugins/<id>/dashboard/`, manifest `"api": "plugin_api.py"`), reach
  it with `ctx.rest('/path', { method?, body?, timeoutMs? })` and its live twin
  `ctx.socket('/events', onMessage)` — both scoped to `/api/plugins/<id>` by
  construction (traversal rejected). `ctx.socket` is a **no-op on OAuth
  remotes**, so always keep a polling fallback. The Python backend is imported
  only when the plugin is in `plugins.enabled` in `config.yaml` (separate from
  the in-app enable toggle). For gateway-wide data use `host.request` /
  `host.onEvent` instead.
- `Contribute` (mount-scoped): render `jsx(Contribute, { area, id, children })`
  inside a component so page-owned chrome (e.g. a titlebar control in
  `TITLEBAR_AREAS.center`) leaves when the page unmounts — `ctx.register` is for
  permanent contributions.
- `defaultEnabled: false` on the default export ships an opt-in plugin: it
  inventories in Settings → Plugins, off until the user flips it on.
- Users manage plugins in Settings → Plugins (enable/disable live, reveal
  folder). A disabled plugin stays disabled across restarts — don't fight
  it; the user turned you off.
- UI: the app's design language, importable directly — `Button`, `Input`,
  `Textarea`, `Select*`, `Switch`, `Checkbox`, `SegmentedControl`, `Tabs*`,
  `Dialog*`, `ConfirmDialog`, `DropdownMenu*`, `ContextMenu*`, `Popover*`,
  `Tip`/`Tooltip*`, `Badge`, `Kbd`/`KbdGroup`, `SearchField`, `ScrollArea`,
  `Separator`, `Skeleton`, `GlyphSpinner`, `EmptyState`, `ErrorState`,
  `CopyButton`, `StatusDot`, `LogView`, `Codicon`, `DecodeText`, plus `cn`
  and `icons.*`. Prefer these over hand-rolled elements so the plugin looks
  native; style with theme vars, never hardcoded colors.

## Procedure

1. Pick a short kebab-case `id`; the folder name must match.
2. Start from `templates/plugin.js`; keep the default export shape
   (`{ id, name, register(ctx) }`).
3. For a pane, register `area: 'panes'` with a `placement` hint and a
   `render` returning your component — the app places it into a sensible
   zone automatically; the user can drag it anywhere afterwards.
4. Fetch data with `host.request` and/or subscribe with `host.onEvent`;
   never poll faster than a few seconds.
5. Write the file with your file tools, then ask the user to run
   **Reload desktop plugins** from ⌘K.

## Pitfalls

- NEVER hardcode colors or backgrounds (`#000`, `black`, `rgb(...)`). Panes
  already sit on the app's editor background — leave the background alone
  and use theme variables for everything else: `var(--ui-text-secondary)`,
  `var(--ui-text-quaternary)`, `var(--ui-stroke-secondary)`,
  `var(--ui-accent)`. For canvas drawing, resolve them once with
  `getComputedStyle(canvas).getPropertyValue('--ui-accent')`.
- Reference only what you imported — a component you forgot to import
  (e.g. `StatusDot`) is a ReferenceError at render. Double-check every
  identifier in your `jsx()` calls appears in the import line.
- Canvas panes MUST track their container with a `ResizeObserver` and
  re-size the canvas (width/height attributes, not just CSS) — panes resize
  constantly (sash drags, layout switches); a mount-time-only size leaves
  blank space or blurry scaling.
- JSX syntax will not parse — the file loads uncompiled. Use
  `jsx('div', { children: ... })` from `react/jsx-runtime`.
- Do not import anything except `@hermes/plugin-sdk`, `react`, and
  `react/jsx-runtime`; other specifiers fail to resolve.
- Handlers must read state imperatively (`$atom.get()`), never from render
  closures — rapid events will otherwise see stale values.
- Keep components small; subscribe (`useValue`) only in the leaf that
  renders the value.

## Verification

- The plugin's UI appears after **Reload desktop plugins**.
- No error toast ("Plugin <name> failed to load") appears; if it does, the
  message names the failure — fix and reload.
- For panes: the new zone is visible and draggable like any core pane.
