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

pacman -S base-devel neovim git networkmanager grub efibootmgr foot irqbalance
pacman -Rs kitty

systemctl enable irqbalance.service
systemctl enable NetworkManager

# nvim /etc/mkinitcpio.conf
# mkinitcpio -p linux

nvim /etc/locale.gen
# uncomment your locale
locale-gen

passwd
useradd -m -G wheel kemplerart
passwd kemplerart

EDITOR=nvim visudo
# uncomment: %wheel ALL=(ALL) ALL

mkdir /boot/efi
mount /dev/sda2 /boot/efi

grub-install --target=x86_64-efi --efi-directory=/mnt/efi --bootloader-id=archgrub --recheck

# ls -l /boot/grub
# mkdir /boot/grub/locale
cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo

# enable os-prober in grub config (if installed; os-prober will require a Windows EFI partition mounted first)
# nvim /etc/default/grub
# or add a custom entry in grub.d/40_custom. For example:

# menuentry "Windows 11" --hotkey=w {
# 	 search --fs-uuid --no-floppy --set=root EC6C-3AFC
# 	 chainloader /EFI/Microsoft/Boot/bootmgfw.efi
# }

# maybe faster boot times with: https://github.com/Th3Whit3Wolf/Faster-Arch/tree/master

grub-mkconfig -o /boot/grub/grub.cfg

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
# 127.0.1.1 archkempler
hostnamectl

# connect to wifi
nmcli device wifi connect Network password Password

sudo git clone https://aur.archlinux.org/yay-git.git
sudo chown -R kemplerart:users yay-git
cd yay-git
makepkg -si
yay -Suy

# gpg keys for eww-waybar
curl -sS https://github.com/elkowar.gpg | gpg --import -i -
curl -sS https://github.com/web-flow.gpg | gpg --import -i -

# hyprland + required packages (note that I use nvidia GPU)
yay -S hyprland-nvidia nvidia-dkms libva libva-nvidia-driver-git qt5-wayland qt6-wayland qt5ct polkit-gnome xdg-desktop-portal-hyprland dunst wl-clipboard tldr lightdm preload wget unzip htop ttf-ibm-plex papirus-icon-theme hyprpaper hyprpicker hyprshot wofi pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber qpwgraph cava wev gnome-tweaks lxappearance otf-sora ttf-nerd-fonts-symbols-common otf-firamono-nerd inter-font ttf-fantasque-nerd noto-fonts noto-fonts-emoji ttf-comfortaa ttf-jetbrains-mono-nerd ttf-icomoon-feather ttf-iosevka-nerd adobe-source-code-pro-fonts zsh gtk-layer-shell eww-wayland less ripgrep

# to get default output/input pipewire sink/source run:
# pactl info 
systemctl --user enable --now pipewire.socket
systemctl --user enable --now pipewire-pulse.socket
systemctl --user enable --now wireplumber.service

# configure lightdm
# enable autologin: https://wiki.archlinux.org/title/LightDM#Enabling_autologin
systemctl enable lightdm.service
systemctl enable preload.service

# install nerd font of your choice, execute:
# mkdir ~/.local/share/fonts/nerd-fonts
# unzip YourFont.zip -d ~/.local/share/fonts/nerd-fonts/
# fc-cache ~/.local/share/fonts/

# set kitty font, for example, in ~/.config/kitty/kitty.conf:
# Font
# font_family DejaVuSansM Nerd Font Mono
# bold_font DejaVuSansM Nerd Font Mono Bold
# bold_italic_font DejaVuSansM Nerd Font Mono Oblique

# install oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
# install powerlevel10k theme
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
# set zsh theme to powerlevel10k/powerlevel10k in ~/.zshrc and then:
source ~/.zshrc
# for configuring powerlevel10k, run:
# p10k configure
# install zsh plugins
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/marlonrichert/zsh-autocomplete.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autocomplete
# add plugins to ~/.zshrc (plugins=(...))

# install user applications
yay -S thunar brave-browser spicetify-cli spotify telegram-desktop webcord figma-linux code obs-studio v4l2loopback-dkms zoom obsidian parsec-bin clapper gimp libreoffice-still snapd apparmor tumbler evince jfbview feh ffmpeg pavucontrol tmux zip unzip

sudo ln -s /var/lib/snapd/snap /snap
sudo systemctl enable --now snapd.socket
sudo systemctl enable --now apparmor
sudo systemctl enable --now snapd.apparmor

sudo snap install blender --channel=4.0/stable --classic

sudo modprobe v4l2loopback

# zoom may crash without the following edit in ~/.config/zoomus.conf
# enableWaylandShare=true
# noSandbox=true
# xwayland=true

# theming thunar: visit https://github.com/catppuccin/gtk for mocha catppuccin theme with maroon accent. Works with catppuccin theme installed using yay.

# theme webcord by firstly downloading a css theme (from betterdiscord library for example, I used midnight).
# then, run: webcord --add-css-theme. Then choose a theme in via the popped-up file picker.

# on /opt/figma-linux/libm.so.6 error when launching figma-linux, this may fix it:
# sudo rm -rf /opt/figma-linux/libm.so.6

# download PureRef.deb package from their official website,
# install debtap, run sudo debtap -u, run debtap PureRef.deb, then pacman -U extracted_PureRef.tar.xf
# lastly, configure PureRef via its gui app.

# may want to change WebCord application name to Discord,
# nvim /usr/share/applications/webcord.desktop
# change name=WebCord to name=Discord

# configure git ssh (more info on https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).
# check existing ssh keys:
ls -al ~/.ssh 
# generate new:
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# verify creation:
ls -al ~/.ssh
# add ssh key to ssh agent:
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/private_key_name_example 
# copy key
wl-copy < ~/.ssh/public_key_name_example.pub
# got to github.com and add a new ssh key.
# lastly, test ssh connection:
ssh -T git@github.com 


# nix package manager install (if needed)
# bash <(curl -L https://nixos.org/nix/install) --daemon
# nix-shell -p nix-info --run "nix-info -m"
```

### Future edits

I will probably use the output of the command below to set up charm.sh tool to select a tmux session at restore to jump into:

```
awk -F'\t' '$1 == "pane" {print $2}' .local/share/tmux/resurrect/last | sort | uniq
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
snap info blender
# pick up channel name e.g. 2.80/stable

# install blender with snap. Replace 2.80/stable with the desired channel name
sudo snap install blender --classic --channel=2.80/stable

# install multiple versions of the same package
sudo snap set system experimental.parallel-instances=true
# specify a package name e.g. "blender", and your custom name tag after the underscore "_"
sudo snap install blender_36 --classic --channel=3.6lts/stable
```