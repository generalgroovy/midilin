# MIDILIN

Use Traktor Kontrol F1 and X1 MK1 controls for Linux/Sway media, audio, display and window actions. A Tk console shows mappings, input activity and diagnostics. [MIDIWIN](https://github.com/generalgroovy/midiwin) is the Windows companion.

[Project overview](https://generalgroovy.web.app/apps/midilin-midiwin/) · [Python implementation](traktor_controller/) · [Tests](tests/)

![Controller layout](assets/layout-overview.svg)

## Install on Garuda/Arch with Sway

The installer uses `pacman`, installs desktop/hardware tools and udev rules, and enables a systemd user service. It is not a distribution-independent installer.

```sh
git clone https://github.com/generalgroovy/midilin.git
cd midilin
bash ./install.sh
systemctl --user import-environment WAYLAND_DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP XDG_RUNTIME_DIR
midilin-gui
```

Existing `config.json` is kept. For an update, use `git pull --ff-only`, then run the installer again. `bash ./install.sh --reset-config` deliberately replaces the profile with defaults after making a timestamped backup; it is not needed for an ordinary update.

Installation refreshes the shipped `defaults/` files even when `config.json` is kept. Before updating, back up the whole configuration directory if you edited those included mappings. Keep custom includes outside `defaults/` to avoid overwriting them on future installs.

After reviewing mappings, reconnect the controllers if newly installed rules require it, then start active control with:

```sh
systemctl --user restart traktor-system-controller.service
```

## Architecture and design

A physical control passes through three stages before it can change the Linux desktop. The same F1 knob can serve different purposes across profiles without changing how its HID report is decoded.

| Stage | Responsibility |
| --- | --- |
| [Hardware](traktor_controller/hardware.py) | `ControllerRuntime` manages device workers. The F1 HID reader and X1 USB or evdev readers translate device-specific input into a common `ControlEvent`. |
| [Routing](traktor_controller/router.py) | `EventRouter.emit()` normalizes the event, tracks held controls and looks up mappings by device, control and event kind. The active profile and layer conditions determine which actions run. |
| [Dispatch](traktor_controller/unified_actions.py) | The desktop dispatcher extends the [base actions](traktor_controller/actions.py) with display and Sway operations. This is the boundary between a mapping and an operating-system command. |

**Two different rates of input.** A moving fader can send many absolute values. The router limits mapped absolute events to one dispatch per key every 40 ms to reduce command traffic. Button presses and releases bypass that throttle so a modifier can still change layers promptly.

**Check a mapping in isolation.** The [inspector](traktor_controller/mapping_inspector.py) uses [mapping rules](traktor_controller/mapping_rules.py) to rehearse an event. [Rehearsal tests](tests/test_mapping_rehearsal.py) exercise the mapping logic independently of a connected controller.

## Check and find controls

The console opens on **Mappings**, ready to explore without hardware. The setup strip shows the profile name, enabled mapping count and last device check. Use the tabs to switch tools; the strip contains only the next setup action. Its next-action button guides **Check saved profile → Detect devices → Monitor input**, with failures kept retryable. The full profile path is in **Display settings**.

Search by device, control, action, layer or state; filter Enabled/Disabled. **Clear filters** resets both the search and state filter and returns focus to search. No matches explains how to recover. Search does not edit the profile.

**Monitor & runtime** separates inspection (mapped actions off) from controls that apply mappings to your desktop. Its persistent process line stays separate from one-off diagnostic feedback. “Device check complete” means the command finished: review its list, then monitor actual input. It does not mean a controller was found or tested. Background state is not assumed at startup.

Select a row and choose **Inspect / try event** (or press Enter). The inspector shows readable field labels (**Show JSON** exposes exact configuration syntax), the complete mapping, referenced script/model definition where present, and an offline routing rehearsal. Choose an event and enter held controls such as `f1.shift`; **Try event** explains which mappings are eligible and why others are blocked. Multiple eligible mappings are shown in configuration order. Search also finds numeric parameters and profile fields; the table scrolls in both directions.

The inspector uses a snapshot of the loaded profile. Reopen it after reloading to inspect new configuration. It never opens controllers or runs mapped commands; it does not simulate action values, throttling, timing or hardware response. Linux aliases and the chosen profile are respected. Linux release mappings see a held control before it is released.

**Monitor & runtime → Inspect last input** opens that same offline inspector for the last control received by this console process. The summary shows its device, control, event and value; the inspector selects the corresponding mapping and lists all routing candidates, including disabled mappings and layer requirements. Unmapped controls are explained too. Held modifiers are not captured: enter them in the rehearsal before interpreting eligibility. This does not replay the event or apply desktop actions. Stopped input stays labeled Last received; starting another console process clears it until fresh input arrives.

One-off diagnostics report their exit code, time out after 20 seconds, and put details in Monitor & runtime. Monitor startup service checks time out after 5 seconds. The log retains the latest 2,000 lines; restarting monitoring discards late output from the old child.

## Use the console

1. **Mappings** shows actions and modifier layers. **Validate** checks the selected configuration.
2. **Monitor & runtime → Detect devices** shows available controllers. **Read-only monitor** temporarily stops an active service and displays input without applying mapped actions.
3. **Stop monitor**, or closing the console, resumes the service only if it was active when monitoring began. **Stop service** is the explicit control for leaving the background service stopped.
4. **Display settings** configures brightness and color-temperature backends. The test sliders apply live changes. Save changes to the profile, then restart the service to reload them.

Use a custom profile with `midilin-gui --config /path/to/config.json`. GUI diagnostics, monitoring and display commands use that resolved path. The **service controls still manage the installed default service**, whose profile is configured by its unit file; opening a custom GUI profile does not change the service definition.

## Inspect and preview

```sh
traktor-system-controller --validate-config
traktor-system-controller --show-layout
traktor-system-controller --list-devices
traktor-system-controller --diagnose-display
traktor-system-controller --dry-run --set-brightness 50
traktor-system-controller --dry-run --set-temperature 4500
```

Display dry runs print planned commands without launching display tools and do not need a Wayland session. Remove `--dry-run` to apply a value. Active color-temperature changes require `WAYLAND_DISPLAY` and compositor gamma-control support.

For terminal input monitoring:

```sh
systemctl --user stop traktor-system-controller.service
traktor-system-controller --monitor --dry-run
```

Stop with Ctrl+C; restart the service explicitly when finished. Unlike the GUI workflow, this terminal sequence does not automatically restore it.

## Configuration and recovery

Unsaved display changes are marked in the settings tab. Reload and close offer **Save / Discard / Cancel**; Cancel keeps both the draft and the current monitor. An invalid or failed save keeps the console open. Saving replaces a fully written profile atomically and preserves configuration fields outside the editor.


The installed profile is `~/.config/traktor-system-controller/config.json`. Included mappings and other files live alongside it under `defaults/`, `hooks/` and `scripts/`. Back up the whole configuration directory if you customize included files. Model-control state may also be written to the configured state-file path.

Restore a selected backup while the service is stopped, validate it, then restart. Invalid/missing configuration and recursive includes are rejected. The console's **Reload** also refreshes editable display fields. A failed reload keeps the current view. **Save configuration** rejects brightness minimums outside 0–100% and temperature ranges that do not increase within 1000–25000 K, leaving the saved profile unchanged. Defaults for a checkout are in `config.default.json`; a hardware-free config check is:

```sh
python traktor-controller.py --config config.default.json --validate-config
```

## Display backends and controls

| Control/backend | Behavior |
| --- | --- |
| F1 Knob 4 | Absolute screen brightness |
| `backlight` | Uses `brightnessctl --class=backlight` |
| `ddc` | Uses `ddcutil setvcp 10` for DDC/CI displays |
| Brightness `auto` | Attempts available backends and reports failures |
| F1 Fader 3 | Color temperature; default maximum resets to neutral |
| Color `auto` | Tries Wlsunset, then Gammastep |
| F1 Reverse | Closes the focused Sway window |
| X1 Browse / Loop encoders | Move / resize the focused window |

Color-temperature ownership can stop the user's existing Wlsunset/Gammastep processes before applying a new value. Inspect `display_controls` if another application already manages display color. Read the journal for backend errors:

```sh
journalctl --user -u traktor-system-controller.service -n 150 --no-pager
```

## Development and limits

Python and Tk are supplied by the target distribution. Hardware access and desktop actions additionally require the packages installed by `install.sh`.

```sh
python -m unittest discover -s tests -v
python -m py_compile traktor-controller.py traktor-system-controller.py traktor_controller/*.py
bash -n install.sh helpers/system-actions examples/model-controls-updated
```

CI checks configuration, Python, tests, shell and SVG assets. Mocked tests establish routing and preview behavior; they do not establish Linux/Sway integration, physical controller input or display response on this Windows development host. [Source](traktor_controller/) · [Tests](tests/)

MIT license.
