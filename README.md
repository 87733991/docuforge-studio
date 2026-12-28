# DocuForge Studio v4.0.0 — Self-Hosted 7-Door Guided AI Video Production Suite

> **Official Storefront & Pricing:** https://studio.jbdatadocs.com
> **v4.0.0 Changelog & SHA-256 Checksums:** https://studio.jbdatadocs.com/changelog.html
> **30% Lifetime Affiliate Program:** https://affiliates.creem.io/join/docuforge-studio
> **Support (Async English / Chinese):** `support@jbdatadocs.com`

**DocuForge Studio v4.0.0** (released 2026-12-27) is a self-hosted AI video production suite shipped as a **pure static Go single binary** (`CGO_ENABLED=0`, zero Python/Node.js/C++ runtime for the core) for **Windows x64, macOS Apple Silicon (arm64), macOS Intel (x64), and Linux x64**. Bring your own models and keys — no per-minute SaaS tax, no vendor lock-in.

*(This public repository hosts documentation and specs. Compiled native binaries are delivered via Ed25519 license activation at [studio.jbdatadocs.com](https://studio.jbdatadocs.com). v3.0.0, v2.0.0, v1.1.0 and v1.0.0 remain available as rollback archives.)*

---

## What's New in v4.0.0

1. **7-Door Guided Production Suite**
   - `docu` — documentary production
   - `drama` — multi-actor micro-drama
   - `ugc` — product shorts with multiple opening variants
   - `motion_mv` — beat-synced street-dance / music video
   - `podcast` — silence jump-cut editing
   - `screencast` — 60fps screen-recording tutorials with guided zoom
   - `dubbing` — multi-language dubbing with ducking mix
2. **Three Entry Routes + Two Guardrails (every door)**
   - Research → script → produce, script → produce, or produce directly.
   - One-click storyboard JSON template for external free LLMs (un-split plain text is blocked), plus a local free 0.01s pre-check and 7 track limit cards before production.
3. **Four Quality Tiers, Single-Shot Reroll, Resume**
   - `draft` 720p / `auto` 1080p / `hero` 2K / `ultra` 4K.
   - Async `ReRollShot` (HTTP 202 + SSE) with model override or lossless live-action replacement upload; `JobCheckpoint` resume.
4. **Open Compute, Zero VRAM Floor (BYOK)**
   - Unified OpenAI-compatible gateway with dynamic `/models` probing, first-class `tela serve` endpoints, custom ComfyUI workflow JSON slots (`{{PROMPT}}`, `{{REF_AUDIO}}`, `{{REF_IMAGE}}`, `{{FIRST_FRAME}}`, `{{LAST_FRAME}}`, `{{WIDTH}}`, `{{HEIGHT}}`, `{{FRAMES}}`, `{{SEED}}`), plus FAL, Replicate, SiliconFlow and Pexels.
5. **Clean Audio, Cards, QC, Handoff**
   - Video-native voice + 5–15s reference audio or uploaded-audio passthrough; BYOK cloud TTS chaining for static/card narration; masters at `-14 LUFS` with zero synthetic fan noise.
   - 15 dynamic HTML info cards (CJK, 9:16), pure-Go 2.5D cutout compositing, 1920×1440 3×4 QC contact sheet.
   - FCPXML v1.9 + OpenTimelineIO export with per-shot dialogue tracks, BCP-47 SRT/ASS subtitles, <= 58s 9:16 Shorts, UI Skills/Presets/Cards extensions, and a **17-tool local MCP server**.
6. **Security Hardening & Isolation**
   - Unified SSRF/DNS-rebinding and cross-origin credential-stripping guard, fail-closed `*os.Root` workspace jail across media and reference paths (verified on native Linux ext4 symlinks), network-isolated headless CDP card rendering, FFmpeg `-protocol_whitelist file`, atomic SQLite budget ledger guards, explicit MCP `--trust-workspace-config` trust boundary, and OSV dependency scan (`0` advisories).

## Known Limits (stated plainly)

- End-to-end acceptance was completed on **Windows (win-x64)**. macOS (`macos-arm64`, `macos-x64`) and Linux (`linux-x64`) builds are `CGO_ENABLED=0` cross-compiled; the unnotarized macOS build needs a Gatekeeper allowance on first open.
- `ffmpeg`/`ffprobe` and optional `whisper-cli` are supplied by the buyer in `tools/bin` or installed via `docuforge bootstrap`.
- If your OpenAI-compatible relay returns no `usage.cost`, the local ledger honestly shows `$0.00`; the real charge is in the relay dashboard.
- Without `whisper-cli` or a VLM endpoint, speech parity (`stt_parity`) and VLM review (`vlm_qc`) show `SKIPPED` (`score: null`), not a fake pass.

## Release Packages (12)

`full` / `pack_a` / `pack_b` × `win-x64` / `macos-arm64` / `macos-x64` / `linux-x64`, each with a published 64-character SHA-256 in the [changelog](https://studio.jbdatadocs.com/changelog.html) and the live manifest at `https://license.jbdatadocs.com/v1/download/manifest`. In v4.0.0, `full` and `pack_b` are byte-identical by design (entitlements are license-gated); `pack_a` keeps only the `docu` preset defaults.

| Package | OS | Filename | Size (Bytes) | SHA-256 |
| :--- | :--- | :--- | ---: | :--- |
| `full` | `win-x64` | `docuforge-full-4.0.0-win-x64.zip` | `10482583` | `ea96f43a6b693451b49367112c107fa4662e3ed5015ce28d9063a0cf55213c8e` |
| `full` | `macos-arm64` | `docuforge-full-4.0.0-macos-arm64.tar.gz` | `8798326` | `759d0bcd9a724725231fc4952707ab087574eeae87d480e481fa5d1cf46f91d6` |
| `full` | `macos-x64` | `docuforge-full-4.0.0-macos-x64.tar.gz` | `9443636` | `87ae63d7d9d7f731c19c926971b57850363296a18fb2cfc1aa4b3b6cb80bef74` |
| `full` | `linux-x64` | `docuforge-full-4.0.0-linux-x64.tar.gz` | `9386835` | `3bfc697b257bbf40f645e903e273ffcfa87cb5a35ea4795e858dcd3f6b401905` |
| `pack_a` | `win-x64` | `docuforge-pack_a-4.0.0-win-x64.zip` | `10464130` | `7b94f6adae55144b36ca4ae8c2afb4338c7ef98540b4e5a6334419c0f24782dd` |
| `pack_a` | `macos-arm64` | `docuforge-pack_a-4.0.0-macos-arm64.tar.gz` | `8791458` | `cd019ed7b9d88912874f0d0733c8542d7b409628fec9280d56b140ba0455e732` |
| `pack_a` | `macos-x64` | `docuforge-pack_a-4.0.0-macos-x64.tar.gz` | `9436779` | `e927c31d90ae8633ddbb1a30c39e5a6b615271da45e7eb069de3fe844588f82c` |
| `pack_a` | `linux-x64` | `docuforge-pack_a-4.0.0-linux-x64.tar.gz` | `9379918` | `7858a60c1de994316b5d4fc07fb7ba21b2a4eb2cd639a8c7c8ab5f846d3edd12` |
| `pack_b` | `win-x64` | `docuforge-pack_b-4.0.0-win-x64.zip` | `10482583` | `ea96f43a6b693451b49367112c107fa4662e3ed5015ce28d9063a0cf55213c8e` |
| `pack_b` | `macos-arm64` | `docuforge-pack_b-4.0.0-macos-arm64.tar.gz` | `8798326` | `759d0bcd9a724725231fc4952707ab087574eeae87d480e481fa5d1cf46f91d6` |
| `pack_b` | `macos-x64` | `docuforge-pack_b-4.0.0-macos-x64.tar.gz` | `9443636` | `87ae63d7d9d7f731c19c926971b57850363296a18fb2cfc1aa4b3b6cb80bef74` |
| `pack_b` | `linux-x64` | `docuforge-pack_b-4.0.0-linux-x64.tar.gz` | `9386835` | `3bfc697b257bbf40f645e903e273ffcfa87cb5a35ea4795e858dcd3f6b401905` |

---

## Modular Licensing (One-Time Lifetime Buyout or Monthly)

| Edition | Price (USD) | What's Included (v4.0.0) |
| :--- | :---: | :--- |
| **Pack A — Script & Research Studio** | **`$199`** | Research/script studio, `docu` preset defaults (lifetime, 1 OS build) |
| **Pack B — Global Dub Studio** | **`$199`** | Multi-language dubbing with ducking mix + Web UI (lifetime, 1 OS build) |
| **Basic** | **`$299`** | All 7 guided doors CLI core + three entry routes + open BYOK · 1 OS build (lifetime) |
| **Standard** | **`$799`** | Basic + Pack A + 15 dynamic cards + 21 presets + custom ComfyUI slots + **17-tool MCP** + NLE handoff · 1 OS build (lifetime) |
| **Premium** | **`$1,299`** | Standard + Pack B + Dark Web UI + **all 4 OS builds** + 1-on-1 onboarding (lifetime) |
| **Monthly Plan (Standard)** | **`$149 / mo`** | Standard features + ongoing updates only (1 OS build; excludes Premium 4-OS bundle & Pack B Global Dubbing; 100% of Month 1 credited toward Standard or Premium lifetime upgrade within 30 days; renews online at job start) |

- **Machine Transfer & Refund Policy:** 1 active machine at a time, **1 free self-service machine rebind every 180 days**, 7-day offline grace on lifetime licenses, and 14-day refund window on unactivated licenses (Creem Merchant of Record).

---

## 17-Tool Local MCP Server Ready
Ships ready-to-use MCP configs + root `AGENTS.md` onboarding for **Antigravity, Claude Code, Cursor, Codex, and Cline**.

👉 **Explore DocuForge Studio v4.0.0 & Live Build Manifest:** https://studio.jbdatadocs.com
