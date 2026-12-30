<p align="center"><img src="logo.svg" width="128" alt="Sidekick"></p>

# Sidekick

Turn a spare Android phone into a desk panel for your computer: PC stats, music controls, AI coding sessions
(Claude Code, Codex) with allow/deny from the phone, and quick games. Works over Wi-Fi or USB. No account, no telemetry. The computer app is free; the phone app has a free 7-day trial on Google Play.

## Get started

**1. Install Sidekick on your computer** (once; it then starts by itself and keeps itself updated)

macOS or Linux, in Terminal:

```sh
curl -fsSL https://riontuscano.github.io/sidekick-releases/setup.sh | bash
```

Windows, in PowerShell (not as administrator):

```powershell
irm https://riontuscano.github.io/sidekick-releases/setup.ps1 | iex
```

**2. Install the phone app**: get [Sidekick on Google Play](https://play.google.com/store/apps/details?id=app.sidekick.panel).

**3. Pair**: the setup opens Sidekick's settings with a QR code. Scan it with the phone's camera and confirm.
The phone connects over Wi-Fi. Both devices must be on the same network.

USB is optional: turn on USB debugging on the phone (Settings › About phone › tap *Build number* 7 times, then
Developer options › *USB debugging*), plug in and allow the prompt. Sidekick then wakes the phone when plugged in
and falls back to USB when Wi-Fi drops.

## Running setup again

Run the same command any time to repair or update. Your settings are kept.

## Privacy

Sidekick talks only to your own computer. See [PRIVACY.md](PRIVACY.md) for every connection it makes.

Sidekick is proprietary software: see [LICENSE](LICENSE), the [terms and refunds](https://riontuscano.github.io/sidekick-releases/terms.html) and the third-party notices in [NOTICE.md](NOTICE.md).
