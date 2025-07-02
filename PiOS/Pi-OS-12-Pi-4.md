| date | server | os |
| ---- | ------ | --- |
| 2025 | [Raspberry Pi 4](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) | [Pi OS](https://www.raspberrypi.com/software/) 12 |

## Install OS

Use the Raspberry Pi imager to install Raspberry Pi OS Lite (64-bit) to a SD card. Configure the imager to add your login account and SSH key. Then insert the SD into the Pi 4 (or 5).

Note: it is _normal_ for the Pi to reboot several times as it configures itself.

## Configure

### remote login

```sh
ssh pi4
sudo su -
# customize this!
cat ~MY_USERNAME/.ssh/authorized_keys > ~root/.ssh/authorized_keys
exit; exit  # disconnect
ssh root@pi4
```

### serverize

Set your Pi's FQDN:

```sh
systemctl stop systemd-hostnamed
systemctl disable systemd-hostnamed
hostnamectl set-hostname pi4.example.com
```
----
Shortcut: do everything below here with a lot less copy/paste!

```sh
curl -sS https://byo-ntp.github.io/tools/pi5/install.sh | sh
curl -sS https://byo-ntp.github.io/tools/zsh/install.sh | sh
```
----

Make it permanent:

```sh
echo $(hostname) > /etc/hostname

echo "
Welcome to $(hostname)!
" > /etc/motd
```

## Update

```sh
apt update && apt -y upgrade
apt autoremove -y
```

## Optimize

We're about to have Stratum 1, we have no use for timesyncd:

```sh
systemctl disable systemd-timesyncd.service
```

If you aren't using bluetooth, disable it entirely.

```sh
for i in alsa-state bluetooth triggerhappy hciuart; do
	systemctl stop $i.service; systemctl disable $i.service
done

apt purge -y bluez bluez-firmware modemmanager
grep -q '^dtoverlay=disable-bt' /boot/firmware/config.txt \
  || echo 'dtoverlay=disable-bt' >> /boot/firmware/config.txt
```

If you aren't using Wifi, banish it too:

```sh
apt purge -y wpasupplicant
grep -q '^dtoverlay=disable-wifi' /boot/firmware/config.txt \
  || echo 'dtoverlay=disable-wifi' >> /boot/firmware/config.txt
```

Disable audio too:

```sh
grep -q audio=on /boot/firmware/config.txt \
  && sed -i -e 's/audio=on/audio=off/' /boot/firmware/config.txt
```

Since this is a server with a static IP, we don't need Zeroconf:

```sh
systemctl disable avahi-daemon.service
systemctl stop avahi-daemon.service
apt purge -y avahi-daemon
apt autoremove -y
```

For a great shell, try a well-configured `zsh` + starship:

```sh
curl -sS https://byo-ntp.github.io/tools/zsh/install.sh | sh
```

## References

- [Pi Optimizations](https://github.com/BYO-NTP/recipes/wiki/Pi#OPTIMIZATION)
- [Pi config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html#common-options)
- Jacob Deane, [Setting up a Pi the right way](https://www.jacobdeane.com/iot/2020/setting-up-a-pi-the-right-way-according-to-me/)
