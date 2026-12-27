# Timbre Blood

A Spotify player for Linux with its own GPU-drawn interface, written in [Blood](https://github.com/anomalyco/blood). It is Timbre, a player written in Go, made again to see what the language and its UI framework can do.

![The library in the Spotify Dark theme](docs/spotify-dark.webp)

| | |
|---|---|
| ![Home, with recently played music and new releases](docs/home.webp) | ![Lyrics that follow the song](docs/lyrics.webp) |

## What it does

- Plays on this computer through Soloist, Spotify's own player program, or controls your other Spotify devices.
- Shows your home page, playlists, albums, artists, podcasts and liked songs, and searches all of Spotify.
- Shows lyrics that follow the song, its credits and similar songs.
- Has a queue you can reorder by dragging.
- Follows your Omarchy theme, takes its colors from the album art, or uses Spotify Dark, Midnight or Daylight. The panels can be docked or floating.
- Keeps playing from the tray, and answers to media keys and shortcuts. They are listed in Settings.
- Lets you look through Deezer's public catalog before you connect an account.

## Themes

The picture at the top is Spotify Dark. The others are:

| Omarchy, here with Event Horizon | Album Art |
|---|---|
| ![The library in the Omarchy theme](docs/omarchy.webp) | ![The library in the Album Art theme](docs/album-art.webp) |
| **Midnight** | **Daylight** |
| ![The library in the Midnight theme](docs/midnight.webp) | ![The library in the Daylight theme](docs/daylight.webp) |

## What you need

- Linux on x86-64 with Wayland or X11, and a graphics driver with Vulkan.
- Spotify Premium to play music.
- `git`, `curl`, `unzip`, `clang` and `xdg-utils`, and the libraries below.

On Arch:

```sh
sudo pacman -S --needed git curl unzip clang xdg-utils wayland libxkbcommon libxcb harfbuzz fontconfig freetype2 vulkan-icd-loader
```

Other distributions have the same packages under similar names, some with `-dev` or `-devel` at the end. Only Arch has been tried.

## Install

In a copy of this repository:

```sh
scripts/setup      # fetches Blood 0.0.25, its source and wgpu, about 300 MB
scripts/install    # builds the app and adds "Timbre Blood" to your launcher
```

The app goes into `~/.local/share/timbre-blood`, its settings into `~/.config/timbre-blood` and the compiler into `~/.blood`. Closing the window leaves the app in the tray. Quit from the tray's menu or with Ctrl+Q.

To remove it:

```sh
rm -r ~/.local/share/timbre-blood ~/.config/timbre-blood
rm ~/.local/bin/timbre-blood ~/.local/share/applications/timbre-blood.desktop ~/.local/share/icons/hicolor/scalable/apps/timbre-blood.svg
```

## Connect Spotify

1. Choose **Connect Spotify** and sign in in your browser. The sign-in is kept in `~/.config/timbre-blood/tokens.json`, which only you can read.
2. To play on this computer, open Settings, choose **Spotify Dashboard** to get a Soloist API key, enter it and choose **Set Up**.
3. Play something in a Spotify app on the same network, open its list of devices and choose "Timbre Blood". You only do this once.

If Spotify doesn't let your account in, register an app of your own on the [Spotify dashboard](https://developer.spotify.com/dashboard) with the redirect URI `http://127.0.0.1:8888/callback`. Put its client ID in `CLIENT_ID` in `app/spotify.blood` and install again.

Soloist is downloaded to `~/.local/share/timbre-blood/soloist` and renewed before its 90 days run out. If it doesn't start, look in `soloist.log` in that folder.

## Work on it

```sh
scripts/blood check app shots --all-errors
scripts/blood test app
scripts/blood build --dev timbre.main -o bin/timbre-blood && bin/timbre-blood
```

`app` is the app, `shots` draws its screens without a window, and `patches` are the changes `scripts/setup` makes to Blood.

Use `scripts/blood` rather than `blood`: it fetches Blood's packages from the patched copy in `vendor/blood`. `.zed/settings.json` makes Zed do the same; set up another editor to start `scripts/blood lsp`. It also keeps the build cache in `~/.cache/blood` under 4 GB, unless `BLOOD_CACHE_MAX_GB` says otherwise.

After changing a patch, run `scripts/setup update` and commit `package.lock`, which names the patched copy.

To save pictures of the screens, filled with sample music:

```sh
scripts/blood build --dev timbre.shots.main -o bin/shots
bin/shots /tmp/shots              # without an account; add `connected`, `playing`, `album`, `browse`, `drag`, `rows`, `looks`, `small` or `speaker` for others
```

## Not carried over from the Go app

- The keyring: the sign-in is a file only you can read, in `~/.config/timbre-blood`.
- Another Spotify client ID by environment variable or `spotify.json`.
- The desktop's "reduce motion" setting.

## What Blood's UI made us work around

- `on_click` goes first inside a container's block, `on_input` right after it.
- A window holds 256 images; `patches/` makes that 1024, and old covers are let go.
- Images can't be tinted, though the GPU already can; `patches/` adds `View.image_tinted`, so each icon is uploaded once, in white, and changing colors uploads nothing.
- `Style.rotation` only works on Android. `patches/` makes it turn images on Linux, with their corners and shadow, for the covers on the browse tiles.
- `std.url.push_query` leaves out the `&` between fields.
- `Font.letter_spacing` and `Font.line_height` only work on Android; `patches/` adds them to Linux. Images that aren't turned ignore their own corner radius.
- A press goes to the topmost box that can be clicked or dragged, never to one around it, and `on_drag` takes the click from `on_click` on the same box; `drag_or_click` tells the two apart.
- Every message draws the whole window again. That takes about 0.6 ms of processor time and happens about 10 times a second while music plays, so nothing is done about it. No public call wakes the window from another task. So it sleeps until something is due (`State.next_due`), and `app/wake.blood` wakes it when a worker has something to show.
- GPU memory is taken in blocks of 64 and then 128 MB, so covers are kept only for what is near the screen (`State.ask_covers`), at 320 pixels unless they are shown large.
- A package that is fetched can only include headers of its own or the system's, so `scripts/setup` copies wgpu's into `ui`.
- There is no D-Bus package, tray or media key support, so `app/bus.blood` speaks D-Bus itself and `app/desktop.blood` builds the rest on it.
- Colour emoji are left out of text on Linux, showing as empty boxes; `patches/` draws them from the system's emoji font.
- The window shows an arrow unless told otherwise, so `cursor_at` in `app/view.blood` picks the cursor.
- `inherit_hover` follows the nearest thing that can be clicked, so what is inside a button that appears on hover has no hover style of its own.
