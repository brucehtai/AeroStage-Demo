# AeroStage Demo

**AeroStage** is a spatial texture enhancement engine for headphone listening.

This Windows VST3 demo package contains four beta/demo builds:

- `PresetA.vst3`
- `PresetB.vst3`
- `PresetC.vst3`
- `PresetD.vst3`

Author: **Hwan-Ching Tai**

Copyright (c) 2026 Hwan-Ching Tai. All rights reserved.

## What AeroStage is intended to do

AeroStage is designed to enhance perceived spatial texture, stage depth, and headphone listening naturalness while aiming to preserve overall tonal balance.

This public demo is distributed only as compiled VST3 binaries. The source code, DSP structure, internal parameters, coefficients, delay values, tuning method, and preset design logic are not included and are not licensed for inspection, extraction, or reuse.

## Included demo presets

The four included VST3 builds are separate demo preset versions. They are intended for listening comparison and beta feedback.

Suggested evaluation material:

- solo voice
- solo violin or acoustic instrument
- chamber music
- orchestral music
- jazz club recordings
- modern pop / K-pop

## Windows installation

1. Download and unzip `AeroStage_Demo_Windows_VST3_v0.1.0.zip`.
2. Copy the four `.vst3` folders into your system VST3 folder:

   ```text
   C:\Program Files\Common Files\VST3\
   ```

3. After copying, the folder should look like this:

   ```text
   C:\Program Files\Common Files\VST3\PresetA.vst3
   C:\Program Files\Common Files\VST3\PresetB.vst3
   C:\Program Files\Common Files\VST3\PresetC.vst3
   C:\Program Files\Common Files\VST3\PresetD.vst3
   ```

4. Restart your VST host or rescan plugins.
5. Load one of the AeroStage demo presets in a VST3-compatible host.

## Foobar2000 note

Foobar2000 requires a VST adapter/component to load VST3 plugins. After copying the `.vst3` folders to the VST3 directory, rescan or manually add the plugins through the VST component settings.

A blank plugin window may appear in some hosts. This is expected for this beta/demo build; the DSP can still run without a finished GUI.

## REAPER / DAW note

In REAPER or other DAWs:

1. Confirm that the VST3 path includes:

   ```text
   C:\Program Files\Common Files\VST3\
   ```

2. Rescan VST3 plugins.
3. Search for the preset names in the FX/plugin browser.

## Demo license summary

This demo is for personal listening evaluation and beta feedback only.

You may not:

- reverse engineer, decompile, disassemble, or inspect the compiled binaries;
- extract or derive the DSP algorithm, internal parameters, delay values, filter coefficients, presets, or tuning method;
- redistribute modified versions;
- sell, sublicense, repackage, or commercially exploit the software;
- use the demo to create commercial remasters or derivative commercial audio products without written permission.

See `LICENSE-DEMO.txt` for the full demo license.

## Feedback

When giving feedback, useful comments include:

- headphone model
- playback chain
- music genre / recording type
- which preset was used
- perceived change in stage width, depth, externalization, tonal balance, bass, treble, and vocal focus

Please do not post reverse-engineering analysis, extracted parameters, or internal implementation guesses.

## Attribution

Project name: **AeroStage**  
Description: **Spatial texture enhancement engine for headphone listening**  
Author: **Hwan-Ching Tai**  
Copyright: **Copyright (c) 2026 Hwan-Ching Tai. All rights reserved.**
