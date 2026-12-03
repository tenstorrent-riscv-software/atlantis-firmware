# atlantis-firmware

## Overview
atlantis-firmware is the meta repository for the firmware of the
Tenstorrent Atlantis SoC. It does not hold the firmware source itself.
Instead it will provide:

* a [repotool](https://github.com/tenstorrent-riscv-software/repotool)
  description that points to the firmware repositories and the versions
  of each to use
* the tooling to assemble the built components into firmware images that
  can be flashed onto the board

The firmware components include:

* [HILT](https://github.com/tenstorrent-riscv-software/hilt) - the
  bootloader for the System Management Controller (SMC)
* [OpenSBI](https://github.com/tenstorrent-riscv-software/opensbi)
* [U-Boot](https://github.com/tenstorrent-riscv-software/u-boot)

Other components will be added over time.

### Hardware Support

atlantis-firmware currently only targets the Atlantis platform.

## Using

atlantis-firmware is in early development. Instructions for fetching the
components and building firmware images will be added here as the
tooling lands.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for information on how to contribute to this project.

## License

This project is licensed under the terms described in:

* [LICENSE](LICENSE) – code license
* [LICENSE_understanding.txt](LICENSE_understanding.txt) – license summary and clarification
