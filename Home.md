# Wiki

This wiki page includes commands as a cheatsheet for fresh OS install and useful configurations I use.

# OS

## Arch

### Fresh installation

```
cfdisk /dev/sdb

mkfs.ext4 /dev/sdb2
mkfs.ext4 /dev/sdb3

mount /dev/sdb2 /mnt
mkdir /mnt/home
mount /dev/sdb3 /mnt/home

mkswap /dev/sdb4
swapon /dev/sdb4

mkdir /mnt/etc
genfstab -U -p /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab

pacstrap -K /mnt base linux linux-firmware linux-headers
arch-chroot /mnt
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
hwclock --systohc

pacman -S neovim git openssh networkmanager wpa_supplicant wireless_tools netctl dialog grub efibootmgr dosftools os-prober mtools base-devel

systemctl enable sshd
systemctl enable NetworkManager
systemctl enable dialog


# nvim /etc/mkinitcpio.conf
# mkinitcpio -p linux

nvim /etc/locale.gen
# uncomment your locale
locale-gen

passwd
useradd -m -g users -G wheel kemplerart
passwd kemplerart

# which sudo
# pacman -S sudo
EDITOR=nvim visudo
# uncomment: %wheel ALL=(ALL) ALL

mkdir /boot/efi
mount /dev/sda2 /boot/efi

grub-install --target=x86_64-efi --efi-directory=/mnt/efi --bootloader-id=GRUB --recheck

# ln -l /boot/grub
# mkdir /boot/grub/locale
cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo

# enable os-prober in grub config
nvim /etc/default/grub

grub-mkconfig -o /boot/grub/grub.cfg
# other OS may be detected

exit
umount -a
reboot
```

### Further configuration of Arch

```
timedatectl list-timezones
timedatectl set-timezone Region/City
systemctl enable systemd-timesyncd

hostnamectl set-hostname kemplerartonarchlinux
cat /etc/hostname
nvim /etc/hosts
# add the following to the hosts file:
# 127.0.0.1 hostname
# 127.0.1.1 kemplerartonarchlinux
hostnamectl

# pacman -S intel-ucode nvidia

# connect to wifi
nmcli device wifi connect Network password Password

sudo git clone https://aur.archlinux.org/yay-git.git
sudo chown -R kemplerart:users yay-git
cd yay-git
makepkg -si
yay -Suy

yay -S hyprland-nvidia nvidia-dkms hyprland-nvidia-hidpi-git nvidia-settigns nvidia-utils libva libva-nvidia-driver-git qt5-wayland qt6-wayland qt5ct pipewire polkit-gnome xdg-desktop-portal-hyprland llvm mesa mesa-utils mako
# next follow: https://wiki.hyprland.org/Nvidia/

# yay -S mesa (if not installed)

# Hyprland
# Windows entry might have been removed from grub.
# Readd it using:
# mount /dev/sda2 /efi
# sudo grub-mkconfig -o /boot/grub/grub.cfg
# Or add a custom entry in /etc/grub.d/

bash <(curl -L https://nixos.org/nix/install) --daemon
nix-shell -p nix-info --run "nix-info -m"

# /run/opengl-driver/ dir might not have been created, run:
sudo ln -s /usr/lib/dri /run/opengl-driver/lib/dri

nix-env --install brave
nix-env --install spotify
```

## Ubuntu

USB WLAN driver install:

```
git clone https://github.com/cilynx/rtl88x2bu.git
cd rtl88x2bu
VER=$(sed -n 's/\PACKAGE_VERSION="\(.*\)"/\1/p' dkms.conf)
sudo rsync -rvhP ./ /usr/src/rtl88x2bu-${VER}
sudo dkms add -m rtl88x2bu -v ${VER}
sudo dkms build -m rtl88x2bu -v ${VER}
sudo dkms install -m rtl88x2bu -v ${VER}
```

## Fedora

```
sudo apt install feh
sudo apt install gcc python3-dev python3-pip libxml2-dev libxslt1-dev zlib1g-dev g++

sudo dnf install gcc-c++
sudo dnf install feh
sudo dnf install picom
sudo dnf install xrandr

# run xrandr for screen names. Command below places Screen1 to the left of the Screen2
xrandr --output Screen2 --auto --pos 0x0 --output Screen1 --auto --left-of Screen2

# install snap
sudo dnf install snapd
sudo ln -s /var/lib/snapd/snap /snap

# get all available blender versions
snap blender info
# pick up channel name e.g. 2.80/stable

# install blender with snap. Replace 2.80/stable with the desired channel name
sudo snap install blender --classic --channel=2.80/stable
```