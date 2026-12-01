---
id: arch-kurulum
aliases:
  - arch kurulum
  - arch linux
tags:
  - arch
  - linux
  - kurulum
---

# Arch Linux Kurulum Notlari

> [!warning]
> Kuruluma baslamadan once BIOS'tan **Secure Boot kapatilmali**.

Bu not uc asamadan olusuyor: canli USB ortaminda disk hazirlama, `arch-chroot` icinde sistem ayarlari ve ilk acilistan sonraki masaustu kurulumu.

---

## 1. Canli USB ortami hazirligi

### Font buyutme

```bash
# Konsol fontunu buyutur (yuksek cozunurluklu ekranda yazilar okunur olsun diye)
setfont ter-132b
```

### Wifi'ye baglanma

```bash
# iwd'nin etkilesimli kabugunu acar
iwctl

# Wifi cihazlarini listeler (genelde wlan0)
device list

# Cihazin cevredeki aglari taramasini baslatir
station wlan0 scan

# Bulunan aglari gosterir
station wlan0 get-networks

# Secilen aga baglanir (sifre sorulur)
station wlan0 connect TP-Link_F858_5G
```

### SSH ile baska bilgisayardan kurulum yapmak

Kurulumu ikinci bir bilgisayardan SSH ile yapip komutlari rahat yapistirmak icin:

```bash
# IP adresini gosterir (wlan0 olan satirdaki adres yerel IP'dir)
ip addr show

# Root kullanicisi icin sifre belirler (SSH girisi icin gerekli)
passwd

# SSH servisinin calisip calismadigina bakar
systemctl status sshd

# SSH servisini hemen baslatir ve acilista otomatik baslamasini saglar
systemctl enable --now sshd
```

Sonra ikinci bilgisayardan baglanin:

```bash
# Ana bilgisayara baglanip kurulumu oradan surdurur
ssh root@IPAdresi
```

### Sistem saati

```bash
# Saat senkronizasyonunu kontrol eder ("System clock synchronized" satiri yes olmali)
timedatectl
```

---

## 2. Disk bolumleme

```bash
# Tum diskleri ve bolumleri listeler
fdisk -l

# Disk bolumleme aracini acar (disk adi fdisk -l ciktisindaki ilk satirdadir)
cfdisk /dev/nvme0n1
```

`cfdisk` icinde sirayla:

1. `D` ile mevcut tum satirlari sil.
2. `N` yaz, `1G` gir, Enter. Bu **EFI** alani. Sonra `T` ile turu **EFI System** sec.
3. `N` yaz, `4G` gir, Enter. Bu **swap** alani. Sonra `T` ile turu **Linux swap** sec.
4. `N` yaz, kalan alanin hepsini ver. Bu ana alanimiz (Linux filesystem).
5. `Shift + W` ile yaz, `yes` yaz ve Enter'a bas.
6. `Quit` ile cik.

Olusan bolumler:

| Bolum | Kullanim |
|---|---|
| `/dev/nvme0n1p1` | EFI (boot) |
| `/dev/nvme0n1p2` | Swap |
| `/dev/nvme0n1p3` | Linux filesystem (sifrelenecek ana alan) |

```bash
# Olusan bolumleri kontrol eder
fdisk -l
```

---

## 3. Sifreleme ve LVM

### Ana bolumu LUKS ile sifreleme

```bash
# p3 bolumunu sifreler (sifreyi belirle, onay sorusuna buyuk harfle YES yaz)
cryptsetup luksFormat /dev/nvme0n1p3

# Sifreli bolumu "lvm" adiyla acar (sifreyi girince acilir)
cryptsetup open --type luks /dev/nvme0n1p3 lvm

# Olusan lvm aygitini gormek icin
ls -l /dev/mapper
```

### LVM yapilandirmasi

```bash
# Acilan sifreli aygiti LVM icin fiziksel birim yapar
pvcreate /dev/mapper/lvm

# volgroup0 adinda bir birim grubu olusturur
vgcreate volgroup0 /dev/mapper/lvm

# 80 GB'lik root alani olusturur
lvcreate -L 80GB volgroup0 -n lv_root

# Kalan tum alani home olarak ayirir
lvcreate -l 100%FREE volgroup0 -n lv_home

# Device mapper kernel modulunu yukler
modprobe dm_mod

# Birim gruplarini tarar
vgscan

# Birim gruplarini aktif eder
vgchange -ay
```

---

## 4. Formatlama ve mount

> [!tip]
> Bolum adlarini `fdisk -l` ile tekrar gorebilirsin.

```bash
# Root alanini ext4 olarak bicimlendirir
mkfs.ext4 /dev/volgroup0/lv_root

# Home alanini ext4 olarak bicimlendirir
mkfs.ext4 /dev/volgroup0/lv_home

# EFI bolumunu FAT32 olarak bicimlendirir
mkfs.fat -F 32 /dev/nvme0n1p1

# Swap alanini hazirlar
mkswap /dev/nvme0n1p2

# Root'u /mnt altina baglar
mount /dev/volgroup0/lv_root /mnt

# Home icin klasor acar
mkdir /mnt/home

# Home alanini baglar
mount /dev/volgroup0/lv_home /mnt/home

# Boot icin klasor acar
mkdir /mnt/boot

# EFI bolumunu (1. bolum) /mnt/boot'a baglar
mount /dev/nvme0n1p1 /mnt/boot

# Swap'i aktif eder
swapon /dev/nvme0n1p2
```

---

## 5. Temel sistemin kurulumu

```bash
# Temel sistemi, cekirdegi, firmware'i, LVM'i, ag yoneticisini, neovim'i ve Intel mikrokodunu kurar
pacstrap -K /mnt base linux linux-firmware lvm2 networkmanager networkmanager-openvpn neovim base-devel intel-ucode

# Bolum tablosunu (fstab) UUID ile olusturur
genfstab -U /mnt >> /mnt/etc/fstab

# Yeni kurulan sisteme girer (artik komutlar yeni sistemde calisir)
arch-chroot /mnt
```

---

## 6. chroot icindeki ayarlar

### mkinitcpio hook'lari

```bash
# Hook ayarlarini acar
nvim /etc/mkinitcpio.conf
```

`HOOKS=(...)` satirini bul ve `block` ile `filesystems` arasina `sd-encrypt lvm2` ekle. Ornek sonuc:

```text
HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt lvm2 filesystems fsck)
```

### Saat dilimi

```bash
# Saat dilimini ayarlar (Tab ile ulke, sonra il secilir)
ln -sf /usr/share/zoneinfo/America/Toronto /etc/localtime

# Donanim saatini sistem saatine esitler
hwclock --systohc
```

### Dil ve bolge

```bash
# Dil listesini acar (/en_US ile ara, en_US.UTF-8 ve ISO-8859-1 satirlarindaki # isaretini kaldir)
nvim /etc/locale.gen

# Secilen dilleri uretir
locale-gen

# Sistem dilini belirler (icine LANG=en_US.UTF-8 yaz, kaydet cik)
nvim /etc/locale.conf
```

### Bilgisayar adi

```bash
# Hostname dosyasini acar (icine mecra-arch yaz, kaydet cik)
nvim /etc/hostname
```

### Ag yoneticisi

```bash
# NetworkManager'i acilista otomatik baslatir (M ve N buyuk harf olmali)
systemctl enable NetworkManager
```

### Kullanicilar

```bash
# Root sifresi belirler
passwd

# mecra kullanicisini olusturur ve wheel, users gruplarina ekler
useradd -m -G wheel,users mecra

# mecra icin sifre belirler
passwd mecra

# sudoers dosyasini duzenler
visudo
```

`visudo` icinde `/%wheel` ile ara ve su satirin basindaki `#` isaretini kaldir:

```text
%wheel ALL=(ALL:ALL) ALL
```

### Nvidia suruculeri

```bash
# Nvidia acik kaynak surucusu, Intel medya surucusu ve nvidia-prime kurar
pacman -S nvidia-open nvidia-utils intel-media-driver nvidia-prime

# initramfs'i yeniden olusturur (hook degisikligi ve surucu icin gerekli)
mkinitcpio -P
```

### Onyukleyici (GRUB)

```bash
# GRUB ve EFI yoneticisini kurar
pacman -S grub efibootmgr

# GRUB'u EFI bolumune kurar
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB

# p3'un UUID'sini kullanarak rd.luks.name satirini uretir (ciktiyi kopyala)
echo "rd.luks.name=$(blkid -s UUID -o value /dev/nvme0n1p3)=lvm"

# GRUB ayar dosyasini acar
nvim /etc/default/grub
```

`GRUB_CMDLINE_LINUX` satirini soyle doldur (UUID kismina yukaridaki ciktiyi yaz):

```text
GRUB_CMDLINE_LINUX="rd.luks.name=UUID=lvm root=/dev/volgroup0/lv_root"
```

Parlaklik ayarinin calismasi icin ayrica sunu ekle:

```text
GRUB_CMDLINE_LINUX_DEFAULT="acpi-backlight=native"
```

```bash
# GRUB yapilandirmasini uretir
grub-mkconfig -o /boot/grub/grub.cfg

# rd.luks satirinin dosyaya yazildigini kontrol eder
grep rd.luks /boot/grub/grub.cfg

# chroot'tan cikar
exit

# Baglanan tum bolumleri ayirir
umount -R /mnt

# Bilgisayari yeniden baslatir
reboot
```

> [!warning]
> Yeniden baslatirken **USB'yi cikarmayi unutma**.

---

## 7. Ilk acilistan sonra

### Aga baglanma ve saat

```bash
# Wifi agina baglanir (SIFREN yerine gercek sifreyi yaz)
sudo nmcli device wifi connect "TP-Link_F858_5G" password "SIFREN"

# Bu aga acilista otomatik baglanmayi acar
nmcli connection modify "TP-Link_F858_5G" connection.autoconnect yes

# Otomatik saat senkronizasyonunu acar (internet gerekli)
sudo timedatectl set-ntp true
```

### Bluetooth

```bash
# Bluetooth paketlerini ve terminal arayuzunu (bluetui) kurar
sudo pacman -S bluez bluez-utils bluez-deprecated-tools bluetui

# Bluetooth servisini hemen baslatir ve acilista otomatik baslatir
sudo systemctl enable --now bluetooth
```

### Guncelleme ve yay (AUR yardimcisi)

```bash
# Sistemi gunceller
sudo pacman -Syu

# yay'i kurmak icin gerekli paketleri kurar, depoyu indirir, derleyip kurar
sudo pacman -S --needed git base-devel && git clone https://aur.archlinux.org/yay.git && cd yay && makepkg -si
```

### Hyprland, fontlar ve giris ekrani

```bash
# Hyprland pencere yoneticisini ve kitty terminalini kurar
pacman -S hyprland kitty

# Yazi tipleri ve emoji destegini kurar
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji

# ly giris ekranini kurar
sudo pacman -S ly

# ly'yi tty2 uzerinde acilista baslatir
sudo systemctl enable ly@tty2

# Yeniden baslatir
sudo reboot
```

---

## 8. Hyprland ilk ayarlar

Giris yaptiktan sonra kisayollar:

- `Win + Q` terminal acar
- `Win + M` Hyprland'den cikar (yine giris yaparak yeniden gir)

```bash
# Firefox ve Thunderbird'i kurar
sudo pacman -S firefox thunderbird

# Firefox'u arka planda baslatir, terminalden bagimsiz kalir
firefox >/dev/null 2>&1 & disown
```

Hyprland'in varsayilan Lua yapilandirmasini su adresten kopyala:
<https://github.com/hyprwm/Hyprland/blob/main/example/hyprland.lua>

```bash
# Yapilandirma dosyasini acar (i ile yazma moduna gec, yapistir, kaydet)
nvim ~/.config/hypr/hyprland.lua
```

Hyprland'den cikip tekrar girerek ayari yukle.

### Monitor ayari

```bash
# Bagli monitorleri ve adlarini gosterir
hyprctl monitors all

# Yapilandirmayi acar ve monitor bilgilerini girer
nvim hyprland.lua
```

Monitor bolumunde su degerler kullaniliyor:

- `output`: monitor ismi (`hyprctl monitors all` ciktisindan)
- `mode`: `1920x1080@144`
- `position`: `0x0`
- `scale`: `1`

### Bildirim, ses ve sistem izleme

```bash
# Bildirim yoneticisi (mako) kurar
sudo pacman -S mako

# Ses firmware'i ve PipeWire ses altyapisini kurar
sudo pacman -S sof-firmware pipewire wireplumber pipewire-audio pipewire-pulse pipewire-alsa pipewire-jack

# Ses denetim arayuzunu kurar
sudo pacman -S pavucontrol

# Sistem izleme araclarini kurar
sudo pacman -S btop htop

# Yeniden baslatir
sudo reboot
```

---

## 9. Masaustu bilesenleri

```bash
# Hyprland icin masaustu portalini kurar (ekran paylasimi vb. icin)
sudo pacman -S xdg-desktop-portal-hyprland

# Qt uygulamalarinin Wayland'de calismasi icin gerekli paketler
sudo pacman -S qt5-wayland qt6-wayland

# Nerd Font iceren JetBrains Mono yazi tipini kurar (simgeler icin)
sudo pacman -S ttf-jetbrains-mono-nerd

# Dosya yoneticisi (nemo), resim goruntuleyici (imv) ve video oynatici (mpv)
sudo pacman -S nemo imv mpv

# Pano araclari, duvar kagidi yoneticisi, kapatma araci ve rofi eklentileri
sudo pacman -S wl-clipboard cliphist wpaperd hyprshutdown rofi-calc rofi-emoji

# Spotify'i AUR'dan kurar
yay -S spotify
```

### Dotfiles ile yapilandirma dosyalarini yerlestirme

```bash
# Neovim ve rofi'yi kurar (Hyprland'de kisayol ile acilacak uygulamalar)
sudo pacman -S neovim
sudo pacman -S rofi

# Hyprland yapilandirma klasorune gecer
cd ~/.config/hypr
```

Dotfiles'tan su dosyalari kopyala:

- `~/.config/hypr/hyprland.lua`
- `~/.config/hypr/.luarc.json`

```bash
# Neovim yapilandirma klasorune gecer
cd ~/.config/nvim

# Obsidian.nvim icin not klasorunu olusturur
mkdir -p ~/Documents/Notes
```

Dotfiles'taki tum nvim dosyalarini bu klasore at. Sonra Neovim icinde:

```vim
" Neovim'i yeniden baslatir
:restart

" LSP ve formatlayici araclarini kurar
:MasonInstall pyright ruff efm
```

### Rofi ayari

```bash
# Rofi yapilandirma klasorunu olusturur
mkdir -p ~/.config/rofi

# Varsayilan rofi ayarini dosyaya dokar
rofi -dump-config > ~/.config/rofi/config.rasi
```

Dotfiles'tan `~/.config/rofi/config.rasi` dosyasini kopyala.

---

## 10. Tema ve diger uygulamalar

```bash
# Medya kontrolu (playerctl) ve parlaklik kontrolu (brightnessctl)
sudo pacman -S playerctl brightnessctl

# GTK tema ayarlayici (nwg-look) ve Adwaita karanlik tema
sudo pacman -S nwg-look gnome-themes-extra
```

GTK temasi icin:

1. `Win + Space` ile rofi'yi ac, `nwg-look` yaz ve calistir.
2. Temayi **Adwaita Dark** sec.
3. Color scheme: **Prefer Dark**.
4. Uygula ve cik.

```bash
# Qt uygulamalari icin tema ayarlayiciyi kurar
sudo pacman -S qt6ct
```

Terminale `qt6ct` yazip calistir, color scheme olarak **darker** sec.

---

## 11. Waybar

```bash
# Ust cubuk (waybar) ve dosya degisimini izleyen inotify-tools'u kurar
sudo pacman -S waybar
sudo pacman -S inotify-tools

# Waybar yapilandirma klasorunu olusturur ve icine girer
mkdir ~/.config/waybar
cd ~/.config/waybar
```

Dotfiles'tan su dosyalari kopyala:

- `~/.config/waybar/config.jsonc`
- `~/.config/waybar/style.css`

```bash
# (Win + Space ile rofi'den terminal ac) Calisan waybar'i kapatir
killall waybar

# Waybar'i yeniden baslatir
waybar
```

---

## 12. Zsh kurulumu

```bash
# Zsh ve kullanisli komut satiri araclarini kurar
sudo pacman -S zsh neovim eza bat fd fzf zoxide starship ripgrep

# Hazir zsh yapilandirmasini indirir
git clone https://github.com/radleylewis/zsh ~/.config/zsh
```

> [!note]
> Yukaridaki repodan dosya almak yerine **kendi Dotfiles**'indaki zsh ayarlarini kullan.

```bash
# zsh'nin ortam dosyasini acar
nvim /etc/zsh/zshenv
```

<https://github.com/radleylewis/zsh/tree/main> sayfasindaki zshenv kodunu buraya ekle ve kaydet.

```bash
# Varsayilan kabugu zsh yapar
chsh -s $(which zsh)

# Yukaridaki calismazsa tam yolu vererek dene
chsh -s /usr/bin/zsh

# zsh'nin kullandigi state ve cache klasorlerini olusturur
mkdir -p ~/.local/state/zsh
mkdir -p ~/.cache/zsh
```

---

## 13. Ek paketler

```bash
# Git ve less (git ciktilari icin sayfalayici)
sudo pacman -S git less

# uv (Python paket yoneticisi), grim ve slurp (ekran goruntusu araclari)
sudo pacman -S uv grim slurp

# notify-send komutunu saglar (bildirim gondermek icin)
sudo pacman -S libnotify

# Sistem bilgisi gosterici (fastfetch) ve parola yoneticisi (keepassxc)
sudo pacman -S fastfetch keepassxc
```

---

## 14. Fan kontrolu (nbfc-linux)

```bash
# NoteBook FanControl'u AUR'dan kurar
yay -S nbfc-linux

# Ozel yapilandirmayi secer
sudo nbfc config --set "custom"

# Fan servisini hemen baslatir ve acilista baslatir
sudo systemctl enable --now nbfc_service

# Fan hizini otomatik moda alir
nbfc set --auto

# 0 numarali fanin sicaklik kaynagini CPU yapar
sudo nbfc sensors set -f 0 -s @CPU

# 1 numarali fanin sicaklik kaynagini GPU yapar
sudo nbfc sensors set -f 1 -s @GPU

# Ayarlarin gecerli olmasi icin servisi yeniden baslatir
sudo systemctl restart nbfc_service

# Sensor degerlerini gosterir
nbfc sensors show

# Fan durumunu gosterir
nbfc status

# nitro-toggle betigini calistirilabilir yapar
chmod +x ~/.local/bin/nitro-toggle
```

### Alternatif: GPU sicakligini betikle okuma

```bash
# gpu-temp betigini calistirilabilir yapar
chmod +x ~/.local/bin/gpu-temp

# 1 numarali fanin sicaklik kaynagini gpu-temp betiginin ciktisi yapar
sudo nbfc sensors set -f 1 -s '$ /home/mecra/.local/bin/gpu-temp'

# Servisi yeniden baslatir
sudo systemctl restart nbfc_service

# Servisin oturmasi icin 3 saniye bekler
sleep 3

# Fan durumunu gosterir
nbfc status

# 0 numarali fani yine CPU'ya baglar
sudo nbfc sensors set -f 0 -s @CPU

# Servisi yeniden baslatir
sudo systemctl restart nbfc_service

# 5 saniye bekler
sleep 5

# Durumu ve sensorleri kontrol eder
nbfc status
nbfc sensors show
```

---

## 15. Imlec temasi ve guc tusu

```bash
# Bibata imlec temasini AUR'dan kurar
yay -S bibata-cursor-theme

# logind ayarini acar
sudo nvim /etc/systemd/logind.conf
```

Dosyada su satiri ayarla (guc tusuna basinca bilgisayar kapanmasin):

```text
HandlePowerKey=ignore
```

```bash
# Ayarin gecerli olmasi icin logind'i yeniden baslatir
sudo systemctl restart systemd-logind
```

---

## 16. Paket listesini yedekleme ve geri yukleme

### Yedek alma

```bash
# Dotfiles klasorune gecer
cd ~/dotfiles

# Resmi depodan, elle kurulan paketlerin listesini dosyaya yazar
pacman -Qqen > ~/dotfiles/system/pkglist-pacman.txt

# AUR'dan kurulan paketlerin listesini dosyaya yazar
pacman -Qqem > ~/dotfiles/system/pkglist-aur.txt
```

### Geri yukleme

```bash
# Listedeki resmi paketleri kurar (kurulu olanlari atlar)
sudo pacman -S --needed - < ~/dotfiles/system/pkglist-pacman.txt

# Listedeki AUR paketlerini kurar (kurulu olanlari atlar)
yay -S --needed - < ~/dotfiles/system/pkglist-aur.txt
```
