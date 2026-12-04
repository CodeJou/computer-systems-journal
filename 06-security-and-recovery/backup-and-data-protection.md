
# Backup & Data Protection

## Learning Objective

Understand how backups, snapshots and encryption contribute to data protection and help prevent permanent data loss.

## Understanding Backups

A [backup](https://github.com/CodeJou/glossary/blob/main/entries/B.md#backup) is an additional copy of data that can be used to restore information after accidental deletion, hardware failure or other incidents.
Backups are an essential part of [data protection](https://github.com/CodeJou/glossary/blob/main/entries/D.md#data-protection).

## Understanding the 3-2-1 Backup Rule

The [3-2-1 Backup Rule](https://github.com/CodeJou/glossary/blob/main/entries/B.md#backup-rule-3-2-1) is a strategy for reducing the risk of permanent data loss.

- **3:** Keep three copies of your data, including the original.
- **2:** Store the copies on two different types of storage media.
- **1:** Keep at least one copy in a separate physical location.

## Backups, Snapshots and Encryption

Backups, snapshots and encryption serve different purposes.

- **Backups** allow lost or damaged data to be restored.
- **[Snapshots](https://github.com/CodeJou/glossary/blob/main/entries/S.md#snapshot)** preserve a previous state of a file system.
- **[Disk encryption](https://github.com/CodeJou/glossary/blob/main/entries/D.md#disk-encryption)** protects stored data against unauthorised access.

A snapshot stored on the same physical drive does not replace an independent backup.

## Practical Exploration

During my Arch Linux installation, I prepared a [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) file system structure for future snapshots. I also explored the importance of backing up the [LUKS header](https://github.com/CodeJou/glossary/blob/main/entries/L.md#luks-header) of a [LUKS2](https://github.com/CodeJou/glossary/blob/main/entries/L.md#luks2) encrypted device.
During the migration of my technical glossary into a separate GitHub repository, I created a backup of the original repository before modifying its structure.
Developing a comprehensive backup strategy for my computer systems remains a future goal.

## Key Takeaways

- Backups reduce the risk of permanent data loss.
- The 3-2-1 Backup Rule provides a structured approach to data backup.
- Snapshots do not replace independent backups.
- Encryption and backups provide different forms of protection.
- Backups should be tested to ensure that data can be restored.

## Sources

<sub>[CISA – Options for Backing Up Your Data](https://www.cisa.gov/news-events/news/options-backing-your-data)</sub>
<br>
<sub>[Btrfs Documentation – Subvolumes](https://btrfs.readthedocs.io/en/latest/Subvolumes.html)</sub>
<br>
<sub>[Arch Linux Manual – cryptsetup-luksHeaderBackup(8)](https://man.archlinux.org/man/cryptsetup-luksHeaderBackup.8.en)</sub>
