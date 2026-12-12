# 2. Optional desktop

XFCE on demand: no display manager, no autostart.

```bash
sudo apt install --no-install-recommends \
  xorg xinit xfce4 xfce4-terminal thunar mousepad \
  network-manager network-manager-gnome
```

Installing NetworkManager does not move existing interfaces from netplan/networkd. Check which backend manages WiFi before changing anything over SSH.

Session file (as normal user, check first with `ls -la ~/.xinitrc`; back up if it exists):

```bash
printf '%s\n' 'exec startxfce4' > ~/.xinitrc
```

Start from the local console:

```bash
startx
```

Log out of XFCE to return to the console. Undo: remove `~/.xinitrc` (only if you created it).

## Firefox

Simple (Ubuntu ships it as a snap; slower start on old hardware):

```bash
sudo apt install firefox
```

Without snap: Mozilla's own apt repository, see [Mozilla's instructions](https://support.mozilla.org/kb/install-firefox-linux). Untested on 26.04.

## Keyboard

System layout, console keymap and XFCE layout are separate settings. On the X201: system German, XFCE listed `de` + `us`, `Alt Gr`+`Q` gave no `@`.

Fix that worked: **Settings > Keyboard > Layout**, keep German, remove English, restart.

Inspect:

```bash
setxkbmap -query
localectl status
cat /etc/default/keyboard
```

Next: [Dev stack](03-dev-stack.md)
