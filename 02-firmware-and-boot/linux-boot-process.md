# Linux Boot Process

## Learning Objective

Understand the Linux boot process from hardware initialization to user login and explore how the components of my encrypted *Arch Linux* system interact during startup.

## Understanding the Linux Boot Process

The following flowchart illustrates the boot process of my Arch Linux system, from power on to user login.

```mermaid
flowchart TD
A[Power On]
B[UEFI Firmware]
C[systemd-boot]
D[Linux Kernel]
E[initramfs]
F[Unlock LUKS2]
G[Mount Btrfs Root]
H[systemd]
I[User Login]

A -->|<i>Start firmware execution</i>| B
B -->|<i>Initialize hardware and launch boot manager</i>| C
C -->|<i>Load kernel and initramfs</i>| D
D -->|<i>Start early userspace</i>| E
E -->|<i>Request passphrase and unlock encrypted volume</i>| F
F -->|<i>Access decrypted storage</i>| G
G -->|<i>Switch to installed system</i>| H
H -->|<i>Start system services and login interface</i>| I

classDef power fill:#374151,color:#fff
classDef firmware fill:#2563eb,color:#fff
classDef bootloader fill:#7c3aed,color:#fff
classDef kernel fill:#0e7490,color:#fff
classDef storage fill:#b45309,color:#fff
classDef system fill:#047857,color:#fff

class A power
class B firmware
class C bootloader
class D,E kernel
class F,G storage
class H,I system
```

<sub>*side note: My understanding of Mermaid is still very limited. Maybe someday I will create the most spectacular diagrams. We will see*</sub>

## Understanding Encrypted Boot

In my Arch Linux system, the root file system is protected by [LUKS2](https://github.com/CodeJou/glossary/blob/main/entries/L.md#luks2) encryption. During startup, the [initramfs](https://github.com/CodeJou/glossary/blob/main/entries/I.md#initramfs) provides the tools required to unlock the encrypted volume.
Once the correct [passphrase](https://github.com/CodeJou/glossary/blob/main/entries/P.md#passphrase) is entered, the [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) root file system can be mounted, allowing the boot process to continue.

## Practical Exploration

During the *Arch Linux* installation, I configured system-boot and the initramfs to support my encrypted system. After completing, I successfully unlocked the encrypted volume using my passphrase and booted into my installed Arch Linux system.


## Key Takeaways

- Understanding the individual stages of the Linux boot process.
- Understanding how firmware, the bootloader, the kernel and initramfs interact.
- Understanding the role of initramfs in an encrypted Linux system.
- Visualizing technical processes using Mermaid flowcharts.
- Identifying technical problems through systematic troubleshooting.

### Sources

<sub>ArchWiki - Arch Boot Process</sub>
<sub>[ArchWiki - ARch Boot Process HERE](https://wiki.archlinux.org/title/Arch_boot_process)</sub>

<sub>ArchWiki - mkinitcpio</sub>
<sub>[ArchWiki - mkinitcpio HERE](https://wiki.archlinux.org/title/Mkinitcpio)</sub>

<sub>Mermaid Documentation - Flowcharts</sub>
<sub>[Mermaid Documentation - Flowcharts HERE](https://mermaid.js.org/synthax/flowchart.html)</sub>





