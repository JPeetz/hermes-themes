<div align="center">

  # MAGI Tactical HUD

  **Turn Hermes Desktop into a NERV tactical command console: an animated hexagonal sync grid and rotating MAGI triad topology rings behind your window, paired with a live typing `SYNC RATIO` telemetry bar and AT-Field shockwaves on your message box.**

  One animated tactical HUD theme for Hermes Desktop, with **NERV Command** (dark) and **MAGI Lab Blueprint** (light) modes.
  Type to drive the harmonic `SYNC RATIO` waveform from `42.0%` to `99.9%`, hit **Enter** to radiate an expanding golden-orange hexagonal AT-Field shockwave, or flip the **CALIBRATE** and **ALERT** corner console switches.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![MAGI Tactical HUD banner showing the NERV cathedral backdrop, rotating MELCHIOR-1, BALTHASAR-2, and CASPER-3 triad topology rings, and live SYNC RATIO waveform console](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later (with the redesigned interface).

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-magi
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-magi
```

</details>

**2. Turn it on.** Enable **MAGI Tactical HUD** in the **Plugins** list.

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin magi-hud
```

## Dark and light modes

- **NERV Command (Dark Mode):** Deep obsidian-charcoal (`#0B0A0A` / `#141210`), tactical amber-orange (`#FF8C1A`), alert crimson (`#E63946`), hyper-cyan telemetry (`#38E8FF`), faint CRT scanlines, and translucent frosted HUD panels.
- **MAGI Lab Blueprint (Light Mode):** Crisp white-slate engineering terminal (`#F4F7FA` / `#E7EEF5`), deep technical charcoal (`#1A2433`), cobalt blue (`#1B5299`), warning vermilion (`#D94826`), and clean drafting grid surfaces.

## Tactical Console & Interactions

- **MAGI Triad Backdrop:** Animated hexagonal synchronization grid and slowly rotating neural topology rings (`MELCHIOR-1`, `BALTHASAR-2`, `CASPER-3`) that run at full brilliance on the landing screen and smoothly dim behind active chats for crisp readability.
- **Live `SYNC RATIO` Console:** Illuminated lock-on brackets hug the top of the composer (automatically tracking the status tray when open) with a compact `SYNC RATIO 42.0% → 99.9%` meter and animated waveform bars that climb with your typing speed and shift from amber → hyper-cyan → overdrive crimson.
- **Enter = AT-Field Shockwave:** Pressing **Enter** radiates an expanding golden-orange hexagonal AT-Field shockwave across the viewport.
- **CALIBRATE Switch (left corner):** Click to fire a harmonic cyan calibration sweep across the composer and MAGI topology rings.
- **ALERT Switch (right corner):** Click to flip the entire room into a dramatic 4-second **Emergency Red-Alert** crimson wireframe pulse with scrolling diagonal hazard chevrons.

## Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS):

- **MAGI HUD: Toggle animation** — freezes or resumes the animated scene (remembered).
- **MAGI HUD: Toggle Tactical HUD** — keeps the backdrop while hiding the composer console HUD (remembered).
- **MAGI HUD: Trigger AT-Field** — immediately radiates an expanding hexagonal AT-Field shockwave.
- **MAGI HUD: Emergency Red Alert** — triggers the 4-second crimson wireframe Red Alert sequence.

## Performance & privacy

- **Zero network requests & zero external dependencies:** Embedded NERV backdrop artwork (compact WebP data URIs) paired with procedural Canvas 2D tactical telemetry inside a single self-contained ESM plugin ([`desktop/plugin.js`](desktop/plugin.js)).
- **Lightweight:** 30 fps back canvas with cached static gradients/scanlines, 60 fps front HUD, automatic pause on `prefers-reduced-motion: reduce`, `document.hidden`, and idle lull (`60s` focused / `6s` unfocused), and full `ctx.onDispose` cleanup.

## Update or remove

```sh
hermes plugins update magi-hud
hermes plugins remove magi-hud
```

## License

[MIT](LICENSE).
