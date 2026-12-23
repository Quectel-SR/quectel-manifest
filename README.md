# Quectel i.MX93 BSP manifest

Repo manifest for the Quectel i.MX93 BSP. The NXP files are mirrored verbatim and
never modified; the Quectel i.MX93 platform layer is added on top.

| Repository | Purpose | Write access |
|---|---|---|
| `Quectel-SR/quectel-manifest` | NXP manifest mirror plus i.MX93 manifest | maintainer direct push |
| `Quectel-SR/meta-quectel-imx93` | Quectel platform layer for i.MX93 | developers via review |

## Layout

This branch is `imx-linux-scarthgap`, the 6.6 baseline.

| File | Purpose |
|---|---|
| `imx-6.6.52-2.2.1.xml` | NXP manifest, mirrored verbatim |
| `qct-imx93-6.6.52-2.2.1.xml` | Adds the Quectel remote and i.MX93 platform layer |
| `default.xml` | Public i.MX93 default entry point |

The i.MX93 platform layer uses branch `scarthgap_6.6.52-2.2.1_qct01`.

## Quick start

Create a new i.MX93 workspace:

```bash
repo init -u https://github.com/Quectel-SR/quectel-manifest \
          -b imx-linux-scarthgap \
          -m qct-imx93-6.6.52-2.2.1.xml
repo sync -j4
```

Build the platform:

```bash
./sources/meta-quectel-imx93/scripts/build.sh srg093x -j 8
./sources/meta-quectel-imx93/scripts/build.sh srg093xw -j 8
```

The first setup creates a `build.sh` symlink in the BSP root. Output is packaged
under `images/<machine>/` with the bootloader, WIC, UUU tool and `uuu.auto`.

Manual setup:

```bash
MACHINE=imx93-srg093x DISTRO=fsl-imx-xwayland \
    source sources/meta-quectel-imx93/scripts/qct-setup-release.sh -b build_srg093x
bitbake qct-image-base swupdate-image
```

## Secure boot

```bash
./build.sh srg093x -m secure -j 8
./build.sh srg093xw -m secure -j 8
```

## Release snapshot

Copy `qct-imx93-6.6.52-2.2.1.xml` to a versioned manifest such as
`qct-imx93-6.6.52-2.2.1-vX.Y.xml`, and pin `meta-quectel-imx93` to the
release commit SHA. The included NXP baseline uses fixed commit SHAs and release
tags; keep that file unchanged. For a fully locked snapshot, use
`repo manifest -r` from the validated workspace and archive the resolved manifest.

## Disclaimer

The software, source code, and SDK packages in this repository are provided by
Quectel on an "AS IS" basis, without warranties of any kind, express or
implied, including but not limited to implied warranties of merchantability,
fitness for a particular purpose, and non-infringement, unless otherwise
expressly agreed in a separate written agreement with Quectel. NXP and i.MX
are trademarks of NXP B.V. This repository has no affiliation with NXP; these
marks are referenced for identification purposes only. Users are responsible
for evaluating the content's suitability and for ensuring that any use,
modification, or redistribution of the content, including combination with
third-party components, complies with all applicable licenses and laws. To the
fullest extent permitted by law, Quectel disclaims all liability for any loss
or damage arising from the use of this repository.

