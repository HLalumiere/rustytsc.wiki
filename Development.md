Building rustytsc, testing it, and how CI makes the packages. [CONTRIBUTING.md](https://github.com/HLalumiere/rustytsc/blob/main/CONTRIBUTING.md) says what helps a change go in.

## Building

Ubuntu 24.04 (WSL2 or bare metal):

```sh
git submodule update --init --depth 1   # vendor/FreeRDP, pinned to 3.33.1
bash scripts/setup-wsl.sh               # build deps + Rust
bash scripts/cargo.sh test --workspace  # cargo with the target dir on the Linux filesystem
bash scripts/cargo.sh run -p rustytsc   # the app from source (-- --manager for the manager)
bash scripts/freerdp-features.sh        # show which FreeRDP features/channels were built
bash scripts/test-server.sh             # end to end with no Windows host: FreeRDP's Sample server and a session in a tab's mode
bash tests/live/run.sh                  # live test suite against a real host (docs/LIVE-TESTS.md)
bash scripts/smoke.sh --jobs 4          # every smoke test below, four at once, then a table of what each did
bash scripts/live-smoke.sh              # the live cases that need no one, on a headless desktop
bash scripts/session-smoke.sh           # the session's window on the test server, driven with no one there
bash scripts/launcher-smoke.sh          # the app's dialogs, manager and questions, likewise (its VNC case runs Xvnc: skipped without tigervnc-standalone-server)
bash scripts/vnc-smoke.sh               # a VNC session against TigerVNC's Xvnc on this machine: sign-in, the picture, keys, the clipboard, sizes, monitors
bash scripts/rfb-servers.sh             # our VNC protocol crate against Xvnc and x11vnc on this machine
bash scripts/input-smoke.sh             # keys, buttons, locks and the bar, checked at the test server
bash scripts/outputs-smoke.sh           # several monitors and a 125 % one, on sway's outputs
bash scripts/rt-server-smoke.sh         # sign-in and the server's end, on our own test server
bash scripts/clip-smoke.sh              # the clipboard both ways, on our own test server
CLIP_FLATPAK=1 bash scripts/clip-smoke.sh  # its file copies again, in the installed Flatpak
bash scripts/sound-smoke.sh             # remote sound, likewise, RDP's and a VNC server's (silent without a private PipeWire)
bash scripts/display-smoke.sh           # resizing, monitors and the pointer, likewise
bash scripts/devices-smoke.sh           # drives and location, likewise
bash scripts/consent-smoke.sh           # files from elsewhere and the keyring's prompt
bash scripts/reconnect-smoke.sh         # sound, the clipboard and drives after a reconnect, on our own test server
bash scripts/gfx-smoke.sh               # the graphics pipeline: drawing, software H.264, frame pacing, likewise
bash scripts/classic-smoke.sh           # classic drawing, and a hidden tab whose server keeps drawing, likewise
RUSTYTSC=PATH bash scripts/flatpak-smoke.sh  # the Flatpak's notification-area icon (CI's flatpak job; PATH: a build behind its bus rules)
```
The first build compiles FreeRDP from `vendor/FreeRDP`, which takes several minutes. To
use the distribution's FreeRDP 3 instead (tested with Ubuntu 24.04's 3.32.2, from
`sudo apt install freerdp3-dev libwinpr3-dev`):

```sh
bash scripts/cargo.sh run -p rustytsc-session --features system -- myhost.rdp
bash scripts/cargo.sh test --workspace --features freerdp-sys/system
```

Distribution builds may leave out optional channels; Ubuntu's has no camera (rdpecam) or
WebAuthn (rdpewa) redirection.

## Live tests

`bash tests/live/run.sh` runs 178 cases in 114 groups, one connection each and named after what they test ([docs/LIVE-TEST-GROUPS.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/LIVE-TEST-GROUPS.md) lists them in run order). 55 of them test only our side and run against FreeRDP's Sample server on this machine, which the runner builds and starts itself (no host or account; it types the answers to the session's terminal questions). 29 are VNC cases (V1 to V29; three of them on an Xvnc the runner starts itself): the runner asks for a VNC server apart from the Windows computer, and what it is (macOS Screen Sharing, RealVNC, TightVNC, UltraVNC, GNOME Remote Desktop, QEMU or a Proxmox console, TigerVNC), so a case for one kind is skipped on the others; with no VNC server they are all skipped. One of them needs no server: it connects to an Xvnc the runner starts. Cases that need you show in a panel inside the session window, with Done and verdict buttons; 58 are judged automatically from the log. It skips, with the reason, what the machine can't do, and commits the results without host or account details.

`bash scripts/live-smoke.sh` runs the 37 automatic cases that need no remote computer and no hands, with no one there (`livetest run --unattended`): on a desktop of their own (`tests/smoke/headless-env.sh`: a headless sway, a private D-Bus bus, throwaway settings folders, an unlocked throwaway keyring, and PipeWire where it's installed). It asks nothing and exits 1 if a case fails. The other smoke tests drive the windows with a virtual keyboard and pointer, and check the logs, sway's window tree and pictures: `scripts/session-smoke.sh` the session's own window (full screen, the bar, smart sizing, the statistics, the shm renderer, monitors) and `scripts/launcher-smoke.sh` the app (its dialogs, the consent and other questions, the manager, the directory and its password), both on FreeRDP's Sample server; `scripts/tabs-smoke.sh` and `scripts/prefs-smoke.sh` the manager's tabs and the app's preferences, with fake sessions; `scripts/shortcut-smoke.sh` the shortcuts held for the remote computer; `scripts/input-smoke.sh` keys, buttons, wheels, lock keys and the connection bar, checked in what the test server received; `scripts/outputs-smoke.sh` several monitors, span, a subset and a 125 % output, on outputs added to sway as it goes; `scripts/rt-server-smoke.sh` signing in (a wrong password, /admin, /restrictedAdmin, /remoteGuard) and the server ending a session, on rt-server, our own test server (`tests/testserver/rt-server.c`, built by `scripts/test-server.sh --build-rt-server`: seconds, once the test server's FreeRDP tree is built, which takes minutes the first time). rt-server's channel modules (`tests/testserver/rt-*.c`) take the next scripts further: `scripts/clip-smoke.sh` the clipboard both ways (text, 1 MB and the 64 MiB limit, pictures, HTML and RTF, files with FUSE and without it, the manager's tab, two sessions at once, huge files refused); `scripts/sound-smoke.sh` remote sound (the backend, the buffer, every block played, a server clock that drifts; a tone is heard only on a private PipeWire, as in CI, and anywhere else the server sends silence); `scripts/display-smoke.sh` resizing the window and the manager's tab, monitors unplugged and back, and the pointer's shapes and hiding, checked pixel for pixel; `scripts/devices-smoke.sh` drives (a throwaway home folder, /tmp, a file written and read) and a location; `scripts/consent-smoke.sh` an `.rtd` exported elsewhere coming in restricted, and the keyring's unlock prompt typed into. `scripts/reconnect-smoke.sh` checks that sound, the clipboard and drives come back after the connection is cut. `scripts/gfx-smoke.sh` runs the graphics pipeline (`--gfx`: fills, a scroll, the cache, planar and H.264 pictures compared pixel for pixel with the server's, software decoding, frames acknowledged, the window hidden (the server told to stop drawing, or slowed by the acknowledgements when it ignores that) and back, and the build against the system's FreeRDP); `scripts/classic-smoke.sh` classic drawing without it (planar and interleaved bitmaps through resizes) and a tab hidden while its server animates, which must come back at once; `scripts/flatpak-smoke.sh`, in CI's flatpak job, the Flatpak's notification-area icon registered by its unique bus name. Each runs inside `tests/smoke/headless-env.sh`; [docs/SMOKE-PLAN.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/SMOKE-PLAN.md) is the plan for turning more live cases into smoke tests.

`bash scripts/smoke.sh` runs them all from one list, goes on after a failure, and ends with a table: each script's result, its checks passed, failed and skipped, and its seconds. `--jobs N` runs N scripts at once: each has a desktop, a bus, a keyring, a scratch folder and a port of its own, so they don't meet (a check that times something can still fail on a busy machine: run that script again alone). Name the ones to run (`bash scripts/smoke.sh clip sound`), or see the list with `--list`. `--ci` requires what CI's runner has, so a check that would skip for want of it fails instead: a GPU, PipeWire, and for the VNC scripts TigerVNC, x11vnc, GTK 4 for Python and ffmpeg (`tigervnc-standalone-server tigervnc-tools x11vnc x11-utils x11-xserver-utils gir1.2-gtk-4.0 ffmpeg` on Ubuntu). Without `--ci`, what a machine lacks is skipped and listed. A new smoke script goes in the list in `scripts/smoke.sh`, with a port of its own: `bash scripts/smoke.sh --check`, which CI runs, fails otherwise.

## The VNC protocol crate

`crates/rfb` is our own client for RFB, VNC's protocol, which VNC sessions use since 1.1.0. `cargo test` holds most of its checks: a strict test server that fails the test at the first rule the client breaks, a misbehaving mode of malformed messages, nine sessions recorded from real servers and replayed by the picture's hash (`crates/rfb/tests/streams`), and some twenty thousand sessions of spoiled bytes. Four scripts go further. The first two run with the smoke tests, here and in CI (the `vnc` shard); the other two by hand:

```sh
bash scripts/vnc-smoke.sh               # the real session against Xvnc, on a headless desktop: 257 checks (build first; needs tigervnc-standalone-server; ffmpeg and ffplay for its JPEG and H.264 checks)
bash scripts/rfb-servers.sh             # the crate against TigerVNC's Xvnc and x11vnc on this machine (a server that isn't installed is skipped)
bash scripts/rfb-record.sh              # record the replayed sessions anew from those servers
bash scripts/qemu-heads.sh              # a QEMU machine's two screens as one session, against a real QEMU (--fetch unpacks one under ~/.cache, with no root; not in CI)
bash scripts/compare-vnc.sh             # rustytsc measured beside TigerVNC's viewer, remote-viewer and Remmina (--fetch unpacks them, with no root; a release build first; 14 minutes; not in CI)
bash scripts/compare-vnc.sh --still --jobs 3   # the same viewers' picture beside the server's after a film stops, from Xvnc and x11vnc (4 minutes; the viewers side by side, since no time is measured)
bash scripts/compare-chroma.sh          # what making colour again with the brightness as a guide would gain over the linear filter, on the processor (gcc and ffmpeg; a minute)
bash scripts/compare-guided.sh          # "Sharper colour in H.264 video" off and on in real sessions, RDP and VNC, their picture beside the one that was sent (three minutes; not in CI)
bash scripts/rfb-fuzz.sh tight 600      # cargo fuzz, one target for ten minutes (no names: every target, a minute each)
```

The fuzz targets (`crates/rfb/fuzz`) need nightly Rust and cargo-fuzz, which nothing else here does: `rustup toolchain install nightly --profile minimal && cargo install cargo-fuzz`.

## The connection option pages

The [[Connection Options|Connection-Options]] pages are written by hand, for people. Their facts come from the settings catalog (`crates/rdpfile/src/catalog.rs`, with `tips.rs` for what each choice does and the risks):
- `bash scripts/wiki-options.sh WIKI_DIR` rewrites each page's reference table, between its `<!-- generated -->` markers, and the whole of [[Unsupported Options|Unsupported-Options]]. Run it on a clone of the wiki whenever the catalog changes, and at each docs pass.
- `bash scripts/wiki-options.sh --raw OUT_DIR` writes everything the catalog says about each setting, page by page: the material for writing or checking a page. Don't publish it.

## CI and packages

GitHub Actions ([.github/workflows/ci.yml](https://github.com/HLalumiere/rustytsc/blob/main/.github/workflows/ci.yml)) runs when main
changes (a merge); a release tag only publishes (below). On another branch, start it by hand from the Actions tab (Run workflow). It runs the build, the unit tests and clippy; the smoke tests on a headless desktop, in six jobs side by side (`scripts/smoke.sh --shard`: VNC sessions and our VNC crate against TigerVNC's Xvnc and x11vnc, which the runner installs; the test server end to end, the tabs, the preferences, the session's window, the app's dialogs and manager, the shortcuts, input, several monitors, signing in, the clipboard, remote sound, the display and the pointer, drives and location, the graphics pipeline, classic drawing, and sound, the clipboard and drives after a reconnect, on our own test server, files from elsewhere and the keyring's prompt, and the unattended live cases); `cargo audit` (also weekly, for
advisories published since); and the packages, each kept as the run's artifact:

- **.deb** built on Ubuntu 24.04, then installed with apt in a clean Ubuntu 24.04 container
  and run.
- **.rpm** built and installed on Fedora.
- **Flatpak** (GNOME 51 runtime) built with flatpak-builder, as a bundle, then installed and its notification-area icon checked (`scripts/flatpak-smoke.sh`). At a `v*` tag,
  CI also turns the bundle into rustytsc's own signed Flatpak repository and publishes it
  on GitHub Pages (`scripts/flatpak-repo.sh`, the `gh-pages` branch); its signing key is
  the secret `FLATPAK_GPG_KEY`, made once with `scripts/flatpak-key.sh`.

CodeQL has a workflow of its own ([.github/workflows/codeql.yml](https://github.com/HLalumiere/rustytsc/blob/main/.github/workflows/codeql.yml)):
it scans the Rust code, the Python scripts and the workflows on every push to any branch,
on pull requests from forks, and weekly. A branch's run fails if it adds an alert of high
or critical severity that main doesn't have: fix it, or dismiss it on GitHub with a
reason, and run the job again. Test code isn't scanned.

All three ship the vendored FreeRDP privately (`/usr/lib/rustytsc`, `/app/lib/rustytsc` in
the Flatpak), beside a distribution's own FreeRDP, never instead of it. To build them
yourself:

```sh
cargo install --locked --features cli cargo-about
bash scripts/notices.sh            # dist/THIRD-PARTY-NOTICES.md: every crate's license, and FreeRDP's
bash scripts/package.sh --deb      # dist/rustytsc_VERSION_ARCH.deb, on the Debian or Ubuntu release it is for
bash scripts/package.sh --rpm      # dist/rustytsc-VERSION-1.ARCH.rpm, on Fedora (rpm-build)
```

The Flatpak's manifest, [packaging/io.github.hlalumiere.rustytsc.yml](https://github.com/HLalumiere/rustytsc/blob/main/packaging/io.github.hlalumiere.rustytsc.yml),
says how to build it. A new version also needs its `<release>` line in
`data/io.github.hlalumiere.rustytsc.metainfo.xml` (`package.sh` checks).

## Versions and releases

Since 1.0.0 (2026-12-21, the first release) versions follow
[semantic versioning](https://semver.org): a merge that fixes or tidies raises the patch
number (1.0.1), one that adds a feature the minor number (1.1.0), and one that breaks a
command-line option, a setting or a file format the major number (2.0.0). Each merge
into main sets the version in `Cargo.toml` and adds its `<release>` line to the
metainfo; [docs/PLAN.md](https://github.com/HLalumiere/rustytsc/blob/main/docs/PLAN.md#versions)
has the rule.

A release is an annotated `vX.Y.Z` tag on a main commit whose CI and CodeQL runs passed:

```sh
git tag -a --cleanup=verbatim v1.0.1 -F notes.txt   # first line the title, then a blank line, then the notes
git push origin v1.0.1
```

`--cleanup=verbatim` keeps the notes' `## ` headings, which git would otherwise drop as
comments. The tag builds and tests nothing again: CI publishes the packages of main's
run on the same commit as the GitHub release (its notes are the tag's message less the
title) and updates the Flatpak repository. It stops, saying why, if that run didn't pass,
if its packages are gone (GitHub keeps them 90 days; run it again), if CodeQL's run on main
didn't pass on the commit or main has an open CodeQL alert of high or critical severity,
or if the tag doesn't match `Cargo.toml`'s version. `scripts/release-run.sh v1.0.1` shows which run a tag would
publish. If publishing itself failed, start CI by hand from the Actions tab (Run
workflow, on main) with the tag in **release_tag**.
