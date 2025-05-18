## INSTALL

Write the latest release of [FreeBSD](https://www.freebsd.org) 14 to a SD card. Change `/dev/disk4` to the apex of the SD card disk (ie, not a partition) mounted on your system.

```sh
export PI_IMG="FreeBSD-14.2-RELEASE-arm64-aarch64-RPI.img.xz"
fetch https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/$PI_IMG
xzcat $PI_IMG | sudo dd of=/dev/disk4 status=progress
```

Insert the SD card into the Pi 4b and boot onto it.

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
sysrc hostname=$(hostname)
echo "
Welcome to $(hostname)!
" > /etc/motd.template
service motd onestart

ntpdate pool.ntp.org
test -e /etc/localtime || tzsetup
```

Disable ttys we don't need:

```sh
sed -i '' -e '/^ttyv[2-7]/ s/onifexists/off/' /etc/ttys
kill -HUP 1
```

For a great shell, try a well-configured `zsh`:

```sh
fetch -o - https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/zsh/install.sh | sh
```

Add this to config.txt so my HD KVM switch works better:

```ini
# avoid USB resets
usb_max_current_enable=1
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

- FreeBSD [14.2 download images](https://download.freebsd.org/releases/arm64/aarch64/ISO-IMAGES/14.2/)
- [Zsh + Starship](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-zsh-starship)
- [Linux/FreeBSD + DTS overlay](https://mywushublog.com/2020/04/stratum-1-raspberry-pi-time-server/)
