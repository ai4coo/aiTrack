# Privacy

aiTrack is a small program that runs on your own computer. It has no account, no server of its own, no analytics
and no crash reporting. **It does not send any information about you or your computer to the author or to anyone
else.**

## What it reads on your computer

- Claude, Grok and Codex usage files and settings that those tools already keep on your computer (for example the Claude
  app's cache, `~/.claude.json`, the Grok CLI's `~/.grok` folder, the Grok Bot app's usage cache and Codex's `~/.codex` folder).
- On a Mac, the sign-in that Claude Code stored in the macOS Keychain (macOS asks you before it is read).

aiTrack only **reads** those files. It never changes them.

For Gemini it runs Google Antigravity's own command-line tool, `agy -p /usage`, which prints your usage. aiTrack does
not read Antigravity's sign-in. When agy lists no limits, aiTrack reads one word from agy's newest log, the sign-in
type (`consumer` or `gcp`), to say "Likely enterprise account"; it does not read or keep the email or project there.

## What it stores on your computer

Its own small files in `~/.aitrack` (readings, settings, which alerts were sent, a price list cache, short logs).
They never hold your sign-in token, your organisation id or your email. The full list is in the README, section
"Files and privacy". Deleting the folder resets aiTrack.

## What it sends over the network

Only these requests, over HTTPS, and only when needed:

- The Claude CLI, if it is installed: every 15 minutes aiTrack starts it in the background (no window, no prompt) and
  asks it only for your plan usage. The Claude CLI then asks Anthropic with its own sign-in, as its `/usage` command
  does. aiTrack sends nothing itself for this and never sees that sign-in.
- `api.anthropic.com`: the Claude usage question, with the Claude CLI's sign-in already on your computer, only when no
  other Claude source has a recent reading.
- `cli-chat-proxy.grok.com`: the Grok billing question, with the sign-in the Grok CLI stored.
- `chatgpt.com`: the Codex usage question, with the sign-in Codex stored.
- `api2.cursor.sh` (Grok Bot's service), only after you sign in under Settings > Display > Grok Bot live usage: the
  sign-in itself, making aiTrack's key, and every 15 minutes the Grok Bot weekly usage question with that key. The key
  is kept in your system's secret store (Windows Data Protection, macOS Keychain or Linux Secret Service), never in a
  plain file. Signing in opens `cursor.com` in your browser. Like any secret-store item made by a command-line tool,
  other programs running under your own account can read it; other accounts cannot.
- `raw.githubusercontent.com`: a download of the public model price list, about once a day.

Sign-in tokens go only to `api.anthropic.com`, `cli-chat-proxy.grok.com`, `chatgpt.com` and `api2.cursor.sh`, are read fresh for each request, and are never written to a file or a
log by aiTrack. Starting the Grok CLI (the Refresh button) makes that CLI contact xAI as it normally does, and running
`agy -p /usage` makes Antigravity ask Google for your usage, as its own usage page does.

## Updates and contact

aiTrack does not check for updates by itself. Questions: aitrack@sirgene.com. Downloads and issues:
https://github.com/ai4coo/aiTrack.
