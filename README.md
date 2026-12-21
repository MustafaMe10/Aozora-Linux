# bocchiOS

**A lightweight, expressive Debian-based desktop for older PCs.**

bocchiOS is being developed around the Toshiba Satellite L305 test target:
Pentium T3400, 4 GB RAM, Intel GMA 4500-class graphics, and a mechanical HDD.

## Design

- Debian 13 (Trixie) amd64 and XFCE.
- Dark plum / rose visual identity, Arc-Dark, Papirus-Dark, Inter and JetBrains Mono.
- One slim top XFCE panel and one Plank dock at the bottom.
- Original bocchiOS logo retained for system branding and Plymouth.
- Multiple SVG wallpapers with a wallpaper switcher.
- Custom Plymouth splash and a boot-animation selector.
- Calamares graphical installer included in the live image.

## Performance profile

The default profile favors responsiveness on older integrated graphics:

- XFCE compositing is disabled.
- Picom is not started automatically (and is not in the default package set).
- No blur, shadows, or expensive desktop animations.
- A conservative LZ4 zram profile is enabled for memory pressure on 4 GB systems.
- The XFCE desktop stays intentionally lean; the xfce4-goodies meta package is not installed.

Live USB performance can be slower than an installed system, especially when booting a compressed live filesystem from a slow USB drive. Hardware testing is still required before claiming performance targets.

## Build and verification

The GitHub Actions workflow builds a hybrid Debian Live ISO and uploads it with a `SHA256SUMS` file. Verify the ISO checksum before copying it to Ventoy or installing it.

The image is intended to boot in Live mode first. Test the desktop and hardware before using Calamares. **The installer can erase or repartition disks; review the target disk and partition plan carefully before confirming installation.**

## Development status

This project is experimental. A successful CI build confirms that the image was produced, not that it has been tested on every machine. The Toshiba Satellite L305 is the primary real-hardware target.

## Project structure

- `config/package-lists/`: packages installed in the live system.
- `config/includes.chroot/`: desktop defaults, artwork, scripts and branding.
- `config/hooks/live/`: live-build chroot hooks.
- `.github/workflows/`: reproducible ISO build workflow.

## License

The project configuration is licensed under MIT. Debian packages and bundled upstream artwork retain their respective licenses.
