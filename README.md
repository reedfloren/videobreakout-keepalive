# videobreakout-keepalive

Keeps [VideoBreakout](https://videobreakout.com) (Render free web service `shorts-signal-web-qx6z`) from spinning down after 15 idle minutes.

The workflow in `.github/workflows/keepalive.yml` requests `https://videobreakout.com/health` every 10 minutes via GitHub Actions cron. GitHub Actions is free for public repositories.

The first day of each month it also makes a small heartbeat commit, because GitHub disables scheduled workflows in public repositories after 60 days without repository activity.
