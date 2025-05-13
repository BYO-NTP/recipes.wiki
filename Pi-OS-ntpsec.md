
## INSTALL

```sh
apt install -y pps-tools ntpsec i2c-tools
mkdir /var/log/ntpsec && chown ntpsec:ntpsec /var/log/ntpsec
```

Optionally, the viz package enables logging and starts an Apache web server to show the graphics it generates.

```
apt install ntpsec-ntpviz
```


## CONFIGURE

```sh
sed -i -e '/^IGNORE_DHCP/ s/""/"yes"/' /etc/default/ntpsec
sed -i -e '/[0,1,3].deb/ s/^pool/#pool/' /etc/ntpsec/ntp.conf
systemctl enable ntpsec
```

### nice the ntpd process to -20 (nice -n -20)

```sh
vim /usr/libexec/ntpsec/ntp-systemd-wrapper
```


## References

- NTPsec
  - [Miscellaneous Commands and Options](https://docs.ntpsec.org/latest/miscopt.html)
  - [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
  - [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
  - [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
