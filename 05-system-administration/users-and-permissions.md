# Users & Permissions

## Learning Objective

Understand how Linux manages [users](https://github.com/CodeJou/glossary/blob/main/entries/U.md#user), [groups](https://github.com/CodeJou/glossary/blob/main/entries/G.md#group), file [ownership](https://github.com/CodeJou/glossary/blob/main/entries/O.md#ownership) and access [permissions](https://github.com/CodeJou/glossary/blob/main/entries/P.md#permissions), and explore how administrative privileges are used to maintain system security.

## Understanding Users and Groups

Linux is a multi-user operating system that allows multiple users to work on the same system while maintaining individual access rights.
User accounts are identified by numerical User IDs (UIDs). Users can also belong to one or more groups, which are identified by Group IDs (GIDs).
The [root](https://github.com/CodeJou/glossary/blob/main/entries/R.md#root) user is the administrative user of a Linux system and has extensive privileges to manage the operating system.
Regular user accounts have restricted privileges to protect the system against accidental or unauthorised modifications.

## Understanding File Ownership and Permissions

Every file and directory in Linux has an associated owner and group. Traditional Linux file permissions distinguish between three categories of users:

| Category | Description |
|---|---|
| Owner | The user who owns the file |
| Group | Other users belonging to the associated group |
| Others | All remaining users |

Each category can have different access permissions.

| Symbol | Permission | Files | Directories |
|---|---|---|---|
| r | Read | Read file contents | List directory entries |
| w | Write | Modify file contents | Create, remove or rename entries, with appropriate additional permissions |
| x | Execute | Execute a file | Access or traverse a directory |

### Understanding Permission Notation

Linux represents file permissions using symbolic or numerical notation.

Example:

`-rw-r--r--`

| Component | Meaning |
|---|---|
| - | Regular file |
| rw- | Owner permissions |
| r-- | Group permissions |
| r-- | Others' permissions |

The numerical representation of permissions is based on the sum of the individual permission values.

| Permission | Numerical Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

For example, `644` grants read and write permissions to the owner and read-only permissions to the group and others.

## Managing Users and Permissions

Linux provides various command-line tools for managing users, groups, ownership and access permissions.

| Command | Purpose |
|---|---|
| `whoami` | Display the current effective username |
| `id` | Display user and group information |
| `ls -l` | Display file ownership and permissions |
| `useradd` | Create a user account |
| `usermod` | Modify a user account |
| `passwd` | Set or change a password |
| `chmod` | Modify file permissions |
| `chown` | Change file ownership |
| `sudo` | Execute commands with the privileges of another user, usually root |

### Administrative Privileges

The [sudo](https://github.com/CodeJou/glossary/blob/main/entries/S.md#sudo) command allows authorised users to execute commands with elevated privileges without permanently working as the root user.
Restricting administrative privileges helps protect the operating system against accidental modifications and unauthorised access.

## Practical Exploration

During my Arch Linux installation, I installed sudo as part of the base system configuration.
While configuring SSH access to GitHub on my Raspberry Pi, I also examined the permissions of the `.ssh` directory. This demonstrated the importance of restricting access to security-related files, particularly private SSH keys.

These practical experiences helped me understand why user privileges and file permissions are essential for maintaining a secure Linux system.

## Key Takeaways

- Linux supports multiple users with individual access rights.
- Users and groups are identified by numerical IDs.
- File ownership and permissions determine access to files and directories.
- Permissions can be represented using symbolic or numerical notation.
- Administrative privileges should only be used when necessary.
- Restrictive file permissions help protect sensitive information.

## Sources

[Linux Manual – inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html)
[Linux Manual – chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html)
[Linux Manual – useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html)
[Arch Linux Manual – sudo(8)](https://man.archlinux.org/man/sudo.8.en)

  
