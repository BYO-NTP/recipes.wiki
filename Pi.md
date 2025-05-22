
## Raspberry Pi

### Model Info

```sh
cat /sys/firmware/devicetree/base/model
```

### UARTs

UART is fancy term for a serial port. In the olden days, we used serial ports to connect to modems and get on the internet.

and settings for them

| UART            | Pi 4              | Pi 5     | /dev/____   | Overlays |
|-----------------|-------------------|----------|-------------|----------|
| UART0           | PL011             | PL011    | ttyAMA0     | uart0    |
| UART1           | mini UART (ttyS0) | PL011    |             | uart1    |
| UART2           | PL011             | PL011    |             | uart2    |
| UART3           | PL011             | PL011    |             | uart3    |
| UART4           | PL011             | PL011    |             | uart4    |
| UART5           | PL011             |          |             | uart5    |
| USB serial      |                   |          | ttyACM0     |          |
| Primary/console | UART1             | ttyAMA10 | serial0     |          |
| Secondary/BT    | UART0             | <dedicated> | serial1 |          |

## Settings

- miniuart-bt: Switches Bluetooth to mini UART, makes UART0 the primary. **DONT** use unless you *need* bluetooth.
- disable-bt: Disables Bluetooth, makes UART0 the primary. Use with `systemctl disable hciuart`
- enable_uart: Default values for Pi 4 (0) and Pi 5 (1)

## REFERENCE

- wikipedia [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)
