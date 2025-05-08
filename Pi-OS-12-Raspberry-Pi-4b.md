## INSTALL

Use the Raspberry Pi imager to install Raspberry Pi OS Lite (64-bit) to a SD card.

Use the imager tool to add your login account and SSH key.

## CONFIGURE

### remote login

```sh
ssh pi5
sudo su -
cat ~MY_USERNAME/.ssh/authorized_keys > ~root/.ssh/authorized_keys
exit; exit  # disconnect
ssh root@pi5
```

### localize

```sh
systemctl stop systemd-hostnamed
systemctl disable systemd-hostnamed
hostname pi5.home.simerson.net
echo $(hostname) > /etc/hostname
```

## UPDATE

```sh
apt update
apt upgrade
apt autoremove
```


## References

- [Pi config.txt](https://www.raspberrypi.com/documentation/computers/config_txt.html#common-options)
