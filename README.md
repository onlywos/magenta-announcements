# Magenta Announcements

Public repo for in-app announcements shown in Magenta on launch.
Separate from `magenta-updates` (app updates) on purpose: changing a
message never touches the update manifest, and vice versa.

## How it works

- The app fetches `messages.json` from this repo on launch
  (`https://raw.githubusercontent.com/onlywos/magenta-announcements/main/messages.json`).
- It shows the first active message as a dialog. Tapping Tutup
  dismisses that message forever on that phone (dismissed ids are
  stored locally in the app).
- Any fetch/parse failure is silent: no dialog, no error.

## messages.json format

```json
{"messages":[{"body":"...","id":"welcome-001","showUntil":"2027-01-31","title":"..."}]}
```

- `id` (string, required): unique per message. A message only shows
  again under a NEW id — editing the text of an already-dismissed id
  will NOT re-show it.
- `title` (string, required), `body` (string, required).
- `showUntil` (string `YYYY-MM-DD`, optional): the message stops
  showing after this date. Omit it and the message never expires.

## To publish a new announcement

1. Edit `messages.json`: add a new object with a NEW `id` at the
   front of the `messages` array.
2. Commit to `main`. No app rebuild needed — phones pick it up on
   their next launch.
