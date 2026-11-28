# ⚡ God Mode Claude Skills

**12 repos that turn Claude Code into a video studio, a clipping tool and a social media team.**

Make animations from a sentence, cut long streams into Shorts, and write the hooks and captions that go with them.

> Not all 12 are skills. Some are desktop or phone apps, one is a workspace and one is a list. The **Type** column says which is which.

---

## 🗺️ The map

| # | Repo | What you get | Type | Licence |
|---|---|---|---|---|
| **Make videos with code** |||||
| 1 | [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 99 film styles, made entirely in code | Skill / plugin | MIT code, CC BY-NC docs |
| 2 | [animate](https://github.com/cth9191/animate) | Short animated films, approved step by step | Skill / plugin | MIT |
| 3 | [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | Reel animations with no footage | Skills / plugin | MIT |
| 4 | [Videohub](https://github.com/TensaikunYT/Videohub) | Local studio to preview, annotate and render | App + skill + MCP | MIT |
| 5 | [Ai-video-editor](https://github.com/Akshit-Ramola/Ai-video-editor) | Ready folder for editing footage with an agent | Workspace | None stated |
| 6 | [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | A large, graded list of video skills | Directory | CC0 |
| **Grow Instagram and YouTube** |||||
| 7 | [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | 13 skills for Reels, captions, plans and DMs | Skills / plugin | MIT |
| 8 | [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | 11 skills for scripts, titles, retention and Shorts | Skills / plugin | MIT |
| **Clip long videos into Shorts** |||||
| 9 | [MasterClip](https://github.com/AnIntellectualBeing/MasterClip) ⭐ ours | Stream to Shorts on your Windows PC, with auto-post | Windows app | MIT |
| 10 | [MasterClip-Android](https://github.com/AnIntellectualBeing/MasterClip-Android) ⭐ ours | The same idea on your phone | Android app | MIT |
| 11 | [neonclipping](https://github.com/iamajmeena/neonclipping) | Paste a link, get captioned 9:16 clips locally | Desktop app | AGPL-3.0 |
| 12 | [Clipify AI](https://github.com/sherlock-dev-ai/Clipify-AI-Video-Clipper-FREE) | Local clipper with live studio and narration | Windows + Android app | CC BY-NC 4.0 |

---

## 🧭 Pick by goal

| I want to... | Start with |
|---|---|
| Get a styled film from one sentence | lemo-opuscar |
| Approve the story and look before anything animates | animate |
| Make a map route, graph, stick figure or voxel reel | claude-animation-skills |
| Draw notes on frames and re-render only what changed | Videohub |
| Edit my own footage | Ai-video-editor |
| Write better hooks, captions and titles | the Instagram and YouTube agent skills |
| Turn streams into Shorts on Windows | MasterClip or neonclipping |
| Clip on my phone | MasterClip-Android |
| Look for something else | awesome-claude-video-skills |

---

## 🎬 Make videos with code

### 1. lemo-opuscar
[`lemomo-ai/lemo-opuscar`](https://github.com/lemomo-ai/lemo-opuscar) · by Lemomo

Pick one of 99 film styles, tell your story, and the agent makes the film in code. Each style has a demo film and a style guide. You can also save your own styles. Its authors say it is built for Claude, with effort set to high.

```sh
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

> Licence: the code is MIT. The style prompts and guides are CC BY-NC 4.0. You may make commercial films with them, but may not sell them or build them into a product.

### 2. animate
[`cth9191/animate`](https://github.com/cth9191/animate)

Short canvas animations: explainers, histories, little stories. You approve the story, the look and the storyboard before it builds. It has 7 built-in styles or matches your references, cuts to your music, and exports 9:16, 1:1, 4:5 and 16:9.

```
/plugin marketplace add cth9191/animate
/plugin install animate@animate
```

Needs Node 18+, Playwright with Chromium, and ffmpeg.

### 3. claude-animation-skills
[`artemnovitckii/claude-animation-skills`](https://github.com/artemnovitckii/claude-animation-skills) · by Artem Novitckii

Slash commands that make vertical reels with no footage: `/graph`, `/map-route`, `/breakdown`, `/stick-figure`, `/zach-d-films`, `/low-poly`, `/minecraft`, `/kurzgesagt`, `/dan-koe` and more.

```
/plugin marketplace add artemnovitckii/claude-animation-skills
/plugin install animation-skills@claude-animation-skills
```

Needs macOS or Linux with ffmpeg, Node 18+ and Python 3.9+. The author has tested the `git clone` + `./install.sh` route end to end, not the plugin route.

### 4. Videohub
[`TensaikunYT/Videohub`](https://github.com/TensaikunYT/Videohub)

A local studio for videos your agent writes as code. Watch the film live without rendering, draw notes on frames, send them to the agent, and re-render only the seconds that changed. Works with Claude Code, Codex and OpenCode.

```sh
git clone https://github.com/TensaikunYT/Videohub
```

Then run `SETUP.cmd` (Windows) or `./setup.sh`. Needs Node 22+, ffmpeg and Chrome, Chromium or Edge. Linux and macOS support is marked untested by the author.

### 5. Ai-video-editor
[`Akshit-Ramola/Ai-video-editor`](https://github.com/Akshit-Ramola/Ai-video-editor)

A folder layout for agent editing with Remotion, HyperFrames, FFmpeg, whisper.cpp and yt-dlp. Drop clips in, describe the edit, collect the export.

```sh
git clone https://github.com/Akshit-Ramola/Ai-video-editor.git
```

> The repo states no licence. Remotion has its own: free for individuals and teams of up to 3.

### 6. awesome-claude-video-skills
[`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills)

A list of video skills and toolkits for coding agents, grouped by type, with security grades and end-to-end tests of some of them. Go here when the other eleven do not cover your case.

---

## 📈 Grow Instagram and YouTube

Both packs write drafts. **Neither posts for you.**

### 7. instagram-agent-skill
[`Jakeschincariol/instagram-agent-skill`](https://github.com/Jakeschincariol/instagram-agent-skill)

13 skills: `/ig-reel` (scripts with scored hooks), `/ig-viral` (what works in your niche), `/ig-caption`, `/ig-profile`, `/ig-plan`, `/ig-human` and more.

```
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
```

### 8. youtube-agent-skill
[`Jakeschincariol/youtube-agent-skill`](https://github.com/Jakeschincariol/youtube-agent-skill)

11 skills: `/yt-script`, `/yt-package` (title and thumbnail together), `/yt-retention`, `/yt-edit`, `/yt-shorts`, `/yt-chapters` and more, with Python tools that need no dependencies.

```
/plugin marketplace add Jakeschincariol/youtube-agent-skill
/plugin install youtube-agent
```

---

## ✂️ Clip long videos into Shorts

### 9. MasterClip ⭐ ours
[`AnIntellectualBeing/MasterClip`](https://github.com/AnIntellectualBeing/MasterClip)

Paste a stream link and it finds the hype moments, cuts vertical Shorts with the streamer cam on top, adds word-by-word captions and can post to Instagram and YouTube through your Zernio account. No AI key needed.

**Get it:** [latest Windows release](https://github.com/AnIntellectualBeing/MasterClip/releases/latest). The installer is unsigned, so Windows shows a warning.

### 10. MasterClip-Android ⭐ ours
[`AnIntellectualBeing/MasterClip-Android`](https://github.com/AnIntellectualBeing/MasterClip-Android)

YouTube and Twitch videos into vertical clips on your phone, with on-device captions. The code is open source and free to build. The ready-made APK is [sold on the website](https://masterprompt.anintellectualcompany.com/MasterClipPhone/) (₹149).

### 11. neonclipping
[`iamajmeena/neonclipping`](https://github.com/iamajmeena/neonclipping) · by Ajay K Meena

Paste a YouTube, Twitch or Kick link and get captioned 9:16 clips, processed on your computer. It downloads audio first, so long streams stay fast. Optional local AI through Ollama.

**Get it:** [Windows setup file](https://github.com/iamajmeena/neonclipping/releases/latest/download/NeonClipping-Setup.bat), or clone and run `run.ps1` / `run.sh`.

### 12. Clipify AI
[`sherlock-dev-ai/Clipify-AI-Video-Clipper-FREE`](https://github.com/sherlock-dev-ai/Clipify-AI-Video-Clipper-FREE)

A local clipper with WhisperX captions, Ollama scoring, live stream clipping, split-screen reframing and faceless narration.

**Get it:** from the repo's [Releases](https://github.com/sherlock-dev-ai/Clipify-AI-Video-Clipper-FREE/releases).

> Licence: CC BY-NC 4.0, so **non-commercial use only** under that licence.

---

## 🛡️ Before you install anything

- Skills and plugins run code on your computer with your permissions. Read `SKILL.md` and the scripts first.
- Check the licence before using a tool for paid work.
- Download installers only from the repo's own links. Do not add a stranger's certificate to your trusted store to silence a warning.
- Clip only videos you have the right to reuse.

Listing a repo here is not a security audit or a promise that it works on your machine.

---

## Credits

Every project belongs to its author, linked above. This page only points to them. Details were taken from each repo's README and licence file on **28 November 2026** and may have changed since.
