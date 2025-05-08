## INSTALL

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
dtparam=audio=on,i2c_arm=on,spi=on
dtoverlay=mmc
dtoverlay=disable-bt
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

### remote login

Set up root user w/ssh key access and disable password logins.

```sh
ssh-copy-id -i ~/.ssh/id_ed25519 freebsd@pi4  # pass: freebsd
ssh freebsd@pi4
su -  # password: root
passwd root  # set the root password
mv /home/freebsd/.ssh /root/ && chown -R root:wheel /root/.ssh
sysrc sshd_flags="-o PermitRootLogin=without-password -o KbdInteractiveAuthentication=no"
service sshd restart
exit; exit  # disconnect
ssh root@pi4
rmuser -y freebsd
```

### localize

```sh
hostname pi4.example.com  # customize this!
sed -i -e "/^hostname/ s/generic/$(hostname)/" /etc/rc.conf
echo "
Welcome to $(hostname)!
" > /etc/motd.template
service motd onestart

ntpdate pool.ntp.org
test -e /etc/localtime || tzsetup
```

## UPDATE FreeBSD

```sh
freebsd-update fetch install
```

### switch pkg repo to latest

This is a preference. The default quarterly updates with only security patches is a good default for production. To get more frequent package updates, switch to latest.

```sh
mkdir -p /usr/local/etc/pkg/repos
cat > /usr/local/etc/pkg/repos/FreeBSD.conf <<EOF 
FreeBSD: {
  url: "pkg+http://pkg.FreeBSD.org/\${ABI}/latest"
}
EOF
pkg upgrade -y
```

## References

- [FreeBSD](https://www.freebsd.org)
  - [14.2 download images](https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/)
- PPS
  - [man ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom)
- UART
  - FTDI FT232R - [man uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
