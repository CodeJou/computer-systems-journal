
# Package Management

## Learning Objective

Understand how software packages are organised, installed, updated and removed in Linux, with a particular focus on package management in Arch Linux.

## Understanding Software Packages

A software package is a collection of files prepared for software installation.

A package may contain:

- Executable files
- Libraries
- Configuration files
- Documentation
- Metadata

[Software](https://github.com/CodeJou/glossary/blob/main/entries/S.md#software) often requires additional programs or libraries to function correctly. These requirements are called dependencies.

## Understanding Package Management

A [package manager](https://github.com/CodeJou/glossary/blob/main/entries/P.md#package-manager) is a tool used to install, update and remove software packages. It also manages dependencies and keeps track of installed packages.
Software packages can be obtained from repositories.

### Package Management in Arch Linux

Arch Linux uses pacman as its package manager.
During the initial system installation, [pacstrap](https://github.com/CodeJou/glossary/blob/main/entries/P.md#pacstrap) can be used to install packages into the future system's root directory.

### Common pacman Operations

| Command | Function |
| --- | --- |
| `pacman -S package` | Install a package |
| `pacman -Syu` | Refresh package databases and upgrade the system |
| `pacman -R package` | Remove a package |
| `pacman -Q` | List installed packages |
| `pacman -Ss keyword` | Search for packages |

## Practical Exploration

During my Arch Linux installation, I used pacstrap to install the base system and additional software packages.
These included:

- Linux kernel
- LTS kernel
- [NetworkManager](https://github.com/CodeJou/glossary/blob/main/entries/N.md#networkmanager)
- [cryptsetup](https://github.com/CodeJou/glossary/blob/main/entries/C.md#cryptsetup)
- [sudo](https://github.com/CodeJou/glossary/blob/main/entries/S.md#sudo)
- [nano](https://github.com/CodeJou/glossary/blob/main/entries/N.md#nano)

What I find particularly interesting about Arch Linux is the possibility of deciding which components I want to include in my operating system.
Instead of using a preconfigured system, I am gradually building my own and learning about the purpose of its individual components.

## Key Takeaways

- Understanding the purpose and structure of software packages.
- Understanding the role of package managers.
- Understanding repositories and dependencies.
- Distinguishing between pacman and pacstrap.
- Gaining practical experience with the installation of a Linux base system.

## Sources

<sub>Arch Linux – pacman(8)</sub>
  <sub>[ HERE ](https://man.archlinux.org/man/pacman.8.en)</sub>

<sub>Arch Linux – pacstrap(8)</sub>
  <sub>[ HERE ](https://man.archlinux.org/man/pacstrap.8.en)</sub>

