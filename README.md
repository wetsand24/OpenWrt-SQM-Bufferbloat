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
| Link Layer Adaptation | Per Packet Overhead (bytes) | `22` (cable / DOCSIS, [why](#why-22-bytes-of-overhead)) | fiber, DSL: see the OpenWrt SQM guide |

The same thing as `/etc/config/sqm` is in [sqm](sqm).

### Why 22 bytes of overhead

The shaper has to know how big each packet really is on the line, not just the IP packet. A cable (DOCSIS) modem adds 18 bytes to every packet:

| Part | Bytes |
|---|---|
| Destination MAC address | 6 |
| Source MAC address | 6 |
| EtherType | 2 |
| Checksum (FCS) | 4 |
| **DOCSIS total** | **18** |
| Possible VLAN tag from your provider | +4 |
| **What I set** | **22** |

OpenWrt's SQM guide recommends 18 + 4 = 22 for cable. Setting it a few bytes too high only costs a tiny bit of speed; setting it too low lets bufferbloat come back when the line is full of small packets (games, calls). Fiber, DSL and VDSL use different numbers: see the overhead section in [OpenWrt's SQM Details](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm-details).

## If it didn't help

- Still bad: lower both speeds by another 5% and test again.
- Lost a lot more than 10% of your speed: the router CPU may be too weak for your plan.
- High ping even when idle: that is not bufferbloat (Wi-Fi, or your provider's route).

Links: Waveform test https://www.waveform.com/tools/bufferbloat · OpenWrt SQM guide https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm-details
