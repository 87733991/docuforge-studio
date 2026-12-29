# DocuForge Studio v4.0.1 — Self-Hosted 7-Door Guided AI Video Production Suite

> **Official Storefront & Pricing:** https://studio.jbdatadocs.com
> **v4.0.1 Changelog & SHA-256 Checksums:** https://studio.jbdatadocs.com/changelog.html
> **30% Lifetime Affiliate Program:** https://affiliates.creem.io/join/docuforge-studio
> **Support (Async English / Chinese):** `support@jbdatadocs.com`

**DocuForge Studio v4.0.1** (released 2026-12-29) is a self-hosted AI video production suite shipped as a **pure static Go single binary** (`CGO_ENABLED=0`, zero Python/Node.js/C++ runtime for the core) for **Windows x64, macOS Apple Silicon (arm64), macOS Intel (x64), and Linux x64**. Bring your own models and keys — no per-minute SaaS tax, no vendor lock-in.

*(This public repository hosts documentation and specs. Compiled native binaries are delivered via Ed25519 license activation at [studio.jbdatadocs.com](https://studio.jbdatadocs.com). v4.0.0, v3.0.0, v2.0.0, v1.1.0 and v1.0.0 remain available as rollback archives.)*

---

## What's New in v4.0.1

- **Authoritative 4-Tier Licensing & Unified License Path**: Enforced SKU-authoritative matrix across CLI, Web UI, HTTP, and MCP (`Basic` 3 doors + 1080p + MCP/ReRoll/ComfyUI; `Standard`/`Monthly` 6 doors + 2K + Shorts/SRT + NLE + Extensions; `Premium` all 7 doors incl. `docu` + 4K + 30–120m Multi-Reel + all 4 OS builds). Unified `.docuforge_license.json` lookup (`explicit → wsDir → exeDir`).
- **Out-of-Box Foundation & Network Safety**: 4-OS portable `ffmpeg`/`ffprobe` auto-bootstrap (verified SHA-256 archives), LAN/Tailscale URL guard allowlisting with strict `DialContext` IP checks, non-blocking `tools/bin` detection for MCP, Windows launcher port-collision fallback (`8860..8870`), and `useCDP` decoupling.
- **Intake, External Free LLM JSON & Anti-PPT Script Gates**: `upl_*` resolution across all 6 upload fields, markdown fence stripping on 5 JSON entrypoints, full 12-template schema hints, evidence-density auto-duration (12–55m, capped `<=600s` outside Premium), multi-chapter `chXX_` prefix & Critic revision loop, strict anti-PPT ratios, and zero-allocation prompt guard scanning.
- **Timeline, NTSC, Clean Audio & Single-Pass Encoding**: Fixed non-storyboard SRT distribution and silent-shot padding, remaining NTSC `60000/1001` & `29.97` paths, transparent `broll_hud_overlay` pass-through, dual-track duration guard, fail-loud MP4 `mdhd` checks, `O(1)` RF64 streaming audio audit, single-pass Closed-GOP H.264 delivery, and 5-asset `ReRollShot` sync.
- **Native AV, Multi-Reel & Open Compute Adapters**: Speech-end preservation for video-native AV, multi-reel sample boundary calculation and SQLite checkpoint resume, `cast_anchors` and cross-reel `carry_last_frame`, crash recovery without double-billing, single-GPU `EvictLocalVRAM`, pre-spend budget gating, adaptive `429` backoff, and `tela serve` / ComfyUI / `openai_compat` / SiliconFlow / Fal / Replicate fixes (incl. `custom_9placeholders_example.json`).
- **Visual Cards, Cover Thumbnails, QC & NLE Polish**: 15 HTML cards upgraded for `16:9`/`9:16` CJK and `fg_framed_fallback`, BrowserPool OS-native CJK `1280×720` `<=250KB` cover thumbnails, blocking QC failures, 16kHz `.wav` `whisper-cli` input with `-l <lang>`, Block DP balanced subtitles, NLE `<timeMap>`/`LinearTimeWarp.1`, relative shot-1 `FirstFramePath` resolution, shared `docu.ExtractDocxText`, and accurate `--url`/`--sha256` `whisper-cli` prompts.

---

## Known Limits (stated plainly)

- End-to-end acceptance was completed on **Windows (win-x64)**. macOS (`macos-arm64`, `macos-x64`) and Linux (`linux-x64`) builds are `CGO_ENABLED=0` cross-compiled; the unnotarized macOS build needs a Gatekeeper allowance on first open.
- `ffmpeg`/`ffprobe` auto-install via `docuforge bootstrap --install ffmpeg` (or manual placement in `tools/bin`). Optional `whisper-cli` is user-supplied in `tools/bin` or installed via `docuforge bootstrap --install whisper-cli --url <archive_url> --sha256 <hex>`.
- If your OpenAI-compatible relay returns no `usage.cost`, the local ledger honestly shows `$0.00`; the real charge is in the relay dashboard.
- Without `whisper-cli` or a VLM endpoint, speech parity (`stt_parity`) and VLM review (`vlm_qc`) show `SKIPPED` (`score: null`), not a fake pass.

## Release Packages (12)

`full` / `pack_a` / `pack_b` × `win-x64` / `macos-arm64` / `macos-x64` / `linux-x64`, each with a published 64-character SHA-256 in the [changelog](https://studio.jbdatadocs.com/changelog.html) and the live manifest at `https://license.jbdatadocs.com/v1/download/manifest`. In v4.0.1, `full` and `pack_b` are byte-identical by design (entitlements are license-gated); `pack_a` and `pack_b` remain published for legacy license holders only.

| Package | OS | Filename | Size (Bytes) | SHA-256 |
| :--- | :--- | :--- | ---: | :--- |
| `full` | `win-x64` | `docuforge-full-4.0.1-win-x64.zip` | `10979526` | `032e68e37b84b544abc2e178937c56327b6968a0b2ac1922c42783458f21eacc` |
| `full` | `macos-arm64` | `docuforge-full-4.0.1-macos-arm64.tar.gz` | `9171023` | `70a3f8a69a6bafbf73fd41a33d2256ae26ef35435f73a66b4346d36a18ec6a36` |
| `full` | `macos-x64` | `docuforge-full-4.0.1-macos-x64.tar.gz` | `9849624` | `2a9edecbfec7bcadf08814329f327f79da470bdfa83cd9329930456d7f4f4fd0` |
| `full` | `linux-x64` | `docuforge-full-4.0.1-linux-x64.tar.gz` | `9791361` | `2c5e967bd11d7164d8e7b031352deae2902ba08b7b5b2052b011fc5bda8cd4eb` |
| `pack_a` | `win-x64` | `docuforge-pack_a-4.0.1-win-x64.zip` | `10961039` | `07f2cc4dbbdd5f39a2363785d94e3dc4576ffd8966b955fb58d3ef95e1213a38` |
| `pack_a` | `macos-arm64` | `docuforge-pack_a-4.0.1-macos-arm64.tar.gz` | `9163927` | `cb276da8653d028abb9b19a85c08806a3ec83fce0fb7deb23111d16a2834deb5` |
| `pack_a` | `macos-x64` | `docuforge-pack_a-4.0.1-macos-x64.tar.gz` | `9842537` | `e44000b233e5eb11e574f40a59a5bc900d1cd6d52255dd784b11da0fa5f42548` |
| `pack_a` | `linux-x64` | `docuforge-pack_a-4.0.1-linux-x64.tar.gz` | `9784288` | `13fef4bae1028b042fc4c2a721790be880cd9ff715e4894cbe9bb3c41350c88e` |
| `pack_b` | `win-x64` | `docuforge-pack_b-4.0.1-win-x64.zip` | `10979526` | `032e68e37b84b544abc2e178937c56327b6968a0b2ac1922c42783458f21eacc` |
| `pack_b` | `macos-arm64` | `docuforge-pack_b-4.0.1-macos-arm64.tar.gz` | `9171023` | `70a3f8a69a6bafbf73fd41a33d2256ae26ef35435f73a66b4346d36a18ec6a36` |
| `pack_b` | `macos-x64` | `docuforge-pack_b-4.0.1-macos-x64.tar.gz` | `9849624` | `2a9edecbfec7bcadf08814329f327f79da470bdfa83cd9329930456d7f4f4fd0` |
| `pack_b` | `linux-x64` | `docuforge-pack_b-4.0.1-linux-x64.tar.gz` | `9791361` | `2c5e967bd11d7164d8e7b031352deae2902ba08b7b5b2052b011fc5bda8cd4eb` |

---

## Licensing (One-Time Lifetime Buyout or Monthly)

| Edition | Price (USD) | What's Included (v4.0.1) |
| :--- | :---: | :--- |
| **Basic** | **`$299`** | 1 OS · Embedded Web UI + CLI · 3 doors (`motion_mv`, `screencast`, `dubbing`; imported dubbing `>600s`) · up to `1080p` · **includes 17-tool MCP, Async Single-Shot ReRoll & Custom ComfyUI Workflow Slot** (lifetime) |
| **Standard** | **`$799`** | 1 OS · Basic + 3 commercial doors (`ugc`, `drama`, `podcast` — 6 doors total; imported dubbing & podcast `>600s`) · up to `2K` · **Auto 9:16 Shorts + multi-language SRT, Pro NLE (FCPXML v1.9 / OTIO) & Custom Extensions UI** (lifetime) |
| **Monthly Plan (Standard)** | **`$149 / mo`** | Official-site-only · Exact **Standard** features + ongoing updates (excludes `docu`, `4K`, Multi-Reel & all-4-OS bundle; 100% of Month 1 credited toward Standard or Premium lifetime within 30 days; online renewal at job start) |
| **Premium** | **`$1,299`** | **All 4 OS builds** · Standard + 7th door (**`docu` Documentary**) · exclusive **`4K`** · exclusive **30–120m Multi-Reel AI Long-Form Engine (Micro-Pilot + resume)** · 1-on-1 async onboarding + 14-day priority support (lifetime) |

*(Legacy standalone Pack A / Pack B SKUs are retired from public sale; existing keys remain supported.)*

- **Machine Transfer & Refund Policy:** 1 active machine at a time, **1 free self-service machine rebind every 180 days**, 7-day offline grace on lifetime licenses, and 14-day refund window on unactivated licenses (Creem Merchant of Record).

---

## 17-Tool Local MCP Server Ready
Ships ready-to-use MCP configs + root `AGENTS.md` onboarding for **Antigravity, Claude Code, Cursor, Codex, and Cline**.

👉 **Explore DocuForge Studio v4.0.1 & Live Build Manifest:** https://studio.jbdatadocs.com
