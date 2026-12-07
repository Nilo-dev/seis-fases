# Seis Fases architecture

[Back to the README](README.en.md) · [Versão em português](ARCHITECTURE.md)

This document describes how the game is organized, without showing code (the source code is private).

<img src="docs/assets/architecture.en.svg" alt="Diagram: player, nginx edge, a Ruby application on Rack over Puma and a MariaDB database in sequence, with curation, tests, privacy and operations as support." width="100%">

## Core idea

The browser is only the interface. **Everything that decides a result happens on the server**: which titles go into a match, whether an answer is right and how many points it is worth. The client shows the rounds, collects answers and displays what the server returns.

The backend is plain Ruby on Rack. Each responsibility is a small, testable piece, instead of a framework that does everything.

## The path of a match

1. The player picks a **theme** (Games or Movies) and a **mode** (daily challenge or free play).
2. The server **builds the match**, drawing six rounds from the catalog: two of each kind. In the daily challenge the draw uses the day's seed, so everyone gets the same rounds. In free play the draw is random.
3. The player answers round by round. Each answer goes to the server, which **validates and scores** it.
4. At the end, the server returns the total and updates the **day streak** and the **ranking**, and the client builds the **share card** and the link to challenge friends.

## Main pieces

| Piece | Responsibility |
|---|---|
| Web | Routes, security headers, origin checks on writes and rate limiting. |
| Game service | Orchestrates the match: builds it, receives answers and closes the result. |
| Match builder | Picks the rounds from the catalog, with a randomizer that accepts a seed. |
| Scoring | Pure scoring rules for each kind of round, including the guess-the-year curve. |
| Catalog | Titles, scores and years. It exists in memory (tests) and in MariaDB (production) behind the same interface. |
| Nicknames | Moderation of the names shown in the ranking. |
| Languages | A PT/EN dictionary on the server and on the client. |
| Metrics and reports | Usage counters and the bug report form. |
| Curation (admin) | A separate, private application to maintain the catalog. |

## Decisions and why

**Plain Rack, no framework.**
The game is small and has few routes. I chose to control each piece and keep dependencies few. It is what I know well, and it keeps the attack surface and the startup time low.

**Scoring on the server.**
It is the only way for the ranking to mean anything. The client never reports points, only answers.

**Injectable clock and randomizer.**
Because time and the draw come in as dependencies, tests pin "today" and the seed. That makes the daily challenge and the day streak testable without waiting for midnight.

**Storage behind an interface.**
The same contract is implemented in memory and in the database. The test suite runs fast and without infrastructure, and production swaps only the implementation.

**A versioned catalog in the database.**
The title base once lived in Git-versioned files, but updating the code could overwrite the curation. Today it lives in the database, with versions, drafts and publishing, and import and curation scripts.

**Curation separate from the game.**
The admin panel is a separate, private application. It detects duplicates and same-name titles, paginates, allows undo and keeps a queue of ambiguities to decide later.

**HTML with content, JavaScript without a framework.**
The home and legal pages arrive rendered, with `canonical`, `hreflang`, Open Graph and structured data. The JavaScript is split into small modules: match, drag sorting, day streak, PWA, languages and privacy.

## Quality

- **TDD:** more than 250 tests in Ruby and JavaScript, covering scoring, match building, the API, the clock, the draw, nicknames, languages, pages and the curation panel.
- **End to end:** automated tests that exercise the game in the browser.
- **Security:** a strict content security policy (no inline scripts or styles), origin checks, rate limiting and containers with minimal privileges.
- **Privacy:** privacy and cookie policy, terms and erasure of player data, in line with Brazil's LGPD.

## Project layout (simplified)

```text
lib/
  web            routes and headers
  game_service   match orchestration
  scoring        point rules
  match_builder  building the rounds
  catalog        catalog (memory and MariaDB)
  admin/         curation
public/          pages and JavaScript modules, service worker, PWA manifest
test/            test suite (Ruby, JavaScript and end to end)
```

The names are illustrative: they show the split of responsibilities, not the exact folder structure.
