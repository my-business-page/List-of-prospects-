# Mad Web Studios — Prospect Portal

30 individual encrypted referrer pages. Each list is encrypted in-browser with AES-GCM (256-bit) and PBKDF2-SHA-256 (310,000 iterations).

## Important
This repository is public. Only encrypted prospect files and code belong here. Never upload plaintext lists or passwords. Use unique passwords of at least 16 characters. Recipients can still copy data after unlocking it.

## Files
- `referrer-01.html` through `referrer-30.html`
- `data/referrer-01.enc.json` through `data/referrer-30.enc.json`
- `tools/encrypt.html` local browser encryption tool

CSV fields: business_name,whatsapp,instagram,website,notes.

## Fill each list
Open `tools/encrypt.html`, choose a referrer, set their unique password, paste their CSV or JSON array, download the encrypted JSON and replace the corresponding placeholder under `data/`.
