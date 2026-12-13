<div align="center">

# 🎬 SnapiVidBot

### A bilingual Telegram video downloader built with Python, yt-dlp, FFmpeg, and Cloudflare Workers.

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python"></a>
  <a href="https://github.com/yt-dlp/yt-dlp"><img src="https://img.shields.io/badge/Media%20engine-yt--dlp-111111" alt="yt-dlp"></a>
  <a href="https://developers.cloudflare.com/workers/"><img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers"></a>
  <a href="https://core.telegram.org/bots/api"><img src="https://img.shields.io/badge/Platform-Telegram-26A5E4?logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

[English](#overview) · [فارسی](#راهنمای-فارسی)

</div>

---

## Overview

SnapiVidBot is a Telegram bot project with two execution paths:

- **Python runner:** a polling-based bot using `python-telegram-bot`, `yt-dlp`, and FFmpeg. It processes a submitted URL, prepares a media file, sends it back to the chat, and removes its temporary download.
- **Cloudflare Worker:** a webhook-based implementation with a bilingual bot flow, a small management dashboard, and usage/settings modules.

Supported sites and formats depend on the current extractor implementation, source-site behavior, and Telegram upload limits. The Python runner currently selects video up to 720p when an appropriate format is available and applies a 49 MB download cap.

## Features

- Telegram chat interface with Persian and English messages in the Worker implementation.
- URL-based media processing.
- Python download pipeline powered by yt-dlp and FFmpeg.
- Temporary local download directory with cleanup after processing.
- Optional serverless webhook path on Cloudflare Workers.
- Health endpoint and dashboard routes in the Worker entry point.

## Project structure

```text
.
├── bot.py                 # Python polling runner
├── requirements.txt       # Python dependencies
├── Dockerfile             # Container image for the Python runner
├── worker.js              # Cloudflare Worker entry point
├── wrangler.jsonc         # Worker configuration
├── src/
│   ├── handler.js         # Telegram update handling
│   ├── resolver.js        # Media resolution and delivery
│   ├── stats.js            # Usage and settings helpers
│   └── dashboard.js       # Management dashboard UI
├── tgcloud/               # Deployment-related files
└── docs/                  # Additional deployment notes
```

## Run the Python bot

### Requirements

- Python 3.11 or newer
- A Telegram bot token
- FFmpeg (the project also uses `imageio-ffmpeg`)

### Install

```bash
git clone https://github.com/saayedh/telegram-video-downloader-bot.git
cd telegram-video-downloader-bot

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

### Configure the bot token

Never put a real token in `bot.py`, a committed `.env` file, or a public issue.

**Windows PowerShell**
```powershell
$env:TELEGRAM_BOT_TOKEN = "YOUR_NEW_BOT_TOKEN"
python bot.py
```

**macOS / Linux**
```bash
export TELEGRAM_BOT_TOKEN="YOUR_NEW_BOT_TOKEN"
python bot.py
```

The token is read from the process environment. The program exits with a clear message if it is missing.

### Docker

Build the image:

```bash
docker build -t snapividbot .
```

Run it while passing the token at runtime:

```bash
docker run --rm -e TELEGRAM_BOT_TOKEN="$TELEGRAM_BOT_TOKEN" snapividbot
```

Do not bake credentials into the image or Dockerfile.

## Cloudflare Worker path

The repository also contains a webhook-based Worker implementation. Configure credentials as Worker secrets rather than plain-text values in `wrangler.jsonc`:

```bash
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put WEBHOOK_SECRET
npx wrangler secret put ADMIN_PASSWORD
```

Then deploy with Wrangler:

```bash
npx wrangler deploy
```

The Worker configuration includes the `KV` binding used by the project. Review `wrangler.jsonc` and the relevant source files before deploying to your own Cloudflare account. Keep the dashboard password and webhook secret private.

## Security

- Credentials must be supplied through environment variables or the platform's secret manager.
- `.env` files and temporary downloads are excluded by `.gitignore`.
- If a bot token has ever been committed to a public repository, revoke it in **@BotFather** and create a replacement. Removing it from the latest commit does not remove it from Git history.
- Treat downloader URLs and third-party extractor responses as untrusted input.
- Only download media you own or have permission to use, and follow the relevant platform terms.

## Notes

This repository contains two implementations with different runtime models. The Python runner uses long polling and local temporary files; the Cloudflare Worker uses Telegram webhooks and its own resolver/worker modules. Their features and deployment requirements are not identical.

---

## راهنمای فارسی

**SnapiVidBot** یک پروژه ربات تلگرام برای پردازش لینک‌های ویدیویی است که دو مسیر اجرایی دارد:

- **نسخه پایتون:** با `python-telegram-bot`، `yt-dlp` و FFmpeg کار می‌کند. فایل موقت را در پوشه `downloads` آماده می‌کند، برای کاربر می‌فرستد و سپس آن را پاک می‌کند.
- **نسخه Cloudflare Worker:** با Webhook تلگرام اجرا می‌شود و شامل رابط دوزبانه، مسیر سلامت و داشبورد مدیریتی است.

### اجرای نسخه پایتون

ابتدا وابستگی‌ها را نصب کن:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

سپس توکن ربات را فقط در متغیر محیطی قرار بده:

```powershell
$env:TELEGRAM_BOT_TOKEN = "YOUR_NEW_BOT_TOKEN"
python bot.py
```

**نکته امنیتی:** توکن واقعی را داخل کد یا فایل عمومی GitHub قرار نده. اگر قبلاً منتشر شده، آن را از طریق `@BotFather` باطل کن و توکن تازه بگیر؛ حذف فایل به‌تنهایی توکن افشاشده را غیرفعال نمی‌کند.

