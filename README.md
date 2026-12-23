# DPDP Consent Check: a free Claude and ChatGPT skill

Check whether your sign-up and opt-in forms are ready for India's Digital Personal Data Protection Rules, which apply in full from 13 May 2027. Upload screenshots and get a readiness score, every gap, and your consent wording rewritten.

By [Biju Nambiar](https://www.linkedin.com/in/biju-nambiar/), co-founder of Comsense. It runs in your own Claude or ChatGPT account.

**[Download the skill (.zip)](https://github.com/bijuname/dpdp-consent-check-skill/releases/latest/download/dpdp-consent-readiness-check.zip)** · More at [bijunambiar.com/free-tools](https://bijunambiar.com/free-tools/dpdp-consent-check)

## What you upload

Screenshots of your sign-up forms, checkout opt-ins, cookie banners and preference centre. Nothing about your customers.

## What you get

- A readiness score out of 100
- 30 checks across notice, consent, withdrawal, children's data and records
- Each gap marked Law or Good practice
- Your consent wording rewritten
- A plan to 13 May 2027

## Install

**Claude (claude.ai or the desktop app):** download the zip above, go to Settings → Capabilities → Skills, and upload it. Then start a chat, say "Run the DPDP Consent Check" and attach your screenshots.

**Claude Code:**
```bash
git clone https://github.com/bijuname/dpdp-consent-check-skill.git ~/.claude/skills/dpdp-consent-readiness-check
```

**ChatGPT:** create a custom GPT, paste `SKILL.md` into its instructions and upload the two files in `references/` as knowledge.

## Not legal advice

This is a readiness check based on the Digital Personal Data Protection Act 2023 and the DPDP Rules 2025. Have your lawyer review anything you change.

## Also free

[Hidden Revenue Audit](https://github.com/bijuname/hidden-revenue-audit-skill): find the revenue sitting in your order history. Both skills together: [free-skills-for-consumer-brands](https://github.com/bijuname/free-skills-for-consumer-brands).

## Want more like this?

[Marty](https://marty.bijunambiar.com/?utm_source=github&utm_medium=readme&utm_campaign=dpdp-consent-check) is my calm, free weekly martech newsletter. Five minutes, every Sunday.

## Licence

MIT. See [LICENSE](LICENSE).
