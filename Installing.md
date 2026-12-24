## Packages

The [releases](https://github.com/HLalumiere/rustytsc/releases) have packages for x86-64, built and checked by CI:

```sh
sudo apt install ./rustytsc_VERSION_amd64.deb          # Ubuntu 24.04
sudo dnf install ./rustytsc-VERSION-1.fc45.x86_64.rpm  # Fedora 45
```

From 1.5.0 on, each release has a SHA256SUMS file. To check what you downloaded, in its folder: `sha256sum --ignore-missing -c SHA256SUMS`.

Then start **rustytsc Remote Desktop** from your desktop's menu, or `rustytsc` in a terminal. The .deb is built for Ubuntu 24.04 and the .rpm for Fedora 45: other releases may lack the library versions they were built against. On Fedora, H.264 needs FFmpeg with its decoder (RPM Fusion's `ffmpeg-libs`); Fedora's own `ffmpeg-free` has none.

## Flatpak

On any desktop with Flatpak, install rustytsc from its own Flatpak repository:

```sh
flatpak install --user https://hlalumiere.github.io/rustytsc/rustytsc.flatpakref
```

This adds the repository as `rustytsc`, so `flatpak update` brings each new release, and adds Flathub too if you don't have it, for the GNOME runtime rustytsc runs on. The repository is signed, and its key comes with the `.flatpakref`. Start rustytsc from your desktop's menu, or with `flatpak run io.github.hlalumiere.rustytsc`.

Each release also has the Flatpak as a single file, `rustytsc-VERSION-x86_64.flatpak`, for a computer without internet access to the repository: `flatpak install --user ./rustytsc-VERSION-x86_64.flatpak`. A file installed so doesn't get updates.

rustytsc isn't on Flathub.

The Flatpak has been installed and run on WSL and on GNOME 51 (Ubuntu 26.04): the dialog, and a session connected to a Windows host. In it, files copied on the remote are copied before they paste (see [[Redirection]]).

### What the sandbox leaves open

Two of the Flatpak's permissions are wide on purpose, so don't count on the sandbox to keep a compromised session out of them:

- **Your home folder, read and write**, so you can share any folder in it with the remote computer as a drive (also `/media`, `/run/media` and `/mnt`). To narrow it, for example to Downloads only:

  ```sh
  flatpak override --user --nofilesystem=home --filesystem=xdg-download io.github.hlalumiere.rustytsc
  ```

  Folders outside what is left can't be shared after that. `flatpak override --user --reset io.github.hlalumiere.rustytsc` puts the defaults back.
- **The Secret Service** (`org.freedesktop.secrets`), where rustytsc keeps saved passwords and the directory's key. The Secret Service has no limit per app: rustytsc can read every item in your unlocked keyring, not only its own. With it removed (`--no-talk-name=org.freedesktop.secrets`), rustytsc can't use your keyring at all.

## From source

See [[Development]]: `bash scripts/cargo.sh run -p rustytsc` builds and runs the app from a checkout.

The packages install rustytsc's desktop entry and icon. From a checkout, `sudo bash scripts/install-desktop.sh` installs them (`--user` for your home folder only), so windows show rustytsc's icon instead of a generic one. It also installs the file types, so a file manager opens `.rdp` and `.rustytsc` files with rustytsc. On WSL, restart Linux afterwards (`wsl --shutdown`) for WSLg to pick it up; the entry then also shows in the Windows Start menu.

## Next

[[Getting Started|Getting-Started]] walks through the first connection.
