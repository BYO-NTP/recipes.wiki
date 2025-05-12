## Install

```sh
apt install -y openntpd
```

## CONFIGURE

```sh
sed -i -e '/^DAEMON_OPTS/ s|-f|-s -f|' /etc/default/openntpd
```



## References

- [OpenNTPD man pages](https://www.openntpd.org/manual.html)
