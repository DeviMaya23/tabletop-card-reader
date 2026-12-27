# Tabletop Card Guide: solution design

26 Dec 2026, updated 27 Dec after the UI mockups. Covers how V1 is built. What it does is in `docs/product.md`. Screens are in `docs/ui.md`.

## Overview

A player photographs a card. The server sends the photo and the card guide to Claude, which fills in a fixed template. The app shows the answer and keeps it in History for 30 days.

```mermaid
flowchart TD
    P[Svelte pages on the phone] <--> S[Go server on Cloud Run<br/>pages, API, all checks]
    S --> K[Kinde<br/>sign-in]
    S --> C[Claude<br/>explains the card]
    S --> N[(Neon Postgres<br/>roles, guide, answers)]
    S --> R[(Cloudflare R2<br/>photos)]
```

The phone never calls Claude directly, so the API key stays on the server.

## Main flow

1. **Sign in.** Kinde only lets in people I've added, because sign-up is switched off. The app has its own Kinde environment, so my other apps aren't affected. The server checks the sign-in and the person's row and role in Neon on every request. No row means no access, so adding someone takes two steps: add them in Kinde and add their row.
2. **Scan.** The phone shrinks the photo and converts it to JPEG.
3. **Ask.** The server sends Claude the photo, the current guide and the template.
4. **Check.** The server confirms the reply fits the template.
5. **Save and show.** An explained card is saved, then shown. If the player leaves after the upload, the server still finishes and saves it.
6. **History.** Reopening uses the saved copy, not the AI.

**The template** is the same for every card and game:
- **Status:** explained, unreadable, or not a supported card. Only explained cards are saved.
- **Card name and short summary.**
- **Any number of parts,** each with what the AI saw, what it means, how a number was worked out, and a mark: clear, can't read, or not in the guide. The app counts the unclear ones and shows the total at the top.

## Data

| What | Where | Deleted |
|---|---|---|
| Who can sign in | Kinde, added there by hand | When I remove them |
| Roles | Neon, edited there directly | When I remove them |
| Card guide, one version per edit | Neon | Kept, so an old version can be restored |
| Answers, with the guide version and model used | Neon | After 30 days, or when the player deletes the scan |
| Photos | Private R2 bucket, only for this app | Same as answers |
| Keys and passwords | Google Secret Manager | Not applicable |

R2 deletes old photos itself, usually within a day of the limit. A daily job deletes old answers. The app hides anything past 30 days straight away. Anthropic normally deletes API data within 30 days, and deleting a scan in the app doesn't speed that up.

## Key decisions

| Choice | Reason | Turned down |
|---|---|---|
| One app on Cloud Run | One thing to deploy, simple sign-in, no charge while idle | Separate frontend and API: extra sign-in setup. Managed backend: access rules live in someone else's system |
| Go backend | Starts quickly, and Claude has an official Go library | SvelteKit for everything: puts the riskiest parts in the newest tool |
| Svelte frontend | Little code for four simple screens, and a low-risk place to learn something new | React: no variety. Vue: a close second. Solid: its new major version is only weeks old |
| Photos and answers kept for 30 days | Covers a few game nights without storing photos forever | Answers only: can't compare with the photo. Keeping answers for a card library: they're unchecked |
| Neon and R2 | Related data suits Postgres. R2 suits images and expires them itself | Everything in Neon: limited space for images. Firestore: another new tool |
| Kinde decides who gets in, and Neon keeps roles | An identity provider handles accounts, so I don't have to build and look after them myself. Someone I remove may stay signed in, but is refused on their next request once their Neon row is gone | My own accounts: I'd have to handle passwords and resets. Google directly: Google accounts only |
| Anthropic's $5 limit only | One limit is shared by everyone, so the app needn't count | Counting in the app: more to build for little gain |
| One template for all cards | Consistent layout, and the app can highlight unclear parts | Plain text: unclear parts are hard to find. Fields per card type: must be redone for each game |
| Fail clearly | Players can check the rulebook | Backup AI or a queue: extra cost and testing |

**Defaults until the card test:**

| Default | What would change it |
|---|---|
| Claude Sonnet 5.6 | Haiku passes (cheaper), or only Opus passes (dearer) |
| Card guide only | Cards are read correctly, but even an improved guide can't explain them |
| One AI call | Photos are often misread, but explained correctly when given the right details |

## Failures

| Problem | What the player sees |
|---|---|
| Too blurry | Asked for a new photo |
| Another game, or no card | Told which game is supported |
| Claude takes over 60 seconds | "This is taking too long, try again". No automatic retry, to avoid paying twice |
| Claude is down or busy | "Scanning is unavailable right now", after one automatic retry |
| $5 limit reached | The same message. The real reason is in the server logs. History still works |
| Reply doesn't fit the template | "Something went wrong, try again" |
| Saving fails | The answer, with "Couldn't save to History" |
| No internet | "No connection" |
| Not approved | Stopped at Kinde's login page |
| A player opens the admin area or someone else's scan | "Page not found" |
| Answer is wrong | The app can't detect this. It notes that AI can make mistakes. The player scans again or sends the admin a screenshot |

After a failure, the photo stays on the page so it needn't be retaken.

## Costs

- **AI:** at most about $5 USD a month. The app has its own Claude workspace, and auto-reload is off so prepaid credit is the final stop.
- **Everything else:** expected to be $0 on free tiers. Some are shared with my other apps, so small charges are possible.

| Model | Estimated cost per scan | Scans for $5 |
|---|---|---|
| Haiku 5.5 | $0.002 | 2,700 |
| Sonnet 5.6 | $0.04 | 135 |
| Opus 5.6 | $0.07 | 65 |

These are estimates from December 2026 prices. The card test will give real numbers.

## Risks

1. **Confident wrong answers (biggest).** The template makes answers consistent, not correct. The card test measures this.
2. **No test photos yet.** If they don't arrive, the card test becomes the first build task.
3. **Similar cards.** Cards from the Slay the Spire video game may be taken for the board game's. Include one in the test.
4. **Svelte is new to me.** If it isn't working after about a day, switch to React. The backend doesn't change.
5. **Finishing a scan after the player leaves** must be tested on Cloud Run itself, not only on my computer.
6. **One player can use up the month's $5.** Accepted for V1.

## Open questions

- Is at least 16 of 20 fully right, and no confident wrong answers acceptable?
- What does a removed person see if they're still signed in?
- Who can share photos and check the enemy card answers?
- What does Kinde show someone who isn't approved?
