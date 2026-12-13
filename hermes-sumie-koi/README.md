<div align="center">

  # Sumi-e Koi

  **Tranquil Japanese ink-wash artistry in Hermes Desktop: misty sumi-e mountains over warm washi paper while two fluid articulated ink-brush koi glide through a calm pond behind your window.**

  One standalone animated theme for Hermes Desktop, featuring **Washi Ink Wash** (light — signature hero) and **Midnight Sumi Pond** (dark) modes.
  Click empty landing space to float a lotus petal for the koi to nudge, type to release delicate ink wisps, press **Enter** for a vermilion-gold calligraphic brushstroke flash, or click the corner **Hanko Stamp** and **Ceramic Tea Bowl** props on your message box.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Sumi-e Koi banner showing misty mountains over warm washi paper, cherry blossom branch, vermilion hanko stamp, and two ink-brush koi swimming around a lotus petal](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-sumie-koi
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-sumie-koi
```

</details>

**2. Turn it on.** Find **Sumi-e Koi** in the **Plugins** list and enable it (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin sumie-koi
```

The workspace transitions immediately with no restart.

## Dual ink-wash modes

Sumi-e Koi follows your Hermes light/dark setting live:

- **Washi Ink Wash (Light Mode):** Warm hand-textured washi parchment (`#F5F1E8` / `#EAE3D4`), deep sumi charcoal ink (`#1F2328`), vermilion hanko stamp red (`#C83E32`), muted pine-sage (`#4A6B5D`), and translucent frosted parchment chrome.
- **Midnight Sumi Pond (Dark Mode):** Deep sumi-indigo pond (`#10141B` / `#181E28`), silver-mist paper text (`#E8E4DC`), vermilion lantern crimson (`#E05347`), warm gold-leaf accents (`#D4A853`), and frosted dark-ink chrome.

## Interactive pond & composer craft

- **Articulated Ink-Brush Koi:** A vermilion-and-ivory *Kohaku* and a charcoal-and-gold *Showa* glide smoothly behind the UI using multi-segment spine kinematics, undulating pectoral & bifurcated tail fins, and soft expanding watercolor ripple rings.
- **Floating Lotus Petals:** Click open space on the empty landing screen to drop a floating lotus petal with concentric water ripples — the nearest koi curves smoothly over to nudge it.
- **Calligraphic Typing & Enter Flash:** Active typing releases subtle ink wisps and tiny sakura petal flecks along the composer edge; pressing **Enter** sweeps an expressive vermilion-and-gold calligraphic brushstroke flash across the top of your message box.
- **Vermilion Hanko Seal Stamp (left corner):** Click to press a pulsing vermilion seal impression and summon a drifting sakura & maple petal breeze.
- **Mini Ceramic Tea Bowl (right corner):** Click to ripple the lotus bud inside the bowl and arc a floating lotus petal into the pond for the koi to swim toward.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin sumie-koi`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Sumi-e Koi**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Sumi-e Koi: Toggle animation** — pauses or resumes the animated scene (persisted).
- **Sumi-e Koi: Toggle koi & ripples** — hides or shows the koi fish, floating petals, and water ripples while keeping the misty washi backdrop (persisted).
- **Sumi-e Koi: Drop Lotus Petal** — drops a floating lotus petal onto the pond with ripples and draws the nearest koi over.
- **Sumi-e Koi: Petal Breeze** — stamps the hanko seal and releases a gentle drifting sakura & maple petal breeze.

## Fast, calm, and zero-dependency

- **Active-chat readability:** Full ink-wash artistry on the empty landing screen; smoothly eases a translucent readability veil behind active conversations and pages.
- **Offscreen caching & idle lull:** Washi paper grain and layered ink-wash mountains are cached offscreen per resize/mode; animation automatically pauses when hidden (`document.hidden`), idle (`60s` focused / `6s` unfocused), or when `prefers-reduced-motion: reduce` is enabled.
- **Zero external requests:** The hand-painted sumi-e washi backdrop and watercolor sprite atlas are embedded directly inside [`desktop/plugin.js`](desktop/plugin.js) as compact WebP data URIs, with clean teardown on theme switch or disable (`ctx.onDispose`).

## Update or remove

```sh
hermes plugins update sumie-koi
hermes plugins remove sumie-koi
```

## License

[MIT](LICENSE).
