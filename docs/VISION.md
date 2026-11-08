# Quizei: Vision
Last updated: 2026-12-06 · Status: approved (2026-12-06)

## One sentence
An absurd-but-true trivia game where the player guesses, compares and estimates, and the real answer, with its source, gives them a "no way!" moment.

## Pillars (priority order; the higher one wins a conflict)
1. **Trust.** Every fact is true and sourced, so the player can believe the "no way!" and a single wrong fact never ships. A question without a source does not exist. `[flexible]` (README.md:40-44; pillar framing inferred, the locked rule is in Never)
2. **Fair footing.** Estimating is about "how many zeros", not exact trivia; a 10x miss still earns half credit, and anyone can play on equal terms, with no crushing edge for know-it-alls. `[flexible]` (README.md:22, 30-36 logarithmic scoring; ideas/14-fun-facts-arena.tr.md:27; pillar framing inferred)
3. **"No way!"** The answer surprises and delights; the reveal is the product, not the score. `[flexible]` (README.md:3-4; ranking as pillar inferred)
4. **Together.** Quick to share and to play with others: same daily five for everyone, emoji-grid share, pass-the-phone party. `[flexible]` (README.md:58-65; pillar framing inferred)

## The finished game (1.0)
- 1.0 is the web game: four modes and a pool of 500+ sourced questions in Turkish and English. `[firm]` (README.md:120; user 2026-12-06)
- Four modes: Daily Five, Arena, Comparison Streak, Party (2-8 players, one device). `[flexible]` (README.md:58-65)
- Turkish and English both first-class. `[firm]` (README.md:110-111)
- The Capacitor mobile wrapper comes after 1.0. `[flexible]` (README.md:121; user 2026-12-06)
- Quizei is the official name; "sahi" stays as the package name. A personal project, not a Yilk Games title. `[firm]` (package.json:2, LICENSE:1, CLAUDE.md:9; user 2026-12-06)

## Never
- A question without a source, or an unverified "fact" (README.md:40-44). `[firm]`
- Fast-moving data (net worth, subscriber counts, satellite counts) in the pool, because it rots within a season (README.md:52-53). `[firm]`
- Bundled third-party fonts or asset packs (CLAUDE.md:11-12). `[firm]`
- A server for the daily mode (README.md:61 "no server"). `[flexible]`

## Open questions
- Monetization and target audience: the idea planned ads plus premium question packs, ads on web (ideas/14-fun-facts-arena.tr.md:11). (decided by: user)
- Online multiplayer with room codes (README.md:122) (decided by: user)
- Category packs and seasonal themes (README.md:123) (decided by: user)

## Change log
- 2026-12-06: first draft extracted from README.md and CLAUDE.md.
- 2026-12-06: approved by the user in one batch, with the recommended answers to the open questions.
