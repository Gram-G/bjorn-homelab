# Bjorn Homelab

A personal home lab project: setting up the open source tool Bjorn on a Raspberry Pi Zero 2 W with a small e-Paper screen, then running it on my own home network.

**I did not write Bjorn.** It is an open source network scanning and offensive security tool by infinition. Original project: https://github.com/infinition/Bjorn

My work here was the setup, two Python 3.13 compatibility fixes, the scans, and the write-up.

## Permission

Every device tested was mine, on my own home network. Bjorn tries to guess logins, so only run it on devices you own or have permission to test.

## Hardware

- Raspberry Pi Zero 2 W
- Waveshare 2.13inch e-Paper HAT V4
- Raspberry Pi OS Lite 32-bit (Trixie)

## Tools

- Bjorn: network scanning and login testing
- Nmap: network scanning
- Wireshark tools and tcpdump: installed for packet capture
- Python 3.13

## Python 3.13 fixes

Bjorn did not work with Python 3.13 out of the box. Two changes fixed it:

1. Updated Pillow from 9.4.0 to 10.4.0 in `requirements.txt`
2. Installed `legacy-cgi` to replace the `cgi` module that Python 3.13 removed

## Session log

[Session 001](logs/session-001.md): setup, first scans, results and troubleshooting. Network addresses and device names are left out on purpose.
