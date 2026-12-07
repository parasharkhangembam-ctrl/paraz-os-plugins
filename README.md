# Paraz plugins for Hyprland

From **Paraz OS** by Parashar Khangembam - moonlight on Loktak.

| Plugin | What it does |
|---|---|
| **Genie** | macOS-style Genie: windows pour out of and back into their Dock icon (open, close, minimise, restore) |
| **Paraz Desks** | iPadOS Stage Manager desktops: push the pointer to the left edge for the desktop strip; every switch is a Swoop with moonlight ripples |
| **Paraz Buttons** | The Lunar pill on every window: - minimise (Genie), [] maximise, x close |

**Built for Hyprland 0.56.2 on Fedora 44 only.** Hyprland plugins load only on the exact
version they were built for; each Hyprland update needs a new release.

## Install
    tar xzf paraz-plugins-*.tar.gz
    bash paraz-plugins-*/install.sh

Remove: `bash install.sh --remove`. If a plugin ever crashes Hyprland, it is skipped at the
next login for 15 minutes.

## Commands
    hyprctl genie status          hyprctl genie duration 0.4
    hyprctl parazdesks status     hyprctl parazdesks swoop on|off   hyprctl parazdesks ripple on|off
    hyprctl parazbuttons status   hyprctl parazbuttons skip <class>

License: free to use, all rights reserved (see LICENSE.txt).

## Stage Manager

Each stage is one desktop with its own set of apps. Move the pointer to the left edge to bring up the strip, then click a card to switch. Ctrl + number creates a desktop or jumps to it.

▶ [Watch the demo](https://github.com/parasharkhangembam-ctrl/paraz-os-plugins/releases/download/plugins-2026.11.15-1008-h0.56.2/paraz-stage-manager.mp4)
