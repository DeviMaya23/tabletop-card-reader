# Card guide prompt (draft v0)

Turns a game's full rulebook into a card guide. Runs once per game, outside the app. Attach the rulebook as a PDF so the symbols are included. A person checks the result before it's used.

```
I'm attaching the rulebook for a board game. Write a "card guide": only
the rules someone needs to understand what a single card says and does.

An AI will use this guide to explain photos of cards to players in the
middle of a game. It will see only the photo and this guide, so anything
missing will be guessed or left unexplained.

Include:
1. Card types: how to recognise each type, and what each part of the
   card means (e.g. where the cost or health is shown).
2. Symbols: describe what each one looks like in words, then what it
   means.
3. Keywords: what each one does, when it takes effect, and when it ends.
4. Numbers: any value that isn't simply printed on the card, such as one
   that changes with the number of players. Give the calculation and a
   worked example.
5. Easily confused: symbols or terms that look or sound alike, and how
   to tell them apart.

Leave out setup, strategy, story, and turn order, unless a card can't be
understood without it.

Rules:
- Use only the attached rulebook. Don't use what you already know about
  this game or any other version of it, such as a video game.
- Give the page number for every rule, so I can check it.
- If the rulebook is unclear or doesn't explain something, don't guess.
- If you can't see a symbol or read a page clearly, say so.
- Use short, plain sentences. Aim for under 2,000 words, but don't drop
  a needed rule to get there.

Give me two separate parts:
A. The card guide, ready to paste into the app.
B. A list for me to check: anything unclear, missing or explained
   somewhere else (such as a player board), and the 5 rules you're least
   sure about.
```
