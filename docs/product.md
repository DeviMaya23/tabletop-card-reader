# Tabletop Card Guide: product brief

## Problem
People playing the Slay the Spire board game get stuck on what a card's symbols and words mean, and sometimes on how its rules work. Today they photograph the card and ask Gemini. Gemini can sound confident even when it's unsure, so players can't tell which parts to trust.

A saved Gemini prompt plus a rules summary could do much of this. The app should be better because:
- there is nothing to set up or type
- everyone uses the same checked rules
- unclear parts are marked instead of guessed

## User
- **Player (normal user):** on their phone, in the middle of a game.
- **Admin:** looks after the rules. Can also scan, to test changes.

## MVP
Scan a card, get an explanation, and reopen it later.

- Mobile web app. Slay the Spire only. One card per photo, taken or chosen from the phone.
- The AI answers from a **card guide**: only the rules that help explain a card.
- An LLM drafts the guide from the full rulebook, outside the app. The admin checks it, then pastes it in. The drafting prompt can be reused for other games.
- People sign in with an account they already have. Only approved emails get in. Roles are assigned outside the app.
- AI spending is limited to $5 USD a month, shared by everyone. When it's reached, the app says scanning is unavailable.

## Main flow and screens
Sign in > Scan > Answer > saved to History

- **Scan:** take or choose a photo, then check it before scanning.
- **Answer:** card name and a short summary, with the full breakdown below. Shows how numbers were worked out, e.g. "Health: 23 (20 + 3)". Marks unclear parts and shows how many there are at the top. Has a small photo that opens larger, and the time of the scan.
- **History:** the user's own scans. Reopen or delete. Reopening doesn't use the AI. Each scan's photo and answer are deleted after 30 days.
- **Admin area:** admins only, designed for computers first. View and edit the card guide and see when it last changed. Warns before unsaved changes are lost. Add and delete game buttons are visible but disabled. On screen, the card guide is called "Card rules" so it isn't confused with the app's name.
- **Everywhere after sign-in:** a sign-out link, except while a scan is running. Admins also get a link to the admin area.

## Example scenarios

| Situation | What happens |
|---|---|
| Clear photo of a Slay the Spire card | Explained and saved |
| Part of the card is unclear | The rest is explained, the unclear part is marked, and it's saved |
| Too blurry to tell which card it is | Asks for a new photo. Not saved |
| Card from another game, or no card in the photo | Rejected, with the supported game named. Not saved |
| The answer looks wrong | The player scans again and can delete the wrong one. If it's still wrong, they tell the admin |
| The card guide is edited | The next scan uses it. Saved answers don't change |
| Someone who isn't approved signs in | Stopped at the login page. Can't scan |
| A player opens the admin area or someone else's scan | "Page not found" |
| No internet | "No connection". The photo stays so they can try again |

## Requirements
Confirmed 27 Dec 2026. All are V1. F6 is built last and dropped first.

**Functional**

| # | Requirement | Why | How to check |
|---|---|---|---|
| F1 | Only approved people can sign in | Scans cost money | Try an approved and an unapproved account |
| F2 | Take or choose a photo, see it, then scan it or pick another | Catches bad photos before paying | Try camera, upload and picking again |
| F3 | Explain the card: name, summary and every part with its workings | The core use | Scan a clear card |
| F4 | Mark parts it can't read or the guide doesn't cover | No guessing | Scan a partly covered card |
| F5 | Reject photos too blurry to identify, and unsupported or missing cards, without saving | No made-up answers | Try a blurry photo, another game's card and no card |
| F6 | Save explained cards, even if the player leaves after upload. Reopen or delete your own. Delete after 30 days | Look up a card again; privacy | Leave mid-scan, reopen, delete, age a scan to 31 days |
| F7 | Admins view and edit card rules, used from the next scan. Players get "Page not found" | Rules can be corrected | Edit a rule and rescan; try as a player |

**Non-functional**

| # | Requirement | Why | How to check |
|---|---|---|---|
| N1 | On 20 cards, at least 16 fully right and no confident wrong answers | Players trust what's marked clear | Card test against the cards and rulebook |
| N2 | AI spend at most $5 USD a month | My budget | Workspace limit set, auto-reload off |
| N3 | 18 of 20 scans answer within 10s; give up at 60s | Used mid-game | Time the card test; force a slow reply |
| N4 | Server checks every request: approved users only, no self sign-up, own scans only, admin-only rules, no API keys on phones. Removed users are refused on their next request | Protects data and money | Try each as the wrong or a removed user |
| N5 | Every failure shows a clear message and keeps the photo | Easy to retry | Cut the internet, force errors |
| N6 | Player screens fit a phone without sideways scrolling; unclear parts have an icon and label | Phone use; not colour alone | View on a phone and in greyscale |
| N7 | Supports up to 10 approved people (a guess) | A handful of players | Review the list; adjust if it grows |

- **Fully right:** every part's meaning and numbers are correct. **Confident wrong:** something incorrect is marked as clear.
- N1 is set before testing. The times in N3 are estimates until the card test. If they're missed, a faster model is used only if it also passes N1.

## Later
- More games, including working out which game a card belongs to
- Reporting a wrong answer inside the app
- Generating the card guide inside the app: the admin pastes in the full rules, clicks "Generate", then checks and edits the draft before it's used
- Tokens and other game pieces
- Photographing the whole board for help when losing (end goal)

## Out of scope
Strategy advice, public sign-up, a native app, an entry for every card, managing users inside the app, spending limits per user, generating the card guide inside the app (in V1 it's drafted with an LLM elsewhere and pasted in by hand).

## Assumptions
- A card guide is enough for correct answers, without an entry for every card. **This is the biggest risk.** Test it on 10-20 cards, mixing player cards (the ones in a player's deck) and enemy cards. The tests so far used one enemy card and Gemini, so they need repeating with the AI model the app will use.
- The app treats the card guide as correct, so it has to be checked first.
- Players have an account they can sign in with, such as Google.
- V1 takes one to two weeks. History is built last and is the first thing to drop.

## Open questions
- Is N1's pass mark (16 of 20, no confident wrong answers) acceptable to my mentor?
- Is the online card database for the board game, not the video game?
- Who can check answers for enemy cards? The database doesn't seem to include them.
- Can a regular player share 3-5 real photos, with Gemini's answers?
- Can someone who knows the game confirm that Snecko starts with 23 health?
