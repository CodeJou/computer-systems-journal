
# Passphrases & Recovery Keys

## Learning Objective

Understand how passwords, passphrases and recovery keys protect access to encrypted data.

## Understanding Passwords and Passphrases

A [password](https://github.com/CodeJou/glossary/blob/main/entries/P.md#password) is a secret sequence of characters used to verify a user's identity or authorise access.
A [passphrase](https://github.com/CodeJou/glossary/blob/main/entries/P.md#passphrase) is typically a longer sequence of characters, often consisting of multiple words.

## Understanding Recovery Keys

A [recovery key](https://github.com/CodeJou/glossary/blob/main/entries/R.md#recovery-key) provides an alternative way to regain access to encrypted data if the original passphrase is lost or forgotten.

## Understanding LUKS2 Keyslots

[LUKS2](https://github.com/CodeJou/glossary/blob/main/entries/L.md#luks2) supports multiple [keyslots](https://github.com/CodeJou/glossary/blob/main/entries/K.md#keyslot), allowing different credentials to unlock the same encrypted storage.
Each configured keyslot provides a way to recover the same [volume key](https://github.com/CodeJou/glossary/blob/main/entries/V.md#volume-key), which is used to encrypt and decrypt the stored data.

```mermaid
flowchart TD
    A[Passphrase] --> C[Keyslot 0]
    B[Recovery Key] --> D[Keyslot 1]
    C --> E[Volume Key]
    D --> E
    E --> F[Access to Encrypted Data]
```

## Practical Exploration

During my Arch Linux installation, I used [cryptsetup](https://github.com/CodeJou/glossary/blob/main/entries/C.md#cryptsetup) to configure encrypted storage with a passphrase and an additional recovery key.
This helped me understand the importance of planning for the loss of access credentials and storing recovery information securely.

## Key Takeaways

- Passphrases can provide strong protection when chosen securely.
- Recovery keys provide an alternative way to unlock encrypted storage.
- LUKS2 supports multiple keyslots.
- Recovery information must be stored securely.

## Sources

<sub>[Arch Linux Manual – cryptsetup(8)](https://man.archlinux.org/man/cryptsetup.8.en)</sub>
<sub>[Arch Linux Manual – cryptsetup-luksAddKey(8)](https://man.archlinux.org/man/cryptsetup-luksAddKey.8.en)</sub>
