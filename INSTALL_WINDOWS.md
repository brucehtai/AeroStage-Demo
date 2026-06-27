# AeroStage Demo — Windows VST3 Installation

## Package contents

This package contains four Windows VST3 demo builds:

```text
PresetA.vst3
PresetB.vst3
PresetC.vst3
PresetD.vst3
```

Each `.vst3` item is a folder-style VST3 bundle. Do not copy only the internal `.vst3` binary file. Copy the entire `.vst3` folder.

## Standard VST3 installation path

Copy all four `.vst3` folders to:

```text
C:\Program Files\Common Files\VST3\
```

The result should be:

```text
C:\Program Files\Common Files\VST3\PresetA.vst3
C:\Program Files\Common Files\VST3\PresetB.vst3
C:\Program Files\Common Files\VST3\PresetC.vst3
C:\Program Files\Common Files\VST3\PresetD.vst3
```

Administrator permission may be required to copy files into this folder.

## After installation

1. Restart the audio host.
2. Rescan VST3 plugins if needed.
3. Search for the AeroStage demo preset names or `PresetA`, `PresetB`, `PresetC`, `PresetD`.
4. Load one preset at a time for comparison.

## Foobar2000

Foobar2000 does not load VST3 plugins natively. You need a VST adapter/component that supports VST3.

General steps:

1. Install a suitable VST3 adapter/component for Foobar2000.
2. Copy the four `.vst3` folders to the standard VST3 path.
3. Open the VST component settings.
4. Rescan or manually add the VST3 plugins.
5. Add one AeroStage preset to the DSP chain.

A blank plugin window may appear in Foobar2000. For this beta/demo build, that can be normal. The plugin can still process audio.

## REAPER

1. Open `Options` → `Preferences` → `Plug-ins` → `VST`.
2. Make sure this path is included:

   ```text
   C:\Program Files\Common Files\VST3\
   ```

3. Click `Clear cache/re-scan` or rescan VST3 plugins.
4. Open the FX browser and search for the preset names.

## Troubleshooting

### The plugin does not appear

- Confirm you copied the entire `.vst3` folder, not only a file inside it.
- Confirm the folders are in `C:\Program Files\Common Files\VST3\`.
- Restart the host.
- Rescan VST3 plugins.
- Check whether your host supports VST3.

### The plugin window is blank

This beta/demo build may not include a finished GUI. A blank window does not necessarily mean the DSP is inactive.

### No audible effect

- Confirm the plugin is inserted in the active playback chain.
- Try one preset at a time.
- Check bypass status.
- Use headphone listening for evaluation.

### Host crashes or refuses to scan

- Remove the four `.vst3` folders from the VST3 directory.
- Restart the host.
- Report the host name, version, Windows version, and which preset caused the issue.
