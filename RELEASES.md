# Windows releases

There are no public downloads. Each authorized release will list the following information.

- Version, release date, changes, fixes and known limitations
- Tested Windows editions, processor architecture and hardware requirements
- Installation, upgrade, data migration, backup and recovery instructions
- Asset filenames, sizes, publisher signature status and full SHA-256 digests
- Third-party notices and support instructions

## Checking a download

Use the exact file named under **Assets** and the matching `SHA256SUMS.txt` from the same release. In PowerShell, replace the example name with the downloaded filename.

    Get-FileHash -Algorithm SHA256 -LiteralPath '.\downloaded-file.msi'

Match all 64 digits against the line for your file. Each line contains a SHA-256 digest, two spaces and the filename. A matching digest checks file integrity. Check the publisher through a trusted independent source as well. If anything differs, leave the file unopened.

## Distribution policy

This repository contains public guidance only. Approved Windows packages, checksums and notices belong in versioned GitHub Release assets. Every release requires review of its packages, notices, compatibility, verification instructions and explicit publisher approval. There is no automatic publication or update channel.
