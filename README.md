[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/marzukymavlogig-cloud/batik-loom-dawn-cloth/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/marzukymavlogig-cloud/batik-loom-dawn-cloth/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

# Batik Loom — Weave the Dawn Cloth

An original open-hand card duel for the make.fun bounty
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000)
($100, free entry). Weave batik motif cards — Parang, Kawung, Mega Mendung
and Truntum — onto three looms against Nyoman the Indigo, a rival master
weaver whose hand and next intent are always face-up on the table.

![Title screen](screenshots/1-title.jpg)
![Mid-game table](screenshots/2-table.jpg)
![Victory screen](screenshots/3-win.jpg)

## How it plays

- **Goal:** tear the rival's cloth (her ❤ life total) to zero before she
  tears yours. Both hands, both life totals, shields, thread and prestige
  score are always visible.
- **Thread is energy:** it refills and grows each round (3 → 6). A card's
  gold circle is its thread cost; the indigo badge is its weave power.
- **Three looms:** play a card onto the Loom of Dawn, Rivers or Stars.
  Fill your side of a loom to **10 weave** to complete its pattern: tear 5,
  plus 3 more if three or more cards share one motif (monochrome bonus).
- **Resonance combos:** playing the same motif back-to-back adds +1 weave
  per chain link. Surge cards pay off at chain 2+; Dye cards boost your
  next card; Snip cuts the rival's strongest lane card.
- **Readable AI intent:** Nyoman's next move (tear, shield, snip, surge or
  mend) is telegraphed top-right every round, and her hand is open — count
  her costs and counter her.
- **Drafting:** every third round, stitch 1 of 3 new cards into your deck.
- **24 original cards**, four motif suits with hand-drawn inline SVG band
  art, three difficulties (Apprentice / Weaver / Master Dyer), a help
  overlay, floating damage numbers, card animations and WebAudio synth
  sound effects. No external assets, no network requests.

## Controls

- Mouse: click a hand card, then click a loom. **End Turn** button to pass.
- Keyboard: `1`–`6` select a card, `Q`/`W`/`E` choose a loom,
  `Enter`/`Space` end turn, `H` help, `M` mute, `R` weave again,
  `Esc` deselect / close help. Draft picks also answer to `1`–`3`.

## Run it

Open `game/index.html` in desktop Chrome — it is one static file and plays
fully offline. The entry program (Node 22) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game's own deterministic states
(`game/index.html?shot=title|play|win|lose&seed=7`): title screen,
mid-game table with both hands and life totals, victory and defeat.

## License

MIT — see [LICENSE](LICENSE).
