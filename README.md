# Disuko
Disuko is over 5 years of spaghetti code but if you want to steal some code from it feel free 

there is A LOT of stuff here that probably should not be here like too many imports

A Discord bot that downloads and re-hosts media from social sites (Instagram, TikTok, X, Threads, Reddit, Facebook, YouTube, Pinterest, Bluesky and more), makes pixel art, and runs temporary email addresses.

## Requirements

- Python 3.10 or newer
- [ffmpeg](https://ffmpeg.org/) on your PATH (yt-dlp uses it to merge video and audio)
- libmagic (for `python-magic`): `sudo apt install libmagic1` on Linux. On Windows, `pip install python-magic-bin` is needed as well.
- A Discord bot application with the **Message Content** intent enabled in the Developer Portal

## Setup

1. Create a virtual environment and install the requirements:

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

   `torch` is large. If you don't need a GPU, install the CPU build from https://pytorch.org first.

2. Copy the example config files and fill them in. The real copies are never committed:

   ```bash
   cp .env.example .env
   cp assets/cookies.example.txt assets/cookies.txt        # optional, for yt-dlp logins
   cp assets/robloxkeys.example.txt assets/robloxkeys.txt  # optional
   cp assets/proxies.example.txt assets/proxies.txt        # optional
   cp assets/apifykeys.example.json assets/apifykeys.json  # optional
   ```

   Each variable in `.env.example` has a comment describing its format. Leave a variable blank if you don't use that feature.

3. Start the bot:

   ```bash
   python main.py
   ```

   This starts the web server on `127.0.0.1:41900` and logs the bot in with `TOKEN`.

## Notes

- Keep `.env` and the other real config files private. Git already ignores them.
- `data.db` (the user database) is created automatically on first run.
- Some features need extra accounts or keys (email, CDN uploads, webhooks). The bot still starts without them, but those commands won't work.
