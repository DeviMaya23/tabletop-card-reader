# Tabletop Card Guide: UI mockups and decisions

27 Dec 2026. Covers how the screens look and behave. What the app does is in `docs/product.md`, and how it's built is in `docs/solution.md`. To be presented on Mon 28 Dec.

**Mockups:** [Card explainer mockups](https://claude.ai/artifact/QRdcuva4rDk4AFKTUYu3NP). The "Screens" page has the 24 final screens. The "Not chosen" page has the two other Answer layouts.

Card details and rules in the mockups are invented samples. They haven't been checked against the real game.

## Screens

| Screen | Versions |
|---|---|
| Answer (phone) | Partly unclear, everything clear, couldn't save, photo opened |
| Scan (phone) | Ready, ready as an admin, photo chosen, waiting |
| Scan failed (phone) | Too blurry, wrong game or no card, unavailable, over 60 seconds, something went wrong, no connection |
| History (phone) | With scans, empty, delete confirmation |
| Sign-in and 404 (phone) | One each. The login page itself is Kinde's |
| Admin (computer) | Viewing, editing, saved, save failed, discard changes |

## Decisions

| Decision | Reason |
|---|---|
| Plain look, light only, teal accent | Quick to read mid-game. One theme means checking each screen once. Teal stays clear of amber (unclear) and red (errors) |
| Answer shows the summary, then every part in card order | Players can follow along with the real card, and nothing is hidden behind a tap |
| Unclear parts get an icon, a label and a count at the top | Meaning doesn't depend on colour, and people who only read the summary still see the warning |
| Small photo that opens larger | Players can check the answer against the card |
| Scan time at the bottom of the Answer | Tells apart two scans of the same card |
| Photo check before scanning | Catches bad photos before a scan is paid for |
| Menu hidden while scanning | A scan ends in an answer or a failure message |
| One layout for all scan failures | Less to build. The main button is "Take a new photo" when the photo is the problem, and "Try again" otherwise |
| "Scanning is unavailable" appears only after a failed scan | The app doesn't count spending, so it can't know earlier |
| Only "No supported card found" names Slay the Spire | The other player screens stay the same when more games are added |
| Delete only from History, with a confirmation | Avoids accidental deletes mid-game |
| Admin link only for admins, and 404 for everyone else | Players never see a page they can't use |
| "Card rules" instead of "card guide" on admin screens | Avoids confusion with the app's name |
| Warning before discarding rule edits | A long paste is easy to lose |

## No mockup needed

- **History can't load or delete:** reuse the "No connection" and "Something went wrong" messages.
- **Closing the tab while editing rules:** the browser shows its own warning.
- **Restoring an old version of the rules:** done in the database for V1.
