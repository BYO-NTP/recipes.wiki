## INSTALL

The Pi 5 is not yet supported by FreeBSD but there's a mostly working workaround. You'll need a USB Ethernet adapter or an Ethernet hat. See details at the [FreeBSD Forums](https://forums.freebsd.org/threads/raspberry-pi-5-status.91406/page-3#post-687889). With that caveat out of the way...onwards!

Write the latest release of [FreeBSD](https://www.freebsd.org) 14 to a SD card.

```sh
export PI_IMG="FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz"
fetch https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/$PI_IMG
xzcat $PI_IMG | sudo dd of=/dev/disk4 status=progress
```

### add PI 5 support

If you're not doing this part on a macOS system, adjust /Volumes/EFI to match where the EFI partition is mounted on your OS.

- Download [rpi5-uefi](https://github.com/worproject/rpi5-uefi/releases)
- cp bcm2712-rpi-5-b.dtb RPI_EFI.fd /Volumes/EFI/
- edit /Volumes/EFI/config.txt to be this:

```ini
[all]
dtparam=audio=off,i2c_arm=on,spi=on
dtoverlay=mmc
dtoverlay=disable-bt
dtoverlay=disable-wifi
device_tree_address=0x4000

[pi4]
arm_64bit=1
hdmi_safe=1
armstub=armstub8-gic.bin
kernel=u-boot.bin

[pi5]
armstub=RPI_EFI.fd
device_tree_address=0x1f0000
device_tree_end=0x210000
framebuffer_depth=32
framebuffer_ignore_alpha=1
disable_overscan=1
usb_max_current_enable=1
```

Insert the SD card into the Pi 5 and boot onto it.

## CONFIGURE

Finish the installation by continuing from the [CONFIGURE section of the Pi 4](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Raspberry-Pi-4#configure) page.