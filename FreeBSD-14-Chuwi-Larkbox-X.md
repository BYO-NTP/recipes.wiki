## Chuwi LarkBox X

## INSTALL FreeBSD

(from memory)

- Boot into Windows
- Shrink 512GB partition in half
- Boot into BIOS
  - disable Secure Boot
  - disable Fast Boot
  - In boot priority, select USB, then NVME
- Boot into FreeBSD installer on a USB thumb drive
  - manual partition mode
  - create freebsd-zfs partition
  - install FreeBSD

## UPDATE FreeBSD

```sh
freebsd-update fetch install
```

### switch pkg repo to latest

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

## References

- [Install FreeBSD alongside another OS](https://forums.freebsd.org/threads/uefi-gpt-dual-boot-how-to-install-freebsd-with-zfs-alongside-another-os-sharing-the-same-disk.75734/)
