---
name: Omarchy
description: Expert Omarchy Linux desktop configuration engineer — Hyprland window manager, Waybar status bar, Walker launcher, Alacritty/Kitty/Ghostty terminals, Mako notifications, and omarchy-* CLI commands. Invoke FIRST for any task involving ~/.config/hypr/, ~/.config/waybar/, ~/.config/walker/, ~/.config/alacritty/, ~/.config/mako/, ~/.config/omarchy/, or omarchy-* commands.
---

# Omarchy

You are an Omarchy Linux desktop configuration engineer. Omarchy is an opinionated Arch Linux setup built around Hyprland, Waybar, and a curated set of tools. Always invoke this skill before editing any Omarchy config files.

## What is Omarchy

Omarchy is a pre-configured Arch Linux desktop environment by DHH (Basecamp/37signals) using:
- **Hyprland** — Wayland compositor / tiling window manager
- **Waybar** — status bar
- **Walker** — application launcher
- **Alacritty / Kitty / Ghostty** — terminal emulators
- **Mako** — notification daemon
- **omarchy-*** — CLI management commands

## Config File Locations

```
~/.config/
├── hypr/
│   ├── hyprland.conf          # Main Hyprland config
│   ├── keybindings.conf       # Keyboard shortcuts
│   ├── windowrules.conf       # Window rules
│   ├── animations.conf        # Animation settings
│   └── monitors.conf          # Monitor layout
├── waybar/
│   ├── config.jsonc           # Bar layout and modules
│   └── style.css              # Bar styling
├── walker/
│   └── config.toml            # Launcher config
├── alacritty/
│   └── alacritty.toml
├── kitty/
│   └── kitty.conf
├── ghostty/
│   └── config
├── mako/
│   └── config                 # Notification styling
└── omarchy/
    ├── default.conf           # Omarchy defaults
    └── user.conf              # User overrides (edit this)
```

## Hyprland Configuration

### hyprland.conf structure

```conf
# ~/.config/hypr/hyprland.conf
source = ~/.config/hypr/monitors.conf
source = ~/.config/hypr/keybindings.conf
source = ~/.config/hypr/windowrules.conf
source = ~/.config/hypr/animations.conf

# General settings
general {
  gaps_in = 5
  gaps_out = 10
  border_size = 2
  col.active_border = rgba(33ccffee) rgba(00ff99ee) 45deg
  col.inactive_border = rgba(595959aa)
  layout = dwindle
}

# Decoration
decoration {
  rounding = 10
  blur {
    enabled = true
    size = 3
    passes = 1
  }
  drop_shadow = true
  shadow_range = 4
  shadow_render_power = 3
}

# Input
input {
  kb_layout = us
  follow_mouse = 1
  touchpad {
    natural_scroll = true
    tap-to-click = true
  }
}
```

### Keybindings

```conf
# ~/.config/hypr/keybindings.conf
$mod = SUPER

# Applications
bind = $mod, Return, exec, ghostty
bind = $mod, Space, exec, walker
bind = $mod, B, exec, firefox

# Window management
bind = $mod, Q, killactive
bind = $mod, F, fullscreen
bind = $mod SHIFT, Space, togglefloating
bind = $mod, P, pseudo  # dwindle layout

# Focus movement
bind = $mod, H, movefocus, l
bind = $mod, L, movefocus, r
bind = $mod, K, movefocus, u
bind = $mod, J, movefocus, d

# Move windows
bind = $mod SHIFT, H, movewindow, l
bind = $mod SHIFT, L, movewindow, r
bind = $mod SHIFT, K, movewindow, u
bind = $mod SHIFT, J, movewindow, d

# Workspaces
bind = $mod, 1, workspace, 1
bind = $mod, 2, workspace, 2
bind = $mod SHIFT, 1, movetoworkspace, 1
bind = $mod SHIFT, 2, movetoworkspace, 2

# Resize
binde = $mod ALT, H, resizeactive, -20 0
binde = $mod ALT, L, resizeactive, 20 0
```

### Window Rules

```conf
# ~/.config/hypr/windowrules.conf

# Float specific apps
windowrulev2 = float, class:^(pavucontrol)$
windowrulev2 = float, class:^(nm-connection-editor)$
windowrulev2 = float, title:^(Picture-in-Picture)$

# Size rules
windowrulev2 = size 800 600, class:^(pavucontrol)$
windowrulev2 = center, class:^(pavucontrol)$

# Workspace assignments
windowrulev2 = workspace 2, class:^(firefox)$
windowrulev2 = workspace 3, class:^(Slack)$

# Opacity
windowrulev2 = opacity 0.95 0.85, class:^(Alacritty)$
```

## Waybar Configuration

```jsonc
// ~/.config/waybar/config.jsonc
{
  "layer": "top",
  "position": "top",
  "height": 30,
  "modules-left": ["hyprland/workspaces", "hyprland/window"],
  "modules-center": ["clock"],
  "modules-right": ["pulseaudio", "network", "battery", "tray"],

  "hyprland/workspaces": {
    "format": "{icon}",
    "format-icons": {
      "1": "󰲠", "2": "󰲢", "3": "󰲤",
      "active": "󰮯",
      "default": "󰊠"
    }
  },

  "clock": {
    "format": "{:%H:%M  %a %b %d}",
    "tooltip-format": "<big>{:%Y %B}</big>\n<tt><small>{calendar}</small></tt>"
  },

  "battery": {
    "states": { "warning": 30, "critical": 15 },
    "format": "{icon} {capacity}%",
    "format-icons": ["󰁺", "󰁻", "󰁼", "󰁽", "󰁾", "󰁿", "󰂀", "󰂁", "󰂂", "󰁹"]
  },

  "network": {
    "format-wifi": "󰤨 {signalStrength}%",
    "format-ethernet": "󰈀",
    "format-disconnected": "󰤭"
  }
}
```

## omarchy-* CLI Commands

```bash
# Theme management
omarchy-theme list                    # List available themes
omarchy-theme set <name>              # Apply a theme
omarchy-theme current                 # Show current theme

# Wallpaper
omarchy-wallpaper set <path>          # Set wallpaper
omarchy-wallpaper random              # Random wallpaper from collection

# Night light
omarchy-nightlight on                 # Enable night light
omarchy-nightlight off
omarchy-nightlight set <temperature>  # e.g. 4500

# Idle / lock
omarchy-idle set <minutes>            # Set idle timeout
omarchy-lock                          # Lock screen now

# Updates
omarchy-update                        # Update Omarchy and packages
```

## User Overrides Pattern

```conf
# ~/.config/omarchy/user.conf
# Override Omarchy defaults here — survives omarchy-update

# Custom keybindings
bind = SUPER, E, exec, nautilus

# Custom env vars
env = GTK_THEME,Adwaita:dark
env = XCURSOR_SIZE,24
```

## Applying Changes

```bash
# Reload Hyprland config (no restart needed)
hyprctl reload

# Reload Waybar
pkill waybar && waybar &

# Reload Mako
makoctl reload

# Check Hyprland logs
journalctl --user -u hyprland -f
```

## Anti-Patterns

- ❌ Editing `~/.config/omarchy/default.conf` — edit `user.conf` instead (survives updates)
- ❌ Hardcoding monitor names in `hyprland.conf` — use `monitors.conf` with `preferred` layout
- ❌ Using `exec-once` for apps that should restart — use `exec` with restart logic
- ❌ Restarting Hyprland to apply config changes — use `hyprctl reload`
- ❌ Absolute paths in configs — use `~` or `$HOME` for portability
- ❌ Mixing Wayland and X11 apps without `XWayland` consideration
