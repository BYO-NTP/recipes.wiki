## CONFIGURE

### HOSTNAME

```sh
hostname pi4.example.com
sysrc hostname=$(hostname)
echo "
Welcome to $(hostname)!
" > /etc/motd.template
service motd onestart
```

### CLOCK

```sh
ntpdate pool.ntp.org
test -e /etc/localtime || tzsetup
```

### TTYS

Disable needless ttys:

```sh
sed -i '' -e '/^ttyv[2-7]/ s/onifexists/off/' /etc/ttys
kill -HUP 1
```

### PKG LATEST

This is a preference. The default quarterly updates with only security patches is a good default for production. To get more frequent package updates, switch to latest.

```sh
mkdir -p /usr/local/etc/pkg/repos
cat > /usr/local/etc/pkg/repos/FreeBSD.conf <<EOF
FreeBSD: {
  url: "pkg+http://pkg.FreeBSD.org/\${ABI}/latest"
}
EOF
pkg upgrade -y
```

### CURL

```sh
pkg install -y curl
```

This is primarily so the documentation doesn't need scores of "If Linux ... elif FreeBSD ... elif Darwin" blocks. The build scripts use curl as a platform independent URL fetcher. Once the NTP server is installed, curl can be deleted.

### ZSH

For a great shell, try a well-configured `zsh` with starship:

```sh
fetch -o - https://byo-ntp.github.io/tools/zsh/install.sh | sh
```

## UPDATE

```sh
freebsd-update fetch install
```

## References

- FreeBSD [home page](https://www.freebsd.org)
  - [Download](https://www.freebsd.org/where/)
  - FreeBSD Handbook, [ports](https://docs.freebsd.org/en/books/handbook/ports/)

### PORTS

Usually not needed, but for reference, here's how to install the ports tree:

```sh
pkg install -y git-lite
git clone https://github.com/freebsd/freebsd-ports.git /usr/ports/
```

