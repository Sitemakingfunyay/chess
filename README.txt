# Duolingo Chess Offline Edition

Double-click `index.html` to run.

File structure:
- index.html: Main application (animations are built in; no external resources required)
- assets/: Chess piece and board assets

This version does not require an internet connection and does not depend on CDNs, external fonts, or online scripts.

## Features

- **Start selection**: On first launch, choose either "Local game (two players taking turns)" or "Play against the computer."
  - Computer play is beginner-level (easy random):
    Evaluate all legal moves → select the **best 3 moves** → weight them by "benefit to the computer,"
    limit each move to a probability of 0%–60%, keep the three probabilities equal to 100%, then randomly choose one move.
    The computer is easy to beat, and you play White first.
- **Back**: Click the « button at the upper left to return to the start-selection screen at any time (and stop AI thinking).
- **King in check (crack animation)**: Pulsing red warning ring + king spring and shake + lightning-crack outline.
- **Checkmate shatter (King Pop)**: 8 flying pieces + red flash + colorful particles + board shake.
- **Captures**: Captured pieces are marked with a green circle.

Tip: To see the checkmate animation, try Fool's Mate: 1.f3 e5 2.g4 Qh4#

Also: pls read the terms of service it can help you follow the rules Updated it 12/8/26


Terms Of Service:
## Terms Of Service & Disclaimer

> **100% fan-made — not official Duolingo.** This Duolingo Chess project is made by a fan, not Duolingo, Inc. It is not endorsed, sponsored, or connected to your real Duolingo account, streaks, or subscription.

By using this project, you agree to the full [Terms of Service](./terms-of-service.html).

- **Age & fair play:** Be 13+ (or your region's consent age) for online features. Don't use engines/bots in rated or multiplayer games, harass people, or abuse bugs.
- **Fake internet points:** Streaks, XP, ratings, and cosmetics have no cash value and can reset anytime.
- **As-is fan project:** Features may break, change, or shut down without notice.

### What I'm not responsible for

To the extent allowed by law, I'm not responsible for:

- Lost streaks, ratings, XP, saves, or cleared browser storage
- Downtime, bugs, bad puzzle solutions, or the project shutting down
- Cheaters, chat messages, or anything other players say or do
- Confusion with official Duolingo or anything on your real Duolingo account
- Third-party sites, links, or hosts you visit from here
- [ADD_YOUR_OWN_ITEM]

### Trademarks & takedowns

Original code, puzzles, and writing belong to [CREATOR_OR_TEAM_NAME]. "Duolingo" and related marks belong to Duolingo, Inc. Rights or takedown request? Email [CONTACT_EMAIL].
