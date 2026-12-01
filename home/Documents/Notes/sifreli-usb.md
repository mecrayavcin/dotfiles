---
id: sifreli-usb
aliases:
  - sifreli usb
  - luks usb
tags:
  - linux
  - usb
  - sifreleme
---

# Sifreli USB Hazirlama (LUKS)

USB bellegi LUKS ile sifreleyip ext4 olarak bicimlendirme adimlari.

> [!danger]
> Bu islem USB'deki **tum veriyi siler**. Komutlardaki `/dev/sda` yerine kendi USB'nin adini yazdigindan emin ol. Yanlis diski secersen bilgisayarin diski silinir.

---

## 1. Hazirlik

```bash
# Diskleri ve bolumleri listeler (USB'nin adini bulmak icin: TRAN sutunu usb olan satir)
lsblk -o NAME,SIZE,TYPE,TRAN,MOUNTPOINT,MODEL

# USB'nin bagli bolumlerini ayirir (bagli degilse hata mesaji gizlenir)
sudo umount /dev/sda1 /dev/sda2 2>/dev/null

# USB uzerindeki tum dosya sistemi imzalarini siler
sudo wipefs -a /dev/sda
```

---

## 2. Bolum olusturma

```bash
# GPT bolum tablosu olusturur ve diskin tamamini kaplayan tek bir bolum acar
sudo parted /dev/sda --script mklabel gpt mkpart primary 1MiB 100%
```

---

## 3. Sifreleme

```bash
# Olusan bolumu LUKS ile sifreler (sifreyi belirle, onay sorusuna buyuk harfle YES yaz)
sudo cryptsetup luksFormat /dev/sda1

# Sifreli bolumu "usbcrypt" adiyla acar (sifreyi girmen gerekir)
sudo cryptsetup open /dev/sda1 usbcrypt
```

---

## 4. Bicimlendirme ve baglama

```bash
# Acilan sifreli aygiti ext4 olarak bicimlendirir ve etiketini USBSECURE yapar
sudo mkfs.ext4 -L USBSECURE /dev/mapper/usbcrypt

# Baglama klasorunu olusturur
sudo mkdir -p /mnt/usbsecure

# Sifreli aygiti bu klasore baglar
sudo mount /dev/mapper/usbcrypt /mnt/usbsecure

# Klasorun sahibini kendi kullanicin yapar (sudo olmadan dosya yazabilmen icin)
sudo chown "$USER:$USER" /mnt/usbsecure
```

Artik `/mnt/usbsecure` icine dosya kopyalayabilirsin.

---

## 5. Isin sonunda guvenle kapatma

```bash
# Baglantiyi ayirir
sudo umount /mnt/usbsecure

# Sifreli aygiti kapatir (USB'yi cikarmadan once mutlaka yap)
sudo cryptsetup close usbcrypt
```

---

## Sonradan tekrar kullanma

Bicimlendirme sadece ilk seferde yapilir. Sonraki kullanimlarda sadece ac ve bagla:

```bash
# Sifreli bolumu acar (sifre sorar)
sudo cryptsetup open /dev/sda1 usbcrypt

# Baglar
sudo mount /dev/mapper/usbcrypt /mnt/usbsecure
```

Kullanim bitince yukaridaki 5. bolumdeki `umount` ve `close` komutlarini calistir.
