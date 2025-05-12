## INSTALL

```sh
curl --silent --location -O https://repos.influxdata.com/influxdata-archive.key && \
echo "943666881a1b8d9b849b74caebf02d3465d6beb716510d86a39f6c8e8dac7515  influxdata-archive.key" | \
  sha256sum -c - && cat influxdata-archive.key | gpg --dearmor | \
  sudo tee /etc/apt/trusted.gpg.d/influxdata-archive.gpg > /dev/null && \
echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main' | \
  sudo tee /etc/apt/sources.list.d/influxdata.list
sudo apt-get update && sudo apt-get install telegraf
```

To track several temperatures (cpu, gpu, disk, & cpu frequency):

```
fetch -o /root/temperature.sh https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/temperature.sh
chmod +x /root /root/temperature.sh
```

Run the temperature.sh script and see how many of cpu, cpu frequency, disk, and gpu work:

```sh
# /root/temperature.sh all
cpu,host=pi4.example.com freq0=600
cpu,host=pi4.example.com temp0=45.764
gpu,host=pi4.example.com temp=46.2
```

## CONFIGURE

```sh
sed -i -e '/LimitMEMLOCK/ s/Limit/#Limit/' /etc/systemd/system/multi-user.target.wants/telegraf.service
systemctl daemon-reload

apt install -y sudo
cat > /etc/sudoers.d/telegraf << EOF
telegraf ALL=(ALL) NOPASSWD: /usr/bin/vcgencmd
telegraf ALL=(ALL) NOPASSWD: /bin/ps
telegraf ALL=(ALL) NOPASSWD: /usr/sbin/ntpctl
telegraf ALL=(ALL) NOPASSWD: /usr/sbin/smartctl
EOF

echo 'TELEGRAF_OPTS="--debug"' > /etc/default/telegraf
curl -o /etc/telegraf/telegraf.conf https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/telegraf.conf
sed -i -e "/hostname/ s/time.example.com/$(hostname)/" /etc/telegraf/telegraf.conf
$EDITOR /etc/telegraf/telegraf.conf
```

Change the INFLUX_SERVER to the IP of your influxdb server and uncomment either the chrony or ntpq stanzas.

```sh
sudo -u telegraf telegraf --config /etc/telegraf/telegraf.conf --once --debug --test
service telegraf start
```
