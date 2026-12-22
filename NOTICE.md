# Third-party notices

The code of this repository is under the BSD-2-Clause-Patent license ([LICENSE](LICENSE)), except for the
parts below, which keep the licenses of their authors.

## ntdevlabs/exynos9810-woa (NTDEV) — WinRE-look boot menu

The touch boot menu of the UEFI (`uefi/TopazOtgDxe/WinRe.c`, bitmaps from `uefi/winre/mkwinre.py`)
copies the Windows-Recovery-Environment look of **NTDEV's**
[exynos9810-woa](https://github.com/ntdevlabs/exynos9810-woa) (`tools/twrp-winre`,
commit `6e2cacf15f6b99b198ed12ad242da69eb2259bac`):

- the layout of the *Choose an option* page (tile size, icon / text positions, font sizes,
  text colours) from `tools/twrp-winre/build.py`;
- the icons `winre_ic_continue/recovery/poweroff/back.png` (original artwork of that
  project), copied unchanged to `uefi/winre/third_party/exynos9810-woa/icons/` (the graphics
  card icon is our own drawing in `mkwinre.py`, in the same stroke style);
- the fonts `winre-light/semilight/regular.ttf`, copied unchanged to
  `uefi/winre/third_party/exynos9810-woa/fonts/`.

Code and artwork: Copyright (c) 2026, exynos9810-woa contributors, BSD-2-Clause-Patent —
full text in `uefi/winre/third_party/exynos9810-woa/LICENSE`.

Fonts: compiled by exynos9810-woa from Microsoft's open-source **Selawik**
(https://github.com/microsoft/Selawik), Copyright 2015 Microsoft Corporation, Reserved Font
Name "Selawik", renamed "S9WoA Sans" as Modified Versions. SIL Open Font License 1.1 —
`uefi/winre/third_party/exynos9810-woa/fonts/OFL.txt` (and that folder's README).

No Segoe UI or other Microsoft font files are used.

## Mu-Silicium (Project Silicium)

The UEFI is built from [Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium);
`uefi/TopazBootGraphicsLib` is based on MsGraphicsPkg BootGraphicsLib (Microsoft, Intel,
BSD-2-Clause-Patent).

`uefi/patches` change files of Mu-Silicium and stay under the licenses of those files.
`uefi/acpi/tapas-DSDT-xhci.dsl` / `.aml` is a disassembled and modified copy of `Platforms/Xiaomi/tapas/DSDT.aml`
from Project Silicium's Silicium-ACPI; the original table is not covered by our LICENSE.

## Microsoft Windows driver samples (MS-PL)

From [Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples), Copyright (c) 2015 Microsoft,
Microsoft Public License - full text in `drivers/TopazDisplay/LICENSE-MSPL.txt`:

- `drivers/TopazDisplay/` is based on the KMDOD sample (`video/KMDOD`). The whole driver stays under MS-PL;
- `drivers/TopazWifi/w*.cpp` are based on the WiFiCx sample; what comes from the sample stays under MS-PL;
- `drivers/TopazSpeaker/circuit.c` is modeled on the ACX sample (`audio/Acx`, RenderCircuit.cpp), rewritten in C.

## Linux

- `drivers/TopazModem/Wlfw.c`: copy-engine tables from ath10k (`drivers/net/wireless/ath/ath10k/snoc.c`),
  Copyright (c) 2018 The Linux Foundation, Copyright (c) Qualcomm Technologies, Inc., ISC license.
- `drivers/TopazGpuW/msm_drm_k.h`: structures of `msm_drm.h` in the MIT-licensed copy that comes with Mesa,
  Copyright (C) 2013 Red Hat, author Rob Clark.
- `drivers/TopazCpu` and `drivers/TopazModem/wwan.c` use register layouts and endpoint numbers read in the Linux
  sources (`qcom-cpufreq-hw.c`, `ipa_data-v4.2.c`).

## Mesa

`mesa-overlay/patches` change files of [Mesa](https://www.mesa3d.org) (freedreno, d3d10umd) and stay under the
licenses of those files, mostly MIT.
