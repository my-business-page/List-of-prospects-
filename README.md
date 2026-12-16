# Mad Web Studios — Project Vanguard Prospect Portal

30 individual member workspaces. Each prospect list is encrypted in-browser using AES-256-GCM with a PBKDF2-SHA-256 derived key (310,000 iterations).

## Member access
- `referrer-01.html` through `referrer-30.html` are the stable existing URLs, branded as Vanguard Member 1–30.
- `data/referrer-01.enc.json` through `data/referrer-30.enc.json` hold each encrypted list.
- Use a unique password of at least 16 characters for each member.

## Encryption
Open `tools/encrypt.html`, select a Vanguard Member, enter their unique password, and paste CSV or a JSON array. The tool previews the row count and downloads an encrypted JSON file. Replace the matching file in `data/`.

CSV columns: `business_name,whatsapp,instagram,website,notes`.

## Security
This repository is public: commit only encrypted files and code, never plaintext prospect lists or passwords. Decryption happens locally in the member's browser. Once unlocked, recipients can still copy displayed data. Use HTTPS hosting.
