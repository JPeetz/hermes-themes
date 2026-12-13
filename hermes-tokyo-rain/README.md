<div align="center">

  # Tokyo Rain

  **A cozy lo-fi Shibuya window in Hermes Desktop: softly blurred neon skyline bokeh behind a rain-streaked glass pane while a sleeping calico cat curls up atop your message box beside a steaming ramen bowl and a lo-fi cassette deck.**

  One standalone animated lo-fi theme for Hermes Desktop, with **Shibuya Rainy Night** (dark) and **Golden Hour Balcony** (light) modes.
  Type to make the calico cat's ears perk up alongside glowing lo-fi equalizer bars, click the steaming ramen bowl for a warm steam curl, or tap the cassette deck to cycle the neon rain palette live.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

</div>

![Tokyo Rain banner showing a rain-streaked Shibuya skyline window, sleeping calico cat, steaming ramen bowl, and glowing lo-fi cassette deck](assets/catalog-banner.png)

## Try it in a minute

Requires Hermes Desktop `0.22.2` or later.

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-tokyo-rain
```

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-tokyo-rain
```

</details>

**2. Turn it on.** Find **Tokyo Rain** in the **Plugins** list and flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin tokyo-rain
```

The window switches immediately with no restart.

## Dark and light modes

Tokyo Rain follows your Hermes light/dark setting live:

- **Shibuya Rainy Night (Dark Mode):** Midnight indigo-slate (`#0C0E1A`), neon magenta (`#FF4D8D`), rain-cyan (`#38E1F0`), and warm ramen amber (`#FFB347`) with translucent rainy-glass panels.
- **Golden Hour Balcony (Light Mode):** Sunlit cream-apricot (`#FAF4EB`), deep espresso ink (`#241D21`), sunset coral (`#E05A52`), and soft sky teal (`#2F8EA8`).

## Rainy Window & Cozy Ledge Props

- **Interactive Rain-Streaked Window (`z-index: -1`):** Softly blurred Tokyo skyline silhouette and glowing neon bokeh circles paired with procedural raindrops that slide down the pane with specular wet trails and gently part around your cursor.
- **Sleeping Calico Cat (`z-index: 45`):** Breathes gently with a swishing tail atop your message box. Typing perks its ears and drives soft lo-fi equalizer bars along the composer edge; hovering or clicking makes it purr with warm `♪` notes and hearts; pressing **Enter** triggers a happy sleepy cat stretch.
- **Steaming Ramen Bowl (left corner):** Click for a warm rising steam curl and a happy cat chirp.
- **Lo-Fi Cassette Deck (right corner):** Spinning dual tape reels — click to cycle the neon rain palette live between **Cyber Magenta**, **Shibuya Cyan**, and **Warm Ramen Amber**.

## Switch any time

| Where | What to do |
| --- | --- |
| **Message box** | `/skin tokyo-rain`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Tokyo Rain**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick actions:

- **Tokyo Rain: Toggle animation** — pauses or resumes the animated rain window and props (remembered).
- **Tokyo Rain: Toggle cat & props** — keeps the rainy Tokyo window while hiding the calico cat and corner props (remembered).
- **Tokyo Rain: Pet Cat** — triggers a purr with warm `♪` notes and hearts.
- **Tokyo Rain: Cycle Neon Rain** — cycles between Cyber Magenta, Shibuya Cyan, and Warm Ramen Amber.

## Built to stay fast and unobtrusive

- **Active chat readability:** Full lo-fi ambiance on the empty landing screen; smoothly fades a readable veil behind active conversations and covered routes.
- **Lightweight:** Cached offscreen skyline/bokeh layers with automatic pausing when hidden, idle (`60s` focused / `6s` unfocused), or under `prefers-reduced-motion: reduce`.
- **Zero network requests:** Self-contained single ESM bundle ([`desktop/plugin.js`](desktop/plugin.js)) with embedded artwork and clean `onDispose` teardown when switching themes or disabling the plugin.

## Update or remove

```sh
hermes plugins update tokyo-rain
hermes plugins remove tokyo-rain
```

## License

[MIT](LICENSE).
