# Hermes CLI Reference

Live sources when anything looks stale: `hermes --help`, `hermes <command> --help`,
https://hermes-agent.nousresearch.com/docs/reference/cli-commands

### Global Flags

```
hermes [flags] [command]        (no subcommand = interactive chat)

  --version, -V             Show version
  -z, --oneshot PROMPT      One-shot: print ONLY the final response (for scripts/pipes)
  -m MODEL  --provider P    Model/provider override for this invocation
  -t, --toolsets LIST       Comma-separated toolsets for this invocation
  --resume, -r SESSION      Resume session by ID or title
  --continue, -c [NAME]     Resume by name, or most recent session
  --worktree, -w            Isolated git worktree mode (parallel agents)
  --skills, -s SKILL        Preload skills (comma-separate or repeat)
  --profile, -p NAME        Use a named profile
  --yolo                    Skip dangerous command approval
  --tui / --cli             Force the Ink TUI / classic REPL
  --ignore-rules            Skip AGENTS.md/SOUL.md/memory/skill injection
  --safe-mode               Disable ALL customizations (troubleshooting)
  --pass-session-id         Include session ID in system prompt
```

### Chat

```
hermes chat [flags]
  -q, --query TEXT          Single query, non-interactive
  --image PATH              Attach a local image to a single query
  -Q, --quiet               Suppress banner, spinner, tool previews
  --checkpoints             Enable filesystem checkpoints (/rollback)
  --max-turns N             Cap tool-calling iterations
  --source TAG              Session source tag (default: cli)
```
(plus the global flags above)

### Configuration

```
hermes setup [section]      Wizard (model|tts|terminal|gateway|tools|agent)
hermes model                Interactive model/provider picker
hermes fallback [add|remove|list]  Fallback provider chain
hermes config [show|edit|get|set|unset|path|env-path|check|migrate]
hermes login / logout       OAuth sign-in / clear stored auth
hermes doctor [--fix]       Check dependencies and config
hermes status [--full]      Component summary (--full: every section)
```

### Tools & Skills

```
hermes tools [list|enable NAME|disable NAME]   Per-platform toolsets (curses UI with no args)

hermes skills list|browse|search QUERY|inspect ID
hermes skills install ID    Hub identifier OR a direct https://…/SKILL.md URL
hermes skills config        Enable/disable skills per platform
hermes skills check|update|uninstall|publish PATH
hermes skills tap add REPO  Add a GitHub repo as a skill source
hermes bundles              Skill bundles (one /<name> alias loads several skills)
```

### MCP Servers

```
hermes mcp add NAME (--url or --command) | remove | list | test NAME
hermes mcp catalog | install NAME     Curated catalog install
hermes mcp configure NAME             Toggle tool selection
hermes mcp-serve                      Run Hermes as an MCP server (mcp-serve plugin)
```
Details (transport, tool discovery, catalog): `references/native-mcp.md`.

### Gateway (Messaging Platforms)

```
hermes gateway run|install|start|stop|restart|status|setup
```

20+ platforms: Telegram, Discord, Slack, WhatsApp (Baileys + Business Cloud API), iMessage (Photon — `hermes photon setup`), Signal, Email, SMS, Matrix, Mattermost, Teams, LINE, SimpleX, ntfy, Google Chat, Home Assistant, DingTalk, Feishu, WeCom, Weixin, API Server, Webhooks. Open WebUI connects via the API Server adapter. Most adapters ship under `plugins/platforms/`.
Docs: https://hermes-agent.nousresearch.com/docs/user-guide/messaging/

### Sessions

```
hermes sessions list|browse|rename ID TITLE|delete ID|export OUT|prune|stats
```

### Cron / Webhooks

```
hermes cron list|create SCHED|edit ID|pause|resume|run ID|remove|status
    Schedules: '30m', 'every 2h', '0 9 * * *', ISO timestamp
hermes webhook subscribe NAME|list|remove NAME|test NAME
```
Webhook payloads/routes: `references/webhooks.md`.

### Profiles

```
hermes profile list|create NAME (--clone|--clone-all|--clone-from)|use|show|delete
hermes profile rename A B | alias NAME | export NAME | import FILE
hermes profile migrate-identity A B   Retry a completed rename's session/routing identity migration
```

### Credentials & Pools

```
hermes auth                 Interactive credential manager
hermes auth add [PROVIDER]  Add OAuth or API-key credential (nous, openai-codex, qwen-oauth, …)
hermes auth list|remove P IDX|reset PROVIDER|status
```
Multiple credentials per provider form a pool that rotates automatically and skips exhausted keys.

### Other

```
hermes desktop / gui        Native desktop app
hermes dashboard            Web admin panel + embedded chat (--stop / --status)
hermes proxy                OpenAI-compatible local proxy backed by an OAuth provider
hermes portal               Quick setup / sign in via Nous Portal
hermes kanban <verb>        Multi-agent work-queue board
hermes project              Named multi-folder workspaces (see references/projects-and-folders.md)
hermes skin list|use|set    Switch/tweak skins (see references/themes.md)
hermes pets <verb>          Pet mascots (see references/petdex.md)
hermes memory setup|status|off|reset   Memory provider
hermes secrets bitwarden|onepassword   External secret stores
hermes moa                  Mixture-of-Agents slots
hermes hooks / security / backup / import / checkpoints / console
hermes logs [-f] [errors]   View agent/error logs
hermes send                 One-off message through a gateway platform
hermes pairing / plugins / insights / journey / computer-use
hermes acp                  ACP server (IDE integration)
hermes completion bash|zsh|fish
hermes update / uninstall
```

Plugin- and provider-supplied subcommands (e.g. `hermes photon setup`) only appear once their plugin is installed/active. Importing from OpenClaw, Claude Code, Codex CLI or Cursor (`hermes import-agent <agent>`, plus the older `hermes claw migrate|cleanup`) comes from the `agent-importers` plugin; a fresh `hermes setup` that finds one of those agents offers to install it.

### Where to Find Things

| Looking for... | Location |
|---|---|
| Config options | `hermes config edit` · [Configuration docs](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) |
| Tools / toolsets | `hermes tools list` · [Tools reference](https://hermes-agent.nousresearch.com/docs/reference/tools-reference) |
| Skills catalog | `hermes skills browse` · [Skills catalog](https://hermes-agent.nousresearch.com/docs/reference/skills-catalog) |
| Provider setup | `hermes model` · [Providers guide](https://hermes-agent.nousresearch.com/docs/integrations/providers) |
| Env variables | `hermes config env-path` · [Env vars reference](https://hermes-agent.nousresearch.com/docs/reference/environment-variables) |
| Gateway logs | `~/.hermes/logs/gateway.log` (or `hermes logs`) |
| Sessions | `hermes sessions browse` (reads state.db) |

---

# Hacking Tools Reference

## BlackArch Linux — Complete Tools List

Setiap paket di repository BlackArch Linux. Jumlah tool: **2868**.

### 0-9

`0d1n`, `0trace`, `3proxy`, `3proxy-win32`, `42zip`

### A

`a2sv`, `abcd`, `above`, `abuse-ssl-bypass-waf`, `acccheck`, `ace`, `aclpwn`, `activedirectoryenum`, `ad-ldap-enum`, `ad-miner`, `adape-script`, `adaptix-c2`, `adassault`, `adenum`, `adexplorersnapshot`, `adfind`, `adfspray`, `adidnsdump`, `admid-pack`, `adminpagefinder`, `admsnmp`, `adpeas`, `adversarial-robustness-toolbox`, `aesfix`, `aeskeyfind`, `aespipe`, `aesshell`, `afflib`, `agafi`, `against`, `aggroargs`, `aide`, `aiengine`, `aimage`, `aimap`, `aiodnsbrute`, `air`, `airflood`, `airgeddon`, `airopy`, `airoscript`, `airpwn`, `airspyhf`, `ajpfuzzer`, `albatar`, `allthevhosts`, `altdns`, `alterx`, `amap`, `amass`, `amber`, `amoco`, `analyzemft`, `analyzepesig`, `androbugs`, `androguard`, `androick`, `android-apktool`, `android-backup-extractor`, `android-ndk`, `android-sdk`, `android-udev-rules`, `androidmeda`, `androidpincrack`, `androidsniffer`, `androwarn`, `angr`, `angr-management`, `angr-py2`, `angrop`, `anontwi`, `anti-xss`, `antiransom`, `anubis-netsec`, `apache-users`, `apachetomcatscanner`, `apacket`, `aphopper`, `apkhunt`, `apkid`, `apkleaks`, `apkstat`, `apkstudio`, `apkurlgrep`, `apnbf`, `appmon`, `apt2`, `aptdec`, `aquatone`, `arachni`, `aranea`, `arcane`, `archivebox`, `ares`, `argus`, `argus-clients`, `arjun`, `armitage`, `armor`, `armscgen`, `arpalert`, `arping-th`, `arpoison`, `arpon`, `arpspoof-smikims`, `arpstraw`, `arptools`, `arpwner`, `artillery`, `artlas`, `asleap`, `asn`, `asnmap`, `asp-audit`, `aspisec`, `assassingo`, `assetfinder`, `assetnote-wordlists`, `astra`, `atear`, `athena-ssl-scanner`, `atlas`, `atscan`, `atstaketools`, `attacksurfacemapper`, `attk`, `aurebeshjs`, `auto-eap`, `auto-xor-decryptor`, `automato`, `autonessus`, `autonse`, `autopsy`, `autopwn`, `autorecon`, `autosint`, `autosploit`, `autovpn`, `avaloniailspy`, `avet`, `avml`, `aws-extender-cli`, `aws-iam-privesc`, `aws-inventory`, `awsbucketdump`, `azazel`, `aztarna`, `azurehound`

### B

`backcookie`, `backdoor-apk`, `backdoor-factory`, `backdoorme`, `backdoorppt`, `backfuzz`, `backhack`, `backoori`, `backorifice`, `bad-pdf`, `badkarma`, `badministration`, `badsecrets`, `bagbak`, `balbuzard`, `bamf-framework`, `bandicoot`, `barf`, `barmie`, `barq`, `base64dump`, `basedomainname`, `bashfuscator`, `bashscan`, `batman-adv`, `batman-alfred`, `bbot`, `bbqsql`, `bbscan`, `bdfproxy`, `bdlogparser`, `bed`, `beebug`, `beef`, `beeswarm`, `beholder`, `belati`, `beleth`, `berate_ap`, `beroot`, `bettercap-ui`, `bfac`, `bfbtester`, `bfuzz`, `bgp-md5crack`, `bgrep`, `billcipher`, `binaryninja`, `bindead`, `bindiff`, `binex`, `binflow`, `bing-ip2hosts`, `bing-lfi-rfi`, `bingoo`, `binnavi`, `binproxy`, `binwally`, `bios_memimage`, `birp`, `bitdump`, `bittwist`, `bkcrack`, `bkhive`, `blackarch-officials`, `blackbox-scanner`, `blackeye`, `blackhash`, `blacknurse`, `bleah`, `bless`, `bletchley`, `blind-sql-bitshifting`, `blindelephant`, `blindsql`, `blindy`, `blisqy`, `bloodhound`, `bloodhound-ce-python`, `bloodhound-cli`, `bloodhound-python`, `bloodyad`, `blue-hydra`, `bluebox-ng`, `bluebugger`, `bluediving`, `bluefog`, `bluelog`, `bluepot`, `blueprint`, `blueranger`, `bluescan`, `bluesnarfer`, `bluffy`, `bluphish`, `bluto`, `bmap-tools`, `bmc-tools`, `bob-the-butcher`, `bof-detector`, `bonesi`, `boofuzz`, `boopsuite`, `bopscrk`, `botb`, `bowcaster`, `box-js`, `bqm`, `braa`, `braces`, `brainstorm`, `brakeman`, `bridgekeeper`, `brosec`, `browselist`, `browser-fuzzer`, `brute-force`, `brute12`, `bruteforce-luks`, `bruteforce-salted-openssl`, `bruteforce-wallet`, `brutemap`, `brutespray`, `brutessh`, `brutex`, `brutexss`, `brutus`, `bsdiff`, `bsqlbf`, `bsqlinjector`, `bss`, `bt_audit`, `btcrack`, `btlejack`, `btproxy-mitm`, `btscanner`, `bulk-extractor`, `bunny`, `burpsuite`, `buster`, `buttinsky`, `bvi`, `byepass`, `bypass-firewall-dns-history`, `bytecode-viewer`

### C

`c5scan`, `c7decrypt`, `cachedump`, `cafebabe`, `cai`, `caido-cli`, `caido-desktop`, `cameradar`, `camover`, `camscan`, `can-utils`, `canalyzat0r`, `canari`, `cangibrina`, `cansina`, `cantoolz`, `capa`, `capfuzz`, `captipper`, `cardpwn`, `cariddi`, `carwhisperer`, `casefile`, `catana`, `catnthecanary`, `catphish`, `ccrawldns`, `cdpsnarf`, `cecster`, `cent`, `centry`, `cero`, `certgraph`, `certi`, `certipy`, `certsync`, `cewl`, `cflow`, `chainsaw`, `chameleon`, `chameleonmini`, `changeme`, `chankro`, `chaos-client`, `chaosmap`, `chaosreader`, `chapcrack`, `cheat-sh`, `check-weak-dh-ssh`, `checkiban`, `checkov`, `chiasm-shell`, `chipsec`, `chiron`, `chisel`, `chkrootkit`, `chopshop`, `choronzon`, `chownat`, `chrome-decode`, `chromefreak`, `chromensics`, `chronoleak`, `chw00t`, `cidr2range`, `cintruder`, `cipherscan`, `ciphertest`, `ciphr`, `cirt-fuzzer`, `cisco-auditing-tool`, `cisco-global-exploiter`, `cisco-ocs`, `cisco-router-config`, `cisco-scanner`, `cisco-snmp-enumeration`, `cisco-snmp-slap`, `cisco-torch`, `cisco5crack`, `cisco7crack`, `ciscos`, `citadel`, `cjexploiter`, `clair`, `clairvoyance`, `clamscanlogparser`, `cleverhans`, `climber`, `cloakify`, `cloud-audit`, `cloud-buster`, `cloud_enum`, `cloudfail`, `cloudflare-enum`, `cloudget`, `cloudlist`, `cloudmare`, `cloudsploit`, `cloudunflare`, `clusterd`, `cminer`, `cmospwd`, `cms-explorer`, `cms-few`, `cmseek`, `cmsfuzz`, `cmsmap`, `cmsscan`, `cmsscanner`, `cnamulator`, `cntlm`, `codeql`, `codetective`, `coercer`, `comission`, `commentor`, `commix`, `commonspeak`, `compp`, `configpush`, `conpass`, `conpot`, `conscan`, `cook`, `cookie-cadger`, `corscanner`, `corstest`, `corsy`, `cottontail`, `country-ip-blocks`, `cpfinder`, `cpp2il`, `cpptest`, `cr3dov3r`, `crabstick`, `cracken`, `crackhor`, `crackle`, `crackmapexec`, `crackmapexec-pingcastle`, `crackpkcs12`, `crackq`, `crackql`, `crackserver`, `crawlic`, `creak`, `create_ap`, `creddump`, `credmap`, `credmaster`, `creds`, `credsniper`, `cribdrag`, `crlf-injector`, `crlfuzz`, `crosslinked`, `crowbar`, `crozono`, `crunch`, `crypthook`, `cryptohazemultiforcer`, `cryptonark`, `csdr`, `csrftester`, `ct-exposer`, `ctf-party`, `ctunnel`, `ctypes-sh`, `cubicsdr`, `cudahashcat`, `cupp`, `cutycapt`, `cve-api`, `cve-search`, `cvechecker`, `cvemap`, `cybercrowl`, `cyberscan`, `cymothoa`

### D

`d-tect`, `dagon`, `dalfox`, `damm`, `daredevil`, `dark-dork-searcher`, `darkarmour`, `darkbing`, `darkd0rk3r`, `darkdump`, `darkjumper`, `darkmysqli`, `darkspiritz`, `datajackproxy`, `datasploit`, `davoset`, `davscan`, `davtest`, `dawnscanner`, `dbd`, `dbpwaudit`, `dbusmap`, `dc3dd`, `dcdetector`, `dcfldd`, `dcrawl`, `ddosify`, `de4dot`, `de4dotex`, `deathstar`, `debinject`, `deblaze`, `decodify`, `deen`, `deepce`, `deepzero`, `delldrac`, `delorean`, `demiguise`, `densityscout`, `depant`, `depdep`, `dependency-check`, `depix`, `der-ascii`, `deskhpsdr`, `det`, `detect-it-easy`, `detect-secrets`, `detect-sniffer`, `detectem`, `devaudit`, `device-pharmer`, `dex2jar`, `dexpatcher`, `dff-scanner`, `dfir-ntfs`, `dftimewolf`, `dga-detection`, `dharma`, `dhcdrop`, `dhcpf`, `dhcpig`, `dhcpoptinj`, `didier-stevens-suite`, `dinouml`, `dirb`, `dirble`, `dirbuster`, `dirbuster-ng`, `directorytraversalscan`, `dirhunt`, `dirscanner`, `dirscraper`, `dirsearch`, `dirstalk`, `disitool`, `dislocker`, `dissector`, `dizzy`, `dkmc`, `dmde`, `dmg2img`, `dmitry`, `dnmap`, `dns-parallel-prober`, `dns-reverse-proxy`, `dns-spoof`, `dns2geoip`, `dns2tcp`, `dnsbf`, `dnsbrute`, `dnscan`, `dnschef`, `dnscobra`, `dnsdiag`, `dnsdrdos`, `dnsenum`, `dnsfilexfer`, `dnsgen`, `dnsgoblin`, `dnsgrep`, `dnsmap`, `dnsobserver`, `dnspredict`, `dnsprobe`, `dnspy`, `dnsrecon`, `dnssearch`, `dnsspider`, `dnsteal`, `dnstracer`, `dnstwist`, `dnsvalidator`, `dnswalk`, `dnswatch`, `dnsx`, `docem`, `dockerscan`, `domain-analyzer`, `domain-stats`, `domained`, `domainhunter`, `domato`, `domi-owned`, `domlink`, `donpapi`, `dontgo403`, `donut`, `doona`, `doork`, `doozer`, `dorkbot`, `dorkme`, `dorknet`, `dorkscout`, `dotdotpwn`, `dotpeek`, `dpeparser`, `dpscan`, `dr-checker`, `dr0p1t-framework`, `dracnmap`, `dradis-ce`, `dragon-backdoor`, `dragonrepo`, `drinkme`, `dripcap`, `dripper`, `droopescan`, `drozer`, `drupal-module-enum`, `drupalscan`, `drupwn`, `dsd`, `dsd-fme`, `dsfs`, `dshell`, `dsjs`, `dsss`, `dsstore-crawler`, `dsxs`, `dtp-spoof`, `dublin-traceroute`, `ducktoolkit`, `dumb0`, `dump1090`, `dumpacl`, `dumpsmbshare`, `dumpusers`, `dumpzilla`, `duplicut`, `dutas`, `dvcs-ripper`, `dwarf`, `dynamorio`

### E

`eapeak`, `eaphammer`, `eapmd5pass`, `easy-creds`, `easyda`, `easyfuzzer`, `eazy`, `ecfs`, `edb`, `eggshell`, `eigrp-tools`, `eindeutig`, `electric-fence`, `elettra`, `elettra-gui`, `elevate`, `elfparser`, `elidecode`, `elite-proxy-finder`, `email2phonenumber`, `emldump`, `emp3r0r`, `empire`, `enabler`, `encodeshellcode`, `ent`, `enteletaor`, `entropy`, `enum-shares`, `enum4linux`, `enum4linux-ng`, `enumerate-iam`, `enumerid`, `enumiax`, `enyelkm`, `eos`, `epicwebhoneypot`, `erase-registrations`, `eraser`, `eresi`, `erl-matter`, `espionage`, `eternal-scanner`, `etherchange`, `etherflood`, `evil-opencode`, `evil-ssdp`, `evil-winrm`, `evil-winrm-py`, `evilclippy`, `evilgrade`, `evilize`, `evillimiter`, `evilmaid`, `evilpdf`, `evine`, `evtkit`, `exabgp`, `exe2hex`, `exe2image`, `exescan`, `exiflooter`, `exitmap`, `expimp-lookup`, `exploit-db`, `exploitpack`, `expose`, `exrex`, `ext4magic`, `extended-ssrf-search`, `extractbitlockerkeys`, `extracthosts`, `extractusnjrnl`, `eyeballer`, `eyepwn`, `eyewitness`

### F

`f-scrack`, `facebash`, `facebookosint`, `facebot`, `facebrok`, `facebrute`, `factordb-pycli`, `fakeap`, `fakedns`, `fakemail`, `fakenet-ng`, `fakenetbios`, `fang`, `faradaysec`, `fastnetmon`, `fav-up`, `favfreak`, `fbht`, `fbi`, `fbid`, `fdsploit`, `featherduster`, `fern-wifi-cracker`, `fernflower`, `fernmelder`, `feroxbuster`, `ffdec`, `ffm`, `ffuf`, `ffuf-scripts`, `fgscanner`, `fhttp`, `fi6s`, `fierce`, `fiked`, `filebuster`, `filefuzz`, `filegps`, `fileintel`, `filibuster`, `fimap`, `finalrecon`, `find-dns`, `find3`, `findmyhash`, `findmyiphone`, `findsploit`, `finduncommonshares`, `fingerprinter`, `firebaseenum`, `firecat`, `firefox-decrypt`, `firefox-security-toolkit`, `fireprox`, `firewalk`, `firmwalker`, `firmware-mod-kit`, `firstexecution`, `firstorder`, `fl0p`, `flare`, `flare-floss`, `flashlight`, `flashscanner`, `flashsploit`, `flask-session-cookie-manager2`, `flask-session-cookie-manager3`, `flask-unsign`, `flasm`, `flowinspect`, `flunym0us`, `fluxion`, `flyr`, `fockcache`, `forager`, `foresight`, `forkingportscanner`, `formatstringexploiter`, `fortiscan`, `fpdns`, `fport`, `fprotlogparser`, `fraud-bridge`, `fred`, `freewifi`, `frida-extract`, `frida-ios-dump`, `fridump`, `frisbeelite`, `fs-exploit`, `fs-nyarl`, `fscan`, `fsnoop`, `fssb`, `fstealer`, `ftester`, `ftp-fuzz`, `ftp-scanner`, `ftp-spider`, `ftpmap`, `ftpscout`, `fuddly`, `fusil`, `fuxploider`, `fuzzap`, `fuzzball2`, `fuzzbunch`, `fuzzdb`, `fuzzdiff`, `fuzzowski`, `fuzztalk`

### G

`g72x++`, `gadgetinspector`, `gadgettojscript`, `galleta`, `garak`, `gasmask`, `gatecrasher`, `gau`, `gcat`, `gcpbucketbrute`, `gcrypt`, `gdbgui`, `gdir.pl`, `gene`, `genisys`, `genlist`, `geoedge`, `geoipgen`, `gerix-wifi-cracker`, `gethsploit`, `getsids`, `getsploit`, `gf`, `gg-images`, `gggooglescan`, `gh-dork`, `ghauri`, `ghettotooth`, `ghidriff`, `ghost`, `ghost-phisher`, `ghost-py`, `ghostdelivery`, `ghostpack`, `ghunt`, `gibberish-detector`, `girsh`, `giskard`, `giskismet`, `git-dump`, `git-dumper`, `git-hound`, `git-wild-hunt`, `gitdorker`, `gitdump`, `gitem`, `gitgraber`, `githack`, `githound`, `github-dorks`, `github-subdomains`, `githubcloner`, `gitmails`, `gitminer`, `gitrecon`, `gitrob`, `gittools`, `gloom`, `glpwnme`, `glue`, `gmsadumper`, `go-exploitdb`, `go-windapsearch`, `gobd`, `gocabrito`, `goddi`, `goldeneye`, `golismero`, `gomapenum`, `goodork`, `goofuzz`, `goog-mail`, `google-explorer`, `googlesub`, `goohak`, `goop`, `goop-dump`, `gooscan`, `gopherus`, `gophish`, `goshs`, `gosint`, `gospider`, `gostringsr2`, `gowitness`, `gplist`, `gpocrack`, `gpowned`, `gpp-decrypt`, `gpredict`, `gps-sdr-sim`, `gqrx-scanner`, `gr-air-modes`, `gr-dect2`, `gr-gsm`, `gr-paint`, `grabbb`, `grabber`, `grabing`, `grabitall`, `graffiti`, `grammarinator`, `graphinder`, `graphql-cop`, `graphql-path-enum`, `graphqlmap`, `graphw00f`, `graudit`, `grepforrfi`, `grokevt`, `grpc-pentest-suite`, `grr`, `grype`, `gsd`, `gsmevil2`, `gspoof`, `gspy`, `gtalk-decode`, `gtfo`, `gtfoblookup`, `gtp-scan`, `guymager`, `gwcheck`, `gwtenum`

### H

`h2buster`, `h2csmuggler`, `h2spec`, `h2t`, `h8mail`, `habu`, `hackersh`, `hackredis`, `hacktv`, `haiti`, `haka`, `hakku`, `hakrawler`, `hakrevdns`, `halberd`, `halcyon`, `halcyon-ide`, `hamster`, `handle`, `harness`, `harpoon`, `hasere`, `hash-buster`, `hash-extender`, `hash-identifier`, `hashcatch`, `hashcheck`, `hashdb`, `hashdeep`, `hasher`, `hashfind`, `hashid`, `hashpeek`, `hashpump`, `hashrat`, `hashtag`, `hatcloud`, `hate-crack`, `havoc-c2`, `haystack`, `hbad`, `hcraft`, `hdcp-genkey`, `hdmi-sniff`, `heaptrace`, `heartbleed-honeypot`, `heartleech`, `hekatomb`, `hellraiser`, `hemingway`, `hercules-payload`, `hetty`, `hex2bin`, `hexhttp`, `hexinject`, `hexodus`, `hexorbase`, `hharp`, `hidattack`, `hiddeneye`, `hiddeneye-legacy`, `hikpwn`, `hlextend`, `hoaxshell`, `hodor`, `holehe`, `hollows-hunter`, `homepwn`, `honeycreds`, `honeyd`, `honeypy`, `honggfuzz`, `honssh`, `hookanalyser`, `hookshot`, `hoover`, `hoper`, `hopper`, `hoppy`, `horusec`, `host-extract`, `hostapd-mana`, `hostapd-wpe`, `hostbox-ssh`, `hosthunter`, `hotpatch`, `hotspotter`, `howmanypeoplearearound`, `hpfeeds`, `hqlmap`, `hsecscan`, `htcap`, `htexploit`, `htpwdscan`, `htrosbif`, `htshells`, `http-enum`, `http-fuzz`, `http-put`, `http-traceroute`, `http2smugl`, `httpbog`, `httpforge`, `httpgrep`, `httppwnly`, `httprecon`, `httprint`, `httprint-win32`, `httprobe`, `httpry`, `httpscreenshot`, `httpsniff`, `httpsscanner`, `httpx`, `hubbit-sniffer`, `hulk`, `hungry-interceptor`, `hurl-encoder`, `hwk`, `hxd`, `hyde`, `hyenae`, `hyperfox`, `hyperion-crypter`

### I

`iaxflood`, `iaxscan`, `ibrute`, `icloudbrutter`, `icmpquery`, `icmpsh`, `icmptx`, `id-entify`, `ida-free`, `idb`, `identywaf`, `idswakeup`, `ifchk`, `ifuzz`, `iheartxor`, `iis-shortname-scanner`, `iisbruteforcer`, `ike-scan`, `ikecrack`, `ikeforce`, `ikeprobe`, `ikeprober`, `ilo4-toolbox`, `ilty`, `imagegrep`, `imagejs`, `imagemounter`, `imhex`, `impacket-ba`, `impulse`, `inception`, `indx2csv`, `indxcarver`, `indxparse`, `inetsim`, `infection-monkey`, `infip`, `infoga`, `inguma`, `injectus`, `innounp`, `inquisitor`, `insanity`, `instagramosint`, `instashell`, `intelmq`, `intelplot`, `intensio-obfuscator`, `interactsh-client`, `intercepter-ng`, `interlace`, `interrogate`, `intersect`, `intrace`, `inundator`, `inurlbr`, `inviteflood`, `invoke-cradlecrafter`, `invoke-dosfuscation`, `invoke-obfuscation`, `inzider`, `iosforensic`, `ip-https-tools`, `ip-tracer`, `ip2clue`, `ipaudit`, `ipba2`, `ipcountry`, `ipdecap`, `iphoneanalyzer`, `ipmipwn`, `ipobfuscator`, `ipscan`, `ipsourcebypass`, `iptodomain`, `iptv`, `ipv4bypass`, `ipv666`, `ipv6toolkit`, `ircsnapshot`, `irpas`, `isf`, `isip`, `isme`, `isr-form`, `issniff`, `ivre`, `ivre-docs`, `ivre-web`

### J

`ja3`, `jaadas`, `jackdaw`, `jaeles`, `jaidam`, `jast`, `javasnoop`, `jbe`, `jboss-autopwn`, `jbrofuzz`, `jbrute`, `jcrack`, `jd-cli`, `jd-gui`, `jdeserialize`, `jdwp-knife`, `jeangrey`, `jeb-android`, `jeb-arm`, `jeb-intel`, `jeb-mips`, `jeb-webasm`, `jefferson`, `jeopardize`, `jexboss`, `jinjector`, `jira-scan`, `jndi-injection-exploit`, `jnetmap`, `johnny`, `jok3r`, `jomplug`, `jondo`, `jooforce`, `joomlascan`, `joomlavs`, `joomscan`, `jpegdump`, `jpexs-decompiler`, `jsearch`, `jsfuck`, `jshell`, `jsonbee`, `jsparser`, `jsql-injection`, `jstillery`, `juicy-potato`, `junkie`, `justdecompile`, `juumla`, `jwscan`, `jwt-cracker`, `jwt-hack`, `jwt-key-recovery`, `jwt-tool`, `jwtcat`, `jynx2`

### K

`k55`, `kacak`, `kadimus`, `kalibrate-rtl`, `kamerka`, `katana-framework`, `katana-pd`, `katsnoop`, `kautilya`, `keimpx`, `kekeo`, `kerbcrack`, `kerberoast`, `kerbrute`, `kernelpop`, `keye`, `kh2hc`, `khc`, `kickthemout`, `killcast`, `killerbee`, `kimi`, `kippo`, `kismet-earth`, `kismet2earth`, `kismon`, `kiterunner`, `kitty-framework`, `klar`, `klee`, `klogger`, `knock`, `knxmap`, `koadic`, `kolkata`, `konan`, `kraken`, `krbjack`, `krbrelayx`, `kscan`, `kube-hunter`, `kubesploit`, `kubestriker`, `kubolt`, `kwetza`

### L

`l0l`, `laf`, `lanmap2`, `lans`, `latd`, `laudanum`, `lazagne`, `lazydroid`, `lbd`, `lbmap`, `ld-shatner`, `ldap-brute`, `ldapconsole`, `ldapenum`, `ldapmonitor`, `ldapscripts`, `ldapwordlistharvester`, `ldeep`, `ldsview`, `leaklooker`, `leena`, `legion`, `leo`, `leroy-jenkins`, `lethalhta`, `letmefuckit-scanner`, `leviathan`, `levye`, `lfi-autopwn`, `lfi-exploiter`, `lfi-fuzzploit`, `lfi-image-helper`, `lfi-scanner`, `lfi-sploiter`, `lfifreak`, `lfimap`, `lfisuite`, `lfle`, `lft`, `lhf`, `libbde`, `libc-database`, `libdisasm`, `libfvde`, `libosmocore`, `libparistraceroute`, `libtins`, `lief`, `liffy`, `lightbulb`, `ligolo-mp`, `ligolo-ng`, `limeaide`, `limelighter`, `linenum`, `linikatz`, `linkedin2username`, `linkedint`, `linkfinder`, `linset`, `linux-exploit-suggester`, `linux-exploit-suggester.sh`, `linux-inject`, `linux-smart-enumeration`, `lisa.py`, `list-urls`, `littleblackbox`, `littlebrother`, `loadlibrary`, `local-php-security-checker`, `locasploit`, `lodowep`, `log-file-parser`, `log4j-bypass`, `log4j-scan`, `logkeys`, `logmepwn`, `loic`, `loki-scanner`, `lolbas`, `loot`, `lorg`, `lorsrf`, `lotophagi`, `lsrtunnel`, `lte-cell-scanner`, `luksipc`, `lulzbuster`, `lunar`, `luyten`, `lyricpass`

### M

`m3-gen`, `mac-robber`, `machinae`, `maclookup`, `magescan`, `magicrescue`, `magictree`, `maigret`, `mail-crawl`, `mailcat`, `mailsend-go`, `make-pdf`, `maketh`, `malboxes`, `malcom`, `malheur`, `malice`, `malicious-pdf`, `maligno`, `mallory`, `malmon`, `malscan`, `maltego`, `maltrail`, `maltrieve`, `malware-check-tool`, `malwareanalyser`, `malwaredetect`, `malybuzz`, `mana`, `mando.me`, `manspider`, `manticore`, `mantra`, `manul`, `mapcidr`, `mara-framework`, `marc4dasm`, `marshalsec`, `maryam`, `maskprocessor`, `massbleed`, `masscan-automation`, `massdns`, `massexpconsole`, `mat`, `matahari`, `matroschka`, `mausezahn`, `mbenum`, `mboxgrep`, `mdbtools`, `mdcrack`, `mdk3`, `mdns-recon`, `meanalyzer`, `medusa-ai`, `meg`, `melkor`, `memdump`, `memfetch`, `memimager`, `mentalist`, `mercury`, `merlin-server`, `metabigor`, `metacoretex`, `metafinder`, `metaforge`, `metagoofil`, `metame`, `metasploit-autopwn`, `meterssh`, `metoscan`, `mfcuk`, `mfsniffer`, `mft2csv`, `mftcarver`, `mftrcrd`, `mftref2name`, `mibble`, `microsploit`, `middler`, `mikrotik-npk`, `mildew`, `mimikatz`, `mimipenguin`, `mingsweeper`, `minimodem`, `minimysqlator`, `miranda-upnp`, `missidentify`, `missionplanner`, `mitm`, `mitm-relay`, `mitm6`, `mitmap`, `mitmap-old`, `mitmer`, `mitmf`, `mkbrutus`, `mkyara`, `mobiusft`, `mobsf`, `modifycerttemplate`, `modlishka`, `modscan`, `moloch`, `mongoaudit`, `monocle`, `monsoon`, `moonwalk`, `mooscan`, `morxbook`, `morxbrute`, `morxbtcrack`, `morxcoinpwn`, `morxcrack`, `morxkeyfmt`, `morxtraversal`, `morxtunel`, `mosca`, `mosquito`, `mots`, `motsa-dns-spoofing`, `mousejack`, `mp3nema`, `mptcp`, `mptcp-abuse`, `mqtt-pwn`, `mrkaplan`, `mrsip`, `mrtparse`, `ms-sys`, `msf-mpc`, `msfdb`, `msfenum`, `msmailprobe`, `mssqlrelay`, `mssqlscan`, `msvpwn`, `mtscan`, `mubeng`, `multiinjector`, `multimac`, `multiscanner`, `multitun`, `munin-hashchecker`, `muraena`, `mutator`, `mwebfp`, `mxtract`, `mybff`, `myjwt`, `mylg`, `myrescue`, `mysql2sqlite`

### N

`n1qlmap`, `naabu`, `nacker`, `naft`, `narthex`, `nasnum`, `navgix`, `nbname`, `nbnspoof`, `nbtenum`, `nbtool`, `ncpfs`, `necromant`, `needle`, `neglected`, `neighbor-cache-fingerprinter`, `nemesis`, `neo-regeorg`, `nerva`, `net-creds`, `netactview`, `netattack`, `netbios-share-scanner`, `netbus`, `netcommander`, `netcon`, `netdiscover`, `netexec-pingcastle`, `netexec`, `netkit-bsd-finger`, `netkit-rusers`, `netkit-rwho`, `netmap`, `netmask`, `netreconn`, `netripper`, `netscan`, `netscan2`, `netscout`, `netsed`, `netspionage`, `netstumbler`, `nettacker`, `network-app-stress-tester`, `networkmap`, `networkminer`, `netz`, `netzob`, `nexfil`, `nextnet`, `nfcutils`, `nfdump`, `nfex`, `nfspy`, `nfsshell`, `ngrok`, `nield`, `nili`, `nimbostratus`, `nimrm`, `nimux`, `nipe`, `nipper`, `nirsoft`, `nishang`, `njsscan`, `nkiller2`, `nmap-parse-output`, `nmbscan`, `nohidy`, `nomorexor`, `noriben`, `nosqlattack`, `nosqli`, `nosqli-user-pass-enum`, `nosqlmap`, `notspikefile`, `novahot`, `nox-framework`, `nray`, `nsdtool`, `nsearch`, `nsec3map`, `nsec3walker`, `nsntrace`, `nsoq`, `ntds-decode`, `ntdsxtract`, `ntfs-file-extractor`, `ntfs-log-tracker`, `ntlm-challenger`, `ntlm-scanner`, `ntlm-theft`, `ntlmrecon`, `ntlmv1-multi`, `ntp-fingerprint`, `ntp-ip-enum`, `ntpdos`, `nuclei`, `nuclei-templates`, `nullinux`, `nullscan`, `nxcrypt`, `nzyme`

### O

`o-saft`, `o365enum`, `o365spray`, `oat`, `obevilion`, `obexstress`, `obfs4proxy`, `objdump2shellcode`, `objection`, `oclhashcat`, `ocs`, `octopwnweb`, `office-dde-payloads`, `ofp-sniffer`, `ohrwurm`, `okadminfinder`, `oledump`, `ollydbg`, `omen`, `omnibus`, `omnihash`, `one-lin3r`, `onesixtyone`, `onetwopunch`, `onioff`, `oniongrok`, `onionscan`, `onionsearch`, `opendoor`, `openpuff`, `openrisk`, `openstego`, `opensvp`, `openvas`, `openwebrx`, `operative`, `ophcrack`, `orakelcrackert`, `origami`, `orjail`, `oscanner`, `osert`, `osfooler-ng`, `osi.ig`, `osint-spy`, `osinterator`, `osintgram`, `osslsigncode`, `ostinato`, `osueta`, `otori`, `outguess`, `outlook-webapp-brute`, `owabf`, `owasp-bywaf`, `owasp-zsc`, `owtf`

### P

`pack`, `packerid`, `packet-o-matic`, `packetq`, `packetsender`, `packit`, `pacu`, `pacumen`, `padbuster`, `padoracle`, `padre`, `pafish`, `pagodo`, `paketto`, `panhunt`, `panoptic`, `pappy-proxy`, `parameth`, `parampampam`, `paramspider`, `paranoic`, `paros`, `parse-evtx`, `parsero`, `pasco`, `pass-station`, `passdetective`, `passe-partout`, `passgan`, `passhunt`, `passivedns`, `pastejacker`, `pastemonitor`, `pasv-agrsv`, `patator`, `patchkit`, `pathzuzu`, `pax-oracle`, `payloadmask`, `payloadsallthethings`, `pblind`, `pbscan`, `pcapfex`, `pcapfix`, `pcapsipdump`, `pcapteller`, `pcapxray`, `pcileech`, `pcode2code`, `pcredz`, `pdblaster`, `pdf-parser`, `pdfbook-analyzer`, `pdfgrab`, `pdfid`, `pdfresurrect`, `pdfwalker`, `pdgmail`, `pe-bear`, `pe-sieve`, `peach`, `peach-fuzz`, `peass`, `peepdf`, `peepingtom`, `peframe`, `pemcrack`, `pemcracker`, `penbox`, `pencode`, `pentbox`, `pentestgpt`, `pentestly`, `pentmenu`, `pepe`, `pepper`, `periscope`, `persistencesniper`, `petools`, `pev`, `pextractor`, `pftriage`, `pgdbf`, `phantap`, `phantom-evasion`, `phantomcollect`, `phemail`, `phishery`, `phishingkithunter`, `phoneinfoga`, `phonesploit`, `phonia`, `phoss`, `photon`, `php-findsock-shell`, `php-malware-finder`, `php-mt-seed`, `php-rfi-payload-decoder`, `php-vulnerability-hunter`, `phpggc`, `phpsploit`, `phpstan`, `phpstress`, `phrasendrescher`, `pidense`, `pin`, `pingcastle`, `pinkerton`, `pintool`, `pintool2`, `pip3line`, `pipal`, `pipeline`, `pirana`, `pius-pi`, `pivotsuite`, `pixd`, `pixload`, `pkcrack`, `pkinittools`, `pkt2flow`, `plasma-disasm`, `platypus`, `plcscan`, `plecost`, `plown`, `plumber.py`, `plutil`, `pmacct`, `pmap`, `pmapper`, `pmcma`, `pmdump`, `pngcheck`, `pnscan`, `pocsuite`, `poison`, `poly`, `polyswarm`, `pompem`, `poracle`, `portia`, `portmanteau`, `portspoof`, `postenum`, `posttester`, `powercloud`, `powerfuzzer`, `powerlessshell`, `powermft`, `powerops`, `powershdll`, `powersploit`, `powerstager`, `pown`, `ppee`, `ppfuzz`, `ppmap`, `ppscan`, `pr0cks`, `prads`, `praeda`, `pre2k`, `preeny`, `pret`, `princeprocessor`, `procdump`, `procscope`, `proctal`, `procyon`, `profuzz`, `prometheus-firewall`, `promiscdetect`, `promptfoo`, `protos-sip`, `protosint`, `prowler`, `proxenet`, `proxify`, `proxybroker2`, `proxycheck`, `proxyp`, `proxyscan`, `ps1encode`, `pscan`, `pshitt`, `pspy`, `pstoreview`, `ptf`, `pth-toolkit`, `pulledpork`, `punk`, `punter`, `pupy`, `pureblood`, `puredns`, `pwcrack`, `pwd-hash`, `pwdlogy`, `pwdlyser`, `pwdump`, `pwfuzz-rs`, `pwnat`, `pwncat`, `pwncat-caleb`, `pwndora`, `pwndrop`, `pwned`, `pwned-search`, `pwnedornot`, `pwnedpasswords`, `pwnloris`, `pyadrecon`, `pyaxmlparser`, `pybozocrack`, `pydictor`, `pyersinia`, `pyew`, `pyexfil`, `pyfiscan`, `pyfuscation`, `pygpoabuse`, `pyinstaller`, `pyinstaller-hooks-contrib`, `pyinstxtractor`, `pyjfuzz`, `pykek`, `pymeta`, `pyminifakedns`, `pyrasite`, `pyrdp`, `pyrit`, `pyssltest`, `pytacle`, `pytbull`, `pythem`, `python-api-dnsdumpster`, `python-cymruwhois`, `python-flow.record`, `python-frida`, `python-frida-tools`, `python-google-streetview`, `python-ivre`, `python-keylogger`, `python-lief`, `python-mmbot`, `python-oletools`, `python-pcodedmp`, `python-peid`, `python-search-engine-parser`, `python-ssh-mitm`, `python-trackerjacker`, `python-uncompyle6`, `python-witnessme`, `python2-api-dnsdumpster`, `python2-capstone`, `python2-cymruwhois`, `python2-darts.util.lru`, `python2-exrex`, `python2-frida`, `python2-frida-tools`, `python2-google-streetview`, `python2-hpfeeds`, `python2-ivre`, `python2-jsbeautifier`, `python2-ldapdomaindump`, `python2-minidump`, `python2-minikerberos`, `python2-oletools`, `python2-pcodedmp`, `python2-peepdf`, `python2-ropgadget`, `python2-shodan`, `python2-utidylib`

### Q

`qark`, `qbdi`, `qradiolink`, `qrgen`, `qrljacker`, `qsreplace`, `quark-engine`, `quickrecon`, `quicksand-lite`, `quickscope`

### R

`rabid`, `raccoon`, `radare2-keystone`, `radare2-unicorn`, `radiography`, `rainbowcrack`, `ranger-scanner`, `rapidscan`, `rasenum`, `ratproxy`, `rats`, `raven`, `rawr`, `rawsec-cli`, `rbac-lookup`, `rbasefind`, `rbkb`, `rbndr`, `rcracki-mt`, `rcrdcarver`, `rdesktop-brute`, `rdp-cipher-checker`, `rdp-sec-check`, `rdpassspray`, `rdwatool`, `rebind`, `recaf`, `recentfilecache-parser`, `recollapse`, `recomposer`, `recon-ng`, `reconnoitre`, `reconscan`, `recoverdm`, `recoverjpeg`, `recsech`, `recuperabit`, `red-hawk`, `redasm`, `redeye`, `redfang`, `redirectpoison`, `redpoint`, `redress`, `redsocks`, `reelphish`, `regeorg`, `regipy`, `reglookup`, `regreport`, `regripper`, `regrippy`, `regview`, `rej`, `rekall`, `relay-scanner`, `remot3d`, `remote-method-guesser`, `replayproxy`, `reptor`, `resourcehacker`, `responder`, `restler-fuzzer`, `retdec`, `retire`, `reverseip`, `revipd`, `revsh`, `rex`, `rext`, `rfcat`, `rfcrack`, `rfidiot`, `rfidtool`, `rhodiola`, `richsploit`, `rickshell`, `ridenum`, `ridrelay`, `rifiuti2`, `rinetd`, `ripdc`, `rita`, `riwifshell`, `rlogin-scanner`, `rmiscout`, `roadlib`, `roadoidc`, `roadrecon`, `roadtx`, `rogue-mysql-server`, `roguehostapd`, `rombuster`, `rookie`, `rootbrute`, `ropeadope`, `ropeme`, `roputils`, `routerhunter`, `rp`, `rpak`, `rpcsniffer`, `rpctools`, `rpdscan`, `rpivot`, `rr`, `rrs`, `rsactftool`, `rsakeyfind`, `rsatool`, `rshack`, `rsmangler`, `rspet`, `rtfm`, `rtl`, `rtl-wmbus`, `rtl8814au-dkms-git`, `rtlamr`, `rtlizer`, `rtlsdr-scanner`, `rtp-flood`, `rtpbreak`, `rubilyn`, `ruler`, `rulesfinder`, `rupture`, `rustbuster`, `rustcat`, `rusthound`, `rusthound-ce`, `rustpad`, `rvi-capture`, `rww-attack`

### S

`s3-fuzzer`, `s3enum`, `s3scanner`, `safecopy`, `sagan`, `sakis3g`, `saleae-logic`, `sambascan`, `samdump2`, `samesame`, `samplicator`, `samydeluxe`, `sandcastle`, `sandmap`, `sandsifter`, `sandy`, `saruman`, `sasm`, `savvycan`, `sawef`, `sb0x`, `sbd`, `sc-make`, `scalpel`, `scamper`, `scanless`, `scannerl`, `scanqli`, `scansploit`, `scanssh`, `scap-security-guide`, `scap-workbench`, `scavenger`, `sccmhunter`, `schnappi-dhcp`, `scout2`, `scoutsuite`, `scrape-dns`, `scratchabit`, `screamer`, `scrounge-ntfs`, `scrying`, `sctpscan`, `sdn-toolkit`, `sdnpwn`, `sdrangel`, `sdrpp`, `sdrsharp`, `sdrtrunk`, `sea`, `search1337`, `seat`, `seccomp-tools`, `seclists`, `second-order`, `secretfinder`, `secscan`, `secure-delete`, `secure2csv`, `see-surf`, `seeker`, `seekr`, `sees`, `semgrep`, `sensepost-xrdp`, `sentrypeer`, `sergio-proxy`, `serialbrute`, `serializationdumper`, `server-status-pwn`, `sessionlist`, `set`, `seth`, `setowner`, `sfuzz`, `sgn`, `sh00t`, `sha1collisiondetection`, `shad0w`, `shadowexplorer`, `shadowfinder`, `shard`, `shareenum`, `sharesniffer`, `sharpfuzz`, `shed`, `shellcode-compiler`, `shellcode-factory`, `shellcodecs`, `shellen`, `shellerator`, `shellinabox`, `shelling`, `shellme`, `shellnoob`, `shellpop`, `shellsploit-framework`, `shellter`, `shellz`, `sherlock`, `sherlocked`, `shhgit`, `shitflood`, `shocker`, `shodanhat`, `shootback`, `shortfuzzy`, `shortscan`, `shosubgo`, `shreder`, `shuffledns`, `shuji`, `sickle`, `sidguesser`, `sigma`, `sign`, `sigploit`, `sigspotter`, `sigthief`, `silenteye`, `silenttrinity`, `silk`, `simple-ducky`, `simple-lan-scan`, `simple-lan-scan3`, `simpleemailspoofer`, `simplify`, `simplyemail`, `simtrace2`, `sinfp`, `siparmyknife`, `sipbrute`, `sipcrack`, `sipffer`, `sipi`, `sipp`, `sippts`, `sipsak`, `sipscan`, `sipshock`, `sipvicious`, `sireprat`, `sitadel`, `sitediff`, `sj`, `sjet`, `skipfish`, `skiptracer`, `skul`, `skydive`, `skyjack`, `skype-dump`, `skypefreak`, `slackpirate`, `sleuthql`, `slipit`, `slither`, `sliver`, `sloth-fuzzer`, `slowloris`, `slowloris-py`, `slurp-scanner`, `smali-cfgs`, `smalisca`, `smap`, `smap-scanner`, `smartphone-pentest-framework`, `smbbf`, `smbclient-ng`, `smbcrunch`, `smbexec`, `smbmap`, `smbrelay`, `smbspider`, `smbsr`, `smod`, `smplshllctrlr`, `smtp-fuzz`, `smtp-test`, `smtp-user-enum`, `smtp-vrfy`, `smtpmap`, `smtpscan`, `smtptester`, `smtptx`, `smuggler`, `smuggler-py`, `sn00p`, `sn1per`, `snallygaster`, `snapception`, `snare`, `snarf-mitm`, `sniff-probe-req`, `sniffer`, `sniffjoke`, `sniffles`, `snitch`, `snmp-brute`, `snmp-fuzzer`, `snmpattack`, `snmpcheck`, `snmpenum`, `snmpscan`, `snoopbrute`, `snoopy-ng`, `snort`, `snow`, `snowman`, `snscan`, `snscrape`, `snuck`, `snyk`, `soapui`, `social-analyzer`, `social-mapper`, `social-vuln-scanner`, `socialfish`, `socialpwned`, `socialscan`, `socketfuzz`, `sockstat`, `sonar-scanner`, `soot`, `sooty`, `sourcemapper`, `spade`, `spaf`, `sparrow-wifi`, `sparta`, `spartan`, `sparty`, `spectools`, `speedpwn`, `spektrum`, `spf`, `spfmap`, `spiderfoot`, `spiderpig-pdffuzzer`, `spiga`, `spike-fuzzer`, `spike-proxy`, `spipscan`, `sploitctl`, `sploitego`, `spoofcheck`, `spooftooph`, `spoofy`, `spookflare`, `spotbugs`, `spray365`, `spraycharles`, `sprayhound`, `sprayingtoolkit`, `spraykatz`, `sps`, `spyse`, `sqid`, `sqlbrute`, `sqldict`, `sqlivulscan`, `sqlninja`, `sqlpat`, `sqlping`, `sqlpowerinjector`, `sqlsus`, `sr`, `ssdp-scanner`, `ssh-honeypot`, `ssh-mitm`, `ssh-privkey-crack`, `ssh-user-enum`, `sshatter`, `sshfuzz`, `sshprank`, `sshscan`, `sshtrix`, `ssl-hostname-resolver`, `sslcaudit`, `ssldump`, `ssllabs-scan`, `sslmap`, `sslnuke`, `sslscan2`, `sslsniff`, `sslstrip`, `sslyze`, `ssma`, `ssrf-proxy`, `ssrf-sheriff`, `ssrfmap`, `sstimap`, `stackflow`, `stacoan`, `stacs`, `staekka`, `stardox`, `starttls-mitm`, `statsprocessor`, `stegcracker`, `stegdetect`, `stegolego`, `stegosip`, `stegseek`, `stegsolve`, `stenographer`, `stepic`, `stews`, `sticky-keys-hunter`, `stig-viewer`, `stompy`, `stoq`, `storm-ring`, `stowaway`, `streamfinder`, `striker`, `stringsifter`, `striptls`, `strutscan`, `stunner`, `sub7`, `subbrute`, `subdomainer`, `subfinder`, `subjack`, `subjs`, `sublert`, `sublist3r`, `subover`, `subscraper`, `subterfuge`, `subzy`, `sucrack`, `suid3num`, `sulley`, `superscan`, `suricata`, `suricata-verify`, `svn-extractor`, `swamp`, `swap-digger`, `swarm`, `swfintruder`, `syborg`, `sylkie`, `syms2elf`, `synflood`, `synner`, `synscan`, `syringe`, `sysinternals-suite`

### T

`t50`, `tabi`, `tachyon-scanner`, `tactical-exploitation`, `taipan`, `takeover`, `talon`, `taof`, `targetedkerberoast`, `tbear`, `tcgetkey`, `tchunt-ng`, `tcpcat`, `tcpcontrol-fuzzer`, `tcpcopy`, `tcpdstat`, `tcpextract`, `tcpjunk`, `tcptrace`, `tcptraceroute`, `tcpwatch`, `tcpxtract`, `teamsuserenum`, `teardown`, `tekdefense-automater`, `tell-me-your-secrets`, `tempomail`, `termineter`, `tfsec`, `tftp-bruteforce`, `tftp-fuzz`, `tftp-proxy`, `tgcd`, `thc-keyfinder`, `thc-pptp-bruter`, `thc-smartbrute`, `thc-ssl-dos`, `thcrut`, `thedorkbox`, `thefatrat`, `thefuzz`, `theharvester`, `themole`, `thezoo`, `threat-dragon`, `threatspec`, `thumbcacheviewer`, `tidos-framework`, `tiger`, `tilt`, `timegen`, `timeverter`, `tinfoleak`, `tinfoleak2`, `tinja`, `titus`, `tls-attacker`, `tls-fingerprinting`, `tls-map`, `tls-prober`, `tlsenum`, `tlsfuzzer`, `tlshelpers`, `tlspretense`, `tlssled`, `tlsx`, `tnscmd`, `token-hunter`, `token-reverser`, `tomcatwardeployer`, `topera`, `tor-autocircuit`, `tor-browser`, `tor-router`, `torcrawl`, `torctl`, `torpy`, `torshammer`, `tpcat`, `tplmap`, `trape`, `traxss`, `treasure`, `trevorproxy`, `trevorspray`, `trid`, `trinity`, `triton`, `trixd00r`, `truecrack`, `truegaze`, `truehunter`, `trufflehog`, `trusttrees`, `tsh`, `tsh-sctp`, `ttpassgen`, `tunna`, `turner`, `tweets-analyzer`, `tweetshell`, `twint`, `twofi`, `typo3scan`, `tyton`

### U

`u3-pwn`, `uacme`, `uatester`, `uberfile`, `ubertooth`, `ubiquiti-probing`, `ubitack`, `udis86`, `udork`, `udp-hunter`, `udpastcp`, `udptunnel`, `udsim`, `uefi-firmware-parser`, `uff`, `ufo-wardriving`, `ufonet`, `uhoh365`, `ultimate-facebook-scraper`, `umap`, `umit`, `unblob`, `uncaptcha2`, `uncover`, `undbx`, `unfurl`, `unibrute`, `unicorn-powershell`, `unicornscan`, `unifuzzer`, `uniofuzz`, `uniscan`, `unisec`, `unix-privesc-check`, `unsecure`, `unstrip`, `untwister`, `upnp-pentest-toolkit`, `upnpscan`, `uppwn`, `uptux`, `urlcrazy`, `urldigger`, `urlextractor`, `urlview`, `urx`, `usb-canary`, `usbrip`, `user-scanner`, `username-anarchy`, `usernamer`, `userrecon`, `userrecon-py`, `usnjrnl2csv`, `usnparser`, `uw-loveimap`, `uw-offish`, `uw-udpscan`, `uw-zone`

### V

`v3n0m`, `valhalla-api`, `vane`, `vanguard`, `vault-scanner`, `vba2graph`, `vbrute`, `vbscan`, `vbsmin`, `vcsmap`, `veil`, `veles`, `venom`, `verinice`, `vfeed`, `vhostscan`, `videosnarf`, `villain`, `vinetto`, `viper`, `vipermonkey`, `viproy-voipkit`, `virustotal`, `visql`, `visualize-logs`, `vivisect`, `vlan-hopping`, `vlany`, `vmap`, `vmcloak`, `vnak`, `vnc-bypauth`, `vncrack`, `voiper`, `voiphopper`, `voipong`, `volafox`, `volana`, `volatility-extra`, `voltron`, `vpnpivot`, `vsaudit`, `vscan`, `vstt`, `vsvbp`, `vt-cli`, `vulmap`, `vulnerabilities-spider`, `vulnx`, `vuls`, `vulture-black`

### W

`w13scan`, `w3af`, `wafninja`, `wafp`, `wafpass`, `wafw00f`, `waidps`, `waldo`, `wapiti`, `wascan`, `waybackpack`, `waybackurls`, `waymore`, `wayparam`, `wcc`, `wce`, `wcvs`, `wdict`, `web-soul`, `web2ldap`, `webacoo`, `webanalyze`, `webborer`, `webenum`, `webexploitationtool`, `webfixy`, `webhandler`, `webhunter`, `webkiller`, `webpwn3r`, `webrute`, `webscarab`, `websearch`, `webshag`, `webshells`, `webslayer`, `websockify`, `webspa`, `websploit`, `webtech`, `webxploiter`, `weebdns`, `weeman`, `weevely`, `weirdaal`, `wepbuster`, `wesng`, `wfuzz`, `whapa`, `whatbreach`, `whatportis`, `whatsmyname`, `whatwaf`, `whatweb`, `whichcdn`, `whispers`, `whitewidow`, `whoxyrm`, `wifi-autopwner`, `wifi-honey`, `wifi-monitor`, `wifi-pumpkin`, `wifibroot`, `wifichannelmonitor`, `wificurse`, `wifijammer`, `wifiphisher`, `wifiscanmap`, `wifitap`, `wig`, `wikigen`, `wildpwn`, `windapsearch`, `windivert`, `windows-binaries`, `windows-exploit-suggester`, `windows-prefetch-parser`, `windows-privesc-check`, `windowsspyblocker`, `winexe`, `winfo`, `winhex`, `winpwn`, `winrelay`, `wireless-ids`, `wirouter-keyrec`, `witchxtool`, `wlan2eth`, `wmat`, `wmbusmeters`, `wmd`, `wmi-forensics`, `wnmap`, `wol-e`, `wolpertinger`, `wondershaper`, `wordbrutepress`, `wordlistctl`, `wordlister`, `wordpot`, `wordpress-exploit-framework`, `wordpresscan`, `wpa-bruteforcer`, `wpa2-halfhandshake-crack`, `wpbf`, `wpbrute-rpc`, `wpbullet`, `wpforce`, `wpintel`, `wpprobe`, `wpseku`, `wpsik`, `wpsweep`, `wreckuests`, `ws-attacker`, `wscript`, `wsfuzzer`, `wssip`, `wsuspect-proxy`, `wups`, `wuzz`, `wxhexeditor`, `wyd`

### X

`x-rsa`, `x-scan`, `x64dbg`, `x8`, `xcat`, `xcavator`, `xcname`, `xerosploit`, `xfltreat`, `xmlrpc-bruteforcer`, `xorbruteforcer`, `xorsearch`, `xpire-crossdomain-scanner`, `xpl-search`, `xplico`, `xprobe2`, `xray`, `xrop`, `xspear`, `xspy`, `xsrfprobe`, `xss-freak`, `xsscon`, `xsscrapy`, `xsser`, `xssless`, `xsspy`, `xsss`, `xssscan`, `xsssniper`, `xsstracer`, `xsstrike`, `xssya`, `xwaf`, `xxeinjector`, `xxeserv`, `xxexploiter`, `xxxpwn`, `xxxpwn-smart`

### Y

`yaaf`, `yaf`, `yasat`, `yasca`, `yasuo`, `yate-bts`, `yawast`, `yay`, `ycrawler`, `yersinia`, `yeti`, `yinjector`, `ysoserial`

### Z

`zackattack`, `zarn`, `zarp`, `zdns`, `zeek`, `zeek-aux`, `zelos`, `zeratool`, `zerowine`, `zeus`, `zeus-scanner`, `zgrab`, `zgrab2`, `zipdump`, `zipexec`, `zirikatu`, `zizzania`, `zond`, `zsteg`, `zulu`, `zulucrypt`, `zykeys`

## Kali Linux Tools

_Sumber: GeeksforGeeks — Last Updated 17 Nov 2025_

Kali Linux is a Linux based operating system, mostly used in penetration testing. Kali.org has recently released its new update with some extra functionalities. There are different types of tools that are present in Kali Linux to perform different operations.

### Types of tools in Kali Linux

Kali Linux offers multiple types of tools, each designed for specific cybersecurity tasks such as scanning, exploitation, and forensics.

### 1. Information Gathering

These software or applications have a job of collecting and formatting the data in a form that could further be used. This is similar to cookies used by different websites or your browsing history used by Google to personalize every advertisement and providing the best services to you. Kali operating system provides these tools to the developer and penetration testing community to help in gathering and formulating captured data. Some of the tools are:

- Nmap
- Zenmap
- Stealth scan
- dmitry
- maltego

Nmap is the most famous in these tools. Go to "Applications" then in "Information Gathering", you will find these tools.

### 2. Vulnerability Analysis

Vulnerability is a state or condition of being exposed to the possibility of being attacked or harmed in one or the other way. These tools are used to check a system or machine for any kind of flow and vulnerability available in them, which could lead to any security breach and data loss. These tools also help in fixing those vulnerability as identification make the user aware of the flow. For example: If windows release its new operating system, before providing it into the end-user they send for vulnerability analysis and fixes. Some of the tools:

- Bed
- Ohrwurm
- Powerfuzzer
- Sfuzz
- Siparmyknife
- nikto

All these tools are very common in the community. Go to "Applications" then in "Vulnerability Analysis", you will find these tools.

### 3. Web Application Analysis

Web Application is a dynamic response web page that helps in a better and interactive client-server relationship. These tools identify and access websites through the browser to check any bug or loophole present, which could lead any information or data to lose. For example, there is a website with a payment gateway then these web analyzers check if sufficient authentication and authorization present of the site. These web application uses:

- SQL injections
- Denial of service
- URL manipulation

Some of the tools are:

- Burpsuite
- Httrack
- Sqlmap
- Vega
- Webscarab
- Wpscan
- zap
- skipfish

Burpsuite, vega, and web scarab are some most famous tools. Go to "Applications" then in "Web Application Analysis", you will find these tools.

### 4. Database Assessment

These applications are made to access the database and analyze it for different attacks and security issues. These assessment shows some opportunities for improvement and changes. They develop a report of the analysis done on the database system. They perform:

- Configuration checking
- Examining user account
- Privilege and role grants
- Authorization control
- Key management
- Data encryption

Some of the tools are:

- Bbqsl
- Jsql injection
- Oscanner
- Sqlmap
- Sqlninja
- Tmscmd10g

Sqlmap is the most famous database assessment tool. This tool injects SQL injection for scanning, detecting, and exploitation. Go to "Applications" then in "Database Assessment", you will find these tools.

### 5. Password Attacks

These are basically a collection of tools that could handle the wordlist or password list to be checked on any login credentials through different services and protocols. Some tools are wordlist collectors and some of them are the attacker. Some of the tools are:

- Cewl
- Crunch
- Hashcat
- John
- Johnny
- Medusa
- ncrack

John the Ripper and Medusa are the most famous tools. Go to "Applications" then in "Password Attacks", you will find these tools.

### 6. Wireless Attacks

These tools are wireless security crackers, like breaking wifi – routers, working and manipulating access points. Wireless attacks are not limited to password cracking these are also used in information gathering and knowing behavior of victims over the internet. For example, the Victim is connected to a compromised access point or a fake access point then it can be used as a Man-in-The-Middle attack. Some of the tools are:

- Aircrack-ng
- Fern- wifi –cracker
- Kismet
- Ghost Phisher
- wifite

Aircrack-ng and Ghost Phisher are the most famous tools. Go to "Applications" then in "Wireless Attacks", you will find these tools.

### 7. Reverse Engineering

Reverse Engineering is to break down the layers of the applications or software. This is used in creating cracks and patches for different software and services. These tools reach the source code of the application, understand its working and manipulate according to needs. For example, Reverse engineering tools are also used by High-End companies to know the logic and idea behind the software. Some of the tools are:

- Apktools
- Ollydbg
- Flasm
- nasm shell

Most famous tools are ollydbg and apltools. Go to "Application" then in "Reverse Engineering", you will find these tools.

### 8. Exploitation Tools

These tools are used to exploit different systems like personal computers and mobile phones. These tools can generate payloads for the vulnerable system and through those payloads information from the devices can be exploited. For example, the Victim’s system is compromised using payloads over internet or installing it if physically accessible. Some of the tools are:

- Armitage
- Metasploit
- Searchsploit
- Beef xss framework
- termineter
- Social engineering toolkit(root)

The most famous tool is Metasploit (there are courses to learn Metasploit alone). Go to "Applications" then in "Exploitation Tools", you will find these tools.

### 9. Sniffing and Spoofing

Secretly accessing any unauthorized data over network is sniffing. Hiding real identity and creating fake identity and use it for any illegal or unauthorized work is spoofing. IP spoofing and MAC spoofing are two famous and mostly used attacks. Some of the tools are:

- Wireshark
- Bettercap
- Ettercap
- Hamster
- Driftnet
- responder
- macchanger

The most used tool is Wireshark. Go to "Applications" then in "Sniffing and Spoofing", you will find these tools.

### 10. Post Exploitation

These tools use back doors to get back to the vulnerable system i.e. to maintain access to the machine. As the name suggests these are useful or mostly used after an attack has previously been made on the victim’s machine. For example, After an attack victim removed the vulnerability from the system, in this situation if attacker wants to access data again, then these tools are helpful. Some of the tools are:

- MSF
- Veil –Pillage framework
- Powersploit
- Powershell empire

The most famous tool is Powersploit. Go to "Applications" then in "Post Exploitation Tools", you will find these tools.

### 11. Forensics

These tools are used by forensic specialist to recover information from any system or storage devices. This helps in collecting information during evidence searching for any cybercrime. Some of the tools are:

- Autopsy
- Binwalk
- Galleta
- Hashdeep
- Volafox
- Volatility

The most famous tool is Autopsy, it has also been used by security forces, many judicial and investigating officials. Go to "Applications" then in "Forensics", you will find these tools.

### 12. Reporting Tools

After all the assessment and vulnerability testing analysts have to report all those to the client in an organised and authenticated way. These tools develop statistics and information to help in analysing. Some of the tools are:

- Dradis
- Faraday IDE
- Pipal
- Magictree
- metagoofil

Most famous tools are faraday, Dradis, and Pipal. Go to "Applications" then in "Reporting Tools", you will find these tools.

### 13. Social Engineering

As the name suggests these tools generate similar services that people use in daily life and extract personal information using those fake services. These tools use and manipulate human behavior for information gathering. For example, Phishing is one of the example of social engineering, in this, a similar looking home page of any social platform is created and then login details are compromised. Some of the tools are:

- SET
- Backdoor-f
- U3-pwn
- Ghost Phisher
- msf payload creator
- SET(social engineering toolkit)

The most famous social engineering tool is SET. Go to "Applications" then in "Social Engineering Tools", you will find these tools.
