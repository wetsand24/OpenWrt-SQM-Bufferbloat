# Fix bufferbloat with SQM on OpenWrt: my settings

The exact SQM settings from my video. Lab line: 50 Mbps down / 10 Mbps up (cable-style), OpenWrt 25.12.

▶️ Video: https://youtu.be/Nee7gS_J1n8

## What you need

- A router running OpenWrt, with its WAN port connected to your modem or provider's box
- Access to its web page (LuCI, usually http://192.168.1.1) or SSH
- Your real download and upload speeds: run the Waveform test below with nothing else using the line

## Results (Waveform bufferbloat test, same PC, same line)

| | SQM off | SQM on |
|---|---|---|
| Grade | D | A+ |
| Unloaded ping | 13 ms | 12 ms |
| Download active | +29 ms | +4 ms |
| Upload active | +334 ms | +0 ms |
| Speed | 49.0 / 9.4 Mbps | 42.7 / 8.5 Mbps |

Ping to 8.8.8.8 with 8 big downloads running: up to 418 ms with SQM off, about 19 ms with SQM on.

## Install

LuCI: System > Software > Update lists, then install `luci-app-sqm`. It brings `sqm-scripts` and `kmod-sched-cake`.

Or over SSH:

```sh
apk update && apk add luci-app-sqm     # OpenWrt 25.12+
# opkg update && opkg install luci-app-sqm   # older releases
```

## Settings (Network > SQM QoS)

| Tab | Setting | My value | Yours |
|---|---|---|---|
| Basic Settings | Enable this SQM instance | ticked | |
| Basic Settings | Interface name | `eth1` (my WAN) | your WAN port |
| Basic Settings | Download speed (ingress), kbit/s | `45000` | about 90% of your download, in kbit/s (Mbps x 1000) |
| Basic Settings | Upload speed (egress), kbit/s | `9000` | about 90% of your upload |
| Queue Discipline | Queueing discipline | `cake` | |
| Queue Discipline | Queue setup script | `piece_of_cake.qos` | |
| Link Layer Adaptation | Which link layer | Ethernet with overhead | |
| Link Layer Adaptation | Per Packet Overhead (bytes) | `22` (cable / DOCSIS) | fiber, DSL: see the OpenWrt SQM guide |

The same thing as `/etc/config/sqm` is in [sqm](sqm).

## If it didn't help

- Still bad: lower both speeds by another 5% and test again.
- Lost a lot more than 10% of your speed: the router CPU may be too weak for your plan.
- High ping even when idle: that is not bufferbloat (Wi-Fi, or your provider's route).

Links: Waveform test https://www.waveform.com/tools/bufferbloat · OpenWrt SQM guide https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm
