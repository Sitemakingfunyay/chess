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
