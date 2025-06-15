## Install

Set the hostname of your Influx DB server

```sh
export INFLUX_DB_HOST=""
```

### Install FreeBSD

```sh
export TELEGRAF_CONF=/usr/local/etc/telegraf.conf
fetch -o - "https://byo-ntp.github.io/tools/telegraf/install.sh" | sh
```

### Install Linux

```sh
export TELEGRAF_CONF=/etc/telegraf/telegraf.conf
curl -sS "https://byo-ntp.github.io/tools/telegraf/install.sh" | sh
```

## Admire

Run the temperature.sh script and see how many of cpu, cpu frequency, disk, and gpu work:

```sh
/usr/local/sbin/temperature.sh all
```

```
cpu,host=pi4.example.com freq0=600
cpu,host=pi4.example.com temp0=45.764
gpu,host=pi4.example.com temp=46.2
```

The install script should have enabled those in telegraf.conf.

## Configure

Test telegraf by running it as the telegraf user:

```sh
sudo -u telegraf telegraf --config $TELEGRAF_CONF --once --debug --test
```

Make any adjustments as needed to the telegraf.conf file, until it runs without errors.

```sh
$EDITOR $TELEGRAF_CONF
```

## Start

```sh
service telegraf start
```

## References

- [telegraf](https://www.influxdata.com/time-series-platform/telegraf/)
- [Grafana](https://grafana.com)
