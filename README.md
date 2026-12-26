# Romux OS

**Robotics and Embedded Linux**

Romux OS is a Yocto-based Linux distribution for robotics and embedded systems on Arm boards. One distribution runs on many boards: each board has its own board support layer, and everything above it is the same, so a security fix made once reaches every supported board.

Romux OS is developed by [EMDSOL Pvt Ltd](https://emdsol.com), Chennai, India.

## Supported boards

| Board | Processor | Yocto release | Standard | PREEMPT_RT | Xen |
|---|---|---|---|---|---|
| Radxa Cubie A7Z | Allwinner A733 | 6.0 "wrynose" LTS | In dev. | In dev. | In dev. |
| Orange Pi 4 Pro | Allwinner A733 | 6.0 "wrynose" LTS | In dev. | In dev. | In dev. |
| Radxa Cubie A5E | Allwinner A527 | 6.0 "wrynose" LTS | Yes | Yes | Yes |
| Raspberry Pi 5 | Broadcom BCM2712 | 6.0 "wrynose" LTS | Yes | Yes | No |
| Radxa ROCK 3C | Rockchip RK3566 | 6.0 "wrynose" LTS | In dev. | In dev. | In dev. |

Romux OS also runs on EMDSOL hardware: the EVIZ edge AI cameras, the ECAMA70 stereo camera and the ERCU10 industrial PC.

## Downloads

Romux OS images are published as [GitHub Releases](../../releases). Each release includes:

- An image for each supported board
- The source tarball of the open-source components, including our kernel patches and device trees
- The licence list
- SHA-256 checksums
- Release notes

## This repository

This repository holds the release notes, documentation and issue tracker for Romux OS. Images and source tarballs are attached to each release, not stored in the repository. The Yocto layers used to build Romux OS are not published here.

## What is in each release

- Prebuilt images for each board, with and without PREEMPT_RT
- Kernel and U-Boot source with our board patches and device trees
- Source of all open-source components, with a licence list
- Release notes and a list of what works on each board
- A getting-started guide to flash, boot and log in

## Getting started

1. Download the image for your board from the latest release.
2. Check the SHA-256 checksum against the one in the release.
3. Write the image to a microSD card, for example with `dd` or balenaEtcher.
4. Insert the card, connect a serial console and power on the board:

```
minicom -b 115200 -D /dev/ttyUSB0
```

5. Log in with the credentials given in the release notes.

## Licence

Romux OS images are free to download and use. The Linux kernel, U-Boot and other open-source components keep their own licences, and we publish their source, including our patches and device trees, with each release. Our Yocto layers and build configuration are not published. Some vendor firmware follows the vendor's own terms.

## Support

Free releases come with best-effort community support. Support plans add guaranteed fix times for critical vulnerabilities, long-term support for older releases, security fixes backported to your customised image and help applying updates.

Services on top of Romux OS include CRA documentation for your product, fleet OTA updates with Mender, custom vision models and porting Romux OS to your own board.

See the plans: https://emdsol.com/romuxos/plans.html

## Contact

- Sales: sales@emdsol.com
- Technical: technical@emdsol.com
- Website: https://emdsol.com/romuxos/
