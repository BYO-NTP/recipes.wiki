## Install

### Freebsd

```sh
pkg install openntpd
```

### Linux

```sh
apt install -y openntpd
sed -i -e '/^DAEMON_OPTS/ s|-f|-s -f|' /etc/default/openntpd
systemctl disable --now fake-hwclock
apt-get remove fake-hwclock -y
```

## CONFIGURE

FreeBSD & Linux users get to skip adding any sensors to OpenNTPD as it open supports GPS units via the OpenBSD sensors implementation.

## References

- [OpenNTPD](https://www.openntpd.org/)
- [OpenNTPD man pages](https://www.openntpd.org/manual.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
