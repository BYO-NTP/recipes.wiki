## Install

```sh
apt install -y openntpd
systemctl disable --now fake-hwclock
apt-get remove fake-hwclock -y
```

## CONFIGURE

```sh
sed -i -e '/^DAEMON_OPTS/ s|-f|-s -f|' /etc/default/openntpd
```

HELP WANTED: Something else is required here to get OpenNTPD to see /dev/ttyAMA0 as a valid source.


## References

- [OpenNTPD man pages](https://www.openntpd.org/manual.html)
