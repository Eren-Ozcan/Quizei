# Quizei (Sahi)

## Vision (summary; full text in docs/VISION.md)
Pillars, in priority order: 1) Trust (every fact true and sourced) 2) Fair footing (log-scale estimation) 3) "No way!" reveal 4) Together (daily, share, party)
Never: a question without a source; fast-moving data; bundled third-party fonts or assets.
Read docs/VISION.md before designing a new feature or a pillar-related change.
Stop and ask the user when a task conflicts with a firm item or the Never list.
Never edit VISION.md without the user's approval; update this summary in the same step.

## Store / Marketing Assets

Pictures repo folder: `C:\Projects\pictures\Sahi\`.

## Licensing

Proprietary repo (all-rights-reserved `LICENSE`, copyright Eren Ozcan, not Yilk Games); never
replace it or leave a scaffold's LICENSE in the root. No third-party fonts or asset packs are
bundled; when one is added, keep its licence text in the repo, ship it with the build if the
licence demands it (SIL OFL does), and create `THIRD-PARTY-NOTICES.md`. `package.json` keeps
`"license": "UNLICENSED"` and `"private": true` so `npm publish` cannot leak the source.
