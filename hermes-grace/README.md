<div align="center">

  # Site of Grace

  **Rest beside a luminous Site of Grace in Hermes Desktop: a swirling golden flame flickers before distant gothic ruins behind your workspace while delicate rays of guidance curve toward your message box as you type.**

  One standalone dark-fantasy theme for Hermes Desktop with **Twilight Sanctuary** (dark) and **Erdtree Dawn** (light) modes.
  Click the Site of Grace on the landing screen to kindle a golden radial surge and ash updraft, stoke the coiled bonfire sword on the left of your composer, or tap the golden rune flask on the right to unleash a sweeping **Guidance Surge**.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Site of Grace banner showing a swirling golden flame before gothic ruins, distant golden Erdtree, coiled bonfire sword, and golden flask](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-grace
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-grace
```

</details>

**2. Turn it on.** Find **Site of Grace** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin site-of-grace
```

The window switches immediately with no restart.

## Dark and light modes

Site of Grace follows your Hermes light/dark setting live:

- **Twilight Sanctuary (Dark Mode):** Deep obsidian-ash stone (`#110F0D` / `#1B1714`), warm antique gold (`#E6B85C`), ember amber (`#D97736`), ivory parchment text (`#EFE9DD`), and frosted dark-stone panels over twilight gothic arches.
- **Erdtree Dawn (Light Mode):** Warm gilded alabaster (`#F7F3E9` / `#EDE4CE`), deep umber-charcoal ink (`#241E18`), burnished gold (`#9E6F1B`), warm bronze (`#B85D2B`), and translucent stone-parchment panels bathed in sunlit dawn rays.

## Grace, Guidance & Composer Props

- **Sanctuary Backdrop (`z-index: -1`):** Painted gothic cathedral ruins opening onto the distant golden Erdtree (full-bleed `cover` framing with subtle cursor parallax in Twilight Sanctuary dark mode, and a sunlit gilded-alabaster morning wash in Erdtree Dawn light mode), slowly drifting golden ash motes, and the illustrated swirling **Site of Grace** glowing in the open courtyard with live curved golden rays, flickering halo, and volumetric warmth. Click the Site of Grace to kindle a radial guidance surge and warm ash updraft.
- **Guidance Wisps on Typing:** As you type in the message box, delicate golden guidance rays curve organically toward the composer, shedding warm floating embers along their path.
- **Golden Rune Shimmer on Enter:** Pressing **Enter** sweeps a refined golden rune-light wave across the top of the composer with a brief calligraphic whisper (*"GRACE RESTORED"*, *"PROMPT KINDLED"*, *"GUIDANCE AWAITS"*).
- **Coiled Bonfire Sword (left corner):** Click to stoke the Grace flame brighter with an upward cascade of golden embers.
- **Ornate Golden Estus Flask (right corner):** Click to unleash a golden **Guidance Surge** sweeping across both canvases.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin site-of-grace`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Site of Grace**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Site of Grace: Toggle animation** — freezes or resumes the animated sanctuary (remembered).
- **Site of Grace: Toggle grace & embers** — keeps the sanctuary backdrop while hiding composer wisps, rune shimmer, and corner props (remembered).
- **Site of Grace: Kindle Grace** — kindles the Site of Grace with a radial golden surge, warm ash updraft, and stoked bonfire flame.
- **Site of Grace: Guidance Surge** — triggers a full golden guidance surge across both canvases.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full sanctuary atmosphere on the empty landing screen; smoothly fades a warm readability veil behind active conversations and covered routes.
- **Lightweight:** Back canvas runs at 30 fps with cached static sky and ruin silhouettes, front canvas stays silky at 60 fps, and animation automatically pauses when hidden, idle (`lull: 60s` focused / `lullAway: 6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** All painted sanctuary artwork and dark-fantasy sprites are embedded as compact WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js).
- **Clean lifecycle:** Both canvases (`pointer-events: none`), observers, and passive listeners tear down completely when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update site-of-grace
hermes plugins remove site-of-grace
```

## License

[MIT](LICENSE).

> **Community project**
>
> Unofficial community theme for Hermes Desktop inspired by dark-fantasy sanctuary aesthetics.
