# Linux Network Configuration

## Learning Objective

Understand the basics of [network](https://github.com/CodeJou/glossary/blob/main/entries/N.md#network) configuration in Linux and learn how wireless network connections can be established and managed using iwd and NetworkManager.

## Understanding Linux Network Configuration

A computer requires a network interface to communicate with a network. This interface provides a connection between the operating system and the network.
The Linux kernel provides support for network [hardware](https://github.com/CodeJou/glossary/blob/main/entries/H.md#hardware) through drivers.
Network management tools allow users to establish connections, configure [IP addresses](https://github.com/CodeJou/glossary/blob/main/entries/I.md#ip-address) and manage network settings.
A wireless network interface may be named `wlan0`, although interface names can vary depending on the system.

## Understanding iwd & NetworkManager

### iwd

iwd (iNet Wireless Daemon) is a background service for managing wireless network connections in Linux.
The command-line tool `iwctl` allows users to scan for available wireless networks and establish connections.

### NetworkManager

NetworkManager is a service for managing wired and wireless network connections.
It can automatically establish network connections, store connection profiles and manage IP settings.
The command-line tool `nmcli` allows users to control NetworkManager through the terminal.

### Comparison

| Feature | iwd | NetworkManager |
|---|---|---|
| Wireless networking | Yes | Yes |
| Ethernet management | No | Yes |
| Command-line tool | iwctl | nmcli |
| Automatic wireless connection | Supported | Supported |

NetworkManager can also use iwd as a backend for managing wireless connections.

## Practical Exploration

During my Arch Linux installation, I used `iwctl` to connect my ThinkPad to my wireless network.
I identified the wireless network interface, scanned for available networks and established a connection.

### Wireless Network Configuration Example

| Command | Purpose |
|---|---|
| `iwctl` | Open the interactive command-line interface |
| `device list` | Display available network devices |
| `station wlan0 scan` | Scan for wireless networks |
| `station wlan0 get-networks` | Display available wireless networks |
| `station wlan0 connect "SSID"` | Connect to a wireless network |
| `exit` | Exit iwctl |

SSID stands for Service Set Identifier and refers to the name of a wireless network.
After establishing the connection, I used the `ping` command to test network connectivity.
For my installed Arch Linux system, I chose [NetworkManager](https://github.com/CodeJou/glossary/blob/main/entries/N.md#networkmanager) because I wanted a convenient way to manage my network connections.
This experience helped me understand that Linux provides different tools for configuring and managing network connections.

## Key Takeaways

- Understanding the purpose of network interfaces.
- Understanding the relationship between network hardware, the Linux kernel and network management tools.
- Distinguishing between iwd and NetworkManager.
- Establishing wireless network connections using iwctl.
- Understanding the basic functionality of NetworkManager.

## Sources

<sub>ArchWiki - iwd [ HERE ](https://wiki.archlinux.org/title/Iwd)</sub>

<sub>ArchWiki - NetworkManager [ HERE ](https://wiki.archlinux.org/title/NetworkManager)</sub>
