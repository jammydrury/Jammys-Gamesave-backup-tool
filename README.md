# Jammys-Gamesave-backup-tool
![Preview](preview.png)

## Download

Current release: [Jammy's Gamesave Backup Tool v0.1.3 Release](https://github.com/jammydrury/Jammys-Gamesave-backup-tool/releases/tag/v01.3).

A tool for backing up gamesaves.


Default mode: Builds a signature from file size (Length) + last modified UTC timestamp.If a file's size changes or its timestamp changes, the signature changes and triggers a backup.

SHA-256 mode: Builds a signature from file size (Length) + SHA-256 content hash. Size is still part of the string, and the hash checks actual byte contents.


Why SHA-256 Is Useful:Some games, cloud syncers, or file tools overwrite a save file with the exact same byte length and preserve or reset LastWriteTimeUtc. Without SHA-256, Get-ItemSignature sees the same Length and Ticks and skips the backup.

May trigger some antivirus software such as "Malwarebytes"
