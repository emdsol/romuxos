# Tanbotix OS

Embedded Linux, Ready for Robotics and Industry.

Tanbotix OS is a Yocto-based Linux distribution for Arm boards, developed by EMDSOL Pvt Ltd. This repository holds the releases: ready-to-flash images and the source code of their open-source components.

- Website: https://tanbotix.emdsol.com
- Downloads: https://tanbotix.emdsol.com/download.html
- Getting started: https://tanbotix.emdsol.com/getting-started.html
- Release notes: https://tanbotix.emdsol.com/releases.html

## Files in a release

| File | Contents |
|---|---|
| `<board>-<build>-<version>.wic.gz` | Image to write to an SD card |
| `<board>-<build>-<version>-sources.tgz` | Source code for that image |

For example, `raspberrypi5-rt-1.0.wic.gz` is the real-time (PREEMPT_RT) image for the Raspberry Pi 5.

## Support

Report bugs in the [issue tracker](https://github.com/emdsol/tanbotix/issues). Community support is best effort. For paid support, see the [plans](https://tanbotix.emdsol.com/plans.html).

## Contact

linux@emdsol.com

## Licence

See [LICENSE.md](LICENSE.md). The Linux kernel and other open-source components keep their own licences.
