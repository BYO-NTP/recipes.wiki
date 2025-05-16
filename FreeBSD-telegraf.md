## Install

```sh
fetch -o /root/temperature.sh https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/temperature.sh
chmod 755 /root/temperature.sh
chmod +x /root
chmod +x /root/temperature.sh
pkg install -y telegraf smartmontools lsof sudo
```

Run the temperature.sh script and see many of cpu, cpu frequency, disk, and gpu work:

```sh
/root/temperature.sh all
cpu,host=pi4.example.com freq0=600
cpu,host=pi4.example.com temp0=45.764
gpu,host=pi4.example.com temp=46.2
```


## CONFIGURE

```sh
fetch -o /usr/local/etc/telegraf.conf https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/telegraf.conf
sed -i -e "/hostname/ s/time.example.com/$(hostname)/" /usr/local/etc/telegraf.conf
vi /usr/local/etc/telegraf.conf
```

Change the INFLUX_SERVER to the IP of your influxdb server and uncomment either the chrony or ntpq stanzas.

```sh
pkg install -y sudo
cat > /usr/local/etc/sudoers.d/telegraf << EOF
telegraf ALL=(ALL) NOPASSWD: /sbin/pfctl -s info
telegraf ALL=(ALL) NOPASSWD: /bin/ps
telegraf ALL=(ALL) NOPASSWD: /usr/local/sbin/ntpctl
telegraf ALL=(ALL) NOPASSWD: /usr/local/sbin/smartctl
EOF

sudo -u telegraf telegraf --config /usr/local/etc/telegraf.conf --once --debug --test
```

Make any adjustments as needed to the telegraf.conf file, until it runs without errors. Then enable and start it.

```sh
sysrc telegraf_enable=YES
service telegraf start
```