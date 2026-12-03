# System Configuration

## Learning Objective

Understand how basic Linux system settings are configured and explore the purpose of system configuration files.

## Understanding System Configuration

System configuration refers to the settings that determine the behaviour of an operating system.
In Linux, many system-wide settings are stored in text-based [configuration files](../glossary/C.md#configuration-file) within the `/etc` directory.
These files can be edited using a text editor such as [nano](../glossary/entrie/N.md#nano). Some settings can also be managed using dedicated command-line tools.

## Basic Linux System Settings

### Hostname

A [hostname](https://github.com/CodeJou/glossary/blob/main/entries/H.md#hostname) is a name used to identify a computer.
Configuration file: `/etc/hostname`

### Time Zone

The time zone determines how the system time is displayed as local time.
Configuration path: `/etc/localtime`
My configuration: `Europe/Berlin`

### Locale

Locale settings determine language and regional conventions, such as date formats, number formats and currencies.
Configuration file: `/etc/locale.conf`
My configuration: `LANG=de_DE.UTF-8`
[UTF-8](https://github.com/CodeJou/glossary/blob/main/entries/U.md#utf-8) is a character encoding that supports a wide range of characters and writing systems.

### Keymap

A [keymap](https://github.com/CodeJou/glossary/blob/main/entries/K.md#keymap) determines how keyboard input is interpreted.
Configuration file: `/etc/vconsole.conf`
My configuration: `KEYMAP=de-latin1`
This setting defines the keyboard layout of the Linux virtual console.

## Practical Exploration

During my Arch Linux installation, I manually configured several basic system settings using the command line and text-based configuration files.
I configured the time zone, locale and console keyboard layout according to my requirements.
What I find particularly interesting is that settings I previously changed through a graphical user interface are now accessible through individual configuration files.
This experience helped me understand not only how to configure my operating system, but also where its settings are stored.

## Key Takeaways

- Understanding the purpose of system configuration files.
- Exploring the role of the `/etc` directory.
- Distinguishing between hostname, time zone, locale and keymap.
- Gaining practical experience with manual system configuration.

## Sources

<sub>Arch Linux – hostname(5)</sub>
<sub>[ HERE ](https://man.archlinux.org/man/hostname.5.en)</sub>

<sub>Arch Linux – localtime(5)</sub>
<sub>[ HERE ](https://man.archlinux.org/man/localtime.5.en)</sub>

<sub>Arch Linux – locale.conf(5)<sub>
<sub>[ HERE ](https://man.archlinux.org/man/locale.conf.5.en)</sub>

<sub>Arch Linux – vconsole.conf(5)</sub>
<sub>[ HERE ](https://man.archlinux.org/man/vconsole.conf.5.en)</sub>
