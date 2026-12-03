# UEFI & Firmware

## Learning Objective

Understanding the role of [UEFI](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uefi) in the boot process and explore the [firmware](https://github.com/CodeJou/glossary/blob/main/entries/F.md#firmware) settings of my ThinkPad.

## Firmware Fundamentals

Firmware is specialized [software](https://github.com/CodeJou/glossary/blob/main/entries/S.md#software) that controls hardware at a fundamental level. System firmware initializes [hardware](https://github.com/CodeJou/glossary/blob/main/entries/H.md#hardware) components and prepares the computer for the boot process.

## Understanding UEFI

While preparing my ThinkPad for the *Arch Linux* installation, I learned that UEFI defines a standardized interface between system firmware and the operating system. 

By exploring the UEFI settings, I gained a better understanding of how a computer starts and how firmware settings can influence the boot process.

## Practical Exploration

Before installing *Arch Linux*, I accessed the UEFI settings of my ThinkPad.
During this practical exploration, I examined the boot configuration, checked the Secure Boot status and learned how to select a bootable USB device. *WHOAA, cool!*

I disabled Secure Boot to start the *Arch Linux* live environment successfully.
What I found particulary interesting was that UEFI firmware is stored on a flash memory chip on the motherboard, independently of the [SSD](https://github.com/CodeJou/glossary/blob/main/entries/S.md#ssd) and the installed operating system.

It seems I've only just scratched the surface of how computers really work! I also made a skretch to help me visualize how the system is structured and how its components interact - but I'll spare you my artistic efforts!

## Key Takeaways

- Understand the relationship between hardware, firmware and the operating system.
- Understanding the role of UEFI in the boot process.
- Learning how firmware settings influence system startup.
- Recognizing that UEFI firmware is stored independently of the operating system.

### Sources
<sub>[UEFI Forum - UEFI Specification, Version 2.11, Chapter 1: Introduction](https://uefi.org/specs/UEFI/2.11/01_Introduction.html)</sub>

<sub>[IBM - What is firmware?](https://www.ibm.com/think/topics/firmware)</sub>
