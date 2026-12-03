<h1 align="center">U He Uhbik - Modular Multi-Effect Plugin for Windows 10/11</h1>

<p align="center"><i>U He Uhbik is a modular multi-effect audio plugin built by U-He for sound design and electronic music production. It bundles ten interchangeable effect units with per-unit modulation and flexible routing. Producers, sound designers, and mix engineers use it when they want one plugin to cover many creative processing jobs.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="U He Uhbik on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ortiznnamdi72.github.io/u-he-uhbik/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About U He Uhbik

U He Uhbik is a modular multi-effect audio plugin from the German software instrument and effect maker U-He. Where most effect plugins ship as a single fixed processor, Uhbik ships as a set of ten individual effect units that can be loaded and rearranged inside a shared rack, which sets it apart from single-purpose effect plugins and from host stock effects that cannot be reordered freely. Each unit has its own controls and its own modulation, and the rack lets you route audio between them in whatever order the patch needs.

The plugin was built for Windows 10 and 11 music production hosts that accept VST2, VST3, or AAX plugins, and it slots into an existing DAW as an insert or send effect rather than running as a standalone application. It works with the same audio and MIDI streams your host already passes around, so it fits alongside your instruments, EQs, and compressors in the normal channel strip. Projects save with their Uhbik rack state inside them, so a patch travels with the session.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 support | Quad-core or better, recent architecture |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, no network needed | Display at 1280x800 or higher |
| Storage | 500 MB for plugin install and presets | 1 GB free on the system drive |
| Host | VST2, VST3, or AAX compatible DAW | Latest version of a major Windows DAW |

## What It Does

* Loads ten separate effect units into a single shared rack that can be reordered without rebuilding the chain.
* Modulates parameters inside each unit with internal LFOs and envelope sources that run independently per unit.
* Routes audio between units in series, parallel, or a mix of both so one patch can carry several signal paths.
* Morphs between saved presets so parameter values crossfade smoothly during playback.
* Saves and recalls full rack states inside host projects so patches reopen exactly as they were left.
* Processes stereo input inside the host as an insert or send effect without leaving the DAW.
* Provides a dedicated editor window with per-unit meters for shaping the patch while audio runs.

## Why It's Useful

Some effects only exist in one form: a filter is only a filter, a delay is only a delay. Uhbik is handy when a sound needs several stages of treatment that each behave differently, and you want them in one window instead of five plugin slots. Rearranging them is a drag away rather than a rebuild of the chain.

Modulation is the part that is slow to recreate elsewhere. If you want a filter to sweep on its own while the delay's feedback drifts in the opposite direction, Uhbik lets both happen from the same patch without extra automation lanes cluttering your arrangement. That matters when you are sketching sound design ideas and do not want to stop to wire up modulators.

Preset morphing is what makes it useful during a live set or a long edit session. Instead of snapping from one patch to the next, you can slide between two saved states and let the rack evolve, which smooths transitions that would otherwise sound abrupt.

## Getting Started

1. Run the U-He installer, accept the license, and choose the VST3, VST2, or AAX format your DAW reads.
2. Open your DAW and rescan plugins under its plugin manager so the new Uhbik entry appears.
3. Insert Uhbik on an audio or MIDI channel, then open its editor window.
4. From the unit list inside the rack, drag one effect into the first slot and press play to hear it.
5. Add a second unit and reorder the two to confirm audio is passing through the chain in the order you expect.
6. Save the host project once the patch sounds right, so the rack state is stored with the session.

## Common Tasks

**Build a modulated filter and delay chain.** Insert Uhbik on a synth channel, drag a filter unit into slot one and a delay unit into slot two, then assign an LFO to the filter cutoff. Adjust the delay feedback by ear while the loop runs.

**Morph between two presets during a transition.** Load a preset from the rack's preset menu, save a second variation under a new name, then use the morph control to crossfade between them. Record the movement as automation if you want it repeatable.

**Run two effect paths in parallel.** Place two units in the rack, set the routing so the incoming signal splits to both, and adjust each path's level to balance them. This is useful for blending a clean delay against a filtered one.

**Recall a patch in another project.** Save the rack state from the preset menu, then load that preset into Uhbik on the new session's channel. Confirm the routing order matches before you start mixing.

## FAQ

### Does Uhbik run as a standalone application?
No. Uhbik is a plugin and needs a host DAW that supports VST2, VST3, or AAX to load it on a channel.

### Can I reorder the effect units inside the rack?
Yes. The rack is modular, so units can be dragged into a different order and the routing updates to match.

### Do the modulation sources reach every unit?
Each unit carries its own modulation controls, and the sources assigned to a unit travel with it when the rack is reordered.

### Will my Uhbik patches open on another machine?
Saved rack presets can be copied between machines, and host projects keep the rack state so a session reopens as it was left.

## Notes

U He Uhbik is a product of U-He. Windows, VST, VST3, and AAX are trademarks of their respective owners. Plugin formats, host compatibility, and installer details can change between releases, so check the U-He product page for the version you install.