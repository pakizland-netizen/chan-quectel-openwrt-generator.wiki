opkg update
opkg install block-mount kmod-fs-ext4 e2fsprogs fdisk
opkg install kmod-sdhci kmod-sdhci-mt7620

ls -l /dev/sd* /dev/mmcblk*

mkfs.ext4 -F /dev/mmcblk0p1
mkdir -p /tmp/cproot
mount /dev/mmcblk0p1 /tmp/cproot
tar -C /overlay -cvf - . | tar -C /tmp/cproot -xf -
umount /tmp/cproot
block detect > /etc/config/fstab
uci set fstab.@mount[0].target='/overlay'
uci set fstab.@mount[0].enabled='1'
uci commit fstab
/etc/init.d/fstab enable
reboot
