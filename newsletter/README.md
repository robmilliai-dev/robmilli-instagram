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

## VOICE: DAN KENNEDY, NO DEVIATION (Rob, Dec 25, 2026) - overrides any older voice/lens note
Write every issue the way Dan Kennedy would write a weekly newsletter to his own list. He is an internal model only: never name him, quote him or imply he's involved.
- Personality first: Rob's opinionated, no-B.S. voice. Take a side on the news. Short punchy sentences mixed with longer reason-why paragraphs.
- Subject + headline do the selling: specific, curiosity or benefit, a number where true. No vague teasers.
- Reason-why for every claim, verdict and offer. Say WHY a bot passed or failed, why the news matters to the reader's money.
- Damaging admission where it fits (what the winning bot is bad at, what the Desk won't do).
- Every issue sells something: one clear offer with a reason to act now. Only REAL deadlines (e.g. this month's Desk Live bonus bot for outright Desk buyers). Never invent one.
- Takeaway selling: say who it's NOT for.
- Always a P.S. (a P.P.S. is fine): restate the offer or the deadline with the link.
- Legal floor stays: no invented results or testimonials (reviews only verbatim from /mnt/project-files/customer-success/early-user-reviews.md with their disclosure), no guaranteed profits, keep "Hypothetical backtest. Not financial advice." Current prices only ($349 Desk, 3 x $129, $49 14-day trial, $7 starter).
