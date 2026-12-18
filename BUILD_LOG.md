# Build log — best-card-game-20261218-0000

Game: **Batik Loom — Weave the Dawn Cloth**, an original open-hand card
duel. Four batik motif suits (Parang, Kawung, Mega Mendung, Truntum),
24 original cards, three looms filled to 10 weave to complete a pattern
and tear the rival's cloth, same-motif Resonance chains, dye/surge/snip/
shield/heal/draw effects, draft 1-of-3 every third round, telegraphed AI
intent with an open rival hand, three difficulties, help overlay,
keyboard + mouse, WebAudio synth SFX, inline SVG motif art, zero network
requests, one static `game/index.html`.

Kit: official tarball from https://make.fun/c/best-card-game-20261218-0000/kit;
kit.json `bundle_sha256` cac5e340…461d8 matches the coordinator's hash.
`makefun init --keypair` run before building (anchor commit 44d828f).
`vendor/makefun-game.ts` copied from the kit unchanged (sha256 dc671875…).

Tests:
- Headless Chromium renders at 1280×480 for `?shot=title|play|win|lose`,
  visually inspected; layout iterated (hand/loom/panel overlap fixed).
- Logic play-test in Node with DOM stubs: 30 greedy-bot duels on Weaver
  finished (28 wins / 2 losses, avg 8.6 rounds, none unfinished);
  shot states, draft pick smoke-tested.
- `main.ts` run twice with Node 22 into two output dirs: `diff -r`
  identical (deterministic), dossier.json written (~497 KB, under cap).
- `grep` confirms no http/fetch/XHR/WebSocket in game/index.html.

Screenshots (1280×480 JPEG, all ≤256 KiB): 1-title, 2-table (both hands,
costs/powers, life totals, intent, looms), 3-win, 4-lose.

Repo: https://github.com/marzukymavlogig-cloud/batik-loom-dawn-cloth
(public, About homepage = bounty URL, topic `makefun`)
Game commit: 49d9d2abf88c7b3cc283e3d6c7ce69db0a9a2848 (this log's own
commit follows it; bundle/submit is the coordinator's step, not done here)
