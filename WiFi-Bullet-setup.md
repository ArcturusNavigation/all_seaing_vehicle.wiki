Last updated Feb. 09, 2026

# Hardware Overview
To establish long-range WiFI connectivity, we are using Ubiquiti Bullet M2s, which act as as the radios, and a 17 dBi directional Yagi antenna. The Bullets and antenna have N-type connectors. To power the Bullets, you must use a power over ethernet (PoE) adapter.

## Shore side
Mainly, the bullet should be connected to an antenna (probably a directional antenna) via the N-type connector, then the ethernet connector to a PoE adapter. The PoE adapter should be connected to power, and to one of the LAN ports on the router.

## Boat Side
Again, the bullet should be connected to an antenna (in this case an omnidirectional antenna). This connection can be done using some length of cable so that the bullet can be inside the EE box, but they should be as short as possible and cable loss should be considered. Cable loss can always be compensated for on transmit by just increasing the transmit power, but it's effect on the receive performance can never be recovered. The bullet should be connected to a PoE adapter, then the PoE adapter should be connected to an appropriate power source and to a network switch that connects to the Jetson (since the LiDAR must also be connected to the Jetson via ethernet)

# Bullet Configuration
The Bullets run airOS v5.6 ([airOS user guide](https://github.com/user-attachments/files/24554389/airOS_UG.pdf)). To configure them, plug them into a router and log into the configuration IP (labeled on the side of the bullet). If you are configuring a fresh bullet, you may run into issues with it's default configuration IP (198.168.1.20) being on a different subnet than the router (198.168.8.xxx). The easiest way to deal with this is just to use a different router with the 198.168.1.xxx subnet.

Here are the main things that need to get configured:

## Shore Side configuration:
* Ubiquiti logo tab:
  * Disable airMax (otherwise only other airMax devices will be able to access it)
* Wireless tab:
  * ssid: arcturus (so that it will appear as a unified network with the router)
  * Channel Width: 20 MHz (maybe doesn't matter, though lower channel width may lead to better noise resiliency)
  * Antenna Gain: whatever the gain of the shore side antenna
  * Output Power: max of what it gives you will give best range
  * Security: WPA2-AES, PSK, then typical password
* Network:
  * Network Mode: Bridge (this is essentially acting as an extension to the network)
  * Static IP (it doesn't always appear on the devices connected to the router)
  * Gateway IP: set it to whatever the router



## Boat Side Configuration:
* Ubiquiti logo tab:
  * airMAX Priority: Base
* Wireless tab:
  * ssid: arcturus (so that it will appear as a unified network with the router)
  * Channel Width: 20 MHz (maybe doesn't matter, though lower channel width may lead to better noise resiliency)
  * Antenna Gain: whatever the gain of the boat side antenna
  * Output Power: max of what it gives you will give best range
  * Security: WPA2-AES, PSK, then typical password
* Network:
  * Network Mode: Bridge (this is essentially acting as an extension to the network)
  * Static IP (it doesn't always appear on the devices connected to the router)
  * Gateway IP: set it to whatever the router
