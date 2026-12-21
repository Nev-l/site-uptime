# site-uptime

A GitHub Actions uptime check. Every 5 minutes (often a few minutes late) it requests each site in the `SITES` secret and expects HTTP 200, with three tries. It posts to the `WEBHOOK` secret (a Discord webhook) only when that changes: when a site stops answering, and when all are back.

- `SITES`: one site per line, `<label> <url>`. Labels and URLs are masked in the run logs.
- Run it by hand from the Actions tab; tick "Post a test message" to check the webhook.
- GitHub turns off schedules in a repository with no commits for 60 days; re-enable it from the Actions tab if that happens.
- Public because Actions minutes are free for public repositories.
