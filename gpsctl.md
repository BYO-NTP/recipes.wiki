gpsctl is a small cli program maintained by Phil Randal that programs a u-blox based GNSS receiver based on settings in a config file.

## INSTALL

```sh
cd
git clone https://github.com/philrandal/gpsctl
cd gpsctl
./build.sh
sudo cp gpsctl /usr/local/bin
sudo cp etc/gpsctl.conf /etc/gpsctl.conf
```

## CONFIGURE

```sh
cd
curl -o gpsctl.conf https://byo-ntp.github.io/tools/gpsctl/gpsctl-u8.conf
$EDITOR gpsctl.conf
```

## References

- gpsctl
  - [Install & Usage](https://www.philrandal.co.uk/blog/archives/2019/04/entry_213.html)
  - [github repo](https://github.com/philrandal/gpsctl/)
- suggested [gpsctl.conf](https://github.com/BYO-NTP/recipes/wiki/gpsctl.conf)
