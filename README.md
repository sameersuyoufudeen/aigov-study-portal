# AI Governance Study Portal

Study site for **PECB ISO/IEC 42001 Lead Implementer** and **IAPP AIGP**. Live at: https://sameersuyoufudeen.github.io/aigov-study-portal/

Plain HTML and JavaScript on GitHub Pages. Sign-in and cloud-saved progress use Firebase (free tier).

## Files

| File | What it is |
|---|---|
| index.html | The site |
| data.js | All content: plan, syllabus, notes, notebook cards, cases, videos, question banks |
| firebase-config.js | Firebase project settings (public by design; security rules protect the data) |
| firestore.rules | Database rules: each account can only read and write its own progress |
| README.md | This guide |

## Tabs

| Tab | What it does |
|---|---|
| Home | Today's task, syllabus readiness, notebook progress, last score |
| Plan | 10-week plan, day by day, with that week's videos |
| Syllabus | All 23 PECB items and 13 AIGP competencies, each linked to lessons, notes, cases, notebook cards and practice |
| Notebook | 60 "Write it down" cards covering every syllabus item. Write mode, revise mode, and a downloadable answer key |
| Cases | 31 cases: 16 real AI incidents and 15 UAE consulting scenarios, each with what a consultant would do |
| Videos | 40 lessons. The video pauses, blurs and shows a "Write it down" card at the moment each point is covered (timed from transcripts) |
| Notes | 11 condensed study notes |
| Cards | Flashcards |
| Tests | PECB 299 questions (3 options, six 5-question scenario sets), AIGP 220 (4 options, 34 multi-select), UAE 12. Full mock papers follow the official blueprints: 80 questions in 3 hours for PECB, 100 in 2 h 45 for AIGP |
| Results | Score history, export and import |
| Account | Sign in so progress follows you to any device |

## Your progress

Progress saves in the browser instantly, and to your account a moment later when you are signed in. Signing in on a new device merges both. Results > Export still gives you a backup file.

After creating your own account, switch off new sign-ups in Firebase: Authentication > Settings > User actions > untick "Enable create (sign-up)".

## Add your own questions

In data.js, copy a question in the bank you want and edit it:

```
{t:"Annex A", q:"Your question?", o:["Right answer","Wrong option","Wrong option"], a:0, e:"Why it is right.", s:"P2.4"}
```

`s` is the syllabus item. Options are shuffled on screen. Keep wrong options about as long and plausible as the right one.

## Honest limits

- Questions are original, written to the official PECB handbook and IAPP Body of Knowledge v2.1. They are not real exam questions, which are confidential.
- Use the IAPP official practice exam before booking AIGP, and the sample scenario in the PECB candidate handbook before booking PECB.
- PECB open-book rules list the standard, training course materials and personal notes from the training course. Check with PECB whether a self-made notebook is allowed in the exam room.
