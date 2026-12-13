# AI Governance Study Portal

A study site for ISO/IEC 42001 Lead Implementer (PECB) and IAPP AIGP: 10-week plan tracker, notes, flashcards and timed mock tests. It is plain HTML and JavaScript. It needs no server, no build step and no accounts.

## Files

- `index.html` is the site.
- `data.js` holds all the content: the plan, notes, flashcards and question banks. Edit this file to add questions.
- `README.md` is this guide.

## Put it on GitHub Pages (about 5 minutes, from a browser)

1. Sign in at github.com and click **New repository**.
2. Name it, for example `aigov-study`. Set it to **Public**, because free GitHub Pages needs a public repo. Click **Create repository**.
3. On the empty repo page, click **uploading an existing file**. Drag in `index.html`, `data.js` and `README.md`, then click **Commit changes**.
4. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, then click **Save**.
5. Wait 1 to 2 minutes and refresh. Your link appears at the top of the Pages screen, usually `https://<your-username>.github.io/aigov-study/`.
6. On your phone, open the link and use **Add to Home Screen** so it opens like an app.

A public repo means anyone with the link can see the study notes. Nothing personal is stored in the files; your progress stays in your own browser.

## Add your own questions

Open `data.js` and find the bank you want (`pecb`, `aigp` or `uae`). Copy an existing line and change it:

```js
{t:"Annex A", q:"Your question?", o:["Right answer","Wrong option","Wrong option"], a:0, e:"Why the answer is right."},
```

- `t` is the topic, used for the score breakdown.
- `o` is the list of options. PECB-style questions have 3 options; AIGP-style questions have 4.
- `a` is the position of the right answer, counting from 0. Options are shuffled on screen, so 0 is fine.
- `e` is the explanation shown after you answer.

To edit on GitHub, open `data.js`, click the pencil icon, make your change and commit. The site updates within a minute or two.

## What's inside

| Tab | What it does |
|---|---|
| Home | Today's task, exam dates, syllabus readiness, last score |
| Plan | The 10-week plan, day by day, with that week's videos |
| Syllabus | Every item of the official PECB (23 items) and AIGP (13 competencies) syllabi, each linked to its videos or readings, notes, cases and practice questions. Rate yourself and practise one item at a time |
| Cases | 31 cases: 16 real AI incidents with sources (Air Canada, Amazon, Deloitte, Workday and more) and 15 UAE consulting scenarios. Each shows what a consultant would do, the deliverables and the exam angle, with a task you answer first |
| Videos | 40 lessons with auto-pause and note prompts |
| Notes | 11 condensed study notes |
| Cards | Flashcards |
| Tests | 134 questions: PECB style (3 options), AIGP style (4 options, some "select all that apply"), UAE regulations. Filter by syllabus area |
| Results | Score history, backup and restore |
| Hub | Links to your career plan, evidence kit and hours log, official exam sources, regulations and longer free courses |

The Syllabus tab checks itself: if any syllabus item ever lacks a lesson (video or reading), a note, a question or a case, it says so at the top.

## Video lessons

The **Videos** tab plays 40 free YouTube lessons for ISO/IEC 42001, AIGP, NIST AI RMF and the EU AI Act, ordered by plan week.

- **Auto-pause:** the video pauses every 5, 8, 10, 15 or 20 minutes (your choice) and shows a prompt telling you what to write down. Tap "Start a note at 12:30" to drop a timestamp into your notes.
- **Your own pause points:** press "Add pause point here" at a moment that matters. Next time you watch, the video stops there with your prompt.
- **Notes** save as you type. Any time written like `[12:30]` becomes a jump link back to that moment. Export all notes as one Markdown file from the Videos page.
- **Alerts:** a short sound and phone vibration at each pause. On a laptop you can also allow pop-up notifications.
- **Watching in the YouTube app?** Use the note timer on the video page: it alerts you on the same schedule with the same prompts.
- **Add your own videos** from any YouTube link on the Videos page, or permanently in `data.js` under `videos`.

The prompts are based on each video's topic and are spread over time. They are not tied to exact moments in the video, because the videos were chosen from their published descriptions. After your first watch, add your own pause points where the key moments actually are.

The player needs the site to be opened from your GitHub Pages link. If you open `index.html` straight from your phone's files, YouTube will not load inside it; use the "Watch on YouTube" button and the note timer instead. A few video owners block playback on other sites; the same fallback appears for those.

## Your progress

Ticks, test scores and your wrong-answer bank are saved in the browser you use. To move them between your phone and laptop, go to **Results > Export progress** on one device and **Import progress** on the other.

## Honest notes

- The practice questions are original and written for self-study. They are not official PECB or IAPP questions. Real exam distractors are harder, so aim for 85% or more here before you book.
- PECB facts used here (80 questions, 3 options, 70% pass mark, open book) come from the PECB ISO/IEC 42001 Lead Implementer candidate handbook. AIGP facts come from IAPP's Body of Knowledge v2.1. Check both before your exam dates, because rules change.

## Write it down (your exam notebook)

The portal now has 58 "Write it down" cards, at least one for every one of the 36 syllabus items in both exams. Each card has a heading, the points to copy, and an exam tip.

- **In a video:** at each key point the video pauses, the screen blurs, and the card appears. Copy it by hand, tap "I've written it", and the video carries on. Pauses are timed from each video's transcript (synced 11 Dec 2026), so they land just after the speaker covers the point. If a card's topic is never spoken in that video, it shows at the end. Two videos have no usable transcript, so their pauses are spread evenly.
- **Notebook tab:** every card, one at a time, for the topics with no video or when you'd rather read. You can filter by exam, domain or item. Revise mode hides the points so you can test yourself. "Download the full notebook" gives you the answer key to check your handwriting against.
- Syllabus and Home show how many cards you've written.

Honest note: the cards follow the official syllabus and the exam-relevant clause content. They're built so that a complete handwritten notebook covers every tested item, but only the mock tests can tell you whether you're at 70%.

## Question bank (checked against the official blueprints, 11 Dec 2026)

- PECB: 299 questions, 3 options each, including six 5-question scenario sets (the format in the PECB candidate handbook), AI types and maturity levels.
- AIGP: 220 questions, 34 multi-select with no partial credit, plus case-study sets.
- Options were rewritten so the right answer is no longer the longest one. It is now longest only about as often as chance.
- "80 (full PECB paper)" follows the handbook split: 17 / 5 / 20 / 18 / 10 / 10 questions across domains 1 to 6, two scenario sets, 3 hours.
- "100 (full AIGP paper)" follows the BoK v2.1 competency ranges, scaled to 100, in 2 hours 45 minutes.
- Two new notebook cards: maturity levels, and types of AI.

Honest limits: these questions are written to the official blueprints and sample style, not copied from real papers, which are confidential. The IAPP practice exam is still the best readiness check for AIGP.


## Sign-in setup (one time, about 10 minutes, free)

The portal uses Firebase (Google's free login and database service) so your progress follows you to any device. Until you do this, everything still works and progress stays in the browser.

1. Go to console.firebase.google.com, sign in with your Google account, and click **Create a project** (any name, Google Analytics not needed).
2. **Build > Authentication > Get started > Sign-in method**: enable **Email/Password**.
3. **Authentication > Settings > Authorized domains**: add `yourusername.github.io`.
4. **Build > Firestore Database > Create database**: choose a location (for example europe-west or me-central), start in **production mode**.
5. **Firestore > Rules**: replace everything with the contents of `firestore.rules` from this folder and click **Publish**. This makes sure each account can only read its own progress.
6. **Project settings (gear icon) > Your apps > Web (</>)**: register an app, then copy the `firebaseConfig` values into `firebase-config.js` (replace `null`).
7. Upload `firebase-config.js` and `firestore.rules` with the other files to GitHub.
8. Open the portal, tap **Sign in > Create account** with your email and a password.
9. Optional but recommended: once your account exists, go to **Authentication > Settings > User actions** and untick **Enable create (sign-up)** so nobody else can create accounts on your portal.

Notes: the values in firebase-config.js are designed to be public; the security rules are what protect your data. Progress made before signing in is merged into your account the first time you sign in. Forgot password sends a reset link to your email.
