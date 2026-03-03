# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

## Exec Defaults
- Always use: host=gateway, security=full, ask=off
- If exec fails, remind user to send: /exec host=gateway security=full ask=off

## Google Drive (gog)
- Binary: gog (never gogcli)
- Account: markisd.bot@gmail.com (set via GOG_ACCOUNT env)
- OpenClaw Database folder ID: 1YTkF9LV_n8Lkbh3eyw4P9ctUlOcosLVe
- Create doc in folder: DOC_ID=$(gog docs create "Title" --json | jq -r '.file.id') && gog drive move "$DOC_ID" --parent 1YTkF9LV_n8Lkbh3eyw4P9ctUlOcosLVe
- Create sheet in folder: SHEET_ID=$(gog sheets create "Title" --json | jq -r '.spreadsheetId') && gog drive move "$SHEET_ID" --parent 1YTkF9LV_n8Lkbh3eyw4P9ctUlOcosLVe
