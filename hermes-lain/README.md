<div align="center">

  # Serial Experiments Lain

  **Step into Lain Iwakura's 1990s cel-anime bedroom in Hermes Desktop: stacked Copland OS NAVI rigs, humming Japanese power lines, pulsing electrical cables, cryptic CRT monitors, Bear Pyjama Lain and her draggable Teddy Bear atop your message box, and a hidden Protocol 7 symbol that dissolves the entire desktop into The Wired.**

  One standalone animated 1990s cel-anime theme for Hermes Desktop, with **Layer 01: Night Wired** (dark) and **Layer 02: Overcast Morning** (light) modes.
  Bear Pyjama Lain swings her legs atop your message box, watches attentively while you type, drifts to sleep during quiet moments, and walks over to hug her draggable Teddy Bear whenever you click it — while your NAVI computer boots into live Copland OS telemetry and a hidden Protocol 7 sigil flips the whole window into The Wired.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Serial Experiments Lain banner showing Lain's 90s cel-anime bedroom with stacked NAVI towers, Japanese power lines outside the window, Bear Pyjama Lain, draggable Teddy Bear, Copland OS NAVI computer, and cryptic CRT monitor](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-lain
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-lain
```

</details>

**2. Turn it on.** Find **Serial Experiments Lain** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin lain-wired
```

The window switches immediately with no restart.

## Dark and light modes

Serial Experiments Lain follows your Hermes light/dark setting live:

- **Layer 01: Night Wired (Dark Mode):** Deep steel-indigo bedroom shadows (`#080D16`), CRT ice-cyan phosphor (`#4BE4FF`), warm amber server-rack LEDs (`#F5C26B`), crimson hairpin accents (`#E03B52`), bundled conduits, and nocturnal Japanese power lines humming outside the window.
- **Layer 02: Overcast Morning (Light Mode):** Pale Tokyo overcast morning light (`#EAEDF2`), crisp indigo-charcoal ink (`#171F2B`), cool cyan phosphor (`#0E7EA6`), crimson accents (`#C43144`), and retro beige hardware tones silhouetted against stark utility poles.

## Lain's Bedroom, Interactive Props & The Wired

- **Bear Pyjama Lain (`z-index: 45`):** Dressed in her fuzzy brown bear kigurumi pyjamas with her asymmetrical brown bob and iconic left-side red X hairpin, perched right atop your message box.
  - Gently swings her dangling legs at rest and looks down attentively as you type.
  - Drifts peacefully off to sleep with soft `zZz` after 16 seconds of quiet idle time.
  - Hops up, walks across the composer ledge, and gives her Teddy Bear a warm shy-blush hug whenever you click it.
- **Draggable Teddy Bear:** Classic brown plush teddy bear resting on the composer ledge.
  - **Click & drag** to move it smoothly anywhere across the screen (releasing near the composer snaps it neatly back onto the ledge) without blocking UI clicks.
  - **Click without dragging** to call Bear Pyjama Lain over for a hug.
- **NAVI Computer (left composer corner):** Retro 90s beige **Copland OS** desktop workstation that powers on with a phosphor CRT boot-up when you type, press **Enter**, or while Hermes is actively generating a response — displaying live `COPLAND OS` status, animated activity bars, estimated token telemetry, and `BUS/TOOL` readouts.
- **Electrical Cables & Power Lines (`z-index: -1`):** Thick dark electrical conduits draped along the window frame paired with subtle 60Hz Japanese power-line hum interference. Typing or generating a response sends glowing electric cyan and pale amber data pulses racing along the cables toward the NAVI and composer.
- **Cryptic CRT Monitor (right composer corner):** Boxy 90s secondary CRT displaying crisp scanlines, occasional horizontal RGB glitches, and rotating *Serial Experiments Lain* transmissions (`PRESENT DAY / PRESENT TIME`, `LAYER 01: WEIRD`, `PROTOCOL 7`, `CLOSE THE WORLD / OPEN THE NEXT`, `EVERYONE'S CONNECTED`).
- **The Wired (Hidden Protocol 7 Symbol):** Click the subtle glowing **Protocol 7** sigil in the upper-right window corner (or run **Serial Experiments Lain: Enter The Wired**) to transform the entire desktop into **The Wired** — shifting the bedroom into flickering dark-crimson and cyan wireframe telemetry, VHS/CRT glitch bars, scrolling Protocol 7 hex streams, corrupted pulsing cables, glowing eyes on Lain, and eerie `"LET'S ALL LOVE LAIN"` / `"EVERYONE IS CONNECTED"` flickers. Click the symbol again to return smoothly to Lain's bedroom.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin lain-wired`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Serial Experiments Lain**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Serial Experiments Lain: Toggle animation** — pauses or resumes the animated bedroom backdrop, power-line hum, cable data pulses, and character loop (remembered).
- **Serial Experiments Lain: Toggle Lain & room props** — keeps Lain's bedroom backdrop and power lines while hiding Bear Pyjama Lain, the Teddy Bear, NAVI, and the mini CRT monitor (remembered).
- **Serial Experiments Lain: Hug Teddy Bear** — sends Bear Pyjama Lain walking across the composer to hug her plush Teddy Bear.
- **Serial Experiments Lain: Trigger CRT Glitch** — fires a burst of VHS/CRT horizontal RGB scanline static across the monitors and viewport.
- **Serial Experiments Lain: Enter The Wired** — toggles **The Wired** corrupted digital reality mode across the entire desktop (remembered).

## Built to stay fast and unobtrusive

- **Active chat readability:** Full 90s cel-anime atmosphere on the empty landing screen; smoothly fades a translucent readability veil behind active conversations and pages while keeping Light Mode crisp and never washed out.
- **Lightweight:** Offscreen-cached bedroom backdrops, capped frame rates (30 fps backdrop / 60 fps foreground props), and automatic pausing when hidden, idle (`60s` focused / `6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** Self-contained single ESM bundle ([`desktop/plugin.js`](desktop/plugin.js)) with embedded WebP bedroom backdrops and cel-anime sprite atlas, non-blocking canvases (`pointer-events: none`), passive input listeners, and clean `onDispose` teardown when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update lain-wired
hermes plugins remove lain-wired
```

## License

[MIT](LICENSE).

> **Community project**
>
> Serial Experiments Lain is an independent community fan theme for Hermes Desktop. It is not affiliated with, endorsed by, sponsored by, or officially associated with [Nous Research](https://github.com/NousResearch), the [Hermes Agent project](https://github.com/NousResearch/hermes-agent), or the creators and copyright holders of *Serial Experiments Lain*.
