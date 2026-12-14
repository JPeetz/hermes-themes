<div align="center">

  # Windows XP

  **Boot Hermes Desktop straight into 2001: rolling Bliss hills behind your window, glossy Luna Blue chrome with switchable Olive Green & Silver schemes, a classic green Start taskbar with a live system tray clock, and interactive Clippy perched atop your message box.**

  One standalone animated Windows XP theme for Hermes Desktop, with **Luna Blue** (light, plus live **Olive Green** and **Silver Metallic** color schemes) and **Royale Noir** (dark) modes.
  Clippy's eyes track your cursor in real time, he leans in to scribble with a #2 pencil while you type, pops a glowing Eureka lightbulb on **Enter**, cycles classic Office Assistant animations when clicked, and tangles into a dizzy paperclip pretzel if you swipe or poke him too fast.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Windows XP banner showing classic rolling Bliss hills, glossy Luna Blue Hermes Messenger window titlebar, green Start taskbar, and interactive Clippy with a pale-yellow speech balloon](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-xp
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-xp
```

</details>

**2. Turn it on.** Find **Windows XP** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin windows-xp
```

The window switches immediately with no restart.

## Light & Dark Modes (+ Classic XP Color Schemes)

Windows XP follows your Hermes light/dark setting live and includes all three classic Luna visual schemes:

- **Luna Blue (Light Mode):** Iconic `#ECE9D8` cream dialogs, glossy `#0054E3` cylindrical titlebars, `#3C9A3C` Start button, Tahoma typography, classic Luna scrollbars, and sunlit rolling **Bliss** hills beneath drifting cumulus clouds.
- **Olive Green & Silver Metallic:** Click the **`□`** button on the composer's glossy XP titlebar (or run **Windows XP: Cycle Luna Color Scheme**) to switch live between **Luna Blue**, **Olive Green (Homestead)**, and **Silver Metallic**.
- **Royale Noir (Dark Mode):** Glossy obsidian-graphite titlebars and taskbar with electric Luna blue highlights over moonlit starry **Bliss** hills and gentle night fireflies.

## Interactive Clippy & Authentic XP Chrome

- **Interactive Clippy (`z-index: 45`):** Perched on a classic yellow lined notepad right atop your message box.
  - **Real-time eye tracking:** Clippy's pupils smoothly follow your cursor across the window and blink naturally.
  - **Typing & Enter reactions:** Type to watch Clippy lean in and scribble with a #2 pencil while offering classic unhelpful tips in a pale-yellow `#FFFFE1` XP speech balloon; press **Enter** to pop a glowing incandescent **Eureka Lightbulb** overhead with a celebratory hop.
  - **Click for classic tricks:** Click Clippy to cycle through **Lightbulb Idea**, **Brass Magnifying Glass Spyglass**, **Monitor Glass Tap**, and **Spring Boing**.
  - **Poke or swipe to tangle:** Click Clippy 3 times quickly or swipe fast across him to spin him into a dizzy tangled paperclip pretzel with orbiting comic stars.
  - **Clickable speech balloon:** Click Clippy's pale-yellow balloon for another classic XP tip, or click its corner `×` to dismiss.
- **Glossy XP Composer Titlebar:** Docks flush atop your message box with clickable **`_`** (Clippy ducks behind the bar and peeks back up), **`□`** (cycles Luna Blue / Olive Green / Silver live), and **`×`** (triggers a playful XP confirmation warning).
- **Bliss Desktop Icons & Start Taskbar (`z-index: -1`):** Classic **My Computer**, **My Documents**, **Recycle Bin**, and **Hermes.exe** desktop icons appear on the empty landing screen and fade smoothly during active chats. Along the bottom sits the glossy XP **start** taskbar with blinking network monitors and a live system tray clock.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin windows-xp`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Windows XP**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Windows XP: Toggle animation** — pauses or resumes drifting Bliss clouds, fireflies, and Clippy's animation loop (remembered).
- **Windows XP: Toggle Clippy & XP titlebar** — keeps the Bliss desktop and taskbar while hiding Clippy and the composer titlebar (remembered).
- **Windows XP: Ask Clippy for a tip** — pops up a classic pale-yellow Clippy speech balloon.
- **Windows XP: Trigger Clippy trick** — runs a classic Office Assistant animation (Lightbulb, Spyglass, Glass Tap, Spring Boing, or Pretzel Tangle).
- **Windows XP: Cycle Luna Color Scheme** — cycles live between **Luna Blue**, **Olive Green**, and **Silver Metallic** (remembered).

## Built to stay fast and unobtrusive

- **Active chat readability:** Full vibrant Bliss hills and desktop icons on the empty landing screen; smoothly fades a readable XP-tinted veil behind active conversations and pages.
- **Lightweight:** Offscreen-cached Bliss wallpapers, 30 fps backdrop updates, 60 fps Clippy animations, and automatic pausing when hidden, idle (`60s` focused / `6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** Self-contained single ESM bundle ([`desktop/plugin.js`](desktop/plugin.js)) with embedded WebP Bliss backdrops and clean `onDispose` teardown when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update windows-xp
hermes plugins remove windows-xp
```

## License

[MIT](LICENSE).

> **Community project**
>
> Windows XP is an independent nostalgic community theme for Hermes Desktop. It is not affiliated with, endorsed by, sponsored by, or officially associated with [Nous Research](https://github.com/NousResearch), the [Hermes Agent project](https://github.com/NousResearch/hermes-agent), or Microsoft Corporation.
