# libinput-gestures Scripts

[![CI](https://github.com/kleinpanic/libinput-gestures-scripts/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/libinput-gestures-scripts/actions/workflows/ci.yml)

Small Bash scripts meant to be bound to touchpad gestures with [`libinput-gestures`](https://github.com/bulletmark/libinput-gestures) on an X11 desktop: open/close the [`skippy-xd`](https://github.com/felixfung/skippy-xd) window overview, and step through dwm tags.

## 📂 Files

```
├── skippy-xd-scripts/
│   ├── skippy-manager.sh   # start | stop skippy-xd (combines the two below)
│   ├── start-skippy.sh     # start skippy-xd if it isn't running
│   └── close-skippy.sh     # kill skippy-xd and refocus the previous window
└── switch_tags/
    └── switch_tag.sh       # next | prev dwm tag (1–9, wraps around)
```

## ✨ What each script does

### `skippy-xd-scripts/skippy-manager.sh {start|stop}`

- `start`: if no `skippy-xd` process is running, launches `skippy-xd` in the background (output discarded).
- `stop`: if `skippy-xd` is running, records the focused window (`xdotool getwindowfocus`), kills `skippy-xd` (`pkill -x`), waits until it has exited, then re-activates that window (`xdotool windowactivate`).
- Any other argument (or none) prints usage and exits 1.

### `skippy-xd-scripts/start-skippy.sh`

Same as `skippy-manager.sh start`, but leaves `skippy-xd`'s output attached.

### `skippy-xd-scripts/close-skippy.sh`

Same as `skippy-manager.sh stop`.

### `switch_tags/switch_tag.sh {next|prev}`

For **dwm with the IPC patch**. Reads the first monitor's current tag bitmask with `dwm-msg get_monitors | jq -r '.[0].tagset.current'`, converts it to a tag number (1–9), then presses `Super+<n>` with `xdotool` to move to the next or previous tag, wrapping 9→1 and 1→9. It assumes your dwm `MODKEY` is Super and `Super+1`…`Super+9` view tags 1–9 (dwm's default `TAGKEYS`). It exits with an error if more than one tag is selected, since the bitmask then isn't a single tag.

## 📋 Requirements

- An X11 session
- `libinput-gestures`: not packaged in Ubuntu, install it from upstream (see its README). Add yourself to the `input` group with `sudo gpasswd -a "$USER" input`, then log out and back in.
- `libinput-tools` (used by `libinput-gestures`), `xdotool`, and `procps` (`pgrep`/`pkill`)
- For the skippy scripts: `skippy-xd` (not in Ubuntu's repos; build it from upstream)
- For `switch_tag.sh`: dwm patched with IPC (provides `dwm-msg`), and `jq`

On Debian/Ubuntu the packaged parts are:

```bash
sudo apt install libinput-tools xdotool jq procps
```

## ⚙️ Configuration

Clone the repo somewhere stable and point `~/.config/libinput-gestures.conf` at the scripts by absolute path. Example (pick whatever gestures you like):

```ini
# 3-finger swipe up/down: open/close the skippy-xd overview
gesture swipe up    3 /path/to/libinput-gestures-scripts/skippy-xd-scripts/skippy-manager.sh start
gesture swipe down  3 /path/to/libinput-gestures-scripts/skippy-xd-scripts/skippy-manager.sh stop

# 3-finger swipe left/right: previous/next dwm tag
gesture swipe right 3 /path/to/libinput-gestures-scripts/switch_tags/switch_tag.sh prev
gesture swipe left  3 /path/to/libinput-gestures-scripts/switch_tags/switch_tag.sh next
```

Then:

```bash
libinput-gestures-setup autostart start   # first time
libinput-gestures-setup restart           # after editing the config
```

Run `libinput-gestures -d` to see which gestures are detected and which command each would run.

## 🧪 Checks

CI runs `bash -n` and `shellcheck` on every `*.sh`. Locally:

```bash
find . -name '*.sh' -not -path './.git/*' -exec bash -n {} \;
find . -name '*.sh' -not -path './.git/*' -exec shellcheck {} +
```

## 📜 License

GPL-3.0. See [`LICENSE`](LICENSE).
