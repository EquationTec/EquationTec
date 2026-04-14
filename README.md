# EquationTec

Scraping engineer. Anti-bot, captcha, proxy rotation, Playwright. Python.

## Available for

- Data extraction from sites with Cloudflare / DataDome / PerimeterX / Akamai
- Captcha automation (image grid, slider, rotate, broken-circle, reCAPTCHA fallback)
- Authenticated + session-persistent scrapers
- Playwright stealth engineering and fingerprint calibration
- Proxy-rotation and health-check infrastructure
- Scraper maintenance retainers

## Open-source

Released under MIT, no hidden strings. Happy to walk through the code on a call.

- **[captcha-toolkit](https://github.com/EquationTec/captcha-toolkit)** —
  classical-CV captcha solvers. Broken-circle shipped; silhouette, slider,
  rotate planned. Synthetic fixtures, zero third-party assets in repo.
- **[pw-stealth-kit](https://github.com/EquationTec/pw-stealth-kit)** —
  Playwright init script covering 13 detection vectors (webdriver, canvas,
  WebGL, AudioContext, WebRTC, iframe toString, screen, etc.) plus
  human-like mouse and timing primitives.
- **[proxy-rotator](https://github.com/EquationTec/proxy-rotator)** —
  async proxy pool. Round-robin / random / least-used strategies,
  exponential-backoff cooldown, sticky sessions, tag filtering, health
  checks via injectable probe. Integrations for Playwright, httpx, requests.

Each repo ships with pinned-SHA CI, ruff + pytest, and docs aimed at a
technical reader skimming in under a minute.

## Stack

Python 3.10+ primary. Playwright, httpx, OpenCV, asyncio. Comfortable in
Linux/systemd/nginx for deployment. Prior experience in security research,
threat intel, and quant research systems.

## Contact

`zach@equation-tec.com`

For paid work, briefly describe the target site, volume, cadence, and any
anti-bot systems you've already identified. Rough quotes within a day.
