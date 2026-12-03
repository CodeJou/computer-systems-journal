# Linux Kernel

## Learning Objective

Understand the responsibilities of the Linux kernel and explore the differences between the standard kernel and the LTS kernel.

## Understanding the Linux Kernel

The kernel is the central component of an operating system. It manages system resources and enables communication between [software](https://github.com/CodeJou/glossary/blob/main/entries/S.md#software) and [hardware](https://github.com/CodeJou/glossary/blob/main/entries/H.md#hardware).
Its main responsibilities include:
- Managing the processor and running processes.
- Managing system memory.
- Controlling hardware devices through device drivers.
- Managing access to file systems.
- Providind system calls for applications.

## Standard Kernel & LTS Kernel

Arch Linux offers several kernel packages, including the standard kernel *(linux)* and the LTS kernel *(linux-lts)*. The standard kernel provides recent features, improvements and support for newer hardware.
LTS stands for **Long-Term Support**. The LTS kernel is based on a kernel version that receives bug fixes and security updates over an extended period.
Both kernels can be installed alongside each other and selected during the boot process. This provides an alternative kernel if problems occur with either one.

## Practical Exploration

When planning my Arch Linux installation, I wanted to give myself enough room to experiment while being prepared for potential mistakes.
Since I am still inexperienced, I deliberately chose to install two kernels. If one stops working, I can try to boot the system using the other kernel and investigate the problem.
After all, I want to be able to experiment without being afraid of my own mistakes.

## Key Takeaways

- Understanding the fundamental responsibilities of the Linux kernel.
- Understanding the communication between hardware and software.
- Understanding the difference between the standard kernel and the LTS kernel.
- Recognizing the benefits of having multiple kernels installed.
- Understanding alternative boot options in case of kernel-related issues.

## Sources

<sub>IBM: What is the Linux kernel?</sub>
<sub>[ HERE ](https://www.ibm.com/think/topics/linux-kernel)</sub>

<sub>The Linux Kernel Archives - Active kernel releases</sub>
<sub>[ HERE ](https://www.kernel.org/category/releases.html)</sub>

