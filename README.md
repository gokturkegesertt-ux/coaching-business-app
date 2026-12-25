# Coaching business app (working name: Koç Defteri)

> A web app that helps independent fitness coaches in Turkey run their day-to-day business. Built and tested as a solo founder.

- **Status:** private beta with real coaches, public launch planned for 2027.
- **Role:** solo founder. I own product, design decisions and testing, and I build the code together with AI coding tools.
- **Code:** private repository. Happy to walk through it in an interview.

---

## The problem, in one paragraph

Independent coaches run their business from chat apps, notes and spreadsheets. In interviews with personal trainers, the same pains kept coming up: details about each student get lost, admin is done by hand, and coaches struggle to show students their progress. Existing tools didn't fit the way these coaches actually work.

## How I worked

- **Interviews first.** I talked to coaches before building and kept a running interview guide. Features were added only when a coach's answer justified them.
- **Written product principles.** I set a few rules early (what we will never build, how AI may and may not act, how sensitive data is handled) and used them to say no to ideas.
- **Simplicity as a goal.** The users are not tech-savvy, so I ran a 25-item simplification audit that removed more UI than any feature added.

## How it was built

- **Stack:** TanStack Start (React 19, SSR), Supabase (Postgres with row-level security), strict TypeScript, Zod validation on every server function, TanStack Query, Vitest.
- **AI:** server-side only, and the API key never reaches the browser. AI drafts and the user approves. Nothing is saved or sent without a tap.
- **Privacy by design:** health-related data handled with Turkish data protection law (KVKK) in mind. No audio stored, consent recorded, data minimised.
- **Security:** every server function requires an authenticated session and every table is protected by row-level security. I verified with a cross-account test that one user cannot read another user's data.

## How it was tested

- **232 automated tests,** including 62 edge-case scenarios. Writing them uncovered real bugs before any user hit them.
- **Synthetic persona walkthroughs.** I drove the live app in a real browser as five different user personas, from a low-tech 50-year-old to a power user with 70 clients. Each round produced a findings report and a set of fixes.
- **Real-world conditions.** I tested on slow 3G and ran a one-hand thumb-zone audit. Both led to concrete fixes: an instant loading screen, recordings that survive a failed upload, and bottom-sheet dialogs on phones.
- **Pilot with real users.** A 14-day test with real coaches against success criteria written before the test started: activation, use on at least 6 different days, week-2 retention, and an "if this closed tomorrow?" interview question.

**Pace:** about 115 small commits in the first ~3 weeks (December 2026).

## Results

_To be filled in after the pilot: activation, week-2 retention, willingness to pay._

## What I learned

- **Interviews beat assumptions.** One interview answer moved a "later" feature into the core of the product.
- **Simplicity takes work.** Removing things was harder, and more valuable, than adding them.
- **AI is most useful when it's invisible.** It does work in the background, and there is no chat assistant anywhere.
