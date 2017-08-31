# Custom made and modified tools

## factory_mac_update

Due the fact that the custom MAC addresses are stored in the `config` partition of the NVRAM instead of the `factory` partition, I wrote this tool.

The tool reads the NVRAM properties `factory_mac` and `factory_wifimac` and writes them to the `factory` partition at position `0x04` for the WiFi MAC and position `0x2E` for the Ethernet MAC.

The goal is that the default kernel driver for Wifi and Ethernet will took the MAC addresses from this memory space. The supra software did the mac setting by hand via module parameters.

```BASH
Usage: factory_mac_update c - check NVRAM macs
       factory_mac_update u - update from NVRAM to factory
```

## gpio

The original `gpio` tool was modified to achieve the minimal functions for the IP Cam.

```BASH
Usage: gpio c <0|1> - disable or enable CAM
       gpio l <0|1> - disable or enable Wire-LED
       gpio i <0|1> - disable or enable IR LEDs
```
