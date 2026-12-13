<div align="center">

  # Grand Line

  **Set sail in Hermes Desktop: the Going Merry glides across the Grand Line behind your window, and pixel Luffy patrols the top of your message box.**

  One animated One Piece theme for Hermes Desktop, with day and night modes.
  By day, the Going Merry sails past Foosha Village's windmills under an East Blue sky.
  By night, the bay turns to moonlit indigo with stars, shimmering water, and warm village lantern glows.
  Luffy walks back and forth across your message box — poke or swipe him off into the ocean, or toss him meat from the treasure chest.

  <sub><a href="../README.md">← ALL HERMES THEMES</a> &nbsp;·&nbsp; FOR <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; VERSION 0.1.0</sub>

  <br /><br />

  [Try it in a minute](#try-it-in-a-minute) &nbsp;·&nbsp; [Night and day](#night-and-day) &nbsp;·&nbsp; [Luffy & the pirate ledge](#luffy--the-pirate-ledge) &nbsp;·&nbsp; [Switch any time](#switch-any-time)

</div>

![Hermes Desktop split diagonally: on the left, East Blue morning with Foosha Village windmill, azure sky, Jolly Roger flag and treasure chest; on the right, moonlit Grand Line night with Luffy walking across the message box and the Going Merry sailing across the ocean](media/banner.png)

## Try it in a minute

Requires Hermes Desktop 0.22.2 or later (with the redesigned interface).

**1. Install.** Run in your terminal:

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-luffy
```

If prompted whether to enable the agent-side plugin, either answer works — Grand Line is a Desktop-only theme with no agent tools or hooks.

<details>
<summary>Or install from Hermes Desktop</summary>

<br />

Open **Hermes Market → Plugins → Install from Git** and enter:

```text
NeoAiLabs/hermes-themes/hermes-luffy
```

</details>

**2. Turn it on.** **Grand Line** appears in the **Plugins** list. Flip its switch on (Desktop plugins installed from a package start disabled).

**3. Pick the theme.** Type this in the message box and press Enter:

```text
/skin grandline
```

The whole window switches immediately with no restart.

## Night and day

Grand Line follows your Hermes light/dark setting.

| [![Night: moonlit Grand Line sky with stars, Going Merry lantern glow, and Luffy patrolling the message box](media/shots/night.png)](media/shots/night.png) | [![Day: sunlit East Blue sky with Foosha Village windmill, clouds, Going Merry, and Luffy on the message box](media/shots/day.png)](media/shots/day.png) |
|:---:|:---:|
| **Night** (dark mode) | **Day** (light mode) |

- **Night.** Deep ocean navy with stars, a golden moon and shimmering water reflection, warm lantern glows in Foosha Village, and a warm cabin lantern glow on the Going Merry.
- **Day.** Bright East Blue morning with sunlit clouds, gliding seagulls, Foosha Village's windmills and cliffs, and crisp Straw Hat crimson & gold accents.

## Luffy & the pirate ledge

| [![Luffy knocked spinning off the message box yelling Whoa!! with comic stars](media/shots/poke.png)](media/shots/poke.png) | [![Rope ladder unrolled from the message box as Luffy climbs back up from the ocean](media/shots/climb.png)](media/shots/climb.png) |
|:---:|:---:|
| **Poke or swipe him off** | **Splashdown & rope ladder rescue** |

- **Luffy walks your message box.** Uses a full 8-frame pixel walk cycle, idle grin, and fist-pump jump along the top edge of the composer (and automatically follows the status tray when it opens above the box).
- **Poke or swipe him off.** Click Luffy or swipe your cursor quickly across him — he tumbles off the ledge with comic stars and a speech bubble, splashes into the ocean at the bottom of the screen, drops a rope ladder, and climbs right back up.
- **Click the Treasure Chest** on the left corner to open it through all 3 stages, burst out gold Berry coins, and toss **meat** onto the message box — Luffy yells *"MEAT!!"*, sprints straight over, and chomps it up.
- **Click the Mini Cannon** on the right corner for a smoke puff, recoil, and a surprise meat launch.
- **Press Enter** to send a message and watch Luffy celebrate with a fist-pump jump.
- **Click the Going Merry** on an empty chat for a playful wave-hop and bow spray.

## Switch any time

Grand Line is a standard Hermes theme:

| Where | What to do |
| --- | --- |
| **Message box** | `/skin grandline`. `/skin list` shows every theme; `/skin nous` returns to the default. |
| **Command palette** | Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS), choose **Change theme**, and pick **Grand Line**. |
| **Settings** | **Settings → Appearance → Advanced**, under **Theme**. |

### Command palette actions

Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>⌘</kbd> <kbd>K</kbd> on macOS) for quick Grand Line commands:

- **Grand Line: Toggle animation** — freezes or resumes the animated scene (remembered).
- **Grand Line: Toggle Luffy & props** — keeps the sailing ocean scene while hiding Luffy and the message-box props (remembered).
- **Grand Line: Drop meat for Luffy** — tosses meat directly onto the message box.
- **Grand Line: Poke Luffy off the chat** — launches Luffy straight into the ocean.

## Small decisions, already made

- **The chat stays readable.** The scene runs at full brightness on an empty chat, and softly dims behind active conversations and pages so text stays crisp.
- **Easy on your machine.** Background ocean updates are capped at 30 fps, the static sky and panorama are cached per resize/mode, and animations pause automatically when the window is hidden or after an idle lull (`lull: 60` seconds focused, `lullAway: 6` seconds unfocused).
- **Respects reduced motion.** With `prefers-reduced-motion: reduce`, the theme renders a clean still scene with no animation loop.
- **Zero network requests.** All 33 pixel sprites and the panorama are packed as WebP data URIs right inside [`desktop/plugin.js`](desktop/plugin.js).
- **Yours to tune.** Edit the `GRAND_LINE` config object near the top of [`desktop/plugin.js`](desktop/plugin.js) to adjust Luffy's height, walk/sprint speed, swipe threshold, ship speed, or idle lull (`lull: 0` never pauses).

## Update or remove

```sh
hermes plugins update hermes-grandline
hermes plugins remove hermes-grandline
```

Or toggle/remove **Grand Line** directly from **Hermes Market → Plugins**.

## What it touches

- **Theme registration & palette commands** through `@hermes/plugin-sdk` (`THEMES_AREA`, `PALETTE_AREA`).
- **Scoped CSS rules** active only while `grandline` is selected, making Hermes's background surfaces translucent so the ocean scene shows through.
- **Two non-blocking canvases** (`pointer-events: none`): one behind the window (`z-index: -1`) for the sky, panorama, and Going Merry; one in front (`z-index: 45`, under menus and dialogs) for Luffy and the composer props. Both are cleanly removed when you switch themes or disable the plugin.
- **Passive listeners** for pointer movement, clicks, Enter key, wheel, resize, focus, and visibility to trigger interactions and idle pausing. Stores only your two toggle preferences in the plugin's own storage; makes no network requests and adds no agent tools, hooks, or middleware.

## License

[MIT](LICENSE).

> **Community project**
>
> Grand Line is an independent community theme inspired by the architecture of [Adolanium/hermes-snowdrift](https://github.com/Adolanium/hermes-snowdrift). It is not affiliated with, endorsed by, sponsored by, or officially associated with [Nous Research](https://github.com/NousResearch), the [Hermes Agent project](https://github.com/NousResearch/hermes-agent), or One Piece / Eiichiro Oda / Shueisha / Toei Animation.
