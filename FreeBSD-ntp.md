## INSTALL

FreeBSD has included the reference ntp daemon and PPS kernel support since the FreeBSD 3 release in 1998.

## UPGRADE

A newer version of ntp may be available in the ports tree. To check:

```sh
😈 root@pi4:~ ❯ ntpd --version
ntpd 4.2.8p18-a (1)
😈 root@pi4:~ ➜ pkg search ^ntp-
ntp-4.2.8p18_4                 The Network Time Protocol Distribution
```

To update/upgrade:

```sh
pkg install -y ntp
sysrc ntpd_program=/usr/local/sbin/ntpd
sysrc ntpdate_program=/usr/local/sbin/ntpdate
```

## CONFIGURE

```sh
sysrc ntpd_enable=YES
ntpdate pool.ntp.org
service ntpd restart
```

