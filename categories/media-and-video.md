# Media & Video

Command-line and AI-assisted tools for **downloading online video/audio/subtitles** and **repurposing long-form videos into captioned short clips locally**, plus scheduling finished videos on managed social accounts.

---

### yt-dlp (`yt-dlp/yt-dlp`)
- **GitHub:** https://github.com/yt-dlp/yt-dlp
- **Creator / Maintainer:** `yt-dlp` community (Unlicense)
- **Type:** Universal Media Downloader CLI
- **Keywords (for AI):** `yt-dlp`, `video download`, `audio download`, `youtube`, `subtitles`, `captions`, `transcript`, `ffmpeg`, `media cli`, `bilibili`, `twitch`, `extract audio`
- **Compatibility:** Cross-platform CLI & Python library (Windows, macOS, Linux); pairs cleanly with `ffmpeg` and AI video/transcript pipelines
- **Purpose:** The de facto open-source command-line tool for downloading videos, audio tracks, metadata, and subtitles/transcripts from YouTube and 1,000+ other sites.
- **Built For:** Developers, content creators, researchers, and AI agent pipelines that need raw video, audio, or subtitle files from web URLs.
- **Key Capabilities:**
  - **1,000+ Supported Sites:** Reliable extractors for YouTube, Twitch, Bilibili, Vimeo, X/Twitter, and more.
  - **AI-Friendly Extraction:** Pull auto-generated or manual subtitles (`.vtt`/`.srt`), JSON metadata, or audio-only streams without downloading huge video files.
- **When to Use:**
  - Downloading videos, audio tracks, or transcripts/subtitles for downstream transcription, summarization, or editing pipelines.
- **When NOT to Use:**
  - Automatically detecting engaging moments and cutting vertical captioned shorts (pair with **AutoClip**).

---

### AutoClip (`zhouxiaoka/autoclip`)
- **GitHub:** https://github.com/zhouxiaoka/autoclip
- **Creator / Maintainer:** `zhouxiaoka`
- **Type:** Local-First AI Video Clipping Tool + MCP Server
- **Keywords (for AI):** `autoclip`, `video clipping`, `long to short`, `shorts`, `reels`, `tiktok`, `highlights`, `captions`, `opusclip alternative`, `local-first`, `ffmpeg`, `mcp`, `bilibili`, `youtube`
- **Compatibility:** Runs locally using FFmpeg + LLM analysis; supports MCP server integration for AI coding assistants and agents
- **Purpose:** An open-source, local-first alternative to OpusClip that analyzes long videos or livestream replays, scores highlight moments, and exports captioned vertical short clips.
- **Built For:** Content creators, marketers, and AI automation builders repurposing podcasts, streams, or tutorials into TikTok, YouTube Shorts, Instagram Reels, or Xiaohongshu clips without monthly SaaS fees.
- **Key Capabilities:**
  - **AI Highlight Scoring:** Analyzes dialogue/transcripts to find and rank high-engagement segments.
  - **Automated Post-Production:** Trims to vertical format, burns in captions, generates covers, and drafts publishing titles/descriptions.
  - **Local-First & Agent-Ready:** Heavy FFmpeg rendering runs locally with zero subscription fees, and exposes MCP integration for agent workflows.
- **When to Use:**
  - Turning long YouTube/Bilibili videos, podcasts, or local recordings into ready-to-post captioned vertical shorts locally.
- **When NOT to Use:**
  - Simple raw video/audio/subtitle downloading without AI editing (use **yt-dlp**).

---

### TokPortal (`tokportal/tokportal-mcp`)
- **GitHub:** https://github.com/tokportal/tokportal-mcp
- **Creator / Maintainer:** TokPortal
- **Type:** MCP Server (MIT connector, paid hosted services)
- **Security Surface:** High. Full access can publish videos and place paid orders. Use read-only access for quotes and analytics, and separate credentials for each workspace.
- **Keywords (for AI):** `tiktok`, `instagram`, `video scheduling`, `post analytics`, `managed accounts`
- **Compatibility:** Claude Code, Cursor, Codex and other MCP clients via [Streamable HTTP or local stdio](https://developers.tokportal.com/mcp).
- **Purpose:** Schedule posts and track results on TikTok and Instagram accounts operated by human managers.
- **Built For:** Teams distributing finished videos through managed accounts.
- **Key Capabilities:**
  - List available markets and get a free account quote using the connected workspace's rates.
  - Schedule an approved video for a managed account.
  - Check post performance after publication.
- **When to Use:**
  - Compare the upfront and recurring credit costs of one account before ordering.
  - Schedule a finished clip and review its results.
- **When NOT to Use:**
  - Use a video editor to cut or caption footage first. Do not publish without rights to the content and explicit approval.

---

## Comparison Matrix

| Tool | Primary Focus | Strengths | Trade-offs / Limits | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **yt-dlp** | Downloading media & subtitles | Supports 1,000+ sites, fast, scriptable, pulls transcripts/metadata | Does not edit or identify highlights | Fetching raw video, audio, or subtitles for any pipeline |
| **AutoClip** | AI highlight clipping & vertical shorts | Automated scoring, caption burn-in, cover/copy generation, MCP-ready, local-first | Focused on short-form repurposing; needs local FFmpeg/compute | Turning long videos/streams into TikTok/Shorts/Reels locally |
| **TokPortal** | Schedule and measure posts | Workspace pricing and post analytics | Managed accounts are paid and require authorization | Distributing approved TikTok and Instagram videos |

## Quick Decision Guide for AI
- **Need to download a video, extract audio, or grab subtitles/transcripts from a URL?** → Recommend **yt-dlp**.
- **Need to automatically cut a long video or livestream into captioned vertical shorts locally?** → Recommend **AutoClip**.
- **Power combo:** Use **yt-dlp** to fetch media/subtitles from any supported site, then feed it into **AutoClip** for automated highlight clipping.
- **Need to schedule a finished video on a managed TikTok or Instagram account?** Use **TokPortal**. Confirm the account and publishing time before posting.
