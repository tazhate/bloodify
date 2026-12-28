# Bloodify on Linux

The same app as on the Mac, with the parts that belong to the system written anew:

| | |
| --- | --- |
| `app/bloodify/linux` | media keys (MPRIS), the icon in the tray, folders, the clipboard, fonts for other scripts |
| `sound/linux` | the speaker and Soloist's sound (PipeWire), WAV, FLAC and MP3 |
| `librespot/linux` | HTTPS and WebSockets (libcurl), the sign-in (Secret Service, or a file only you can read) |
| `soloist/linux` | runs Spotify's Soloist |
| `visuals/linux` | the visuals, with WebGPU on Vulkan |

## Run the Ubuntu 24.04 x86-64 build

Download `Bloodify-linux-x86_64` from the Linux workflow on `feat/linux`, unzip it and run these commands inside the extracted folder. Keep `lib/` and `fonts/` beside the executable: the archive includes wgpu-native.

```sh
sha256sum -c Bloodify-*-linux-x86_64.tar.gz.sha256
tar -xzf Bloodify-*-linux-x86_64.tar.gz
./bloodify-linux/bloodify
```

## What it needs

x86-64, Wayland or X11, a Vulkan driver, PipeWire with WirePlumber, and [wgpu-native](https://github.com/gfx-rs/wgpu-native) 29. `zenity` or `kdialog` chooses folders; `wl-clipboard`, `xclip` or `xsel` copies.

Arch:

```
sudo pacman -S --needed clang pkgconf curl pipewire wireplumber libsecret glib2 wayland libxkbcommon libxcb freetype2 harfbuzz fontconfig dbus vulkan-icd-loader zenity wl-clipboard
yay -S wgpu-native
```

Ubuntu 24.04:

```
sudo apt install clang-19 pkg-config libcurl4-openssl-dev libpipewire-0.3-dev libsecret-1-dev libglib2.0-dev libwayland-dev libxkbcommon-dev libxcb1-dev libxcb-randr0-dev libfreetype-dev libharfbuzz-dev libfontconfig-dev libdbus-1-dev mesa-vulkan-drivers zenity wl-clipboard
```

Clang has to be 19 or later, so say `export BLOOD_REAL_CC=clang-19` before you build. There wgpu-native comes from [its releases](https://github.com/gfx-rs/wgpu-native/releases/tag/v29.0.1.1): unpack `wgpu-linux-x86_64-release.zip` into `/usr/local` and run `sudo ldconfig`.

## Build

With Blood 0.0.23:

```
source env-linux.sh
blood pkg fetch
app/bloodify/build-linux.sh    # makes out/bloodify-linux
out/bloodify-linux/bloodify
```

`env-linux.sh` puts a small script before clang: Clang 23 no longer takes a kind of assembly that Blood's window toolkit uses.

For the menu of your desktop, put `bloodify` on your `PATH` and copy `bloodify.desktop` to `~/.local/share/applications` and `bloodify.png` to `~/.local/share/icons/hicolor/512x512/apps`.

## Tests

```
blood test app/bloodify app/wire
blood test librespot soloist sound vorbis    # sound needs ffmpeg
blood test visuals/linux
soloist/fake/test.sh
```

`blood test visuals` also picks the tests for Metal, which can't run here.

## The tray

Where the desktop has a tray (StatusNotifierItem), closing the window puts Bloodify there and the music plays on. A click on the icon brings the window back, its menu has Quit, and Settings turns this off. Without a tray, closing the window ends Bloodify.

## Where it keeps things

- Settings and the library's last state: `$XDG_DATA_HOME/bloodify`, usually `~/.local/share/bloodify`
- Covers and heard songs: `$XDG_CACHE_HOME/bloodify`, usually `~/.cache/bloodify`

## What is missing

- AAC, ALAC and AIFF files don't play, and are left out of the list.
- Media keys show no cover.
- Spotify signs its Soloist for the Mac and Windows only. Here nothing but HTTPS says that the download is theirs.
