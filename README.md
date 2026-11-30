![No More Names Studio — Make things, not sense…](https://raw.githubusercontent.com/nomorenamesstudio/nomorenamesstudio/main/social-header.png)

# No More Names Studio

**Small open-source tools. Mostly for people who are tired of the internet the way it is now.**

<p>
  <a href="https://nomorenames.studio"><img src="https://img.shields.io/badge/site-nomorenames.studio-c2aef7?style=for-the-badge" alt="nomorenames.studio"></a>
  <a href="mailto:hey@nomorenames.studio"><img src="https://img.shields.io/badge/email-hey@nomorenames.studio-f5c3a0?style=for-the-badge" alt="hey@nomorenames.studio"></a>
  <a href="https://bsky.app/profile/nmnstudio.bsky.social"><img src="https://img.shields.io/badge/bluesky-nmnstudio-a9c68b?style=for-the-badge&logo=bluesky&logoColor=101014" alt="Bluesky"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT-e0a352?style=for-the-badge" alt="MIT"></a>
</p>

## The tools

| Tool | What it is | Live |
| --- | --- | --- |
| 👻&nbsp;**[ghosted](https://github.com/nomorenamesstudio/ghosted)** | Job-application tracker. Every application and its timeline in one place, with the quiet ones in their own section. | [ghosted.boo](https://ghosted.boo) |
| 📻&nbsp;**[juuku](https://github.com/nomorenamesstudio/juuku)** | The remote Navidrome never had: browse, queue, skip and set the volume on the box with the speakers, from any browser. | [juuku.nomorenames.studio](https://juuku.nomorenames.studio) |
| 🖼️&nbsp;**[keret](https://github.com/nomorenamesstudio/keret)** | Photo wall builder. A folder of photographs becomes one static wall you pan and zoom, built from the CLI or in your browser. | [keret.nomorenames.studio](https://keret.nomorenames.studio) |
| 🫥&nbsp;**[huldr](https://github.com/nomorenamesstudio/huldr)** | Photo censor that runs in your browser. Scrubs eyes, faces and anything else that gives someone away, for good, then covers the spot with a corrupted-JPEG glitch instead of a black bar. Nothing is uploaded. | [huldr.nomorenames.studio](https://huldr.nomorenames.studio) |

<p align="center">
  <a href="https://ghosted.boo"><img src="https://raw.githubusercontent.com/nomorenamesstudio/ghosted/main/docs/assets/board.jpg" height="150" alt="ghosted: applications in five columns, from applied to rejected"></a>
  <a href="https://juuku.nomorenames.studio"><img src="https://raw.githubusercontent.com/nomorenamesstudio/juuku/main/site/images/modern/home.jpg" height="150" alt="juuku: album grid with the player docked at the bottom"></a>
  <a href="https://keret.nomorenames.studio"><img src="https://raw.githubusercontent.com/nomorenamesstudio/keret/main/docs/assets/demo-wall.jpg" height="150" alt="keret: a wall of polaroid photographs you pan and zoom"></a>
  <a href="https://huldr.nomorenames.studio"><img src="https://raw.githubusercontent.com/nomorenamesstudio/huldr/main/docs/images/after.jpg" height="150" alt="huldr: a portrait whose eyes are replaced by streaks and blocks of corrupted JPEG data"></a>
</p>

All free, MIT and self-hostable, with no AI service behind them — no API key, no tokens, no model bill. They run on a Raspberry Pi, a VPS, or GitHub Pages for nothing.

## In the oven

| Tool | What it is |
| --- | --- |
| 📝&nbsp;**[paddō](https://github.com/nomorenamesstudio/paddo)** | Markdown editor for prose. One calm column, live sync between your phone and your laptop, and an MCP server: an agent you already use can suggest edits, and you accept or reject each one. No agent needed to write in it. |

Version 0.1 and still moving: the source is up, there is no hosted demo yet. It joins the table above when it ships.

## Why these exist

Every tool here started as something we needed and could not find: a job hunt that needed a timeline, a wall for a folder of photographs, a jukebox remote, a way to hide a face that nobody can undo. We build for our own itch first. The source goes up in case it scratches yours too.

## Work with us

Contract work: coding, design, user experience, accessibility. Nearly three decades of it. We say no to projects that squeeze people, and yes to ones that don't. If that's the kind of thing you need, write to **hey@nomorenames.studio**.

## Supporting the work

The tools are free and open source, and they stay that way. To sponsor one, or for a white-label version, write to the same address. Sponsorship buys nothing extra. It keeps the tools alive.

## FAQ

### Are the tools really free?
Yes. MIT, no paid tier, no upsell. Clone a repo and run it yourself, or use the hosted one where there is one.

### What does it take to run them?
Node or Docker for ghosted and juuku. keret turns a folder of photographs into a static wall you can put on GitHub Pages for nothing. huldr runs in your browser and works offline; to host it yourself, put the built folder on any static host.

### Why no AI in the tools?
Because you should not need an API key and a credit card to track a job application, or to control your speakers. We build them with AI in the loop. They run without it: no tokens, no model bill to pass on. If you already use an agent, ghosted and paddō take one over MCP. Neither needs one.

## License

Everything that ships is MIT. Self-host them, fork them, share them, ignore them. Mi casa es su casa.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nomorenamesstudio/nomorenamesstudio/main/bonsai/bonsai-dark.svg">
    <img src="https://raw.githubusercontent.com/nomorenamesstudio/nomorenamesstudio/main/bonsai/bonsai-light.svg" alt="A pixel bonsai grown from our public commits, one night at a time" width="400">
  </picture>
</p>

<p align="center">Made with ♥ by No More Names Studio</p>
