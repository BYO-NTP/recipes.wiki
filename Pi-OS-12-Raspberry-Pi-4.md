## INSTALL

Use the Raspberry Pi imager to install Raspberry Pi OS Lite (64-bit) to a SD card. Configure the imager to add your login account and SSH key. Then insert the SD into the Pi 4 (or 5).

Note: it is _normal_ for the Pi to reboot several times as it configures itself.

## CONFIGURE

### remote login

```sh
ssh pi4
sudo su -
cat ~MY_USERNAME/.ssh/authorized_keys > ~root/.ssh/authorized_keys  # replace MY_USERNAME
exit; exit  # disconnect
ssh root@pi4
```

### localize

```sh
systemctl stop systemd-hostnamed
systemctl disable systemd-hostnamed
hostname pi4.example.com         # customize this
echo $(hostname) > /etc/hostname

echo "
Welcome to $(hostname)!
" > /etc/motd
```

For a great shell, try a well-configured `zsh`:

```sh
curl -sS https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/zsh/install.sh | sh
```

## UPDATE

```sh
apt update && apt -y upgrade
apt autoremove
```

## OPTIMIZE

If you aren't using bluetooth & WiFi, disable them entirely.

```sh
for i in avahi-daemon alsa-state bluetooth triggerhappy hciuart; do
	systemctl disable $i.service; systemctl stop $i.service;
done

apt purge -y bluez bluez-firmware modemmanager wpasupplicant
apt autoremove -y

grep '^dtoverlay=disable-bt' /boot/firmware/config.txt \
  || echo 'dtoverlay=disable-bt' >> /boot/firmware/config.txt

grep '^dtoverlay=disable-wifi' /boot/firmware/config.txt \
  || echo 'dtoverlay=disable-wifi' >> /boot/firmware/config.txt


# disable audio
grep audio=on /boot/firmware/config.txt \
  && sed -i -e 's/audio=on/audio=off/' /boot/firmware/config.txt
```

## References

- [Pi config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html#common-options)
- Jacob Deane, [Setting up a Pi the right way](https://www.jacobdeane.com/iot/2020/setting-up-a-pi-the-right-way-according-to-me/)
