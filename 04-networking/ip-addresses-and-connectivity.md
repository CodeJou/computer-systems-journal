# IP Addresses & Connectivity

## Learning Objective

Understand the purpose of IP addresses, distinguish between IPv4 and IPv6, and learn how to test [network](https://github.com/CodeJou/glossary/blob/main/entries/N.md#network) connectivity.

## Understanding IP Addresses

IP stands for Internet Protocol. It defines rules for addressing and transmitting data packets across networks.
An [IP address](https://github.com/CodeJou/glossary/blob/main/entries/I.md#ip-address) is a numerical address assigned to a network interface. It allows data packets to be directed towards their intended destination.
Similar to a postal address, an IP address helps data reach the correct recipient.
There are two main versions of the Internet Protocol:

- **IPv4 (Internet Protocol Version 4):** Uses 32-bit addresses, such as `192.168.1.10`.
- **IPv6 (Internet Protocol Version 6):** Uses 128-bit addresses, allowing a much larger number of unique addresses.

## Understanding Network Connectivity

Network connectivity allows devices to send and receive data. Data is divided into smaller units called packets.
A router connects different networks and forwards data packets towards their destination.
The `ping` command can be used to test whether another device is reachable over a network.
Ping uses the Internet Control Message Protocol (ICMP) to send requests and wait for replies. A successful reply indicates that the destination is reachable and responds to the request.
However, a missing reply does not necessarily mean that there is no network connection. ICMP requests may be blocked by a firewall.

## Practical Exploration

During my Arch Linux installation, I used the `ping` command to test my network connection.
I sent three requests to the public IPv4 address `1.1.1.1` and received three successful replies.

```bash
ping -c 3 1.1.1.1
```

The option `-c` stands for count and specifies the number of requests to send.
This allowed me to confirm that my ThinkPad could communicate with an external network at that time. This experience helped me understand how a simple terminal command can be used for network diagnostics.

## Key Takeaways

- Understanding the purpose of IP addresses.
- Distinguishing between IPv4 and IPv6.
- Understanding the basic function of a router.
- Testing network connectivity using the `ping` command.

## Sources

<sub>Cloudflare - What is the Internet Protocol? [ HERE ](https://www.cloudflare.com/learning/network-layer/internet-protocol/)</sub>

<sub>Linux Manual Pages - ping(8) [ HERE ](https://man7.org/linux/man-pages/man8/ping.8.html)</sub>
