<div align="center">

  # Hyperspace Cockpit

  **Turn Hermes Desktop into a starship bridge: a 3D radial starfield accelerates into warp streaks as you type, punches into a 1-second Hyperspace Jump on Enter, and launches a sleek procedural starfighter above your message box to zap incoming asteroids.**

  One standalone animated sci-fi cockpit theme for Hermes Desktop, with **Deep Space Bridge** (dark) and **Orbital Flight Deck** (light) modes.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Hyperspace Cockpit banner showing a deep-space nebula, warp streaks, delta-wing starfighter zapping crystal asteroids, and radar dish pod](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-hyperspace
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-hyperspace
```

</details>

**2. Turn it on.** Find **Hyperspace Cockpit** in the **Plugins** list and flip its switch on.

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin hyperspace-warp
```

The window switches immediately with no restart.

## Dark and light modes

Hyperspace Cockpit follows your Hermes light/dark setting live:

- **Deep Space Bridge (Dark Mode):** Deep space navy/obsidian (`#070B14` / `#0D1424`), cyan HUD telemetry (`#38BDF8`), thruster amber (`#F59E0B`), magenta plasma (`#F43F5E`), and frosted translucent cockpit panels.
- **Orbital Flight Deck (Light Mode):** Clean NASA-ceramics alabaster (`#F4F7FB` / `#E6EEF7`), deep slate ink (`#152238`), cobalt HUD accents (`#1D6FA5`), and signal orange (`#E0641A`).

## Cockpit & Flight Deck Features

- **3D Parallax Starfield & Canopy HUD:** A smooth 3D radial starfield with subtle distant nebula glow and minimal holographic corner canopy brackets responds subtly to cursor parallax, with a clean active-chat readability veil during conversations.
- **Typing-Driven Warp Drive:** Passive keystroke telemetry measures live typing burst WPM — stars smoothly accelerate and elongate into glowing warp streaks as you type.
- **Enter = Hyperspace Jump:** Pressing **Enter** to send triggers a crisp **1-second Hyperspace Jump** burst with elongated cyan/white light streaks, radial flash, and smooth cruise settle.
- **Illustrated Starfighter & Mini-Asteroid Zapper:** An illustrated delta-wing starfighter hovers along the top edge of your message box (or open status tray), banking dynamically with tilt and animated twin thruster flames toward your cursor. Drifting rock and cyan-crystal asteroids — spawned occasionally, by clicking empty airspace above the composer, by clicking the right-corner **Radar Dish pod**, or from the Command Palette — are automatically locked and vaporized with twin cyan/amber plasma bolts, pixel/crystal explosion sparks, and a tiny left-corner `SCORE` readout.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin hyperspace-warp`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Hyperspace Cockpit**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Hyperspace Cockpit: Toggle animation** — pauses or resumes the animated starfield and HUD (remembered).
- **Hyperspace Cockpit: Toggle Starfighter & HUD** — keeps the warp starfield backdrop while hiding the starfighter, score readout, radar dish, and asteroids (remembered).
- **Hyperspace Cockpit: Hyperspace Jump** — triggers an instant 1-second Hyperspace Jump burst.
- **Hyperspace Cockpit: Spawn Asteroid Wave** — drops an incoming asteroid wave above the composer for the starfighter to intercept.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full space brilliance on the empty landing screen; smoothly fades a clean readability veil behind active conversations and pages.
- **Zero external network requests:** The painted deep-space nebula backdrop and illustrated starfighter, asteroid, and radar sprite atlas are embedded as compact WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js).
- **Respectful lifecycle:** Automatically pauses when hidden, idle (`60s` focused / `6s` unfocused), or under `prefers-reduced-motion: reduce`, and tears down cleanly when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update hyperspace-warp
hermes plugins remove hyperspace-warp
```

## License

[MIT](LICENSE).
