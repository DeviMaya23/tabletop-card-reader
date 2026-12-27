# Tabletop Card Guide

A mobile web app that explains board game cards. A player photographs a card and gets a short explanation, with a full breakdown below. Parts the app can't read or doesn't have rules for are marked instead of guessed.

V1 supports one game: Slay the Spire: The Board Game.

**Status:** design finished, nothing built yet. The first task is the card test, which checks whether the answers are accurate enough.

## Where things live

| Folder | What's in it |
|---|---|
| `docs/product.md` | What the app does, the requirements (F1-F7, N1-N7) and what's out of scope |
| `docs/ui.md` | The screens and UI decisions, with a link to the mockups |
| `docs/solution.md` | How it's built, key decisions, failures, costs and risks |
| `prompts/scan.md` | The prompt that explains a card |
| `prompts/card-guide.md` | The prompt that turns a rulebook into a card guide |
| `guides/` | The card guide for each game |

Docs say what and why. GitHub Issues say what's next.

## How I work

1. Decide what to build, how it looks, then how it's built, before any code.
2. Split the work into milestones and small stories. Each story names the requirement it covers and has a "done when..." line.
3. Work on one story at a time:
   - The AI agent suggests a plan, and I approve or change it.
   - One agent builds it on a branch, with tests.
   - Automatic checks run, and I check it against "done when...".
   - I read the risky parts closely: sign-in, permissions and anything that spends money.
   - Merge, deploy, close the issue.
4. At the end of each milestone, test the whole app by hand.
