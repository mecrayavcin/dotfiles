---
id: nvidia-guc-yonetimi
aliases:
  - "nvidia power"
  - "nvidia guc tasarrufu"
tags:
  - arch
  - nvidia
  - guc
---

# Nvidia Dinamik Guc Yonetimi

Amac: kullanilmadigi zamanlarda Nvidia ekran kartinin uykuya gecmesini saglamak, boylece pil omrunu uzatmak ve isiyi dusurmek.

Dort asamadan olusuyor. Sirayla uygula.

---

## 1. Asama: Dinamik guc yonetimini acma

```bash
# Nvidia surucusune "ince ayarli dinamik guc yonetimi" (0x02) secenegini verir
echo 'options nvidia NVreg_DynamicPowerManagement=0x03' | sudo tee /etc/modprobe.d/nvidia-pm.conf
```

---

## 2. Asama: udev kurallari

```bash
# Guc yonetimi kurallarini yazacagimiz dosyayi acar
sudo nvim /etc/udev/rules.d/80-nvidia-pm.rules
```

Dosyanin icine sunlari yapistir. Her blogun ustundeki satir ne yaptigini aciklar:

```text
# Varsa Nvidia USB xHCI denetleyici aygitlarini kaldir
ACTION=="add", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x0c0330", ATTR{power/control}="auto", ATTR{remove}="1"

# Varsa Nvidia USB Type-C UCSI aygitlarini kaldir
ACTION=="add", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x0c8000", ATTR{power/control}="auto", ATTR{remove}="1"

# Varsa Nvidia ses aygitlarini kaldir
ACTION=="add", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x040300", ATTR{power/control}="auto", ATTR{remove}="1"

# Surucu baglaninca Nvidia VGA/3D denetleyicilerinde runtime guc yonetimini ac
ACTION=="bind", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x030000", TEST=="power/control", ATTR{power/control}="auto"
ACTION=="bind", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x030200", TEST=="power/control", ATTR{power/control}="auto"

# Surucu ayrilinca ayni aygitlarda runtime guc yonetimini kapat
ACTION=="unbind", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x030000", TEST=="power/control", ATTR{power/control}="on"
ACTION=="unbind", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x030200", TEST=="power/control", ATTR{power/control}="on"
```

---

## 3. Asama: LTS cekirdek ve surucu

```bash
# LTS cekirdegini ve ona uygun Nvidia acik kaynak surucusunu kurar
sudo pacman -S linux-lts nvidia-open-lts

# GRUB menusunu yeniden uretir (LTS cekirdek secenek olarak eklenir)
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 4. Asama: Servisi durdurma ve yeniden baslatma

```bash
# Fan kontrol servisini durdurur ve acilista baslamasini kapatir (GPU'yu surekli uyandirmasin diye)
sudo systemctl disable --now nbfc_service

# initramfs imajlarini yeniden olusturur
sudo mkinitcpio -P

# Bilgisayari yeniden baslatir
sudo reboot
```

> [!tip]
> Acilista GRUB menusunden **LTS cekirdegini** secmeyi unutma.

---

## Kontrol

```bash
# Nvidia kartinin guc durumunu gosterir
cat /proc/driver/nvidia/gpus/0000:01:00.0/power

# Kartin runtime durumunu gosterir (suspended ise kart uykuda demektir)
cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status
```

> [!note]
> `0000:01:00.0` bilgisayarina gore farkli olabilir. Dogru adresi `lspci | grep -i nvidia` ile bulabilirsin.

Kontrol bittikten sonra fan servisini tekrar acabilirsin:

```bash
# Fan kontrol servisini hemen baslatir ve acilista calisacak sekilde acar
sudo systemctl enable --now nbfc_service
```

Baglantili not: [[arch-kurulum]] (fan kontrol bolumu)
