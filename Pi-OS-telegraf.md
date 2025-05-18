## INSTALL

```sh
export INFLUX_DB_HOST="" # set this!
TOOLS_URI="https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools"
fetch -sSo "$TOOLS_URI/telegraf/install.sh" | sh
```

## ADMIRE

Run the temperature.sh script and see how many of cpu, cpu frequency, disk, and gpu work:

```sh
# /usr/local/sbin/temperature.sh all
cpu,host=pi4.example.com freq0=600
cpu,host=pi4.example.com temp0=45.764
gpu,host=pi4.example.com temp=46.2
```

The install script should have enabled those already in telegraf.conf.

## CONFIGURE

Test telegraf:

```sh
sudo -u telegraf telegraf --config /etc/telegraf/telegraf.conf --once --debug --test
```

Make any necessary changes:

```sh
$EDITOR /etc/telegraf/telegraf.conf
```

Then start it up:

```sh
service telegraf start
```
