# Aozora Linux

**A lightweight, blue-themed Debian desktop for older PCs.**

Aozora Linux is an independent Debian 13 (Trixie) live desktop project built with XFCE, focused on a polished blue visual identity and practical performance on older hardware.

## Identity
- Name: Aozora Linux (青空 — “blue sky”).
- Palette: midnight navy, electric blue and cyan.
- Symbol: original geometric A mark with a sweeping orbit and guiding star.
- Artwork: original Aozora SVG mark and blue desktop wallpapers.

## Desktop
- Debian 13 (Trixie), amd64, XFCE.
- One slim top XFCE panel and a Plank dock.
- Arc-Dark / Papirus-Dark, Inter and JetBrains Mono.
- Custom wallpapers, wallpaper switcher, welcome and control-center utilities.
- Plymouth boot splash and boot-animation selector.
- Calamares graphical installer included in the live image.

## Performance profile
The default profile favors responsiveness on older integrated graphics:
- XFCE compositing is kept conservative; no blur or expensive animations are enabled.
- Plank uses a translucent blue theme.
- LZ4 zram is enabled to help under memory pressure.
- Legacy Intel Xorg support is included for older integrated graphics.
- The desktop avoids the xfce4-goodies meta package.

Live USB performance can be slower than an installed system, especially from a slow USB drive. Hardware testing is required before claiming performance targets.

## Build and verification
ISO builds are manual so ordinary source changes do not trigger long builds or cancel one another. In GitHub Actions, run **Build Aozora Linux ISO** with **Run workflow** when the source is ready to test. The workflow uploads a hybrid ISO and a SHA256SUMS file. A successful CI build confirms that an image was produced, not that it has been validated on physical hardware. Boot the live image and test hardware before installing.

## Project structure
- config/package-lists/: packages installed in the live system.
- config/includes.chroot/: desktop defaults, artwork, scripts and branding.
- config/hooks/live/: live-build chroot hooks.
- .github/workflows/: reproducible ISO build workflow.

## License
Project configuration is licensed under MIT. Debian packages and bundled upstream artwork retain their respective licenses.
