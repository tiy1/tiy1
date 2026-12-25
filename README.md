# Tiyi Ayeva

I'm the founder of [EMBR](https://embrhealthcare.com), a health record for the menopause transition, now in beta. I run product and engineering: I decide what gets built, review it and ship it.

### What I'm building

EMBR turns symptom and cycle entries into a summary people can bring to their doctor.

- **Rules first, AI last.** Fixed rules calculate every pattern, so the same record gives the same result. A language model only puts those results into words.
- **AI output is checked.** Automated checks catch invented citations, prohibited medical language and the wrong language, using 15 fictional records in English, French and Japanese.
- **Privacy is built in.** Personal notes are encrypted and never sent to the model. Employers only see totals for groups of five or more.

### Stack

**Web and mobile:** TypeScript, Next.js, React, React Native (Expo)<br>
**Backend:** Node.js, Express, PostgreSQL, Prisma, Redis<br>
**Testing and CI:** Vitest, Playwright, GitHub Actions

### How I work

I build with Claude Code, which writes much of the code. I set the scope, make the product and privacy decisions, and review and merge the changes. Every pull request runs type checks, unit and browser tests, and a secret scan.

Before EMBR, I worked in strategy, finance and technology, including at Chanel, Christian Dior Couture and Deloitte.

### See it

**Code:** [ai-summary-checks](https://github.com/tiy1/ai-summary-checks) is a small, standalone version of how I check AI-written health summaries, with tests that prove the checks catch bad output.

**Product:** EMBR's own code is private, but you can see the [website](https://embrhealthcare.com) · [sample record](https://embrhealthcare.com/maya.html) · [why I built it](https://embrhealthcare.com/founder.html)
