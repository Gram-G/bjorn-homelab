# Session 001: Setup and First Scans

**Date:** 2026-04-30
**Goal:** Install Bjorn on a Raspberry Pi and run the first scans of my home network
**Permission:** Every device tested was mine, on my own home network.

Bjorn is an open source tool I did not write: https://github.com/infinition/Bjorn

Network addresses and device names are left out on purpose.

## Environment

- Device: Raspberry Pi Zero 2 W with a Waveshare 2.13inch e-Paper HAT V4
- OS: Raspberry Pi OS Lite 32-bit
- Kernel: 6.12.75+rpt-rpi-v7
- Tools: Bjorn, nmap, wireshark-common, tcpdump, net-tools

## Setup

1. Flashed a fresh OS with Raspberry Pi Imager
2. Enabled SSH in the Imager settings
3. Turned off WiFi power management in rc.local and confirmed it was off with `iwconfig`
4. Set a static IP address in dhcpcd.conf
5. Updated system packages (4 upgraded)
6. Installed nmap, wireshark-common, tcpdump and net-tools
7. Added the Pi's user account to the wireshark group
8. Cloned and installed Bjorn from GitHub
9. Fixed two Python 3.13 compatibility problems:
   - Updated Pillow from 9.4.0 to 10.4.0 in `requirements.txt`
   - Installed `legacy-cgi` system-wide to replace the removed `cgi` module
10. Confirmed the Bjorn service was running
11. Confirmed the e-Paper screen displayed correctly

## Manual Nmap scan

Command: `sudo nmap -sn <home network>`

- Hosts found: 9
- Scan time: 3.63 seconds

## Bjorn scan

- Hosts found: 10 (one more device appeared during the session)
- Hosts alive: 9

| Device | Open ports |
|---|---|
| Router | 22, 53, 80, 443 |
| File server | 22, 53, 80, 139, 443, 445 |
| TV | 8080 |
| Raspberry Pi running Bjorn | 22 |

## Login attempts

| Target | Service | Result |
|---|---|---|
| Router | SSH | Failed, as expected |
| File server | SSH | Failed, as expected |
| File server | SMB | Failed, as expected |

Bjorn's login attempts didn't get into any device. It collected no credentials or files.

## What I checked

- **Router, SSH open:** expected
- **File server, ports 139 and 445:** looked into it and confirmed it was the Samba file sharing I had set up
- **TV, port 8080:** likely a casting or screen mirroring service, low risk

## Troubleshooting

- A USB network adapter made the WiFi unstable, so I removed it for this session
- Bjorn did not work with Python 3.13 until I made the two fixes above
- I turned off wpa_supplicant by accident while working on power management and had to reflash the Pi
