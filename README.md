# Jellyfin-Client-on-Arch-Linux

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

To check just the one package:
```bash
yay -Ss jellyfin-desktop
```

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
sudo pacman -S intel-media-driver
# AMD
sudo pacman -S libva-mesa-driver mesa-vdpau
# NVIDIA
sudo pacman -S nvidia-utils libva-nvidia-driver
```

**8. Verify hardware acceleration**
```bash
vainfo
```
It should list profiles such as `VAProfileH264Main` and `VAProfileHEVCMain`. An error means the driver from step 7 is missing or wrong.

**9. Check audio is running**
```bash
pactl info | grep "Server Name"
```
It should show PipeWire or PulseAudio.

**10. Confirm the launch command**
```bash
pacman -Ql jellyfin-desktop | grep /usr/bin/
```
Your output showed the binary is `/usr/bin/jellyfin-desktop`, so the command is `jellyfin-desktop`.

**11. Launch it**
```bash
jellyfin-desktop
```
To run it without tying up the terminal:
```bash
jellyfin-desktop &
```
You can also open it from your application menu.

If you get a black screen or a crash, force the X11 backend:
```bash
QT_QPA_PLATFORM=xcb jellyfin-desktop
```

**12. Connect to your server**

Enter `http://<server-ip>:8096`, or `http://localhost:8096` if the server runs on this machine. Then sign in.

**13. If the server is on another machine and the connection fails**

Run these on the server:
```bash
sudo ss -tlnp | grep 8096
sudo systemctl status jellyfin
```
If a firewall is active:
```bash
# ufw
sudo ufw allow 8096/tcp
# firewalld
sudo firewall-cmd --permanent --add-port=8096/tcp && sudo firewall-cmd --reload
```

**14. Update later**
```bash
yay -Syu
```

**15. Uninstall**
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

Open `http://<server-ip>:8096` in a browser. It's the same web UI the desktop app wraps.

## Troubleshooting

| Problem | Fix |
|---|---|
| Black screen or crash on Wayland | `QT_QPA_PLATFORM=xcb jellyfin-desktop` |
| Build fails | `yay -S jellyfin-desktop --rebuild`, then read the error; `sudo pacman -S --needed base-devel` fixes most |
| Stuttering video | Enable hardware decoding in the client's playback settings, or use direct play |
| No audio | `systemctl --user restart pipewire pipewire-pulse wireplumber` |
| Won't start after a system update | `yay -S jellyfin-desktop --rebuild` |
| `vainfo` errors | Install the correct GPU driver (step 7) |
| Can't reach the server | Check port 8096, the Jellyfin service, and the firewall (step 13) |
