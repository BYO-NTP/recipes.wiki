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

Linux users get to skip adding any sensors to OpenNTPD as it seems to require the OpenBSD sensors implementation.

## References

- [OpenNTPD man pages](https://www.openntpd.org/manual.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)