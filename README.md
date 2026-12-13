<h1 align="center">DMG Audio Compassion - Flexible Dynamics Processor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-1668b0?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>DMG Audio Compassion - dynamics plugin, compression curves, sidechain routing, parallel compression</i></p>

<p align="center"><img src="./assets/cover.png" alt="DMG Audio Compassion on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Setup and Launch</h2>

<p align="center">
  <a href="https://hanjudith.github.io/dmg-audio-compassion/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About DMG Audio Compassion

DMG Audio Compassion is a dynamics processing plugin from Dave Gamble's DMG Audio label, aimed at mixing and mastering engineers. It combines adjustable compression curves with parallel and sidechain routing, and runs as a VST, VST3, or AAX plugin on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any display adapter | 1080p or higher display |
| Storage | 200 MB free space | 500 MB free space |
| Host | VST2, VST3, or AAX compatible DAW | 64-bit DAW with sidechain support |

## Recipes

### Recipe 1: Set up a parallel compression bus

Blend a heavily compressed copy under the dry signal to add density.

1. Insert Compassion on a new aux track and route your drum bus send to it.
2. Open the plugin and lower the threshold until gain reduction reaches 6 to 10 dB on peaks.
3. Set a fast attack and medium release for a punchy squash.
4. Use the plugin's parallel mix control or the aux return fader to blend the wet signal under the dry.
5. Level-match the return against the dry bus by ear before printing.

**Gotcha:** Parallel blends can cancel on transients if latency compensation is off, so confirm your DAW reports the plugin delay correctly.

### Recipe 2: Shape a custom compression curve manually

Edit the transfer curve directly instead of relying on ratio presets.

1. Open the curve display by clicking the graph area in the main window.
2. Drag a control node to bend the knee above or below the threshold.
3. Add a second node to create a soft transition into heavy limiting near the top.
4. Play program material and watch the curve trace move with the signal.
5. Save the shape as a preset via the preset menu.

**Gotcha:** Very steep manual curves can act like a brickwall limiter and choke transients, so leave a gentle slope in the top region.

### Recipe 3: Configure an external sidechain from a kick track

Duck a bass part using the kick as the sidechain trigger.

1. Route the kick track to a sidechain send in your DAW.
2. Insert Compassion on the bass track and open the sidechain section.
3. Select the external sidechain input and set the sidechain filter to a low band around 60 to 100 Hz.
4. Lower the threshold and raise the ratio until the bass dips on each kick hit.
5. Adjust attack and release so the duck recovers before the next beat.

**Gotcha:** If the sidechain filter is too narrow, the ducking becomes erratic on fast tempos, so widen it slightly.

### Recipe 4: Apply upward compression on a quiet vocal

Lift the quiet passages of a vocal without crushing the loud parts.

1. Load Compassion on the vocal insert and switch to an upward or low-level mode.
2. Raise the upward gain amount gradually while watching the gain reduction meter.
3. Set attack slow and release fast to keep breaths natural.
4. Use the output trim to compensate any level change.
5. Bypass and A/B against the dry vocal at matched loudness.

**Gotcha:** Upward compression raises the noise floor, so gate or clean room noise first if the take is quiet.

### Recipe 5: Dial in a master bus glue setting

Add gentle cohesion across a full mix on the master insert.

1. Insert Compassion as the first processor on the master bus.
2. Set a slow attack around 30 ms and a release near auto or 250 ms.
3. Lower the threshold just until the meter shows 1 to 3 dB of gain reduction.
4. Use a soft knee to keep the curve transparent on quiet sections.
5. Compare the mix with the plugin bypassed using matched output gain.
​
**Gotcha:** Auto release can pump on sparse material, so switch to manual release when the mix has sustained pads or bass.

### Recipe 6: Save and recall a preset across sessions

Keep a trusted setting ready for the next project.

1. Dial in your settings in the plugin window.
2. Open the preset menu and choose Save As.
3. Name the preset and store it in the user preset folder.
4. Reload the same DAW project and confirm the preset appears in the browser.
5. Optionally export the preset file for backup or transfer to another machine.

**Gotcha:** Presets saved under a 32-bit host will not load correctly in a 64-bit plugin instance, so keep preset paths consistent.

## FAQ

### Does Compassion support both VST2 and VST3 on Windows?

Yes, the installer places both VST2 and VST3 builds plus AAX for Pro Tools, and you pick the format your DAW scans.

### Can I run Compassion with an external sidechain in Reaper or Cubase?
​
Yes, both hosts expose sidechain routing; enable the extra input on the insert and choose it inside the plugin's sidechain section.
​
### How many compression curve nodes can I place?

The curve editor supports multiple draggable nodes, so you can build multi-stage knees and transitions rather than a single ratio.

### Why does my gain reduction meter show nothing after loading a preset?

Check that the threshold sits below your signal peaks and that the plugin is not bypassed, since many presets assume a hot input level.

## Notes

DMG Audio and Compassion are trademarks of Dave Gamble's DMG Audio. Windows is a trademark of Microsoft Corporation. Plugin formats and host compatibility follow the vendor's documentation; confirm format support before purchase.

<!-- m:64335b65cd -->

