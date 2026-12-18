# AI, Tested (weekly newsletter)

milli-ai.com reads `issues.json` + `issues/*.md` from this folder at runtime (raw.githubusercontent, cached 10 min). No publish needed.

- An issue is emailed to every non-unsubscribed lead once its `sendAt` passes (window: 72 h). Each lead gets each issue at most once.
- Fields: number (unique int), slug (url), title (web page), subject (email), preview (meta description), sendAt (ISO UTC), file.
- Allowed placeholders in issue markdown: {{firstName}} {{siteUrl}} {{offerUrl}} {{unsubscribeUrl}}. Others are stripped.
- Web: https://milli-ai.com/api/newsletter/issues/<slug> and /api/newsletter/archive. Sign-up page: https://milli-ai.com/newsletter.html
- Kill switch: env NEWSLETTER_ENABLED=false. To pull an issue before it sends, move its sendAt into the future or delete its entry.
- Rules: real, dated, sourced news only. Bot on Trial numbers only from backtests/VERIFIED-STATS.md.
