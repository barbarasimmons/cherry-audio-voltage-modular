<h1 align="center">Cherry Audio Voltage Modular - Virtual Modular Synth Patching for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Cherry Audio Voltage Modular - virtual modular synthesizer, module patching, VST plugin, Windows audio software</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Cherry Audio Voltage Modular on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download and Install</h2>

<p align="center">
  <a href="https://barbarasimmons.github.io/cherry-audio-voltage-modular/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Cherry Audio Voltage Modular

Cherry Audio Voltage Modular is a software modular synthesizer from Cherry Audio that lets you build patches by dragging modules and routing cables in a virtual rack. It runs standalone or as a VST, VST3, and AAX plugin inside a Windows DAW.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 9 compatible | DirectX 11 compatible |
| Storage | 1 GB free space | 4 GB free space, SSD |
| Host | Standalone or VST2/VST3/AAX host | VST3 host with sidechain support |

## Recipes

### Recipe 1: Build a basic subtractive voice from scratch

Start a patch from an empty rack and wire an oscillator into a filter and amplifier.

1. Open the app and choose File > New Patch to clear the default rack.
2. Right-click the empty rack, then add an Oscillator, a Filter, and an Amplifier from the module browser.
3. Drag a cable from the oscillator Output jack to the filter Input jack, then from the filter Output to the amplifier Input.
4. Patch the amplifier Output to the Master Out module and play a few notes on the on-screen keyboard.

**Gotcha:** Modules stay silent until a cable reaches Master Out, so a correctly wired voice with no master connection produces no sound.

### Recipe 2: Save and recall a custom rack as a preset
​
Store a finished patch so it reloads with every module and cable intact.

1. Build or open the patch you want to keep.
2. Click the preset name field at the top of the rack and type a descriptive name.
3. Open the Preset menu and choose Save Preset to store it in the current bank.
4. Use File > Save Patch As to write a standalone .voltagepatch file for backup or sharing.
​
**Gotcha:** Presets saved to a bank live inside the app's preset library, while standalone patch files are separate, so back up both if the patch matters.

### Recipe 3: Load Voltage Modular as a plugin in your DAW

Run the rack inside a host so it follows your project tempo and tracks.

1. Install the VST3 build during setup and confirm the plugin scan in your DAW completes.
2. Add Voltage Modular as an instrument on a new MIDI track.
3. Route the host's MIDI input to the plugin and set the plugin's audio output to the track.
4. Save the project, then reopen it to verify the patch and all module states restore.

**Gotcha:** A DAW that only scans VST3 folders will not see a VST2-only install, so check which plugin format your host actually loads.

### Recipe 4: Sync an LFO and sequencer to host tempo

Lock modulation and note timing to the project clock instead of free-running.

1. Add an LFO module and a Sequencer module to the rack.
2. Set the LFO rate control from free Hz to a tempo-synced division such as 1/4 or 1/8.
3. Open the Sequencer timing menu and choose Host Sync.
4. Start playback in your DAW and confirm the LFO and sequence lock to the transport.

**Gotcha:** Tempo sync only works when the plugin is hosted in a DAW with a running transport; in standalone mode the clock uses its own internal tempo setting.

### Recipe 5: Route MIDI from a controller to specific modules

Play one module from keys and another from pads using separate MIDI channels.

1. Connect your MIDI controller and confirm it appears under the app's MIDI input settings.
2. Right-click a module and open its MIDI settings to assign an input channel.
3. Set the first synth voice to channel 1 and a drum or percussion module to channel 10.
4. Switch your controller between channels and verify each module responds only to its assigned channel.

**Gotcha:** Omni mode listens on all channels and overrides per-module channel assignments, so disable it before splitting channels.

### Recipe 6: Export a patch as a self-contained bundle

Package a patch with its referenced module set so another user can open it cleanly.

1. Finish the patch and remove any modules you do not intend to share.
2. Choose File > Export Patch and pick a destination folder.
3. Include any custom samples or wavetables the patch references when the export dialog offers the option.
4. Open the exported file on a second machine to confirm all modules load.

**Gotcha:** Patches that reference third-party or store modules will not fully load on a system lacking those modules, so list dependencies alongside the file.

## FAQ

### Can I use my own samples and wavetables inside Voltage Modular?

Yes. Sampler and wavetable modules load standard WAV and AIFF files, and you point them at folders on your drive through the module's file browser.

### Does Voltage Modular support MIDI learn for hardware knobs?

Yes. Right-click most controls and choose MIDI Learn, then move the hardware control you want mapped to that parameter.

### Can I run more than one instance of the plugin at once?

Yes. Each plugin instance loads its own rack, so you can run several instances across tracks in the same project.

### Where are patches and presets stored on disk?

Preset banks and user patches are kept in the app's data folder under your user profile, and you can relocate or back up that folder from the app's settings.

## Notes

Voltage Modular is a product of Cherry Audio. Windows, VST, VST3, and AAX are trademarks of their respective owners. Module availability and plugin formats depend on the edition and installer you download from Cherry Audio.

<!-- m:f32f0d56b5 -->

