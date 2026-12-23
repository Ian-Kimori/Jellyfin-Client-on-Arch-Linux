# Jellyfin-Client-on-Arch-Linux

## Part 1: Install

**1. Update the system**
```bash
sudo pacman -Syu
```
Reboot if the kernel was updated.

**2. Install build tools**
```bash
sudo pacman -S --needed base-devel git
```

**3. Install yay (skip if `yay --version` already works)**
```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd .. && rm -rf yay
```

**4. Search for the package**
```bash
yay -Ss jellyfin | grep -i -E "desktop|media-player"
```
Your results showed `aur/jellyfin-desktop` (2.0.0-5) is the current official client. `aur/jellyfin-media-player` is marked "Legacy", so use `jellyfin-desktop`.

**5. Install the client**
```bash
yay -S jellyfin-desktop
```
Press Enter at each prompt to accept the defaults. The build can take a while.

**6. Install playback dependencies**
```bash
sudo pacman -S mpv libva-utils
```

**7. Install your GPU driver (pick one)**
```bash
# Intel
sudo pacman -S intel-media-driver vulkan-intel
# AMD
sudo pacman -S libva-mesa-driver mesa-vdpau
# NVIDIA
sudo pacman -S nvidia-utils libva-nvidia-driver
```

**8. Verify hardware acceleration**
```bash
vainfo
```
It should list profiles such as `VAProfileH264Main` and `VAProfileHEVCMain`.

**9. Check audio is running**
```bash
pactl info | grep "Server Name"
```

**10. Confirm the launch command**
```bash
pacman -Ql jellyfin-desktop | grep /usr/bin/
```
Output on your system: `/usr/bin/jellyfin-desktop`.

**11. Launch it**
```bash
jellyfin-desktop
```
To run it without tying up the terminal: `jellyfin-desktop &`. You can also open it from the application menu.

**12. Connect to your server**

If the server runs on the same machine, enter:
```
http://localhost:8096
```
Use `localhost` instead of the LAN IP, because it keeps working when your IP changes. For a server on another machine, use `http://<server-ip>:8096`.

## Part 2: Troubleshooting (the issue we solved)

**Symptom:** the window opens small, sits on the Jellyfin splash screen, and never shows the connect screen. Relaunching does nothing, and the terminal prints:
```
LIRC Socket Error :  QLocalSocket::ServerNotFoundError
vo/libmpv: No render context set.
cplayer: Error opening/initializing the VO window.
```
The LIRC line is harmless (it only looks for an infrared remote). Two separate problems were involved.

**Problem 1: stale client process swallowing new launches**

Later launches exited immediately with exit code 0 and no output, because a stuck `jellyfin-desktop` instance from the first launch was still running.

1. Check what's running:
```bash
pgrep -a jellyfin
```
You'll see two kinds of process: `/usr/bin/jellyfin` (the **server**, leave it alone) and `/usr/bin/jellyfin-desktop` (the client).

2. Kill only the client:
```bash
pkill -f jellyfin-desktop
sleep 2
pgrep -a jellyfin
```
Only the server line should remain. If the client survives, use `pkill -9 -f jellyfin-desktop`.

3. **Never run `pkill -f jellyfin`.** It matches the server too and stops it.

**Problem 2: stale saved server address**

The debug log showed the client auto-connecting to a saved address, `http://192.168.100.25:8096`, and failing with `Host unreachable`. The splash screen then hung while waiting on it.

1. Relaunch with debug logging to see what it's doing:
```bash
jellyfin-desktop --windowed --log-level debug
```
2. Look for lines like `Auto-connect: savedServer = http://...` followed by `Host unreachable`.
3. Check your current IP and whether the server answers:
```bash
ip -4 addr | grep inet
curl -I http://localhost:8096
curl -I --max-time 5 http://192.168.100.25:8096
```
If `localhost` answers (a `302` redirect to `web/` is normal) and the saved IP times out, the saved address is stale.
4. Wait about 30 seconds. After the timeouts, the client falls back to the **Server Address** screen.
5. Enter `http://localhost:8096` and click **CONNECT**.

If it never falls back, clear the saved state:
```bash
pkill -f jellyfin-desktop
ls ~/.config ~/.local/share | grep -i jellyfin
mv ~/.local/share/jellyfin-desktop ~/.local/share/jellyfin-desktop.bak
mv ~/.config/jellyfin-desktop ~/.config/jellyfin-desktop.bak
jellyfin-desktop --windowed
```
Use the folder names the `ls` actually lists, and skip any `mv` for a folder that doesn't exist. Don't touch `/var/lib/jellyfin` or any server data folder. To test without touching your real config:
```bash
jellyfin-desktop --config-dir /tmp/jf-test --windowed
```

## Part 3: Diagnostic steps (if you hit the render error again)

These ruled out graphics problems on your system.

**Check OpenGL works**
```bash
sudo pacman -S --needed mesa mesa-utils
glxinfo -B | grep -i -E "renderer|version|direct rendering"
```
Yours showed `direct rendering: Yes` on Mesa Intel UHD Graphics 620 with Mesa 26.3.1, so the GPU was fine. A renderer of `llvmpipe` or `software` would mean acceleration isn't working.

**Check your session type**
```bash
echo $XDG_SESSION_TYPE
```
Yours was `wayland`.

**Try the platform backends**
```bash
jellyfin-desktop --platform xcb --windowed --log-level debug
jellyfin-desktop --platform wayland --windowed --log-level debug
```
`--platform` is equivalent to `QT_QPA_PLATFORM`.

**Disable GPU acceleration for the web view**
```bash
jellyfin-desktop --platform xcb --disable-gpu --windowed --log-level debug
```
If this loads, the web view's GPU path is the problem.

**Rule out a conflicting mpv config**
```bash
mv ~/.config/mpv ~/.config/mpv.bak
```
Skip it if the folder doesn't exist.

**Check for missing libraries**
```bash
ldd /usr/bin/jellyfin-desktop | grep "not found"
```
Any output means a library mismatch. Fix it with `yay -S jellyfin-desktop --rebuild`.

**Useful flags** (from `jellyfin-desktop --help`): `--windowed`, `--fullscreen`, `--disable-gpu`, `--platform <platform>`, `--config-dir <path>`, `--log-level <debug|info|warn|error|fatal>`, `--scale-factor <n>`.

## Part 4: Other common fixes

| Problem | Fix |
|---|---|
| Black screen or crash | `jellyfin-desktop --platform xcb --windowed` |
| Build fails | `yay -S jellyfin-desktop --rebuild`, then read the error; `sudo pacman -S --needed base-devel` fixes most |
| Stuttering video | Enable hardware decoding in the client's playback settings, or use direct play |
| No audio | `systemctl --user restart pipewire pipewire-pulse wireplumber` |
| Won't start after a system update | `yay -S jellyfin-desktop --rebuild` |
| Stuck window, relaunch does nothing | `pkill -f jellyfin-desktop`, then relaunch |
| Can't reach a remote server | `sudo ss -tlnp \| grep 8096` and `sudo systemctl status jellyfin` on the server, then open the port (`sudo ufw allow 8096/tcp` or the firewalld equivalent) |
| Server not responding locally | `curl -I http://localhost:8096` and `systemctl status jellyfin` |

## Part 5: Maintenance

**Update**
```bash
yay -Syu
```

**Uninstall**
```bash
yay -Rns jellyfin-desktop
```

## Fallback: Flatpak (no build)

```bash
sudo pacman -S flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak search jellyfin
flatpak install flathub org.jellyfin.JellyfinDesktop
flatpak run org.jellyfin.JellyfinDesktop
```
Use the app ID that `flatpak search` lists if it differs. To give Flatpak access to media on another drive:
```bash
flatpak override --user --filesystem=/path/to/media org.jellyfin.JellyfinDesktop
```

## No-install option

Open `http://localhost:8096` (or `http://<server-ip>:8096`) in a browser. It's the same web UI the desktop client wraps.
