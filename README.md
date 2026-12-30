# Playground

A collection of small, self-contained web utilities — no build step, no
backend, no accounts. Each one lives in its own subdirectory and is playable
directly from GitHub Pages.

**https://jokajak.github.io/playground/**

## Utilities

| Utility | Description | Live |
|---|---|---|
| [Jeopardy Maker](jeopardymaker/) | A Jeopardy clone for 2–6 players on a shared screen, with a built-in board editor. | [Play](https://jokajak.github.io/playground/jeopardymaker/) |
| [Bracket Maker](bracketmaker/) | Generates printable single-elimination tournament brackets (2–64 participants). | [Use it](https://jokajak.github.io/playground/bracketmaker/) |
| [QR Code Maker](qrcodemaker/) | Generates QR codes, with optional embedding onto an uploaded picture. | [Use it](https://jokajak.github.io/playground/qrcodemaker/) |
| [OpenGrid Planner](opengridplanner/) | Plans OpenGrid wall layouts and tile counts, optimized for BambuLab printer bed sizes. | [Use it](https://jokajak.github.io/playground/opengridplanner/) |
| [Multiplication Fluency](multiplicationfluency/) | Quick-recall times-table drills with spaced repetition, and a menagerie of animals to earn. | [Use it](https://jokajak.github.io/playground/multiplicationfluency/) |
| [ROP Playground](ropplayground/) | Learn return-oriented programming by building and stepping gadget chains on a toy x86-64 machine. | [Use it](https://jokajak.github.io/playground/ropplayground/) |
| [Chess Game Review](chessreview/) | Coach-style review of your Lichess games: rated moves, plain-language explanations, and find-the-better-move practice. | [Use it](https://jokajak.github.io/playground/chessreview/) |
| [The LLM Plinko Machine](llmplinko/) | Step-by-step lessons on how language models pick tokens: sampling, temperature, filters, context, branching, reasoning and other uses of extra effort. | [Use it](https://jokajak.github.io/playground/llmplinko/) |

### Cubing

| Utility | Description | Live |
|---|---|---|
| [1×2×3 Character Cube Scrambler](cubing/1x2x3-scrambler/) | Uniform random-state scrambles for the 1×2×3 puzzle, rendered as a character cube. | [Use it](https://jokajak.github.io/playground/cubing/1x2x3-scrambler/) |
| [2-Look CFOP Cheat Sheet](cubing/2look-cfop-cheatsheet/) | Printable OLL/PLL algorithm reference with a finger-trick trigger table. | [Use it](https://jokajak.github.io/playground/cubing/2look-cfop-cheatsheet/) |
| [4x4 Study Guide](cubing/4x4-study-guide/) | Printable color order, centers, last two edges and parity cases for the 4x4, with diagrams. Prints on one page without the move notation, two with it. | [Use it](https://jokajak.github.io/playground/cubing/4x4-study-guide/) |
| [WCA Scorecard Generator](cubing/wca-scorecard-generator/) | Prints blank, official-style WCA competition scorecards to fill in by hand. | [Use it](https://jokajak.github.io/playground/cubing/wca-scorecard-generator/) |

Each utility has its own README with usage instructions and details.

## Adding a new utility

Each utility is a self-contained directory (its own `index.html`, `src/`,
and `README.md`) that works when served from a subpath, so it can be dropped
in here and linked from the table above and from the [landing page](index.html).

## License

Playground itself is licensed under AGPL-3.0 (see [LICENSE](LICENSE)). Each
utility subdirectory carries its own license — check the `LICENSE` file
inside it.
