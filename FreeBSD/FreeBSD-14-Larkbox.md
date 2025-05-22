| date | server | os |
| ---- | ------ | --- |
| 2025 | [Chuwi Larkbox X](https://us.chuwi.com/products/larkbox-x) | [FreeBSD](https://www.freebsd.org) 14.2 |

## INSTALL

(from memory)

- Boot into Windows
- Shrink 512GB partition in half
- Boot into BIOS
  - disable Secure Boot
  - disable Fast Boot
  - In boot priority, select USB, then NVME
- Boot into FreeBSD installer on a USB thumb drive
  - manual partition mode
  - create freebsd-zfs partition
  - install FreeBSD
  - create a user, so you can log in remotely (root cannot, yet)

## CONFIGURE

### remote login

Set up root user w/ssh key access and disable password logins.

```sh
ssh-copy-id -i ~/.ssh/id_ed25519 matt@chuwi  # change matt to your username
ssh matt@chuwi
su -
passwd root  # set the root password
cp -r ~matt/.ssh /root/ && chown -R root:wheel /root/.ssh
sysrc sshd_flags="-o PermitRootLogin=without-password -o KbdInteractiveAuthentication=no"
service sshd restart
exit; exit  # disconnect
ssh root@pi4
```

### enable re1

The 2.5Gb NIC will be recognized with the newer driver:

```sh
pkg install -y realtek-re-kmod
cat >> /boot/loader.conf <<EOSYS
if_re_load="YES"
if_re_name="/boot/modules/if_re.ko"
hw.re.max_rx_mbuf_sz="2048"
EOSYS

DISABLED="$(grep ^ifconfig_re0= /etc/rc.conf | grep txsum)"
if [ -z "$DISABLED" ]; then
  ifconfig re0 -rxcsum -txcsum -rxcsum6 -txcsum6
  ifconfig re1 -rxcsum -txcsum -rxcsum6 -txcsum6
  sed -i '' -e '/^ifconfig_re0=/ s/"$/ -rxcsum -txcsum -lro"/' /etc/rc.conf
fi

DISABLED="$(grep ^ifconfig_re0_ipv6 /etc/rc.conf | grep sum6)"
if [ -z "$DISABLED" ]; then
  sed -i '' -e '/^ifconfig_re0_ipv6/ s/"$/ -rxcsum6 -txcsum6"/' /etc/rc.conf
fi
```

### disable wifi

```sh
sysrc devmatch_blocklist="if_iwlwifi iwlwifi if_iwlwifi-Qu-b0-hr-b0 if_iwlwifi-Qu-c0-hr-b0 if_iwlwifi-QuZ-a0-hr-b0 if_iwlwifi-so-a0-hr-b0"
```

### update

```sh
freebsd-update fetch install
reboot
```

### localize

```sh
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

### Install and configure zsh

```sh
curl -sS https://byo-ntp.github.io/tools/zsh/install.sh | sh
```

### Add ports

If needed, install the ports tree:

```sh
pkg install -y git-lite
git clone https://github.com/freebsd/freebsd-ports.git /usr/ports/
```

## References

- [Install FreeBSD alongside another OS](https://forums.freebsd.org/threads/uefi-gpt-dual-boot-how-to-install-freebsd-with-zfs-alongside-another-os-sharing-the-same-disk.75734/)
