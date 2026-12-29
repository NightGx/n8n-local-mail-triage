# Local AI Email Triage, Security Alerting & Daily Digest (n8n + Ollama)

A 100% self-hosted, privacy-first email triage, cybersecurity alerting, and evening digest pipeline combining **n8n**, **Ollama**, **Wake-on-LAN**, and **Discord Webhooks** across a two-tier, two-stage hybrid homelab architecture (**V2 — Daily Mail Digest & VRAM Fallback**).

---

## Overview & Objectives

- **Zero Cloud Leakage:** Every email body, sender address, JSONL buffer entry, and inference prompt remains strictly inside the local network. No external LLM APIs are used.
- **Two-Stage JSONL Buffer Architecture:**
  - **Stage 1 (Real-Time Triage):** Continuous IMAP classification (`24/7`) routes emails into folders, triggers instant security alerts for suspicious logins, and appends a compact structured entry to `/data/digest/daily_emails.jsonl`.
  - **Stage 2 (`Daily Mail Digest`):** Every evening, a scheduled batch workflow aggregates the day's JSONL entries by category (`alert`, `news`, `promo`, `facture`, `jeux`, `deleted`), synthesizes a cohesive daily summary via Ollama, posts a rich Discord Digest Embed (with real-time notification status badges `✅`/`⚠️` on alerts), and purges the buffer.
- **On-Demand GPU Power Efficiency & Automatic VRAM Fallback:** Routine classification runs 24/7 on a low-power Debian server CPU (`qwen2.5:3b`). The GPU workstation wakes via Wake-on-LAN only for `URGENT` security checks or the evening `Daily Mail Digest` (`qwen3:14b`). If VRAM is already occupied (for example during an active gaming session), synthesis automatically falls back to lightweight models (`qwen2.5:7b` / `qwen2.5:3b`).
- **Resilient JSON Guardrails:** A JavaScript post-processor strips Markdown code fences, validates JSON syntax, and forces escalation to the 14B model whenever confidence drops below `80%` (or `< 92%` for `SPAM`).
- **Dual-Boot Safety (Arch Linux / Windows 11):** `scripts/arch-power.sh` detects when Windows 11 is booted instead of Arch Linux and exits cleanly with a dedicated status code (`2`) without blocking either workflow or issuing invalid shutdown commands.

---

## Hybrid Two-Tier Architecture

| Tier | Host / OS | Hardware | Role & AI Workload | Availability |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1** | Debian 13 (`debian-server`) | AMD Ryzen 5 5500, 16 GB RAM | Docker stack (`n8n` + `ollama-server`), continuous IMAP listener, fast JSON pre-triage with `qwen2.5:3b` (`OLLAMA_NUM_PARALLEL=1`, `OLLAMA_KEEP_ALIVE=24h`), TLS IMAP folder routing, JSONL buffer persistence (`/srv/data/mail-digest:/data/digest`), evening `Schedule Trigger` | **24/7** |
| **Tier 2** | Arch Linux Workstation (Dual-Boot Windows 11) | AMD RX 6750 XT (12 GB VRAM) | Woken on demand via Wake-on-LAN (`enp9s0`, `Wake-on: g`), contextual threat analysis & evening digest synthesis with `qwen3:14b` (`num_ctx: 4096`, `"think": false`) and automatic VRAM fallback (`qwen2.5:7b` / `qwen2.5:3b`) | **On demand** |

### Two-Stage Decision & Digest Pipeline

```mermaid
flowchart TD
    subgraph S1["Stage 1: Workflow 1 — Real-Time IMAP Triage & JSONL Logger"]
        A["Email Trigger (IMAP)"] --> B["Tier 1: Basic LLM Chain (Debian CPU - qwen2.5:3b strict JSON)"]
        B --> C["Resilient JS Parser & Guardrail"]
        C -->|"Invalid JSON OR confiance < 80 OR (SPAM and confiance < 92)"| D["Force categorie_finale = URGENT"]
        C -->|"Confidence >= 80"| E["Switch on categorie_finale"]
        D --> E

        E -->|"SPAM"| F1["IMAP TLS: Copy to Trash + Expunge"]
        E -->|"FACTURE"| F2["IMAP TLS: Move to FACTURES"]
        E -->|"JEUX"| F3["IMAP TLS: Move to JEUX"]
        E -->|"PROMO"| F4["IMAP TLS: Move to PROMO"]
        E -->|"NEWSLETTER"| F5["IMAP TLS: Move to NEWSLETTERS"]
        E -->|"URGENT"| G["SSH: sudo /opt/n8n-stack/arch-power.sh wake"]

        G --> H{"Ping OK but SSH (22) & Ollama (11434) closed?"}
        H -->|"Yes after DUALBOOT_GRACE_SEC (Windows 11)"| I["Exit code 2 -> ARCH_POWER_JSON tier=local"]
        H -->|"No: Arch Linux + Ollama ready (code 0)"| P1["SSH forced-command: arch-wol-agent probe (VRAM + game + RocketLeague.exe)"]
        I --> SW1["Select/Switch Security Tier (14b / 7b / local)"]
        P1 --> SW1
        SW1 -->|"14b (qwen3:14b, think: false)"| J["Tier 2: Arch :11434/api/chat (14B -> error fallback 7B -> 3B)"]
        SW1 -->|"7b (qwen2.5:7b)"| J
        SW1 -->|"local (qwen2.5:3b)"| J2["Tier 1: Debian ollama-server:11434/api/chat (0% Arch GPU)"]
        J2 --> K

        J --> K{"If: alerte_discord_requise === true?"}
        K -->|"true (Suspicious login or critical event)"| L["Real-Time Discord Webhook Node (Embed #E74C3C, On Error: Continue)"]
        K -->|"false (Legitimate activity)"| M["SSH: sudo /opt/n8n-stack/arch-power.sh shutdown"]
        L --> M

        F1 --> Z1["Append JSONL Entry (fs): /data/digest/daily_emails.jsonl"]
        F2 --> Z1
        F3 --> Z1
        F4 --> Z1
        F5 --> Z1
        M --> Z1
    end

    subgraph S2["Stage 2: Workflow 2 — Daily Mail Digest (Evening Batch)"]
        T["Schedule Trigger (Evening Cron)"] --> ROT["Atomic rotation: mv daily_emails.jsonl -> daily_emails.jsonl.processing"]
        ROT --> R["Read .processing + keep only entries from the last 24h (Node.js fs)"]
        R -->|"Empty / No recent entries"| X["Delete .processing & Exit Cleanly (Skip Digest)"]
        R -->|"Entries Present"| GRP["Group by Category: alert, news, promo, facture, jeux, deleted"]
        GRP --> W2["Wake Up (WoL): arch-power.sh wake + arch-wol-agent probe"]
        W2 --> SW2["Select/Switch Model Tier (14b / 7b / local)"]
        SW2 -->|"14b"| LLM["Arch qwen3:14b (think: false, num_ctx: 4096)"]
        SW2 -->|"7b"| FB1["Arch qwen2.5:7b (num_ctx: 4096)"]
        SW2 -->|"local"| FB2["Debian ollama-server qwen2.5:3b (0% Arch GPU)"]
        LLM -->|"Error / OOM"| FB1
        FB1 -->|"Error / OOM"| FB2
        LLM -->|"Success"| SD2["Shutdown (WoL): arch-power.sh shutdown (arch-wol-agent -> safe-wol-shutdown)"]
        FB1 --> SD2
        FB2 --> SD2
        SD2 --> EMB["Format Rich Discord Digest Embed (Direct node refs, 6 Categories, ✅/⚠️)"]
        EMB --> DISC2["Post Daily Digest Embed to Discord Webhook"]
        DISC2 --> PURGE["Cleanup Digest: delete daily_emails.jsonl.processing"]
    end
```

---

## Two-Stage JSONL Buffer Design

To decouple real-time IMAP routing from evening summarization without introducing an external database, **Workflow 1** and **Workflow 2** communicate through a shared append-only JSON Lines buffer:

- **Host Path (Debian 13):** `/srv/data/mail-digest/daily_emails.jsonl`
- **Container Path (`n8n`):** `/data/digest/daily_emails.jsonl`
- **Docker Bind Mount:** `/srv/data/mail-digest:/data/digest`
- **Required n8n Env Flag:** `NODE_FUNCTION_ALLOW_BUILTIN=tls,net,fs` (enables Node's built-in `fs` module inside n8n `Code` nodes alongside `tls` and `net` for IMAP).

### JSONL Record Schema

Each processed email appends one single-line JSON object to `/data/digest/daily_emails.jsonl`:

```json
{
  "timestamp": "2026-12-02T18:10:04.120Z",
  "category": "alert",
  "entity": "Steam Guard",
  "summary": "New login attempt flagged outside expected home region; real-time alert dispatched.",
  "url": "https://mail.google.com/mail/u/0/#inbox/...",
  "notified_realtime": true
}
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `timestamp` | ISO-8601 string | UTC/local timestamp recorded when Workflow 1 finished processing the email |
| `category` | string | Normalized digest bucket: `alert`, `news`, `promo`, `facture`, `jeux`, or `deleted` |
| `entity` | string | Sender brand, service name, or primary actor extracted during triage |
| `summary` | string | Concise one-line summary of the email content |
| `url` | string | Direct reference/deep link (or empty string if unavailable) |
| `notified_realtime` | boolean | `true` if a real-time Discord `#E74C3C` alert was successfully delivered; `false` otherwise |

### Category Grouping, Alert Audit & Atomic Buffer Rotation

1. **Atomic Rotation & Grouping:** At scheduled evening execution, Workflow 2 first renames (`fs.renameSync`, i.e. an atomic `mv`) `/data/digest/daily_emails.jsonl` to `daily_emails.jsonl.processing`, so emails triaged while the LLM is running keep appending to a fresh `daily_emails.jsonl`. It then reads the `.processing` file, drops entries whose `timestamp` is older than 24 hours (safety guard against replaying previous days), ignores malformed/blank lines safely, and groups items across all 6 digest buckets: `alert`, `news`, `promo`, `facture`, `jeux`, and `deleted`.
2. **Real-Time Notification Status (`✅` / `⚠️`):** Every `alert` item rendered in the Discord Digest Embed displays whether Stage 1 already notified Discord in real time (`✅` when `notified_realtime === true`, `⚠️` when `notified_realtime === false`, e.g., if Tier 2 was in Windows 11 dual-boot or a webhook call failed).
3. **Safe Cleanup & Permissions:** `daily_emails.jsonl.processing` is deleted by the final `Cleanup Digest` node **only after** the Discord Digest Embed has been delivered. If a run fails earlier, the `.processing` file is kept and merged into the next run (the 24h guard discards stale entries), so no day's entries are lost on transient network or LLM errors. On the Debian host, `/srv/data/mail-digest` must be owned by `1000:1000` (matching the `node` user inside the official `n8n` container).

---

## Automatic VRAM Fallback & Gaming Coexistence

The Tier 2 Arch Linux workstation runs a **12 GB VRAM AMD RX 6750 XT** (`qwen3:14b` consumes roughly `9.3 GB` VRAM with `num_ctx: 4096`). Both **Workflow 1** (`URGENT` security checks) and **Workflow 2** (`Daily Mail Digest`) perform **proactive GPU probing before loading any model** so an active game or compositor is never crashed by VRAM exhaustion:

1. **Read-Only GPU Probe (`arch-wol-agent probe`):** Right after `arch-power.sh wake` confirms Ollama is reachable, it calls the forced-command SSH dispatcher `arch-wol-agent probe [pattern]` (no `sudo` on Arch). The probe reads `/sys/class/drm/card*/device/mem_info_vram_{total,used}`, adds back Ollama's currently loaded `size_vram` from `/api/ps` (so resident models never self-block), averages 3 samples of `gpu_busy_percent` (0.2 s apart), checks active game processes (`gamescope`, `reaper`, `wine64-preloader`), and checks excluded processes via `GPU_EXCLUDE_PROCS` (default: `RocketLeague.exe`, case-insensitive, matched via `ENVIRON` with self-match filtering).
2. **Wallpaper-Engine-Safe 3-Tier Decision (`ARCH_POWER_JSON`):**
   - **Excluded process running** (e.g., `RocketLeague.exe`) → **`local`** (`reason: "excluded_process_active"`, zero Arch GPU usage, zero FPS impact).
   - **No game running** *(animated desktop / Wallpaper Engine keeps `gpu_busy_percent` elevated, so load is ignored here)*: `vram_free_mb >= 9800` (`VRAM_MIN_14B_MB`) → **`14b`** (`qwen3:14b`); `>= 6800` (`VRAM_MIN_7B_MB`) → **`7b`** (`qwen2.5:7b`); otherwise → **`local`**.
   - **Non-excluded game running**: `vram_free_mb >= 6800` **and** `gpu_busy_percent < 75` (`GPU_BUSY_MAX_GAME_PCT`) → **`7b`** (`ok_7b_light_game`); otherwise → **`local`** (`game_vram_low` or `game_gpu_busy`).
   - **Dual-boot Windows 11, timeout, or failed SSH probe** → **`local`**.
3. **Runtime Cascade Fallback (`14b` → `7b` → `3b`):** If a selected Arch model still errors or times out at runtime, `continueErrorOutput` automatically cascades to `qwen2.5:7b` (Arch) and then `qwen2.5:3b` (`http://ollama-server:11434`, local Debian CPU).
4. **ROCm Fix, Desktop Responsiveness & Power Guard:**
   - `systemd/ollama-override.conf` sets `HSA_OVERRIDE_GFX_VERSION=10.3.0` (required on AMD RX 6750 XT / Navi 22 `gfx1031` to prevent `ROCm error: device kernel image is invalid`), plus `OLLAMA_MAX_LOADED_MODELS=1`, `Nice=15`, `CPUSchedulingPolicy=batch`, and `IOSchedulingClass=idle` so model loads never starve an active **Hyprland/Wayland** session.
   - At the end of both workflows, `Shutdown (WoL)` runs `arch-power.sh shutdown` → `arch-wol-agent shutdown` → `sudo /usr/local/bin/safe-wol-shutdown`, which aborts cleanly (`ABORT_LOCK_FILE`, `ABORT_HYPRLAND_ACTIVE`, `ABORT_GAME_ACTIVE`, `ABORT_AUDIO_PLAYING`) unless the user has been idle for 4 minutes with no game running and no media playing.

---

## Production Walkthrough & Observed Metrics

### Workflow 1 — Real-Time Triage Overview

![n8n Workflow Overview](docs/images/01-n8n-workflow-overview.png)

Workflow 1 orchestrates `Email Trigger (IMAP)`, `Basic LLM Chain` (`qwen2.5:3b`), `Code in JavaScript`, `Switch`, direct TLS IMAP Code nodes (`SPAM - Delete`, `FACTURES - Move`, `JEUX - Move`, `PROMO - Move`, `NEWSLETTERS - Move`), the `URGENT` escalation path (`Wake Up (WoL)` -> `HTTP Request` -> `If` -> `Discord` -> `Shutdown (WoL)`), and the JSONL logger writing to `/data/digest/daily_emails.jsonl`.

### Structured JSON Output from `qwen3:14b` (Suspicious Steam Login Example)

![qwen3:14b JSON Output in n8n](docs/images/02-n8n-llm-json-output.png)

In this live execution (`total_duration: 2.76 s` including `1.47 s` model load into VRAM, `464` prompt tokens, `429` generated tokens), `qwen3:14b` flags a login attempt originating outside the expected home region and ISP and returns deterministic JSON consumed by the `If` and `Discord` nodes:

```json
{
  "est_alerte_connexion": true,
  "localisation_detectee": "Moscou, Fédération de Russie",
  "connexion_legitime": false,
  "alerte_discord_requise": true,
  "resume_court": "Alerte de sécurité : nouvelle connexion détectée à un compte Steam depuis Moscou, Russie."
}
```

### Real-Time Discord Security Embed (`#E74C3C`)

![Discord Security Alert Embed](docs/images/03-discord-security-embed.png)

When `alerte_discord_requise` evaluates to `true`, the native **Discord** Webhook node (`On Error: Continue`) sends a red Embed card (`15158332` / `#E74C3C`) containing the sender, detected geolocation, subject, and short AI summary, and marks `notified_realtime: true` in the JSONL entry.

### Evening `Daily Mail Digest` Discord Embed (Workflow 2)

Each evening, Workflow 2 posts a consolidated **Daily Mail Digest** Embed summarizing every email processed during the day across all six categories:

- **Alertes (`alert`):** Lists security/urgent items with their real-time delivery indicator (`✅` notified immediately vs `⚠️` pending review).
- **Factures (`facture`):** Payment receipts, order confirmations, and billing statements.
- **Jeux (`jeux`):** Game patch notes, drops, and account notifications.
- **Promos (`promo`):** Commercial offers, bundles, and discount campaigns.
- **Newsletters (`news`):** Digests, creator updates, and technical feeds.
- **Supprimés (`deleted`):** Spam/phishing messages moved to Trash so false positives remain auditable.

### Tier 1 CPU Inference Logs (`qwen2.5:3b` on Debian 13)

![Ollama CPU Inference Terminal Logs](docs/images/04-infrastructure-terminal.png)

On the headless Debian 13 server (Ryzen 5 5500 CPU), KV-cache slot reuse (`cached n_tokens = 806` on `n_ctx_slot = 4096`) keeps per-email classification between **`4.24 s` and `7.12 s`** at a steady **`~14.9 tokens/s`**.

---

## Edge-Case Hardening & Engineering Decisions

- **Dual-Boot Windows 11 Detection (`scripts/arch-power.sh`):** Because both OSes share the same physical machine and LAN IP, ICMP ping alone cannot distinguish Arch Linux from Windows 11. If the host replies to ping while both SSH (`22`) and Ollama (`11434`) remain closed beyond `DUALBOOT_GRACE_SEC` (`25 s`, preventing false positives during a normal Linux boot), `arch-power.sh` exits immediately with **code `2`**. `arch-power.sh shutdown` enforces the same guard before invoking SSH.
- **LLM Output Resilience & Latency Control:**
  - `Code in JavaScript` strips Markdown code fences before `JSON.parse()` and routes any parse error, unknown category, `confiance < 80`, or `SPAM` with `confiance < 92` directly to `URGENT`.
  - Tier 2 `HTTP Request` sets `"think": false`, `"temperature": 0`, and `"num_ctx": 4096` on `qwen3:14b` to prevent extended reasoning overhead and bound VRAM usage.
  - Tier 1 sets `OLLAMA_NUM_PARALLEL=1` so burst email arrivals queue cleanly without thrashing CPU threads.
- **JSONL Buffer Integrity & Rotation Order:** Workflow 1 appends atomically per item, while Workflow 2 atomically rotates the buffer to `daily_emails.jsonl.processing` before reading it, filters the last 24 hours, and only deletes the `.processing` file after the evening Discord embed returns HTTP 2xx—preventing silent data loss if Ollama or Discord is temporarily unreachable.
- **VRAM Fallback & Gaming Coexistence:** `qwen3:14b` synthesis automatically degrades to `qwen2.5:7b` / `qwen2.5:3b` if GPU memory is contended by an active game, ensuring the daily digest always completes without crashing the desktop session.
- **Symlink-Safe `.env` & SSH Hardening (`scripts/arch-power.sh`):**
  - Resolves symlinks with `readlink -f "${BASH_SOURCE[0]}"` before searching `${SCRIPT_DIR}/.env` and `${SCRIPT_DIR}/../.env` (preventing failures when invoked via `/opt/n8n-stack/arch-power.sh`).
  - Checks SSH `rc=255` output for auth/connection errors (`Permission denied`, `Host key verification failed`, `Connection refused`, etc.) so failed SSH sessions return `exit 1` instead of being mistaken for an immediate `poweroff` disconnect.
- **Least-Privilege SSH Dispatcher (`scripts/arch-wol-agent`):**
  - Enforced via `authorized_keys` `command="/usr/local/bin/arch-wol-agent",no-port-forwarding,no-X11-forwarding,no-agent-forwarding`.
  - Allows only two strict commands via `$SSH_ORIGINAL_COMMAND`: read-only `probe [pattern]` / `vram [pattern]` (strictly validated regex `^[A-Za-z0-9._|-]+$`, zero `sudo`) and `shutdown` (strictly no extra arguments, executes `sudo /usr/local/bin/safe-wol-shutdown`).
- **Docker DNS Boot-Order Resilience (Tier 1 Debian):**
  - When `docker.service` starts before DHCP/Tailscale finishes at boot, Docker can fall back to `ExtServers: [host(127.0.0.1)]`, causing `EAI_AGAIN` inside `n8n` and silent IMAP trigger deactivation. Setting explicit upstream DNS in `/etc/docker/daemon.json` and ordering `docker.service` after `network-online.target` and `tailscaled.service` prevents this permanently.
- **IMAP TLS & n8n Sandbox Hardening:**
  - All 5 IMAP TLS Code nodes use a line-buffered (`\r\n`) parser with `rejectUnauthorized: true`, `servername: host`, a `settled` guard, tagged `A<n> OK`/`NO`/`BAD` matching, and safe `process` detection (`typeof process !== 'undefined' && process.env ? process.env : {}`) so they work even when `N8N_BLOCK_ENV_ACCESS_IN_NODE` is not explicitly `false`.
  - `JSON to summary workflow` reads `mailData.textPlain || mailData.text || mailData.textHtml || mailData.html` and verifies `!discordItems.some((i) => Boolean(i.json?.error))` so failed webhook calls under `continueRegularOutput` never record a false `notified_realtime: true`.
  - `Format Discord Digest Embed` uses direct `$('<Node Name>').first()` lookups (instead of dynamic helper strings) so n8n auto-renaming on import never breaks references.
- **Workstation Anti-Freeze & Least-Privilege Shutdown:**
  - `systemd/ollama-override.conf` applies `HSA_OVERRIDE_GFX_VERSION=10.3.0`, `Nice=15`, `CPUSchedulingPolicy=batch`, `IOSchedulingClass=idle`, and `OLLAMA_MAX_LOADED_MODELS=1` on Arch Linux so ROCm runs reliably on RX 6750 XT (`Navi 22 / gfx1031`) and loading `qwen3:14b` never freezes an active **Hyprland/Wayland** desktop session.
  - Instead of granting broad passwordless poweroff rights, Debian only holds a scoped sudoers entry (`<user> ALL=(ALL) NOPASSWD: /usr/local/bin/safe-wol-shutdown`) reachable only through `arch-wol-agent shutdown`. `scripts/safe-wol-shutdown` aborts cleanly (`exit 0`) on a manual lock file (`/tmp/no-auto-shutdown`), or—while the auto-login `Hyprland` session runs—if the user was active within the last 4 minutes (`/tmp/hypr-user-idle` managed by a `hypridle` 240s listener), a game is running (`gamescope`, `reaper`, `wine64-preloader`), or an MPRIS player reports `Playing` (`playerctl -a status` on the desktop user's D-Bus session; ALSA/PipeWire states are not used because browsers keep silent streams `RUNNING`).

---

## Repository Structure

```text
n8n-local-mail-triage/
├── .env.example                            # Sanitized environment template (V1 + V2 digest & fallback vars)
├── .gitignore                              # Ignores .env, Docker volumes, SSH keys, logs, and *.jsonl buffers
├── README.md                               # V2 architecture documentation & deployment guide
├── docker-compose.yml                      # Tier 1 stack (n8n + ollama-server, fs builtin, /data/digest mount)
├── docs/
│   └── images/
│       ├── 01-n8n-workflow-overview.png
│       ├── 02-n8n-llm-json-output.png
│       ├── 03-discord-security-embed.png
│       └── 04-infrastructure-terminal.png  # (Add V2 Daily Mail Digest screenshots here when captured)
├── scripts/
│   ├── arch-power.sh                       # WoL wake/status/probe/shutdown controller with Dual-Boot & VRAM tiering
│   ├── arch-wol-agent                      # Forced-command SSH dispatcher on Arch (read-only probe + shutdown)
│   └── safe-wol-shutdown                   # Arch Linux shutdown guard (idle, games, MPRIS media & lockfile)
├── systemd/
│   └── ollama-override.conf                # Arch Linux systemd drop-in (ROCm gfx override, CPU/IO/VRAM throttling)
└── workflows/
    ├── mail-triage-workflow.json           # Workflow 1: Real-time IMAP triage + JSONL logger (sanitized)
    └── daily-mail-digest-workflow.json     # Workflow 2: Evening Daily Mail Digest + VRAM fallback (sanitized)
```

---

## Deployment Guide

### Prerequisites

- **Tier 1 (Debian 13):** Docker Engine, Docker Compose v2, `openssh-client`, `nc` (`netcat-openbsd`), and `wakeonlan` (or `python3`).
- **Tier 2 (Arch Linux):** Wake-on-LAN capable NIC (`enp9s0`), Ollama with ROCm/GPU acceleration, and OpenSSH server.

### 1. Tier 1 Setup (Debian 13 Server)

Clone the repository, create the persistent JSONL buffer directory with `n8n` container ownership (`1000:1000`), and configure environment variables:

```bash
git clone https://github.com/TLableigne/n8n-local-mail-triage.git /opt/n8n-stack
cd /opt/n8n-stack
cp .env.example .env
chmod 600 .env
# Edit .env with your IMAP credentials, Arch MAC/IP, SSH user/key, and Discord webhooks

sudo mkdir -p /srv/data/mail-digest
sudo chown -R 1000:1000 /srv/data/mail-digest
```

Verify in `docker-compose.yml` that the `n8n` service includes both the digest volume mount and `fs` builtin access:

```yaml
    environment:
      - NODE_FUNCTION_ALLOW_BUILTIN=tls,net,fs
    volumes:
      - ./n8n_data:/home/node/.n8n
      - /srv/data/mail-digest:/data/digest
```

Start the stack and pull the Tier 1 model (`qwen2.5:3b`):

```bash
docker compose up -d
docker exec -it ollama-server ollama pull qwen2.5:3b
chmod +x /opt/n8n-stack/scripts/arch-power.sh
ln -sf /opt/n8n-stack/scripts/arch-power.sh /opt/n8n-stack/arch-power.sh
```

Harden Docker DNS against fast-boot race conditions with DHCP / Tailscale:

```bash
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "dns": ["1.1.1.1", "9.9.9.9"]
}
EOF

sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/wait-network.conf >/dev/null <<'EOF'
[Unit]
After=network-online.target tailscaled.service
Wants=network-online.target
EOF

sudo systemctl daemon-reload && sudo systemctl restart docker
```

### 2. Tier 2 Setup (Arch Linux Workstation)

1. **Enable Wake-on-LAN** in UEFI/BIOS (*Resume by PCI-E Device*) and persist `Wake-on: g` via NetworkManager:
   ```bash
   sudo ethtool enp9s0 | grep Wake-on   # Expected: Wake-on: g
   nmcli connection modify "<Ethernet_Connection_Name>" 802-3-ethernet.wake-on-lan magic
   ```
2. **Install the Ollama systemd drop-in** and pull `qwen3:14b` plus the lightweight VRAM fallback models (`qwen2.5:7b` and `qwen2.5:3b`):
   ```bash
   sudo mkdir -p /etc/systemd/system/ollama.service.d
   sudo cp systemd/ollama-override.conf /etc/systemd/system/ollama.service.d/override.conf
   sudo systemctl daemon-reload
   sudo systemctl enable --now ollama.service
   ollama pull qwen3:14b
   ollama pull qwen2.5:7b
   ollama pull qwen2.5:3b
   ```
3. **Install the shutdown guard, SSH dispatcher, and scoped sudoers rule:**
   ```bash
   sudo install -m 755 -o root -g root scripts/safe-wol-shutdown /usr/local/bin/safe-wol-shutdown
   sudo install -m 755 -o root -g root scripts/arch-wol-agent /usr/local/bin/arch-wol-agent
   echo "archuser ALL=(ALL) NOPASSWD: /usr/local/bin/safe-wol-shutdown" | sudo tee /etc/sudoers.d/safe-wol-shutdown
   sudo chmod 440 /etc/sudoers.d/safe-wol-shutdown
   ```
   Restrict the Debian SSH public key in `~/.ssh/authorized_keys` to `arch-wol-agent`:
   ```text
   command="/usr/local/bin/arch-wol-agent",no-port-forwarding,no-X11-forwarding,no-agent-forwarding ssh-ed25519 ...
   ```

### 3. Import & Configure the n8n Workflows

1. Open n8n (`http://<DEBIAN_IP>:5678`) and import both workflows:
   - `workflows/mail-triage-workflow.json` (**Workflow 1 — Real-Time Triage & JSONL Logger**)
   - `workflows/daily-mail-digest-workflow.json` (**Workflow 2 — Daily Mail Digest & VRAM Fallback**)
2. Bind the credentials in n8n:
   - **IMAP Account** (`Email Trigger (IMAP)`)
   - **Ollama Server** targeting `http://ollama-server:11434` (`Ollama Model`)
   - **SSH Private Key** to run `sudo /opt/n8n-stack/arch-power.sh` on the Debian host (`Wake Up (WoL)` and `Shutdown (WoL)`)
   - **Discord Security Webhook** (Workflow 1 real-time `#E74C3C` alerts)
   - **Discord Digest Webhook** (Workflow 2 evening summary embed)
3. Update the Tier 2 Ollama `HTTP Request` node URLs (`http://<ARCH_IP>:11434/api/chat`) in both workflows, verify your target IMAP folders (`FACTURES`, `JEUX`, `PROMO`, `NEWSLETTERS`) exist, and adjust the evening `Schedule Trigger` cron time in Workflow 2.
4. Publish/activate both workflows.

### 4. Manual Power Control & Testing

```bash
# Check workstation status (0 = Ollama ready, 1 = offline, 2 = Windows 11 dual-boot)
./scripts/arch-power.sh status

# Probe GPU VRAM, conditional game load & excluded processes (outputs ARCH_POWER_JSON)
./scripts/arch-power.sh probe

# Wake Arch Linux, wait for Ollama, and emit ARCH_POWER_JSON tier (exits 2 cleanly on Windows 11)
./scripts/arch-power.sh wake

# Trigger conditional shutdown (aborts cleanly if user active, game running or media playing)
./scripts/arch-power.sh shutdown

# Inspect the buffered daily JSONL entries on Debian
cat /srv/data/mail-digest/daily_emails.jsonl

# Temporarily block auto-shutdown during maintenance
touch /tmp/no-auto-shutdown
```

---

## Author

Managed by **TLableigne** ([GitHub](https://github.com/TLableigne)).
