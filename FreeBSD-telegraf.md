## INSTALL

```sh
export INFLUX_DB_HOST="" # set this!
TOOLS_URI="https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools"
fetch -o - "$TOOLS_URI/telegraf/install.sh" | sh
```

Run the temperature.sh script and see many of cpu, cpu frequency, disk, and gpu work:

```sh
# /usr/local/sbin/temperature.sh all
cpu,host=pi4.example.com freq0=600
cpu,host=pi4.example.com temp0=45.764
gpu,host=pi4.example.com temp=46.2
```

The install script should have enabled those in telegraf.conf.

## CONFIGURE

Test telegraf by running it as the telegraf user:

```sh
sudo -u telegraf telegraf --config /usr/local/etc/telegraf.conf --once --debug --test
```

Make any adjustments as needed to the telegraf.conf file, until it runs without errors.

```sh
$EDITOR /usr/local/etc/telegraf.conf
```

Then enable and start it.

```sh
service telegraf start
```
