# AI, Tested (weekly newsletter)

milli-ai.com reads `issues.json` + `issues/*.md` from this folder at runtime (raw.githubusercontent, cached 10 min). No publish needed.

- An issue is emailed to every non-unsubscribed lead once its `sendAt` passes (window: 72 h). Each lead gets each issue at most once.
- Fields: number (unique int), slug (url), title (web page), subject (email), preview (meta description), sendAt (ISO UTC), file.
- Allowed placeholders in issue markdown: {{firstName}} {{siteUrl}} {{offerUrl}} {{unsubscribeUrl}}. Others are stripped.
- Web: https://milli-ai.com/api/newsletter/issues/<slug> and /api/newsletter/archive. Sign-up page: https://milli-ai.com/newsletter.html
- Kill switch: env NEWSLETTER_ENABLED=false. To pull an issue before it sends, move its sendAt into the future or delete its entry.
- Rules: real, dated, sourced news only. Bot on Trial numbers only from backtests/VERIFIED-STATS.md.

## HARD RULES (Rob, Dec 19-20, 2026) - these override any older issue or prompt
- NEVER compare to holding: no "buy-and-hold", "beat holding", "than holding", "vs holding" or hold curves, anywhere in an issue.
- Bot on Trial uses the 3 tests and verdicts in /mnt/project-files/instagram/pipeline/3d/BOT-ON-TRIAL.md (profitable 10+/12; worst drop shallower than -40% on 8+/12; no trade lost more than 25% on 10+/12). Use the verdict listed there.
- Before committing an issue, grep it for "hold" and rewrite any comparison.
- Verdict names (Rob 12-21): PASS / YELLOW CARD / FAIL. Never "SEATBELT" or "PROBATION".
