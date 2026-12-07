<div align="center">

<img src="docs/assets/hero.en.svg" alt="Seis Fases, a daily quiz about games and movies. Six rounds, six thousand points." width="100%">

**[▸ Play now](https://seisfases.com.br/en)** · [Architecture](ARCHITECTURE.en.md) · [Versão em português](README.md)

</div>

> This repository is the game's **showcase**: overview, captures and technical decisions. **The source code is private.**

## What it is

Seis Fases ("Six Rounds") is a games and movies quiz that runs in the browser, in Portuguese and English. Each match has six rounds, with up to a thousand points each, for a total of six thousand. No sign-up and no limit on matches.

It was inspired by daily games such as Framed and Wordle, but it does not limit you to one match per day: there is the daily challenge, the same for everyone, and free play, to keep going until you get tired or top the ranking.

**Who it is for.** Anyone. You do not need to be a gamer or a film buff, which is why the game has two themes: Games, for those who lived the LAN house era, and Movies, for the whole family. If you like something denser, I also made [Cold Vanguard: Azura](https://github.com/Nilo-dev/vanguarda-fria-azura).

## How it plays

There are three kinds of round, twice each:

| Round | What you do | Points |
|---|---|---|
| **Higher or lower** (2×) | Pick which of the two titles has the higher score. | 0 or 1,000 |
| **Sort** (2×) | Drag the titles from oldest to newest. | up to 1,000 |
| **Guess the year** (2×) | Guess the release year. The closer you are, the more points. | up to 1,000 |

- **Daily challenge:** the same six rounds for everyone, with a new challenge each day and a day streak.
- **Free play:** random rounds, as many matches as you want.
- **Ranking and challenges between friends:** a ranking per theme, a visual card to share your result and links to challenge whoever you like.

## In action

One run of the daily challenge, in four moments.

| Higher or lower | Sort | Guess the year | Result |
|---|---|---|---|
| <img src="docs/media/mais-ou-menos.gif" alt="Picking which title has the higher rating and seeing the result" width="150"> | <img src="docs/media/ordenar.gif" alt="Dragging titles into release order" width="150"> | <img src="docs/media/chute-de-ano.gif" alt="Adjusting the year on the control and confirming the guess" width="150"> | <img src="docs/media/resultado.gif" alt="Result screen with final score and confetti" width="150"> |

## Screenshots

*(The screenshots show the Portuguese version; the game also runs in English.)*

![Home page on desktop: title, summary and theme choice](docs/screenshots/01-home-desktop.jpg)

| Higher or lower | Sort |
|---|---|
| ![Round 1: which of the two games has the higher critic score](docs/screenshots/02-fase-mais-ou-menos.jpg) | ![Round 2: sort four games from oldest to newest](docs/screenshots/03-fase-ordenar.jpg) |

| Guess the year | On mobile |
|---|---|
| ![Round 3: guess the release year with the year control](docs/screenshots/04-fase-chute-de-ano.jpg) | <img src="docs/screenshots/05-home-mobile.jpg" alt="Home page on mobile" width="260"> |

## Tech

`Ruby (Rack)` · `Puma` · `MariaDB` · `Docker Compose` · `nginx` · `PWA` · `PT/EN`

The backend is **plain Ruby on Rack, with no Rails or any other framework**. The front end is HTML and JavaScript without a framework, installable as a PWA.

## Decisions worth highlighting

- **Scoring computed on the server.** The browser only sends the answers. Nobody can inflate a result by tampering with the client code.
- **Own, curated catalog.** Instead of depending on external APIs, the game uses a database with only the titles, scores and years that matter, stored in the database and versioned. A private curation panel lets me review, publish and undo, and it flags duplicates and same-name titles.
- **A testable daily challenge.** The draw uses the day's seed and the clock is injectable, so the same challenge comes out identical for everyone and tests control time.
- **TDD from the start.** More than 250 tests in Ruby and JavaScript, plus an end-to-end browser flow. Every scoring rule was born with a test.
- **Security and privacy as part of the product.** A strict content security policy, no inline scripts, origin checks on writes and rate limiting. Privacy policy, terms of use and data erasure, in line with Brazil's LGPD.
- **Content visible without JavaScript.** Pages arrive with the text already in the HTML, with `canonical`, PT/EN `hreflang`, Open Graph and structured data, which helps search engines and screen readers.
- **Simple operations.** Everything in containers with Docker Compose, daily catalog backups and operations docs.

More detail in [ARCHITECTURE.en.md](ARCHITECTURE.en.md).

## How I work

I code with AI every day (Claude Code). I define what the game is, its rules and its architecture, review every change and approve what goes live, with automated tests along the way. AI speeds up the writing; the decisions and the responsibility are mine.

## Next steps

No dates, only direction:

- New themes beyond Games and Movies.
- A better experience on mobile devices.

## Status and code

The game is **live**. Feedback is very welcome, from bugs to suggestions (through the "Report a bug" link in the game's footer).

The code is private and all rights to the game and this material are reserved. Scores and years are approximate, just for fun. Brands and titles mentioned belong to their owners.

---

Made by [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Part of [Morph Systems](https://morphsys.com.br/)
