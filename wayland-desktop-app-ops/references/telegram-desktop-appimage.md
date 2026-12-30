# Telegram Desktop — sudoless AppImage install + launch (verified 2026-10-24)

Official AppImage, no root, self-updating (ships an Updater binary alongside).

```bash
# 1. Fetch + extract
mkdir -p ~/Applications
curl -sL -o "$TMPDIR/telegram.tar.xz" https://telegram.org/dl/desktop/linux
tar -xJf "$TMPDIR/telegram.tar.xz" -C "$TMPDIR"
mv "$TMPDIR/Telegram" ~/Applications/Telegram

# 2. CLI + app-menu wiring
ln -sf ~/Applications/Telegram/Telegram ~/.local/bin/telegram
cat > ~/.local/share/applications/telegram.desktop <<'EOF'
[Desktop Entry]
Name=Telegram
Exec=$HOME/Applications/Telegram/Telegram %U
Icon=telegram-desktop
Type=Application
Terminal=false
Categories=Network;InstantMessaging;
StartupWMClass=telegram-desktop
EOF

# 3. Launch INTO the Wayland session (terminal background=true, env inline)
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export WAYLAND_DISPLAY=wayland-1
export HYPRLAND_INSTANCE_SIGNATURE=$(ls $XDG_RUNTIME_DIR/hypr | grep -m1 -v '\.sock')
exec ~/Applications/Telegram/Telegram

# 4. Confirm window mapped
hyprctl clients | grep -i -A3 telegram   # want: mapped: 1
```

Notes:
- Without the exported env the Qt app dies with `Failed to create wl_display` — session-env problem, not an app problem.
- Login handoff: user enters phone number; code arrives in their existing Telegram session first, SMS is fallback; cloud password if 2FA is on. Never drive credentials.
- Package-managed alternative the user can run: `sudo pacman -S telegram-desktop` (repo `extra`); login/data carry over from `~/.local/share/TelegramDesktop` untouched. Say the word before removing the AppImage.
