# Secure Boot

## Learning Objective

Understand the purpose and functionality of Secure Boot and explore how this security mechanism affects the installation and startup of Arch Linux on my ThinkPad.

## Security Fundamentals

Security is important even before the operating system starts. Malicious [software](https://github.com/CodeJou/glossary/blob/main/entries/S.md#software) can interfere with the boot process and compromise the system before the operating system's security mechanisms become activ.

## Understanding Secure Boot

Secure Boot is a security feature of UEFI that uses digital signatures to verify boot components before they are executed.
The [UEFI](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uefi) [firmware](https://github.com/CodeJou/glossary/blob/main/entries/F.md#firmware) checks these signatures against its databases of trusted and revoked signatures. If a boot component is not authorized, its execution is blocked.
What I found particularly interesting was that even a legitimate operating system may fail to boot if its bootloader is not trusted by the firmware.

## Practical Exploration

Initially, Secure Boot prevented my ThinkPad from booting from the Arch Linux USB drive. After disabling it in the UEFI settings, I successfully started the live environment.
This experience helped me understand the practical impact of Secure Boot.

## Key Takeaways

- Understanding the purpose of Secure Boot.
- Understanding the role of digital signatures in the boot process.
- Recognizing the relationship between security and operating system compatibility.
- Understanding the consequences of disabling Secure Boot.

### Sources
<sub>ArchWiki - Unified Extensible Firmware Interface/Secure Boot.</sub>
<sub>[ArchWiki - Secure Boot](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)</sub>


