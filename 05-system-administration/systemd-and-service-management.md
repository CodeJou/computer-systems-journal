# systemd & Service Management

## Learning Objective

Understand how systemd manages system services in Linux and how these services can be controlled using systemctl.

## Understanding systemd

[systemd](https://github.com/CodeJou/glossary/blob/main/entries/S.md#systemd) is a system and service manager for Linux. It initialises the system during startup and manages services and other system resources.

## Understanding Services and Units

A [service](https://github.com/CodeJou/glossary/blob/main/entries/S.md#service) provides a specific function within an operating system. Many services run as background processes known as [daemons](https://github.com/CodeJou/glossary/blob/main/entries/D.md#daemon).
systemd manages system resources through [units](https://github.com/CodeJou/glossary/blob/main/entries/U.md#unit), which are described by [configuration files](https://github.com/CodeJou/glossary/blob/main/entries/C.md#configuration-file) called unit files.

## Managing Services with systemctl

The [systemctl](https://github.com/CodeJou/glossary/blob/main/entries/S.md#systemctl) command is used to control systemd units.

- `systemctl start` – Start a service.
- `systemctl stop` – Stop a service.
- `systemctl enable` – Configure a service for automatic activation.
- `systemctl disable` – Remove automatic activation settings.
- `systemctl status` – Display the current status of a service.

## Practical Exploration

During my Arch Linux installation, I installed [NetworkManager](https://github.com/CodeJou/glossary/blob/main/entries/N.md#networkmanager) to manage network connections.
This introduced me to the importance of service management and the difference between starting a service immediately and enabling it for automatic startup.

## Key Takeaways

- systemd manages system services and resources.
- Units represent resources managed by systemd.
- systemctl is used to control units.
- Starting and enabling a service are different operations.

## Sources

[systemd – Official Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.html)
<br>
[systemctl – Official Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
