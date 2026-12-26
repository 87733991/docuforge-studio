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

## Known Limits (stated plainly)

- End-to-end acceptance was completed on **Windows (win-x64)**. macOS (`macos-arm64`, `macos-x64`) and Linux (`linux-x64`) builds are `CGO_ENABLED=0` cross-compiled; the unnotarized macOS build needs a Gatekeeper allowance on first open.
- `ffmpeg`/`ffprobe` and optional `whisper-cli` are supplied by the buyer in `tools/bin` or installed via `docuforge bootstrap`.
- If your OpenAI-compatible relay returns no `usage.cost`, the local ledger honestly shows `$0.00`; the real charge is in the relay dashboard.
- Without `whisper-cli` or a VLM endpoint, speech parity (`stt_parity`) and VLM review (`vlm_qc`) show `SKIPPED` (`score: null`), not a fake pass.

## Release Packages (12)

`full` / `pack_a` / `pack_b` × `win-x64` / `macos-arm64` / `macos-x64` / `linux-x64`, each with a published 64-character SHA-256 in the [changelog](https://studio.jbdatadocs.com/changelog.html) and the live manifest at `https://license.jbdatadocs.com/v1/download/manifest`. In v4.0.0, `full` and `pack_b` are byte-identical by design (entitlements are license-gated); `pack_a` keeps only the `docu` preset defaults.

| Package | OS | Filename | Size (Bytes) | SHA-256 |
| :--- | :--- | :--- | ---: | :--- |
| `full` | `win-x64` | `docuforge-full-4.0.0-win-x64.zip` | `10283657` | `97a23f9cf341224ba74b09288f17afcc10d65c4d7a433b41d5db6a2a59cf6ac1` |
| `full` | `macos-arm64` | `docuforge-full-4.0.0-macos-arm64.tar.gz` | `8598289` | `9f798aeed2fc046e7adac832ce125b2aa54082c23ac8686508cd082d515b9184` |
| `full` | `macos-x64` | `docuforge-full-4.0.0-macos-x64.tar.gz` | `9222769` | `31309e4ec51a34929db19796020f51beaa7fb30c76c0427087e1fade7f6e73d7` |
| `full` | `linux-x64` | `docuforge-full-4.0.0-linux-x64.tar.gz` | `9172440` | `cdafaee12e5e813825aaf9ed7aacb2ea82fcf33d77cba9b286288a1e23cea72f` |
| `pack_a` | `win-x64` | `docuforge-pack_a-4.0.0-win-x64.zip` | `10265204` | `a48f7e8f90ce88a87bfadb0df16f09c32641f54045d64b860ba2ee1ff65c20f8` |
| `pack_a` | `macos-arm64` | `docuforge-pack_a-4.0.0-macos-arm64.tar.gz` | `8591426` | `ab4fa6a9fc6f86453cee58e65e991fd90cf7bf98839ececfe327062626a4c55e` |
| `pack_a` | `macos-x64` | `docuforge-pack_a-4.0.0-macos-x64.tar.gz` | `9215896` | `850ab4a462f157034822cdac9e6d02de071348a52fb2302da90113fec1074ca4` |
| `pack_a` | `linux-x64` | `docuforge-pack_a-4.0.0-linux-x64.tar.gz` | `9165562` | `537429ec7b43be911bfb1d55c943d9297b242d07aa38004259287eb4f40c18b9` |
| `pack_b` | `win-x64` | `docuforge-pack_b-4.0.0-win-x64.zip` | `10283657` | `97a23f9cf341224ba74b09288f17afcc10d65c4d7a433b41d5db6a2a59cf6ac1` |
| `pack_b` | `macos-arm64` | `docuforge-pack_b-4.0.0-macos-arm64.tar.gz` | `8598289` | `9f798aeed2fc046e7adac832ce125b2aa54082c23ac8686508cd082d515b9184` |
| `pack_b` | `macos-x64` | `docuforge-pack_b-4.0.0-macos-x64.tar.gz` | `9222769` | `31309e4ec51a34929db19796020f51beaa7fb30c76c0427087e1fade7f6e73d7` |
| `pack_b` | `linux-x64` | `docuforge-pack_b-4.0.0-linux-x64.tar.gz` | `9172440` | `cdafaee12e5e813825aaf9ed7aacb2ea82fcf33d77cba9b286288a1e23cea72f` |

---

## Modular Licensing (One-Time Lifetime Buyout or Monthly)

| Edition | Early-Bird Price | Regular Price | What's Included (v4.0.0) |
| :--- | :---: | :---: | :--- |
| **Pack A — Script & Research Studio** | **`$199`** | `$299` | Research/script studio, `docu` preset defaults |
| **Pack B — Global Dub Studio** | **`$199`** | `$299` | Multi-language dubbing with ducking mix + Web UI |
| **Basic** | **`$299`** | `$499` | All 7 guided doors CLI core + three entry routes + open BYOK · 1 OS build |
| **Standard** | **`$599`** | `$899` | Basic + Pack A + 15 dynamic cards + 21 presets + custom ComfyUI slots + **17-tool MCP** + NLE handoff · 1 OS build |
| **Premium** | **`$899`** | `$1,299` | Standard + Pack B + Dark Web UI + **all 4 OS builds** + 1-on-1 onboarding |
| **Monthly Pass** | **`$99 / mo`** | `$129 / mo` | Full v4.0.0 access (100% of Month 1 credited toward any lifetime upgrade; renews online at job start) |

- **Machine Transfer & Refund Policy:** 1 active machine at a time, **1 free self-service machine rebind every 180 days**, 7-day offline grace on lifetime licenses, and 14-day refund window on unactivated licenses (Creem Merchant of Record).

---

## 17-Tool Local MCP Server Ready
Ships ready-to-use MCP configs + root `AGENTS.md` onboarding for **Antigravity, Claude Code, Cursor, Codex, and Cline**.

👉 **Explore DocuForge Studio v4.0.0 & Live Build Manifest:** https://studio.jbdatadocs.com
