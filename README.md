# Jammys-Gamesave-backup-tool
![Preview](https://github.com/jammydrury/Jammys-Gamesave-backup-tool/blob/main/preview%20v0%201%206.png)

## Download

**Current release:** [Jammy's Gamesave Backup Tool Latest Release](https://github.com/jammydrury/Jammys-Gamesave-backup-tool/releases/tag/v0.1.7).

You only need the **.exe** to run.


May trigger some antivirus software such as "Malwarebytes".

May need to delete the .json when overwriting with a newer version.

## INFO
A tool for backing up gamesaves.


Default mode: Builds a signature from file size (Length) + last modified UTC timestamp. If a file's size changes or its timestamp changes, the signature changes and triggers a backup.

SHA-256 mode: Builds a signature from file size (Length) + SHA-256 content hash. Size is still part of the string, and the hash checks actual byte contents.

**Note:** **The calculated SHA-256 hashes are not saved to disk—they are held only in memory inside $script:lastStates while the script is running.**


Why SHA-256 Is Useful: Some games, cloud syncers, or file tools overwrite a save file with the exact same byte length and preserve or reset LastWriteTimeUtc. Without SHA-256, Get-ItemSignature sees the same Length and Ticks and skips the backup.


## ⚠️ Disclaimer & Backup Warning
This tool is provided "as is", without warranty of any kind, bugs can happen. The author is not responsible for lost, corrupted, or overwritten game saves.
