# WeChat Official Account RSS Crawler

A Claude Code skill that subscribes to WeChat Official Accounts via [WeWe RSS](https://github.com/cooderl/wewe-rss), using only a single article URL.

## How It Works

Give Claude a WeChat article link → it calls the WeWe RSS API to fetch the account info and add the subscription → returns your RSS feed URL. No manual copy-pasting of `__biz` values needed.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- [Claude Code](https://claude.ai/code) with skills support

## Setup

### 1. Start WeWe RSS

```bash
docker compose up -d
```

This starts WeWe RSS at `http://localhost:4000` with SQLite storage. Your account data is stored in `~/.wewe-rss/` on your machine — **never committed to this repo**.

### 2. Login with WeChat Reading account

1. Open `http://localhost:4000/dash/accounts`
2. Click **Add Account** and scan the QR code with the **WeChat Reading (微信读书) App**
3. Confirm login on your phone

### 3. Install the skill in Claude Code

Copy `skill.md` to your Claude skills directory:

```bash
mkdir -p ~/.claude/skills/wechat-rss
cp skill.md ~/.claude/skills/wechat-rss/skill.md
```

### 4. Use it

Just paste a WeChat article URL into Claude Code:

```
https://mp.weixin.qq.com/s/xxxxxxxxxx
```

Claude will automatically subscribe and return:
- RSS feed URL: `http://localhost:4000/feeds/<id>.atom`
- Dashboard link: `http://localhost:4000/dash/feeds/<id>`

## Subscribing the RSS Feed

Use any RSS reader to subscribe to the feed URL (e.g. [NetNewsWire](https://netnewswire.com/), [Reeder](https://reeder.app/), [Inoreader](https://www.inoreader.com/)).

## Privacy

- Your WeChat account, subscriptions, and article data are stored locally in `~/.wewe-rss/`
- Nothing personal is stored in or required by this repository
- The `AUTH_CODE` defaults to `123456` — change it in `docker-compose.yml` if needed

## Troubleshooting

| Error | Fix |
|-------|-----|
| WeWe RSS not running | `docker start wewe-rss` |
| "暂无可用读书账号" | Re-scan QR code at `http://localhost:4000/dash/accounts` |
| Token expired | Re-scan QR code |
| Network error (AggregateError) | Retry after a few seconds |
