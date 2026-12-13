<h1 align="center">Hofa 4u Meter Phase - Phase Correlation Metering Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat&labelColor=1f2328" alt="Version v1.0"></p>
​
<p align="center"><i>Hofa 4u Meter Phase - phase correlation meter, stereo level metering, mixing plugin, Windows VST</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hofa 4u Meter Phase on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://amitreyes1987.github.io/hofa-4u-meter-phase/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hofa 4u Meter Phase

Hofa 4u Meter Phase is a metering plugin from Hofa that shows phase correlation and level information inside Windows mixing sessions. It keeps mono compatibility and channel balance visible while you work on a mix.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 9 capable display | 1920x1080 display |
| Storage | 150 MB free | 500 MB free |
| Plugin format | VST3 host | VST3 host with side-chain support |

## Recipes

### Recipe 1: Insert the meter on your master bus

Goal: keep phase correlation visible across the full mix.

1. Open your DAW and load the project you want to check.
2. Add Hofa 4u Meter Phase as an insert on the master bus.
3. Set the meter to show correlation and level simultaneously.
4. Play the loudest section and watch the correlation readout.

**Gotcha:** Placing the meter before a limiter shows pre-limiter phase, not the final output.

### Recipe 2: Check a stereo track for phase cancellation

Goal: catch a track that collapses when summed to mono.

1. Solo the suspect track in your DAW mixer.
2. Insert Hofa 4u Meter Phase on that channel.
3. Play the section and note how far the correlation needle drifts toward negative.
4. Toggle your host mono button and compare the level drop.

**Gotcha:** A correlation reading near zero on a wide synth pad can be normal, so audition in mono before editing.

### Recipe 3: Compare two mic channels on a source

Goal: align a close and room mic pair using the correlation display.

1. Route both mic channels to a bus with the meter inserted.
2. Play the performance and read the correlation value.
3. Nudge one channel's delay by small increments until correlation improves.
4. Recheck the summed level and phase reading together.

**Gotcha:** Correlation improving does not always mean better tone, so trust your ears on comb filtering.
​
### Recipe 4: Set the meter refresh rate for a busy session

Goal: keep the display readable during dense playback.

1. Open the plugin settings panel from the meter window.
2. Locate the refresh or ballistics option.
3. Choose a slower response for steady reading, faster for transient detail.
4. Save the setting as your default preset.

**Gotcha:** Very fast ballistics make wide stereo content look unstable and hard to judge.

### Recipe 5: Save and recall a metering preset

Goal: reuse the same meter layout across projects.

1. Configure correlation and level views as you prefer them.
2. Open the preset menu in the plugin header.
3. Choose Save Preset and name it for the session type.
4. Load that preset in the next project's master bus.

**Gotcha:** Presets store display settings only, so the meter will not carry over per-track routing.

### Recipe 6: Diagnose a lopsided stereo image

Goal: find why one side sits louder than the other.

1. Insert Hofa 4u Meter Phase on the suspect bus.
2. Compare left and right level bars during playback.
3. Mute individual tracks feeding the bus to isolate the imbalance.
4. Check pan law in the host if the meter stays uneven.

**Gotcha:** A host pan law change can shift perceived balance without any change in the meter itself.

## FAQ

### Does Hofa 4u Meter Phase work as a VST3 plugin in Reaper?

Yes, load it through the Reaper FX browser under the VST3 category, and it appears on any track or bus insert.

### Can the meter show both phase correlation and peak levels at once?

Yes, the display combines a correlation readout with level bars, so you can watch both while mixing.

### Does the plugin add latency to my signal chain?

It is a metering tool, so it does not introduce audible processing delay to your mix.

### How do I reset the correlation display during a session?

Close and reopen the plugin window, or reload the preset, to clear the current readout and start fresh.

## Notes

Hofa 4u Meter Phase is a product of Hofa, and all trademarks belong to their respective owners. This page describes usage guidance only and is not affiliated with or endorsed by Hofa.

<!-- m:5daee02e6d -->
