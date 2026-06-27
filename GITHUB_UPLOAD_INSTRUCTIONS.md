# GitHub Hosting Instructions for AeroStage Demo

## Recommended public-facing naming

Repository name:

```text
AeroStage-Demo
```

Repository description:

```text
AeroStage — spatial texture enhancement engine for headphone listening. Windows VST3 demo presets.
```

Release tag:

```text
v0.1.0-demo
```

Release title:

```text
AeroStage Demo v0.1.0 — Windows VST3
```

Release asset to upload:

```text
AeroStage_Demo_Windows_VST3_v0.1.0.zip
```

## Where to put your name

Use the name **Hwan-Ching Tai** in these places:

1. README author line:

   ```text
   Author: Hwan-Ching Tai
   ```

2. Copyright line:

   ```text
   Copyright (c) 2026 Hwan-Ching Tai. All rights reserved.
   ```

3. Demo EULA copyright holder:

   ```text
   Author and copyright holder: Hwan-Ching Tai
   ```

4. GitHub release notes:

   ```text
   Author: Hwan-Ching Tai
   ```

This is enough for attribution and ownership while keeping the public-facing presentation clean.

## Repository setup

Create a public GitHub repository named:

```text
AeroStage-Demo
```

Upload these files to the main repository page:

```text
README.md
LICENSE-DEMO.txt
INSTALL_WINDOWS.md
RELEASE_NOTES.md
CHECKSUMS.txt
```

Do not upload source code, DSP diagrams, parameter tables, delay values, filter coefficients, or implementation notes.

## GitHub Release setup

1. Go to the repository.
2. Click `Releases`.
3. Click `Draft a new release`.
4. Enter tag:

   ```text
   v0.1.0-demo
   ```

5. Enter release title:

   ```text
   AeroStage Demo v0.1.0 — Windows VST3
   ```

6. Paste the release notes from `RELEASE_NOTES.md`.
7. Upload:

   ```text
   AeroStage_Demo_Windows_VST3_v0.1.0.zip
   ```

8. Publish the release.

## Suggested Head-Fi / forum wording

```text
I am sharing a beta/demo version of AeroStage, a spatial texture enhancement engine for headphone listening.

This Windows VST3 demo includes four preset builds: A, B, C, and D. The goal is to improve perceived spatial texture, stage depth, and headphone listening naturalness while aiming to preserve tonal balance.

This is a compiled demo release only. The DSP method and internal parameters are proprietary and are not disclosed.
```

## What not to disclose publicly

Avoid publishing:

- exact delay values
- gain/crossfeed ratios
- filter coefficients
- frequency split points
- DSP block diagrams
- full preset parameter tables
- source code
- detailed implementation theory

Public wording should describe the listening goal and user experience, not the internal recipe.
