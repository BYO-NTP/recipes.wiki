## INSTALL FreeBSD to a SD card

```sh
fetch https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz
xzcat FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz | sudo dd of=/dev/disk4 status=progress
```
Once the image is written to the SD card, boot your Pi 4b onto it.


***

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

- PPS
  - [man ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom)
- UART
  - FTDI FT232R - [man uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
