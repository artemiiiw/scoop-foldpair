# Official Scoop Bucket for Foldpair

Install **Foldpair (`0.2.928`)** on Windows via [Scoop](https://scoop.sh/):

```powershell
scoop bucket add foldpair https://github.com/artemiiiw/scoop-foldpair
scoop install foldpair
```

## What Foldpair Does (Windows, macOS, Linux + Android beta)

- Syncs selected folders across Windows, macOS, and Linux behind separate Wi-Fi networks, mobile hotspots, CGNAT, and active VPNs over outbound HTTPS without port forwarding or cloud storage rent.
- Synchronizes rich formatted desktop clipboards (plain text, HTML/RTF styling, and PNG images up to 8 MiB) across your own computers, plus one-off encrypted Send batches (up to 100 files, 1 GiB/file), Android 8.0+ companion transfers (no 2-way Android folder sync yet; iOS coming soon), and Phone-to-PC Remote Browse on Pro/Team.
- Uses on-device `AES-256-GCM` encryption (`FastRsync` and `64 KiB TBE1 v2` delta sync) with zero mandatory login wall on launch.

## Plans (`https://foldpair.com`)

- **Free ($0 forever):** 2 devices, 1.5 GiB relay buffer, 24-hour offline hold, 2 external collaborators, 10 daily sends.
- **Pro ($4.99/mo or $39.99/yr):** 5 devices, 10 GiB buffer, 7-day offline hold, unlimited sends, Phone-to-PC Remote Browse, headless Linux VPS + SSH tunnel, 90-day local version history.
- **Team 10 / 20 / 30 ($29 / $59 / $89 per mo or $290 / $590 / $890 per yr):** managed access for 10, 20, or 30 people (up to 10 own devices per user), 30 GiB buffer, 30-day offline hold, centralized Owner/Editor/Reader roles, plus Custom 30+ / Self-Hosted deployments (`https://foldpair.com/enterprise/`).
