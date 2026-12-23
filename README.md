# Timbre Blood

[Timbre](../../webville/timbre)'s Spotify player rewritten in [Blood](https://github.com/anomalyco/blood) 0.0.19, to see what the language and its UI framework can do. The Go app is the one to use every day.

```sh
scripts/setup      # fetches the compiler, its source and wgpu
scripts/install    # builds, then installs "Timbre Blood" in ~/.local
scripts/blood test app
```

Closing the window leaves it in the tray, still playing. Quit from the tray's menu or with Ctrl+Q.

Before you connect Spotify, the home page, search, artists, albums and playlists come from Deezer's public catalog, which can be looked through but not played. Everything of yours says to connect. Once connected it plays on this computer or controls another device, which takes Premium. The sign-in is kept in `~/.config/timbre-blood/tokens.json`, apart from the Go app's.

To play on this computer, open Settings and enter a Soloist API key. Timbre Blood downloads its own copy of Soloist, Spotify's player program, to `~/.local/share/timbre-blood/soloist` and renews it before its 90 days run out. Then choose "Timbre Blood" once in a Spotify app's device list. If it doesn't start, look in `soloist.log` in that folder.

## Looking at screens without a window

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
- Images can't be drawn at an angle, so the covers on the browse tiles are tilted as they are decoded (`Pixels.sleeve` in `app/art.blood`).
- `std.url.push_query` leaves out the `&` between fields.
- Text has no letter spacing or line height, and images ignore their own corner radius.
- A press goes to the topmost box that can be clicked or dragged, never to one around it, and `on_drag` takes the click from `on_click` on the same box; `drag_or_click` tells the two apart.
- Every message draws the whole window again, and no public call wakes the window from another task. So it sleeps until something is due (`State.next_due`), and `app/wake.blood` wakes it when a worker has something to show.
- GPU memory is taken in blocks of 64 and then 128 MB, so covers are kept only for what is near the screen (`State.ask_covers`), at 320 pixels unless they are shown large.
- The language server loads every package in `workspace.blood`, so only those the app needs are listed. Add a Blood package there before using it.
- There is no D-Bus package, tray or media key support, so `app/bus.blood` speaks D-Bus itself and `app/desktop.blood` builds the rest on it.
- The HTTP client refuses a reply whose `Connection` header names `Transfer-Encoding`, as Deezer's do; `patches/` lets it through.
- Colour emoji are left out of text on Linux, showing as empty boxes; `patches/` draws them from the system's emoji font.
- The Linux window never sets the mouse cursor, so the last app's stays, and keeps things highlighted after the mouse leaves; `patches/` fixes both on Wayland, and `cursor_at` in `app/view.blood` picks the cursor.
- `inherit_hover` follows the nearest thing that can be clicked, so what is inside a button that appears on hover has no hover style of its own.
- `patches/` adds right and middle clicks, which the Linux window did not pass on, and keeps a window's title when it is hidden and shown again.
