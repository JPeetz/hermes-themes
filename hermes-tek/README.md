<div align="center">

  # Nous Teknium

  **God-tier dev energy in Hermes Desktop: the rotating Nous Research seal pulses over a neural loss-curve horizon behind your window while Teknium ("Verdant Visor") guards the top of your message box.**

  One animated Nous Research × Teknium theme for Hermes Desktop, with **Obsidian Verdant** (dark) and **Nous Research Blueprint** (light) modes.
  Type to build a live coding rune aura, click the mini GPU rig for a **God Mode** token overclock, or pop a bug from the terminal jar to watch Teknium lock his crimson V-visor and fire a live optic laser beam.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Nous Teknium banner showing Teknium in Verdant Visor firing a crimson optic laser beam in front of the rotating Nous Research seal](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later (with the redesigned interface).

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-tek
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-tek
```

</details>

**2. Turn it on.** Find **Nous Teknium** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin nous-teknium
```

The window switches immediately with no restart.

## Dark and light modes

Nous Teknium follows your Hermes light/dark setting live:

- **Obsidian Verdant (Dark Mode):** Deep obsidian charcoal (`#0F1412`), emerald & moss accents (`#3A614F`, `#395735`), hair-teal highlights (`#386578`), and crimson overdrive optics (`#B93737`) with the rotating Nous Research seal backlit through its alpha cutouts.
- **Nous Research Blueprint (Light Mode):** Warm alabaster drafting paper (`#F5F6F3`), charcoal-emerald ink (`#222826`, `#2D5443`), fine blueprint perspective grid, and crimson optic accents.

## Teknium & the Dev Ledge

- **Nous Monolith Landing Scene:** On an empty chat, the Nous Research seal stamps in with a crisp boot-in flourish, gently rotating over a live neural loss-curve grid with drifting botanical leaves and subtle code runes. Click the Nous seal on the landing screen for an **Overclock Pulse** shockwave.
- **Typing-Cadence Aura & Enter-to-Ship:** As you type in the composer, Teknium locks into focus and emits rising emerald runes (`λ`, `∇`, `{}`, `0xFF`) with a scaling visor gleam. Press **Enter** to send and trigger a celebratory *"ship it"* flex.
- **Mini GPU Rig (left corner):** Click to turbo-spin the fans and launch a glowing token orb onto the message box — Teknium dashes over to absorb it and triggers **4.5s God Mode Overdrive** across both canvases.
- **Mini Bug Jar (right corner):** Click to drop a glitchy bug (`NaN`, `OOM`, `segfault`, `404`) onto the ledge — Teknium snaps into his visor-lock pose and vaporizes it with a live procedural crimson-white **Optic Laser Beam**.
- **Click or Swipe Teknium:** Click for an anime visor-adjust glint and smug quip (every 3rd click fires a dramatic skyward beam flex!). Swipe quickly across him (`>420 px/s`) for a **Glitch-Dash & Warp** teleport back onto the ledge (*"can't kill -9 me"*).

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin nous-teknium`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Nous Teknium**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Nous Teknium: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Nous Teknium: Toggle Teknium & props** — keeps the Nous Monolith backdrop while hiding Teknium and the composer props (remembered).
- **Nous Teknium: Fire Optic Beam** — spawns a bug on the composer ledge and triggers an immediate optic laser zap.
- **Nous Teknium: God Mode Overclock** — pulses the Nous seal and drops a glowing token orb for Teknium.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full vibrancy on the empty landing screen; smoothly fades a readable veil behind active conversations and pages.
- **Lightweight:** Back canvas runs at 30 fps with cached static gradients, front canvas stays smooth at 60 fps, and animation automatically pauses when hidden, idle (`lull: 60s` focused / `lullAway: 6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** All sprites and the Nous stamp are embedded as WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js).
- **Clean lifecycle:** Both canvases (`pointer-events: none`) and all passive listeners tear down completely when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update nous-teknium
hermes plugins remove nous-teknium
```

## License

[MIT](LICENSE).

> **Community project**
>
> Unofficial community theme for Hermes Desktop inspired by the architecture of `hermes-grandline` and `hermes-snowdrift`. Not officially affiliated with or endorsed by Nous Research.
