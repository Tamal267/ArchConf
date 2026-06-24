# Arch Linux + Hyprland

Complete installation and configuration guide for an HP Pavilion 15-eg0xxx laptop running Arch Linux with Hyprland.

## Overview

This guide uses UEFI booting with LVM and installs a Hyprland-based desktop stack with Waybar, Rofi, SwayNC, Hyprlock, Wlogout, SDDM, PipeWire, Bluetooth, and common desktop utilities.

## Reference Config

| Item | Value |
| --- | --- |
| Target | HP Pavilion 15-eg0xxx |
| Locale | Bangladesh (Dhaka) |
| Boot mode | UEFI + LVM |

## Stack

- Compositor: Hyprland
- Bar: Waybar
- Launcher: Rofi-Wayland with rounded-nord-dark theme
- Notifications: SwayNC
- Lock screen: Hyprlock
- Session menu: Wlogout
- Login manager: SDDM
- Terminal: Ghostty
- File manager: Thunar with tumbler and ffmpegthumbnailer
- Wallpaper: Hyprpaper
- Clipboard: cliphist with Rofi preview
- Audio: PipeWire and WirePlumber
- Bluetooth: bluez, bluez-utils, blueman
- Theme: nwg-look for GTK, qt6ct for Qt
- Fonts: JetBrains Mono Nerd Font, Noto Sans, Noto Emoji
- Browser: Google Chrome

## 1. Pre-installation

### Requirements and firmware

- Back up everything before proceeding. This process wipes the target disk.
- Download the latest Arch ISO from archlinux.org/download and write it to USB using Rufus, dd, or balenaEtcher.
- Boot the USB by tapping Esc at power on, then use F9 Boot Options.
- In UEFI firmware, disable Secure Boot and confirm UEFI mode is enabled.

### Connect to the internet

#### Wired

```bash
ip addr show
ping -c 5 8.8.8.8
```

#### Wi-Fi using iwctl

```bash
iwctl
device list
station wlan0 get-networks
station wlan0 connect "YourNetworkName"
exit
ping -c 5 8.8.8.8
```

Note: `linux-firmware` is required for Wi-Fi and is installed during `pacstrap`. If wireless is unavailable in the live environment, connect with Ethernet first.

## 2. Partitioning and LVM

### Identify the disk

```bash
lsblk
```

Identify the internal NVMe drive, for example `/dev/nvme0n1`, and do not confuse it with the USB stick.

### Partition with fdisk

```bash
fdisk /dev/nvme0n1

# Inside fdisk:
g          # new GPT table
n -> -> +1G  # partition 1: EFI
n -> -> +1G  # partition 2: /boot
n -> -> ->   # partition 3: rest of disk (LVM PV)
w          # write changes
```

### Format partitions

```bash
mkfs.fat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
```

### Set up LVM

```bash
pvcreate /dev/nvme0n1p3
vgcreate volgroup0 /dev/nvme0n1p3
lvcreate -L 30G volgroup0 -n lv_root
lvcreate -L 800G volgroup0 -n lv_home
modprobe dm_mod
vgscan
vgchange -ay
mkfs.ext4 /dev/volgroup0/lv_root
mkfs.ext4 /dev/volgroup0/lv_home
```

### Mount everything

```bash
mount /dev/volgroup0/lv_root /mnt
mkdir -p /mnt/boot /mnt/home
mount /dev/nvme0n1p2 /mnt/boot
mount /dev/volgroup0/lv_home /mnt/home
```

## 3. Base system installation

### Pacstrap

```bash
pacstrap -i /mnt base linux-firmware
genfstab -U -p /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

### Chroot

```bash
arch-chroot /mnt
passwd
useradd -m -g users -G wheel yourusername
passwd yourusername
```

### Core packages

```bash
pacman -S base-devel dosfstools grub efibootmgr lvm2 mtools nano networkmanager os-prober sudo openssh
pacman -S linux linux-headers linux-lts linux-lts-headers
pacman -S intel-ucode mesa vulkan-intel intel-media-driver libva-intel-driver
```

### Hyprland and desktop stack

```bash
pacman -S hyprland wayland xdg-desktop-portal-hyprland hyprpolkitagent hyprpaper hyprlock hypridle waybar rofi-wayland swaync wlogout ghostty ghoosty thunar pipewire wireplumber pipewire-audio pipewire-pulse bluez bluez-utils blueman qt5-wayland qt6-wayland wl-clipboard sddm brightnessctl playerctl grim slurp cliphist
```

### Audio firmware

```bash
pacman -S sof-firmware alsa-firmware alsa-utils pavucontrol
```

### Thumbnail support for Thunar

```bash
pacman -S tumbler ffmpegthumbnailer
```

### GTK and Qt dark theme tools

```bash
pacman -S nwg-look gnome-themes-extra qt6ct
```

### Fonts

```bash
pacman -S ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji noto-fonts-cjk
```

## 4. System configuration

### mkinitcpio

Edit `/etc/mkinitcpio.conf` so `HOOKS` includes `lvm2` between `block` and `filesystems`.

```bash
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block lvm2 filesystems fsck)
```

Then rebuild initramfs:

```bash
mkinitcpio -p linux
mkinitcpio -p linux-lts
```

### Locale and timezone

Edit `/etc/locale.gen` and uncomment:

```text
en_US.UTF-8 UTF-8
bn_BD UTF-8
```

Then run:

```bash
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "arch-hypr" > /etc/hostname
ln -sf /usr/share/zoneinfo/Asia/Dhaka /etc/localtime
hwclock --systohc
```

### GRUB bootloader

```bash
mkdir -p /boot/EFI
mount /dev/nvme0n1p1 /boot/EFI
```

Set in `/etc/default/grub`:

```bash
GRUB_CMDLINE_LINUX="root=/dev/volgroup0/lv_root"
```

Then install and generate config:

```bash
grub-install --target=x86_64-efi --bootloader-id=grub_uefi --recheck
cp /usr/share/locale/en@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo
grub-mkconfig -o /boot/grub/grub.cfg
```

### Enable services

```bash
systemctl enable NetworkManager
systemctl enable sddm
systemctl enable sshd
systemctl enable bluetooth
```

### Finish and reboot

```bash
exit
umount -a
reboot
```

Remove the USB drive when the machine restarts. SDDM should appear; select Hyprland and log in.

## 5. Post-boot network

Connect through NetworkManager:

```bash
nmcli device wifi list
nmcli device wifi connect "YourNetworkName" password "YourPassword"
nmcli connection show --active
ping -c 3 archlinux.org
```

## 6. AUR helper and extra packages

### Install yay

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si
```

### AUR packages

```bash
yay -S google-chrome
yay -S wlogout
yay -S rofi-themes-collection-git
```

## 7. Hyprland configuration

Config file location: `~/.config/hypr/hyprland.lua`.

### Monitor setup

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = "auto" })
hl.monitor({ output = "eDP-1", mode = "preferred", position = "auto", scale = 1.2 })
```

### Autostart

```lua
hl.on("hyprland.start", function()
  hl.exec_cmd("waybar")
  hl.exec_cmd("systemctl --user start hyprpolkitagent")
  hl.exec_cmd("swaync")
  hl.exec_cmd("hypridle")
  hl.exec_cmd("hyprpaper")
  hl.exec_cmd("wl-paste --type text --watch cliphist store")
  hl.exec_cmd("wl-paste --type image --watch cliphist store")
end)
```

### Environment variables

```lua
hl.env("XCURSOR_SIZE", "24")
hl.env("HYPRCURSOR_SIZE", "24")
hl.env("QT_QPA_PLATFORMTHEME", "qt6ct")
```

### Key bindings

- Super + T: Open terminal
- Super + E: Open file manager
- Super + B: Open browser
- Super + Space: Open app launcher
- Super + V: Open clipboard history
- Super + Q: Close focused window
- Super + F: Toggle maximize
- Super + P: Toggle pseudo-tile
- Super + J: Toggle split
- Super + S: Toggle scratchpad
- Super + Shift + S: Move to scratchpad
- Super + Shift + Q: Open session menu
- Print: Area screenshot to clipboard
- Shift + Print: Full screenshot to clipboard

## 8. Waybar

Config location: `~/.config/waybar/config.jsonc` and `~/.config/waybar/style.css`.

### Auto-reload script

Create `~/.config/waybar/auto-reload.sh` and make it executable.

```bash
#!/bin/bash
while inotifywait -e close_write ~/.config/waybar; do
    killall -SIGUSR2 waybar
done
```

### Style highlights

- Transparent window with rounded corners
- Cyan active workspace highlight
- Red urgent workspace state
- Dark module backgrounds with subtle borders
- Custom PipeWire slider and dark tooltips

## 9. Hyprlock

Config location: `~/.config/hypr/hyprlock.conf`.

### Layout summary

- Blurred screenshot background
- Large centered time display
- Username label with icon
- Rounded password field
- Red error text
- Battery percentage in the bottom-right corner

## 10. Hyprpaper

Config location: `~/.config/hypr/hyprpaper.conf`.

```bash
wallpaper {
    monitor = eDP-1
    path = /home/eagle/.local/share/wallpapers/1224122.png
    fit_mode = cover
}
splash = false
ipc = off
```

Store wallpapers in `~/.local/share/wallpapers/`.

## 11. Rofi launcher

Config location: `~/.config/rofi/config.rasi`.

### Theme

Use `rounded-nord-dark.rasi` from `rofi-themes-collection`.

```bash
@theme "/home/eagle/.local/share/rofi/themes/rounded-nord-dark.rasi"
```

### Clipboard preview script

Location: `~/.local/bin/cliphist-rofi-preview`.

## 12. Wlogout

Config location: `~/.config/wlogout/layout` and `~/.config/wlogout/style.css`.

### Button layout

- lock -> hyprlock
- hibernate -> systemctl hibernate
- logout -> hyprctl dispatch exit
- shutdown -> systemctl poweroff
- suspend -> systemctl suspend
- reboot -> systemctl reboot

## 13. SDDM login manager

Use SDDM for Wayland session integration and theming support.

```bash
sudo pacman -S sddm
sudo systemctl enable sddm
```

Optional theme example:

```bash
yay -S sddm-theme-corners-git
```

## 14. Audio

The HP Pavilion 15-eg0xxx uses Intel HDA with Sound Open Firmware (SOF). Without `sof-firmware`, the kernel cannot initialize the audio DSP.

```bash
sudo pacman -S sof-firmware alsa-firmware alsa-utils
sudo pacman -S pipewire pipewire-audio pipewire-pulse wireplumber
sudo pacman -S pavucontrol
systemctl --user enable pipewire pipewire-pulse wireplumber
```

Verify with:

```bash
pactl info | grep 'Server Name'
wpctl status
aplay -l
```

## 15. Bluetooth

```bash
sudo pacman -S bluez bluez-utils blueman
sudo systemctl enable --now bluetooth
```

CLI pairing example:

```bash
bluetoothctl
power on
scan on
pair XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
exit
```

## 16. Thunar file manager

- Install `thunar`, `tumbler`, and `ffmpegthumbnailer`
- In Thunar, open Preferences -> Advanced -> Show thumbnails -> Always
- Optional plugins: archive, media tags, and gvfs support

## 17. Config file reference

| Component | Path |
| --- | --- |
| Hyprland | `~/.config/hypr/hyprland.lua` |
| Hyprpaper | `~/.config/hypr/hyprpaper.conf` |
| Hyprlock | `~/.config/hypr/hyprlock.conf` |
| Hypridle | `~/.config/hypr/hypridle.conf` |
| Waybar | `~/.config/waybar/config.jsonc` |
| Waybar CSS | `~/.config/waybar/style.css` |
| Waybar reload | `~/.config/waybar/auto-reload.sh` |
| Rofi | `~/.config/rofi/config.rasi` |
| Rofi theme | `~/.local/share/rofi/themes/rounded-nord-dark.rasi` |
| Wlogout layout | `~/.config/wlogout/layout` |
| Wlogout CSS | `~/.config/wlogout/style.css` |
| Cliphist preview | `~/.local/bin/cliphist-rofi-preview` |
| Wallpapers | `~/.local/share/wallpapers/` |
| SDDM | `/etc/sddm.conf.d/default.conf` |

## 18. Troubleshooting

- No Wi-Fi after reboot: verify `linux-firmware` and the `iwlwifi` module.
- No sound: verify `sof-firmware` and reboot.
- Hyprland will not start: check the SDDM session and `xdg-desktop-portal-hyprland`.
- Waybar not showing: test `waybar` manually and reload with `SIGUSR2`.
- Screen tearing: try `i915.enable_psr=0` in `GRUB_CMDLINE_LINUX`.

## Appendix

The extracted config is available in `arch-hyprland.config.js`.
