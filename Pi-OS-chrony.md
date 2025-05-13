## Install [gpsd](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-gpsd)

## Install chrony

```sh
test -d /etc/chrony || mkdir /etc/chrony

cat > /etc/chrony/chrony.conf <<EOCR
server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst

# REFCLOCK(s) here

keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony

log tracking measurements statistics
logdir /var/log/chrony

maxupdateskew 100.0
rtcsync
makestep 1 3
leapsectz right/UTC
EOCR

apt install -y chrony
```

## References

- [chrony](https://chrony-project.org)
- [chrony.conf](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)