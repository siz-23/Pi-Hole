# Pi-hole
Home lab documentation for Pi-hole DNS filtering on a Raspberry Pi.

## What's running
- **Raspberry Pi OS Lite (64-bit)** – headless, managed over SSH
- **Pi-hole** – blocks ads and trackers at the DNS level and logs to a dashboard

## Setup
1. Imaged headless: set the user, Wi-Fi, and SSH before the first boot.
2. Reserved the Pi's IP address through the Xfinity admin page.
3. Pi-hole upstream DNS is Quad9.
4. Query logging is on with privacy level 0, so I can see everything on my private network.
5. DNS is set per device because the Xfinity gateway won't let me change it network-wide.

## Troubleshooting
1. Imager crashed mid-write. Windows couldn't see the card until I reinserted it.
2. After an update, the Pi kept blinking green 4 times. That's the "can't find boot files" error. Reflashed and started over.
3. `pi.local` stopped responding, so I connected by IP, then reserved that IP.
4. `pi.hole/admin` only works once your device uses the Pi for DNS, so use the IP the first time.
