<div align="center">

  # Bioluminescent Abyss

  **Serene deep-sea luminescence in Hermes Desktop: volumetric underwater light shafts, pulsing bioluminescent jellyfish, a gliding leviathan silhouette, and a cursor-reactive boids school of glowing plankton behind your workspace.**

  One animated ocean-depth theme for Hermes Desktop, with **Midnight Trench** (dark) and **Sunlit Reef Shallows** (light) modes.
  Type in your message box to release delicate rising micro-bubbles and sparkles, press **Enter** for a shimmering bubble stream, click the **Abyssal Beacon** to ping the deep and illuminate the distant whale, or tap the **Glowing Coral Anemone** to send out luminous bubbles and darting reef fish.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Bioluminescent Abyss banner showing glowing jellyfish, whale silhouette, Abyssal Beacon lantern, and Glowing Coral Anemone](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-abyss
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-abyss
```

</details>

**2. Turn it on.** Find **Bioluminescent Abyss** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin biolum-abyss
```

The window switches immediately with no restart.

## Dark and light modes

Bioluminescent Abyss follows your Hermes light/dark setting live:

- **Midnight Trench (Dark Mode):** Deep abyssal teal-navy (`#040C14` / `#091926`), bioluminescent cyan (`#22D3EE`), jellyfish violet (`#A78BFA`), seafoam glow (`#2DD4BF`), translucent deep-glass panels, and cool abyssal light shafts.
- **Sunlit Reef Shallows (Light Mode):** Sunlit turquoise & coastal alabaster (`#EDF8FA` / `#D6F0F4`), deep ocean ink (`#0E3042`), lagoon teal (`#0D8A9C`), warm coral accents (`#E06D53`), and shimmering golden-aqua sun caustics.

## Living Ocean & Interactive Composer

- **Volumetric Deep-Sea Backdrop:** Swaying underwater light shafts, rising plankton motes, drifting translucent jellyfish with rhythmic bell pulses and flowing sine-wave tentacles, and a serene distant whale silhouette gliding across the deep.
- **Cursor Light & Current:** A fluid boids school of tiny luminous plankton and lantern-fish orbits your cursor glow and gracefully parts when you sweep through them.
- **Landing Sonar Ripple:** Click open water on the empty landing screen to emit a soft glowing sonar ripple that gently attracts nearby jellyfish.
- **Typing Sparkles & Enter Bubble Stream:** Typing releases rising micro-bubbles and bioluminescent sparkles along the top edge of your message box; pressing **Enter** launches a crisp shimmering bubble stream.
- **Abyssal Beacon (left corner):** Click the bathysphere lantern on the left corner of the composer to send out a deep sonar ping that ripples the water and briefly illuminates the distant whale silhouette.
- **Glowing Coral Anemone (right corner):** Click the swaying coral anemone on the right corner to release a playful cluster of luminous bubbles and tiny darting reef fish.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin biolum-abyss`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Bioluminescent Abyss**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Bioluminescent Abyss: Toggle animation** — freezes or resumes the animated ocean scene (remembered).
- **Bioluminescent Abyss: Toggle marine life & props** — keeps the serene underwater lighting while toggling jellyfish, whale, boids school, and composer props (remembered).
- **Bioluminescent Abyss: Sonar Ping** — triggers an immediate Abyssal Beacon sonar pulse illuminating the distant whale silhouette.
- **Bioluminescent Abyss: Bubble Burst** — launches a shimmering bubble stream and darting reef fish burst from the composer.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full vibrancy on the empty landing screen; smoothly fades a readable veil behind active conversations and covered routes.
- **Lightweight:** Back canvas runs at 30 fps with a cached static depth backdrop, front canvas stays silky at 60 fps, and animation automatically pauses when hidden, idle (`60s` focused / `6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** The illustrated deep-sea whale backdrop and sprite atlas (jellyfish, Abyssal Beacon lantern, and Glowing Coral Anemone) are embedded as compressed WebP data URIs inside [`desktop/plugin.js`](desktop/plugin.js).
- **Clean lifecycle:** Both canvases (`pointer-events: none`) and all passive listeners tear down completely when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update biolum-abyss
hermes plugins remove biolum-abyss
```

## License

[MIT](LICENSE).
