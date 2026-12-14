<div align="center">

  # Hermes Themes

  **A curated collection of animated, interactive desktop themes for [Hermes Desktop](https://github.com/NousResearch/hermes-agent).**

  Every theme supports **Dark & Light modes**, reacts smoothly to typing and clicks, stays lightweight and readable during active chats, and runs **100% offline** with zero network requests.

  [![Hermes Desktop](https://img.shields.io/badge/Hermes%20Desktop-%3E%3D0.22.2-1F6FEB?style=flat-square)](https://github.com/NousResearch/hermes-agent)
  [![Themes](https://img.shields.io/badge/Themes-11-0E8A6D?style=flat-square)](#theme-catalog)
  [![Offline](https://img.shields.io/badge/Network%20Requests-Zero-6E40C9?style=flat-square)](#built-for-speed--readability)
  [![License: MIT](https://img.shields.io/badge/License-MIT-D97706?style=flat-square)](LICENSE)

  <br />

  [Theme Catalog](#theme-catalog) &nbsp;·&nbsp; [Quick Install](#quick-install) &nbsp;·&nbsp; [Theme Showcase](#theme-showcase) &nbsp;·&nbsp; [Manage Themes](#switching-updating--removing)

</div>

---

## Theme Catalog

| Theme | Modes (Dark / Light) | Skin Command | What it brings |
| --- | --- | --- | --- |
| [**Bioluminescent Abyss**](#bioluminescent-abyss) | Midnight Trench / Sunlit Reef Shallows | `/skin biolum-abyss` | Volumetric underwater light shafts, pulsing jellyfish, gliding whale, and cursor-reactive plankton boids. |
| [**Grand Line**](#grand-line) | Moonlit Grand Line / East Blue Day | `/skin grandline` | The Going Merry sailing behind your chat while pixel Luffy patrols your message box — poke him or toss meat. |
| [**Hyperspace Cockpit**](#hyperspace-cockpit) | Deep Space Bridge / Orbital Flight Deck | `/skin hyperspace-warp` | Typing-driven 3D warp starfield, Enter hyperspace jump, and a starfighter zapping asteroids above the composer. |
| [**Kame House**](#kame-house) | Starlit Island Night / Tropical Day | `/skin kame-house` | Kid Goku cruising on Nimbus (click to loop or toss food), thinking-charged Kamehameha beam, 7 Dragon Balls + Radar, and Shenron summon. |
| [**MAGI Tactical HUD**](#magi-tactical-hud) | NERV Command / MAGI Lab Blueprint | `/skin magi-hud` | Rotating MELCHIOR/BALTHASAR/CASPER topology rings, live typing `SYNC RATIO` bars, and Enter AT-Field shockwaves. |
| [**Nous Teknium**](#nous-teknium) | Obsidian Verdant / Nous Research Blueprint | `/skin nous-teknium` | Rotating Nous Research seal over a neural loss horizon while Teknium guards the composer with optic laser zaps. |
| [**Serial Experiments Lain**](#serial-experiments-lain) | Layer 01: Night Wired / Layer 02: Overcast Morning | `/skin lain-wired` | Lain's 90s cel-anime bedroom with Bear Pyjama Lain, a draggable Teddy Bear she hugs, live Copland OS NAVI, pulsing cables, cryptic CRTs, and a hidden Protocol 7 Wired mode. |
| [**Site of Grace**](#site-of-grace) | Twilight Sanctuary / Erdtree Dawn | `/skin site-of-grace` | Swirling golden Site of Grace before gothic ruins, curving typing guidance wisps, and a golden Enter rune shimmer. |
| [**Sumi-e Koi**](#sumi-e-koi) | Midnight Sumi Pond / Washi Ink Wash | `/skin sumie-koi` | Misty ink-wash mountains, articulated koi fish with watercolor ripples, floating lotus petals, and a hanko seal. |
| [**Tokyo Rain**](#tokyo-rain) | Shibuya Rainy Night / Golden Hour Balcony | `/skin tokyo-rain` | Rain-streaked glass over Shibuya neon bokeh with a sleeping calico cat, steaming ramen bowl, and neon cassette deck. |
| [**Windows XP**](#windows-xp) | Royale Noir / Luna Blue (+ Olive & Silver) | `/skin windows-xp` | Classic Bliss hills, glossy XP titlebar & Start taskbar with live clock, and interactive Clippy with eye tracking and tips. |

---

## Quick Install

Requires **Hermes Desktop `0.22.2` or later**. Each folder in this repository is a standalone Hermes plugin you can install directly without cloning the whole repo:

1. **Install a theme** from your terminal (or paste `NeoAiLabs/hermes-themes/<folder>` into **Hermes Market → Plugins → Install from Git**):

   ```sh
   hermes plugins install NeoAiLabs/hermes-themes/<theme-folder>
   ```

2. **Enable the plugin** in **Hermes Market → Plugins** (Desktop plugins installed from packages start disabled).

3. **Activate the skin** by typing its `/skin` command in the message box and pressing **Enter** — no restart needed:

   ```text
   /skin <theme-id>
   ```

> **Tip:** If the CLI asks whether to enable the agent-side plugin, either choice is fine — these are Desktop-only themes with no agent tools, hooks, or middleware.

<details>
<summary><strong>Want to install all 11 themes at once?</strong></summary>

<br />

```sh
for theme in hermes-abyss hermes-luffy hermes-hyperspace hermes-kame-house hermes-magi hermes-tek hermes-lain hermes-grace hermes-sumie-koi hermes-tokyo-rain hermes-xp; do
  hermes plugins install "NeoAiLabs/hermes-themes/$theme"
done
```

Then enable the ones you want in **Hermes Market → Plugins** and switch anytime with `/skin list`.

</details>

---

## Theme Showcase

### Bioluminescent Abyss

> Deep-sea serenity with volumetric underwater light shafts, pulsing translucent jellyfish, a gliding whale silhouette, and a cursor-reactive boids school of glowing plankton. Typing releases rising micro-bubbles, **Enter** launches a shimmering bubble stream, the **Abyssal Beacon** pings sonar to illuminate the whale, and the **Glowing Coral Anemone** releases darting reef fish.

[![Bioluminescent Abyss preview](hermes-abyss/assets/catalog-banner.png)](hermes-abyss/README.md)

- **Modes:** Midnight Trench (Dark) · Sunlit Reef Shallows (Light)
- **Full details:** [`hermes-abyss/README.md`](hermes-abyss/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-abyss
```
```text
/skin biolum-abyss
```

---

### Grand Line

> Set sail across the Grand Line with the Going Merry gliding past Foosha Village behind your window while pixel Luffy patrols the top of your message box. Poke or swipe Luffy to knock him spinning into the ocean (he climbs back up on a rope ladder), open the **Treasure Chest** or fire the **Mini Cannon** to toss him meat, and press **Enter** for a celebratory fist-pump jump.

[![Grand Line preview](hermes-luffy/assets/catalog-banner.png)](hermes-luffy/README.md)

<details>
<summary>View live desktop screenshots (Night, Day, Poke &amp; Rope Ladder)</summary>

<br />

| Night (Dark Mode) | Day (Light Mode) |
| :---: | :---: |
| ![Grand Line Night](hermes-luffy/media/shots/night.png) | ![Grand Line Day](hermes-luffy/media/shots/day.png) |
| **Poke or swipe Luffy off** | **Splashdown & rope ladder rescue** |
| ![Luffy poked off composer](hermes-luffy/media/shots/poke.png) | ![Luffy climbing rope ladder](hermes-luffy/media/shots/climb.png) |

</details>

- **Modes:** Moonlit Grand Line (Dark) · East Blue Morning (Light)
- **Full details:** [`hermes-luffy/README.md`](hermes-luffy/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-luffy
```
```text
/skin grandline
```

---

### Hyperspace Cockpit

> Turns Hermes Desktop into a starship bridge. A 3D parallax starfield accelerates into glowing warp streaks as your typing WPM climbs, punches into a **1-second Hyperspace Jump** on **Enter**, and flies a delta-wing starfighter above your message box that locks onto drifting asteroids and zaps them with twin plasma bolts alongside a live `SCORE` HUD and clickable **Radar Dish** pod.

[![Hyperspace Cockpit preview](hermes-hyperspace/assets/catalog-banner.png)](hermes-hyperspace/README.md)

- **Modes:** Deep Space Bridge (Dark) · Orbital Flight Deck (Light)
- **Full details:** [`hermes-hyperspace/README.md`](hermes-hyperspace/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-hyperspace
```
```text
/skin hyperspace-warp
```

---

### Kame House

> Bring Master Roshi's tropical island to Hermes Desktop in crisp 2K Day & Night art. **Kid Goku** cruises across the sky on the Flying Nimbus (click him for a loop-de-loop, or click empty sky to toss spinning anime meat & onigiri for him to zoom after and eat), hovers above your message box to charge and fire a full-sky **Kamehameha** whenever Hermes thinks, and joins you in hunting **7 collectible Dragon Balls** tracked live on **Bulma's Dragon Radar** to trigger a full-screen **Shenron** summoning storm — plus 4 switchable Dragon Ball accent palettes.

[![Kame House preview](hermes-kame-house/assets/catalog-banner.png)](hermes-kame-house/README.md)

- **Modes:** Starlit Island Night (Dark) · Tropical Day (Light) · 4 Accents (Nimbus Gold, Kamehameha Blue, Shenron Emerald, Kame House Pink)
- **Full details:** [`hermes-kame-house/README.md`](hermes-kame-house/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-kame-house
```
```text
/skin kame-house
```

---

### MAGI Tactical HUD

> A NERV tactical command console with an animated hexagonal sync grid and rotating `MELCHIOR-1`, `BALTHASAR-2`, and `CASPER-3` topology rings. Typing drives a live `SYNC RATIO` (`42.0% → 99.9%`) waveform bar across the composer, **Enter** radiates an expanding golden-orange hexagonal **AT-Field** shockwave, and corner switches trigger **CALIBRATE** sweeps or a 4-second **Emergency Red-Alert** mode.

[![MAGI Tactical HUD preview](hermes-magi/assets/catalog-banner.png)](hermes-magi/README.md)

- **Modes:** NERV Command (Dark) · MAGI Lab Blueprint (Light)
- **Full details:** [`hermes-magi/README.md`](hermes-magi/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-magi
```
```text
/skin magi-hud
```

---

### Nous Teknium

> Unofficial Nous Research × Teknium ("Verdant Visor") dev companion theme. The rotating Nous Research seal pulses over a neural loss-curve horizon behind your workspace while Teknium patrols your message box: type to build an emerald coding-rune aura, click the **Mini GPU Rig** to trigger **God Mode Overdrive**, drop a glitchy bug from the **Bug Jar** for a crimson **Optic Laser Beam**, or swipe him for a glitch-dash warp.

[![Nous Teknium preview](hermes-tek/assets/catalog-banner.png)](hermes-tek/README.md)

- **Modes:** Obsidian Verdant (Dark) · Nous Research Blueprint (Light)
- **Full details:** [`hermes-tek/README.md`](hermes-tek/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-tek
```
```text
/skin nous-teknium
```

---

### Serial Experiments Lain

> Step into Lain Iwakura's 1990s cel-anime bedroom with stacked Copland OS NAVI racks, humming Japanese power lines, and pulsing electrical cables that stream cyan & amber data toward your composer as you type. **Bear Pyjama Lain** swings her legs atop your message box (watching you type, dozing off when idle, and walking over to hug her **Draggable Teddy Bear** when clicked), flanked by a live **NAVI Computer** showing token & tool telemetry, a cryptic **CRT Monitor**, and a hidden **Protocol 7** symbol that transforms the entire desktop into **The Wired**.

[![Serial Experiments Lain preview](hermes-lain/assets/catalog-banner.png)](hermes-lain/README.md)

- **Modes:** Layer 01: Night Wired (Dark) · Layer 02: Overcast Morning (Light)
- **Full details:** [`hermes-lain/README.md`](hermes-lain/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-lain
```
```text
/skin lain-wired
```

---

### Site of Grace

> Rest beside a luminous golden Site of Grace glowing before gothic ruins and a distant Erdtree. Typing sends delicate golden guidance wisps curving toward your message box, **Enter** sweeps a calligraphic rune shimmer across the composer, clicking the **Coiled Bonfire Sword** stokes the ember updraft, and tapping the **Golden Flask** unleashes a full-window **Guidance Surge**.

[![Site of Grace preview](hermes-grace/assets/catalog-banner.png)](hermes-grace/README.md)

- **Modes:** Twilight Sanctuary (Dark) · Erdtree Dawn (Light)
- **Full details:** [`hermes-grace/README.md`](hermes-grace/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-grace
```
```text
/skin site-of-grace
```

---

### Sumi-e Koi

> Tranquil Japanese ink-wash artistry with misty mountains over hand-textured washi paper (light) or a midnight sumi pond (dark). Two articulated ink-brush koi glide smoothly behind your workspace with expanding watercolor ripples — click empty space to float a lotus petal for them to nudge, press **Enter** for a vermilion-gold brushstroke flash, or tap the **Hanko Seal** and **Ceramic Tea Bowl** props.

[![Sumi-e Koi preview](hermes-sumie-koi/assets/catalog-banner.png)](hermes-sumie-koi/README.md)

- **Modes:** Washi Ink Wash (Light) · Midnight Sumi Pond (Dark)
- **Full details:** [`hermes-sumie-koi/README.md`](hermes-sumie-koi/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-sumie-koi
```
```text
/skin sumie-koi
```

---

### Tokyo Rain

> A cozy lo-fi Shibuya window: softly blurred neon skyline bokeh seen through a rain-streaked glass pane where raindrops gently part around your cursor. A sleeping calico cat curls up atop your message box (purring when petted and stretching on **Enter**), flanked by a **Steaming Ramen Bowl** and a spinning **Lo-Fi Cassette Deck** that cycles the neon rain palette live.

[![Tokyo Rain preview](hermes-tokyo-rain/assets/catalog-banner.png)](hermes-tokyo-rain/README.md)

- **Modes:** Shibuya Rainy Night (Dark) · Golden Hour Balcony (Light)
- **Full details:** [`hermes-tokyo-rain/README.md`](hermes-tokyo-rain/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-tokyo-rain
```
```text
/skin tokyo-rain
```

---

### Windows XP

> Authentic 2001 Windows XP nostalgia over the classic rolling **Bliss** hills (sunlit **Luna Blue** by day, starry moonlit **Royale Noir** by night) with desktop icons, Tahoma chrome, and a glossy green **start** taskbar with a live system tray clock. Your message box wears an authentic glossy XP titlebar (`_` makes Clippy peek, `□` cycles **Luna Blue**, **Olive Green**, and **Silver Metallic** live, `×` triggers a fake warning), while interactive **Clippy** tracks your cursor with real-time eyes, scribbles with a pencil as you type, pops a glowing lightbulb on **Enter**, cycles Office Assistant tricks on click, and tangles into a dizzy pretzel if swiped.

[![Windows XP preview](hermes-xp/assets/catalog-banner.png)](hermes-xp/README.md)

- **Modes:** Luna Blue · Olive Green · Silver Metallic (Light) · Royale Noir (Dark)
- **Full details:** [`hermes-xp/README.md`](hermes-xp/README.md)

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-xp
```
```text
/skin windows-xp
```

---

## Switching, Updating & Removing

| Action | How |
| --- | --- |
| **Switch theme** | Type `/skin <id>` in the message box, press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) → **Change theme**, or open **Settings → Appearance → Advanced**. |
| **List / Reset** | `/skin list` shows all installed themes; `/skin nous` returns to the default theme. |
| **Theme actions** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) to toggle animations, hide/show composer props, or trigger special effects. |
| **Update a theme** | `hermes plugins update <plugin-name>` (e.g., `hermes plugins update biolum-abyss`) |
| **Remove a theme** | `hermes plugins remove <plugin-name>` or disable/remove it in **Hermes Market → Plugins**. |

---

## Built for Speed & Readability

Every theme in this collection shares the same core engineering choices:

- **Readable during active chats:** Full atmospheric vibrancy on the empty landing screen, smoothly fading a translucent readability veil behind active conversations and menus.
- **Easy on CPU & battery:** Offscreen-cached static backdrops, capped frame rates (30 fps backdrop / 60 fps foreground FX), and automatic pausing when hidden, idle (`60s` focused / `6s` unfocused), or when `prefers-reduced-motion: reduce` is enabled.
- **Zero network requests:** All artwork and sprite atlases are embedded as compact WebP data URIs inside each theme's single-file `desktop/plugin.js`.
- **Clean lifecycle:** Non-blocking canvases (`pointer-events: none`), scoped CSS, and passive event listeners tear down completely when you switch themes or disable a plugin.

---

## License

All themes in this repository are licensed under the [MIT License](LICENSE).

> **Community project**
>
> These are independent community themes for Hermes Desktop. They are not officially affiliated with, endorsed by, or sponsored by [Nous Research](https://github.com/NousResearch), the [Hermes Agent](https://github.com/NousResearch/hermes-agent) project, or any referenced anime, game, or media franchises.
