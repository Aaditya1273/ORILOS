<p align="center">
  <img src=".github/assets/mascot.png" width="88" alt="ORILOS">
</p>

<h1 align="center">ORILOS</h1>

<p align="center"><b>Long in. Short out.</b></p>

<p align="center">
  Paste a link into Claude Code or Codex. Get captioned, hooked, vertical shorts, ready to post.<br>
  Free. No AI key. On your own computer...
</p>

<p align="center">
  <a href="https://orilos.pages.dev"><img alt="Website" src="https://img.shields.io/badge/website-orilos.pages.dev-ff2e93?style=flat-square&labelColor=000"></a>
  <a href="https://orilos.pages.dev/docs"><img alt="Docs" src="https://img.shields.io/badge/docs-read-ffffff?style=flat-square&labelColor=000"></a>
  <a href="https://orilos.pages.dev/docs/connect"><img alt="Works with Claude Code and Codex" src="https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex-ffffff?style=flat-square&labelColor=000"></a>
  <a href="https://pypi.org/project/orilos-mcp/"><img alt="PyPI" src="https://img.shields.io/pypi/v/orilos-mcp?style=flat-square&labelColor=000&color=ff2e93"></a>
  <img alt="Windows, macOS, Linux" src="https://img.shields.io/badge/runs%20on-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-ffffff?style=flat-square&labelColor=000">
</p>

<p align="center">
  <img src=".github/assets/platforms/shorts.png" width="32" alt="YouTube Shorts" title="YouTube Shorts">&nbsp;
  <img src=".github/assets/platforms/tiktok.png" width="32" alt="TikTok" title="TikTok">&nbsp;
  <img src=".github/assets/platforms/insta.png" width="32" alt="Instagram Reels" title="Instagram Reels">&nbsp;
  <img src=".github/assets/platforms/x.png" width="32" alt="X" title="X">&nbsp;
  <img src=".github/assets/platforms/linkedin.png" width="32" alt="LinkedIn" title="LinkedIn">&nbsp;
  <img src=".github/assets/platforms/fb.png" width="32" alt="Facebook" title="Facebook">&nbsp;
  <img src=".github/assets/platforms/threads.png" width="32" alt="Threads" title="Threads">&nbsp;
  <img src=".github/assets/platforms/pintrest.png" width="32" alt="Pinterest" title="Pinterest">&nbsp;
  <img src=".github/assets/platforms/bluesky.png" width="32" alt="Bluesky" title="Bluesky">
</p>

<p align="center">
  <img src=".github/assets/clips.jpg" width="100%" alt="Shorts made by ORILOS from a gaming stream and a podcast">
</p>

<p align="center"><sub>Real ORILOS output. Sources: Veloren gameplay by Nookrium (CC BY) and "Winning Conversations" by Heritage of Faith CC (CC BY).</sub></p>

---

## What it does

You tell the AI you already use: *"clip this"* and a link. ORILOS does the rest.

| | |
|---|---|
| **Finds the moments people loved** | YouTube's most replayed graph, chat explosions, the clips viewers made, the loudest seconds, and every word said. |
| **Frames for 9:16** | Follows the speaker, stacks a facecam over gameplay, or fits a wide shot. Shot by shot. |
| **Captions every word** | 67 caption looks. Any script: Hindi, Arabic, Chinese, Japanese, Korean, Thai, Russian and more. |
| **Edits like a pro** | Jump cuts, punch-in zooms, lit keywords, sound hits, a progress bar, all inside each app's safe zone. |
| **Speaks** | A spoken hook in 52 languages, with free voices that run offline. |
| **Your brand** | Your logo, colours and font on every clip. Never an ORILOS watermark. *(Pro)* |
| **Posts everywhere** | TikTok, Reels, Shorts, X, LinkedIn, Facebook, Threads, Pinterest and Bluesky. Now, or at each platform's best hours. |
| **Autopilot** | Watches your Twitch, Kick or YouTube channel and clips every stream while you sleep. *(Pro)* |
| **Studio** | A private page on your computer to watch, approve, edit and drag clips onto a calendar. |

## How it works

```mermaid
flowchart LR
    A["You: clip this + a link"] --> B["Your AI<br/>Claude Code or Codex"]
    B --> C["ORILOS on your computer<br/>download, transcribe, hot moments"]
    C --> B
    B -- "picks the moments<br/>writes hooks and captions" --> D["ORILOS renders<br/>9:16, captions, edits, brand"]
    D --> E["Studio<br/>approve and schedule"]
    E --> F["9 platforms"]
```

Your AI is the creative director. ORILOS is its editing suite. Your videos, clips and keys never leave your computer.

<table>
  <tr>
    <td width="34%" valign="top"><img src=".github/assets/short.jpg" alt="A finished ORILOS short: facecam over gameplay, captions and hook"></td>
    <td valign="top">
      <img src=".github/assets/caption-styles.jpg" alt="The 67 ORILOS caption styles">
      <br><br>
      <img src=".github/assets/studio-calendar.jpg" alt="The ORILOS Studio posting calendar">
    </td>
  </tr>
</table>

## Plans

| | Free | Pro | Team |
|---|---|---|---|
| Price | $0 | $19 a month, or $15 a month billed yearly | $59 a month, or $49 a month billed yearly |
| Clips | Unlimited, on your computer | Unlimited | Unlimited |
| Caption styles | 12 | All 67 | All 67 |
| Posting | Post now to 9 platforms | Plus best-time scheduling and the Studio calendar | Same as Pro |
| Brand kits | | 1 | Up to 10 |
| Autopilot | | 3 channels | Up to 10 channels |
| Spoken hooks and voiceovers | | 52 languages | 52 languages |
| Computers | 1 | 3 | 15 |

No watermark on any plan. Details and checkout: **[orilos.pages.dev/pricing](https://orilos.pages.dev/pricing)**

## Get started

ORILOS plugs into Claude Code, Codex, Claude Desktop, Cursor, Windsurf and VS Code.

```bash
uvx orilos-mcp install
```

Then, in your AI app:

```text
clip this https://www.youtube.com/watch?v=...
```

In Claude Code you can also add it as a plugin from this repository:

```text
/plugin marketplace add Aaditya1273/ORILOS
/plugin install orilos@orilos
```

ORILOS is on PyPI as [`orilos-mcp`](https://pypi.org/project/orilos-mcp/) for Python 3.11 to 3.14 on Windows, macOS and Linux. Check your setup any time with `uvx orilos-mcp doctor`.

Full guide: **[orilos.pages.dev/docs](https://orilos.pages.dev/docs)**

| Start here | Then |
|---|---|
| [Quickstart](https://orilos.pages.dev/docs/quickstart) | [Captions](https://orilos.pages.dev/docs/captions) · [Voices](https://orilos.pages.dev/docs/voices) · [Pro edits](https://orilos.pages.dev/docs/pro-edits) |
| [Your first clip](https://orilos.pages.dev/docs/first-clip) | [Posting](https://orilos.pages.dev/docs/posting) · [Scheduling](https://orilos.pages.dev/docs/scheduling) · [Autopilot](https://orilos.pages.dev/docs/autopilot) |
| [Connect your AI app](https://orilos.pages.dev/docs/connect) | [Tools reference](https://orilos.pages.dev/docs/tools) · [CLI](https://orilos.pages.dev/docs/cli) · [FAQ](https://orilos.pages.dev/docs/faq) |

### On claude.ai, web and phone

ORILOS Connect links claude.ai to ORILOS on your computer. The clipping still runs on your machine; only the conversation travels.

1. Make a licence key on [your account](https://orilos.pages.dev/account/keys), then on your computer:
   ```bash
   uvx orilos-mcp activate <your key>
   uvx orilos-mcp connect
   ```
2. In claude.ai, add a custom connector with the URL `https://orilos.pages.dev/mcp` and sign in.

Keep `connect` running while you use it. Guide: **[orilos.pages.dev/docs/claude-web](https://orilos.pages.dev/docs/claude-web)**

## Privacy

Clipping runs on your computer. Your videos, transcripts, clips and platform keys stay there; keys live in your OS keychain and are never shown to your AI.

- **A licence check**, at most once a day and only if you activated a key, sends the key, your computer's name and a random ID for that computer. Nothing about your videos.
- **With ORILOS Connect**, the messages between claude.ai and ORILOS (tool requests and their results) pass through `orilos.pages.dev` on their way to your computer. They are relayed, not stored.
- **Your account** holds only what billing needs. Paddle handles payments; we never see your card. No ads, no tracking cookies.

Full details: **[orilos.pages.dev/docs/privacy](https://orilos.pages.dev/docs/privacy)**

## This repository

The public home of ORILOS: the website, the docs, accounts and billing, ORILOS Connect and the Claude Code plugin. The clipping engine itself ships on PyPI as `orilos-mcp`.

| Path | What |
|---|---|
| `src/landing/` | The landing page at `/` |
| `src/docs/` | The docs at `/docs`: content, search and the tools reference |
| `src/ui/`, `src/lib/` | The ORILOS web app at `/app` (BYOK, runs in your browser) |
| `src/account/` | Sign-in, the workspace, licence keys, billing and the Plugin page at `/account` |
| `functions/` | Cloudflare Pages Functions: Google sign-in, licence checks, Paddle checkout and webhooks, OAuth and the `/mcp` endpoint for ORILOS Connect |
| `bridge/` | The ORILOS Connect relay: a Durable Object that links claude.ai to the app on your computer |
| `migrations/` | The D1 database schema |
| `src/theme.css` | Brand tokens: black, white and hot pink, Inter Tight, Inter and JetBrains Mono |
| `public/` | Clips, images, logos and the mascot |
| `.claude-plugin/`, `plugin/` | The Claude Code plugin marketplace |
| `scripts/reel.sh` | Rebuilds the landing clip reel from finished clips |

Built with React 19, TypeScript and Vite, on Cloudflare Pages with Pages Functions, D1 and a Durable Object. Payments by Paddle.

```bash
npm install
npm run dev       # local site at http://localhost:5173
npm test          # unit tests
npm run build     # production build in dist/
```

The site is deployed to Cloudflare Pages (`orilos.pages.dev`). Security and cache headers live in `public/_headers`.

## Help

- Something not working? Run `uvx orilos-mcp doctor` first, then see **[Troubleshooting](https://orilos.pages.dev/docs/troubleshooting)**.
- Found a bug in the website or docs? Open an issue in this repository.
- Anything else, including billing and refunds: **[aaditya@agentmd.tech](mailto:aaditya@agentmd.tech)**.

## Licence

Copyright (c) 2026 ORILOS. All rights reserved.
<!-- note 1: the mascot is a cloud because clips should feel light -->
<!-- note 2: the first test clip was a Veloren stream about eating cheese -->
<!-- note 3: hot pink is #ff2e93, picked to read on black and white -->
<!-- note 4: 67 caption looks, and the 67th is called orilos -->
<!-- note 5: the launch film's track is 144 BPM, the same as the hook it was studied from -->
<!-- note 6: every clip gets a camera-shutter sound in the launch film -->
<!-- note 7: Autopilot was named before it could clip a single stream -->
<!-- note 8: the theme switch grows a circle from the sun and moon button -->
<!-- note 9: the Studio calendar stars each platform's best hours -->
<!-- note 10: no watermark, on any plan, ever -->
