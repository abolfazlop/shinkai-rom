# Shinkai ROM Modder

Remote inspection workspace for the Shinkai Project ROM for POCO X7 Pro (rodin).

## Current workflow

The **Inspect Shinkai ROM** workflow downloads the ROM directly on a GitHub-hosted runner, validates the ZIP archive, and publishes a small inspection report as a workflow artifact. The ROM itself is not committed to this repository.

1. Open the **Actions** tab.
2. Select **Inspect Shinkai ROM**.
3. Press **Run workflow** on the `main` branch.
4. Open the completed run and download the `shinkai-rom-inspection` artifact.

Source archive:
`Shinkai-Project_rodin-heptakaideka-20261223-1625.zip`

## Safety

This repository does not yet produce a flashable ROM. Do not flash any generated file until its partition layout, device compatibility, AVB/vbmeta handling, and ZIP installer behavior have been verified. Keep an untouched copy of the original ROM.

## Next step

Review the inspection report, then define the requested customizations before modifying or rebuilding any partition images.
