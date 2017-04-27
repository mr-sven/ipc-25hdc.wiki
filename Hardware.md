## Baseboard
| | |
|-|-|
| **Type**        | Maginon IPC-25 HDC                   |
| **OS**          | BusyBox Linux                        |
| **Boot loader** | U-Boot                               |
| **Vendor**      | supra Foto-Elektronik-Vertriebs-GmbH |
| **GPL Source**  | http://gpl.supra-elektronik.com/     |
| **CPU**         | [Ralink RT5350F](https://wikidevi.com/wiki/Ralink_RT5350) |
| **Flash**       | Winbond W25Q64BV (64MBit, 8MByte)    |
| **RAM**         | 32 Mbyte                             |

## Camera module
| | |
|-|-|
| **Vendor**     | Unknown                                  |
| **Type**       | NIF380VX-EMI-V6                          |
| **Connection** | USB                                      |
| **USB Driver** | AIT8433 (Alpha Imaging Technology Corp.) |

## Pinout Camera Connector
| Pin     | Description                       |
|---------|-----------------------------------|
| 5V      | VCC                               |
| 5V      | VCC                               |
| DM      | USB Data Minus                    |
| DP      | USB Data Plus                     |
| GND     | Ground                            |
| LEDCTRL | IR Filter Enabled, high if active |
| GND     | Ground                            |
| LCR     | IR LED Control                    |
| RST     | Module Reset                      |

## RT5350 GPIO Pinout
| Pin | Direction | Function                               |
|----:|:---------:|----------------------------------------|
|   0 |     in    | Button on network connector socket     |
|  11 |    out    | IR-LED Enable                          |
|  12 |    out    | Enable Camera (Reset)                  |
|  13 |    out    | Yellow LED on network connector socket |
|  14 |     in    | IR-Filter active on Cam                |

## Serial Connection
The TTL level is 3.3V.

![](https://github.com/mr-sven/ipc-25hdc/raw/master/pictures/pinout.jpg)