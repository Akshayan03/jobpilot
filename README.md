# JobPilot

**Download page: https://akshayan03.github.io/jobpilot/**

JobPilot is a Mac app that applies to jobs for you. Drop in your resume; it finds new openings at the companies you pick, writes a tailored one-page resume and cover letter for each, fills in the application, and sends it when you say so. You can also text it a job link from your phone through your own Telegram bot.

This repository hosts the download page (`index.html`, `assets/`) and the macOS builds ([Releases](https://github.com/Akshayan03/jobpilot/releases)). The app's source code isn't public.

## Download

| Mac | File |
|---|---|
| Apple Silicon (M1 and later), macOS 14+ | [JobPilot-mac-arm64.dmg](https://github.com/Akshayan03/jobpilot/releases/latest/download/JobPilot-mac-arm64.dmg) |
| Intel | the older [3.6.1](https://github.com/Akshayan03/jobpilot/releases/tag/v3.6.1) |

Each release lists the file's SHA-256 checksum (`SHA256SUMS.txt`). Check yours with `shasum -a 256 ~/Downloads/JobPilot-mac-arm64.dmg`.

## You need

- A Mac with Apple Silicon on macOS 14 Sonoma or later
- A Claude Pro or Max subscription, with [Claude Code](https://code.claude.com/docs/en/setup) installed and signed in. JobPilot checks this when it opens.
- Nothing else: JobPilot sets up its own Python environment for building PDFs. If macOS offers to install the command line developer tools, click Install.

## First open

JobPilot isn't notarized by Apple, so macOS asks you to confirm it once: open it, click **Done**, then go to System Settings → Privacy & Security and click **Open Anyway** next to "JobPilot was blocked". On macOS 14 you can instead Control-click the app → Open → Open. The download page shows each step.

## Privacy

Everything stays on your Mac (`~/Library/Application Support/JobPilot`). There's no JobPilot server, account or analytics. Writing goes through Claude Code on your Mac, under your own Claude account. If you turn on the Telegram bot, its messages go through Telegram between your bot and you.

## Review-first

JobPilot never submits an application for you unless you turn on Auto-submit in Settings (off until you agree to it; at most 10 a day by default, one per role, each site's confirmation kept). It never invents employers, dates, titles or numbers, never answers work authorization, sponsorship, self-identification or legal questions you haven't answered yourself, and never automates LinkedIn or solves CAPTCHAs.

## License

All rights reserved; free to download and use. See [LICENSE](LICENSE).
