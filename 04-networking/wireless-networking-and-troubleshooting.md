# Wireless Networking & Troubleshooting

## Learning Objective

Understand how wireless networks operate, identify factors that affect connection quality and explore basic methods of wireless network troubleshooting.

## Understanding Wireless Networking

Wireless networks use radio waves to transmit data without requiring a physical cable connection between communicating devices.
A wireless network adapter allows a device to transmit and receive radio signals.
A wireless access point allows devices to connect to a network. In home networks, the wireless access point is often integrated into the router.
Wi-Fi operates across different frequency bands, including 2.4 GHz and 5 GHz.
GHz stands for gigahertz. One gigahertz corresponds to one billion oscillations per second.

### Frequency Bands

| Characteristic | 2.4 GHz | 5 GHz |
|---|---|---|
| Signal range | Generally longer | Generally shorter |
| Wall penetration | Generally better | Generally weaker |
| Potential data rate | Often lower | Often higher |
| Interference | Often more common | Often less common |

Actual performance depends on the environment, network hardware and configuration.

## Signal Strength & Troubleshooting

Signal strength describes the power of a received radio signal. It is often measured in dBm.
dBm stands for decibels relative to one milliwatt. It is a logarithmic unit used to express power.
Received Wi-Fi signal strength is usually expressed as a negative dBm value. A value closer to zero indicates a stronger received signal.

### Factors Affecting Wireless Connectivity

- Distance between the device and the wireless access point.
- Physical obstacles such as walls and ceilings.
- Interference from other wireless networks and devices.
- Antenna design and positioning.
- The selected frequency band.

### Wireless Repeaters

A wireless repeater receives and retransmits signals from an existing wireless network to extend its coverage.
A repeater should be positioned where it can still receive a sufficiently strong signal from the original access point.
Extending network coverage does not automatically increase internet speed. Retransmitting data can also reduce the available throughput.

### Basic Troubleshooting

Troubleshooting is the systematic process of identifying and resolving technical problems.
Basic methods for investigating wireless connectivity problems include:

- Checking the received signal strength.
- Comparing the connection quality at different locations.
- Testing network connectivity using the `ping` command.
- Comparing the performance of different devices.
- Checking whether changing the frequency band improves the connection.

A strong wireless signal does not necessarily guarantee a stable or fast internet connection.

## Practical Exploration

While working on my GitHub documentation using my Raspberry Pi, I repeatedly experienced wireless connectivity problems.
Since my router is located on a different floor, I started exploring how distance and physical obstacles affect wireless signal strength.
To improve network coverage, I installed a wireless repeater. Afterwards, I observed an improvement in the reported signal strength.
However, occasional connectivity problems continued to occur. This made me realise that a stronger wireless signal does not necessarily guarantee a stable network connection.
I also noticed that other devices appeared to experience fewer connectivity problems than my Raspberry Pi.
Could the wireless hardware be part of the problem? Or could other technical factors be responsible?
I have not yet identified the exact cause. Investigating these problems systematically will be an interesting topic for a future technical experiment.

## Key Takeaways

- Understanding the basic principles of wireless networking.
- Distinguishing between the 2.4 GHz and 5 GHz frequency bands.
- Understanding wireless signal strength.
- Identifying potential causes of connectivity problems.
- Understanding the purpose and limitations of wireless repeaters.
- Recognising the importance of systematic troubleshooting.

## Sources

<sub>Intel - 2.4 GHz vs. 5 GHz vs. 6 GHz: What's the Difference? [ HERE ](https://www.intel.com/content/www/us/en/products/docs/wireless/2-4-vs-5ghz.html)</sub>
