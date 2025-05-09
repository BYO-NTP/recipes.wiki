## Chuwi LarkBox X

- Boot into Windows
- Shrink 512GB partition in half
- Boot into BIOS
  - disable Secure Boot
  - disable Fast Boot
  - In boot priority, select USB, then NVME
- Boot into FreeBSD installer
  - manual partition mode
  - create freebsd-zfs partition
  - install FreeBSD

## References

- [Install FreeBSD alongside another OS](https://forums.freebsd.org/threads/uefi-gpt-dual-boot-how-to-install-freebsd-with-zfs-alongside-another-os-sharing-the-same-disk.75734/)
