## Packages

The [releases](https://github.com/HLalumiere/rustytsc/releases) (betas until 1.0) have packages for x86-64, built and checked by CI:

```sh
sudo apt install ./rustytsc_VERSION_amd64.deb          # Ubuntu 24.04
sudo dnf install ./rustytsc-VERSION-1.fc45.x86_64.rpm  # Fedora 45
flatpak install --user ./rustytsc-VERSION-x86_64.flatpak  # any desktop with Flatpak and Flathub
```

Then start **rustytsc Remote Desktop** from your desktop's menu, or `rustytsc` in a terminal (`flatpak run io.github.hlalumiere.rustytsc` for the Flatpak). The .deb is built for Ubuntu 24.04 and the .rpm for Fedora 45: other releases may lack the library versions they were built against. On Fedora, H.264 needs FFmpeg with its decoder (RPM Fusion's `ffmpeg-libs`); Fedora's own `ffmpeg-free` has none. The Flatpak hasn't been run on a desktop yet.

## From source

See [[Development]]: `bash scripts/cargo.sh run -p rustytsc` builds and runs the app from a checkout.

The packages install rustytsc's desktop entry and icon. From a checkout, `sudo bash scripts/install-desktop.sh` installs them (`--user` for your home folder only), so windows show rustytsc's icon instead of a generic one. On WSL, restart Linux afterwards (`wsl --shutdown`) for WSLg to pick it up; the entry then also shows in the Windows Start menu.

## Next

[[Getting Started|Getting-Started]] walks through the first connection.
