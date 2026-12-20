# bocchiOS

**A lightweight, expressive Debian-based desktop for older PCs.**

bocchiOS is being developed for older x86_64 hardware, with the Toshiba Satellite L305 (Pentium T3400, 4 GB RAM, Intel GMA 4500-class graphics) as the primary test target.

## Design goals

- Debian 13 (Trixie) amd64 base.
- XFCE desktop for low memory use and broad hardware compatibility.
- A distinctive dark, rose-accented visual identity rather than a stock desktop.
- Subtle window fades and shadows through Picom's XRender backend.
- No expensive blur or always-on heavy animations: effects should not make the laptop unpleasant to use.
- Reproducible live ISO builds through GitHub Actions.

## Current status

Early development scaffold. The first milestone is a bootable live ISO with the package set, desktop defaults, wallpaper, and compositor configuration in this repository. Hardware testing on the Toshiba is still required.

## Build

The GitHub Actions workflow in `.github/workflows/build-iso.yml` builds a Debian Live ISO and uploads it as an artifact. You can also build on a Debian 13 amd64 machine with `live-build` installed:

```bash
sudo apt update
sudo apt install live-build debootstrap squashfs-tools xorriso
lb config
sudo lb build
```

The output is normally named `live-image-amd64.hybrid.iso`.

## Hardware notes

The Toshiba's Intel GMA 4500-class GPU is old. bocchiOS therefore defaults to XRender compositing and avoids blur-heavy effects. If compositing causes lag or graphical glitches, disable Picom from **Session and Startup → Application Autostart** or run:

```bash
pkill picom
```

## Project structure

- `config/package-lists/`: packages installed in the live system.
- `config/includes.chroot/`: files copied into the live filesystem.
- `.github/workflows/`: automated ISO build.

## License

The project configuration is licensed under MIT. Debian packages retain their own licenses.
