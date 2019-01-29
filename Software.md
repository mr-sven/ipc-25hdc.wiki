# Custom made and modified tools

## ~~factory_mac_update~~

Due the fact that the custom MAC addresses are stored in the `config` partition of the NVRAM instead of the `factory` partition, I wrote this tool.

The tool reads the NVRAM properties `factory_mac` and `factory_wifimac` and writes them to the `factory` partition at position `0x04` for the WiFi MAC and position `0x2E` for the Ethernet MAC.

The goal is that the default kernel driver for Wifi and Ethernet will took the MAC addresses from this memory space. The supra software did the mac setting by hand via module parameters.

```BASH
Usage: factory_mac_update c - check NVRAM macs
       factory_mac_update u - update from NVRAM to factory
```

Currently it is not working, single byte writes to the MTD Device "Factory" is not working.

## gpio

The original `gpio` tool was modified to achieve the minimal functions for the IP Cam.

```BASH
Usage: gpio c <0|1> - disable or enable CAM
       gpio l <0|1> - disable or enable Wire-LED
       gpio i <0|1> - disable or enable IR LEDs
```

## strace

The `strace` tool was extende with `usb` and `uvc_xu_control` decoding functions.

Ex.:
```
ioctl(20, 0x80085504 {_IOW('U', 4, 8)}, 0x7f872af8 {uvc_xu_control(unit = 6, selector = 1, size = 8, data = 0x0c 0x00 0x00 0x00 0x00 0x00 0x00 0x00}) = 0
```

## v4l2rtspserver

To stream the H.264 video direct, the v4l2rtspserver application from the repository (https://github.com/mpromonet)/v4l2rtspserver)

The source is striped down to match the Cam features.
* removed audio
* removed codec switching (only H.264 left)
* removed multicast
* removed http server
* removed multiple input devices
* removed log4cpp
* added AIT extension

Change the frame rate will only work if the AIT extension is enabled.

```BASH
v4l2rtspserver [-Q queueSize] [-I interface] [-P RTSP port] [-u unicast url] [-c]
                  [-t timeout] [-T] [-S[duration]] [-W width] [-H height] [-F fps]
                  [-a [-m] [-f] [-i mode]] [device]
         -Q length : Number of frame queue  (default 10)
         RTSP/RTP options :
         -I addr   : RTSP interface (default autodetect)
         -P port   : RTSP port (default 8554)
         -U user:password : RTSP user and password
         -R realm  : use md5 password 'md5(<username>:<realm>:<password>')
         -u url    : unicast url (default unicast)
         -c        : don't repeat config (default repeat config before IDR frame)
         -t timeout: RTCP expiration timeout in seconds (default 65)
         V4L2 options :
         -W width  : V4L2 capture width (default 640)
         -H height : V4L2 capture height (default 480)
         -F fps    : V4L2 capture framerate (default 25)
         AIT Extension :
         -a        : enable AIT Extension
         -f        : Flip vertical
         -m        : Mirror horizontal
         -i mode   : IR Cut Mode ([0] Default; [1] Day mode; [2] Night mode)
         Devices :
         [V4L2 device] : V4L2 capture device (default /dev/video0)
```