**PLEASE ADVISE THIS IS NOT MY GUIDE, IM SAVING A COPY IN MY REPOSITORY**
### Format the Hard Drive
```
fdisk -l
fdisk /dev/sda
```
`d` and `enter` to delete partitions, then create new partitions with `n`. 
1st partion: `+512M` and `t` & `1` for EFI systems
`w` to write
```
mkfs.fat -F32 /dev/sda1
```
```
mkfs.ext4 /dev/sda2
```
### Mount the 2nd partition, install the base firmware
```
mount /dev/sda2 /mnt
pacstrap /mnt base linux linux-firmware nano
```
### generate fstab and chroot
```
genfstab -U /mnt /mnt/etc/fstab
arch-chroot /mnt
```
### first-time setups (Change password, Setup Language , Time & Date, Hostname)
```
passwd
nano /etc/locale.gen
```
Uncomment `#` `en_US.UTF-8 UTF-8`
```
locale-gen
echo LANG=en_US.UTF-8 > /etc/locale.conf
export LANG=en_US.UTF-8
timedatectl list-timezones
timedatectl set-timezone America/Toronto
echo Lenovo > /etc/hostname
```  
### Setup a Host File
```
nano /etc/hosts
```
```
127.0.0.1   localhost
::1         localhost
127.0.1.1   Lenovo
```
### Setup Bootloader
```
mkdir /boot/efi
mount /dev/sda1 /boot/efi
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --bootloader-id=ARCH --efi-directory=/boot/efi
grub-mkconfig -o /boot/grub/grub.cfg
```
```
cd boot
cd efi
cd EFI
mkdir boot
cd ARCH
cp grubx64.efi ../boot/bootx64.efi
```
### Setup Xorg and Desktop Environment
```
pacman -S xorg
pacman -S 

