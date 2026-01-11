Last updated Jan. 11, 2026

# Hardware Overview
To establish long-range WiFI connectivity, we are using Ubiquiti Bullet M2s, which act as as the radios, and a 17 dBi directional Yagi antenna. The Bullets and antenna have N-type connectors. To power the Bullets, you must use a power over ethernet (PoE) adapter.

# Bullet Configuration
The Bullets run airOS v5.6 ([airOS user guide](https://github.com/user-attachments/files/24554389/airOS_UG.pdf)). To configure them, plug them into a router and log into the configuration IP (labeled on the side of the bullet). If you are configuring a fresh bullet, you may run into issues with it's default configuration IP (198.168.1.20) being on a different subnet than the router (198.168.8.xxx). The easiest way to deal with this is just to use a different router with the 198.168.1.xxx subnet.

Here are the main things that need to get configured:

* Wireless tab:
* * test
