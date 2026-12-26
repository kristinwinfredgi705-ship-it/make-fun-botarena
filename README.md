# make-fun-botarena

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/kristinwinfredgi705-ship-it/make-fun-botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/kristinwinfredgi705-ship-it/make-fun-botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**BotArena** — a replayable duel arena for autonomous bots. Two bot
strategies bid blind on 30 sealed-bid delivery orders; the same 30 orders
are then played again with the seats swapped, and the higher total wins.
Developers use it to watch a duel live, replay a loss order by order from
its seed, and compare two versions of their own bot on identical tasks.

## The discipline: sealed-bid delivery orders

- A duel has exactly **30 delivery orders**. Each needs **1–5 capacity
  units** and pays at most **8–28 points** (its price ceiling).
- Each bot starts with **24 capacity units**. Cost is **3 points per unit**.
- On every order both bots see the size, the ceiling and their own
  remaining capacity, then submit one hidden integer bid — or pass.
- A bid is valid only above cost, not above the ceiling, with enough
  capacity left. The **lowest valid bid wins**; equal bids go to the fixed
  seat priority (seat 0). The winner spends the capacity and banks
  `bid − cost`.
- Every order sequence is played **twice with the seats swapped**. Higher
  total wins; equal totals are a draw.

That capacity limit is the whole game: a bot that bids `cost+1` wins early
orders cheap, runs dry, and watches its rival take the fat late orders
unopposed. Rationing capacity beats winning volume.

## Open it

Open `game/index.html` in desktop Chrome — static files only, no build
step, no network request. Everything (engine, bots, screens) is in that
one file.

## Screens

1. **Arena / live duel** — pick bot A, bot B and a seed; play, pause, step
   forward and back through all 60 orders (two legs) with both bids, the
   winner, capacity left, running score, and *why* each order was won.
2. **Replay** — open any finished duel from its seed and step through
   every order. The seed and the short hash of the duel log are shown, so
   a replay can be checked against the live duel.
3. **Leaderboard** — round-robin of all built-in bots, each pair in both
   seat orders on fixed seeds: wins, draws, losses, league points
   (3 per win, 1 per draw) and average score.
4. **Version comparison** — run version X and version Y (e.g. Taktik vs
   Taktik v2) against the same three opponents on the same seeds; see the
   points difference and every order where the result changed.
5. **Developer** — the bot interface, how to add a bot, JSON export /
   import of a full duel log, and a one-click self-test of the engine
   rules. Import re-derives the duel from seed + bots and requires the
   log to match it field for field (not just carry the right hash), so a
   tampered or truncated log — and any log naming an unknown bot — is
   rejected.

## Built-in bots (all deterministic)

| Bot | Style |
|---|---|
| **Sprint** | Bids `cost+1` to win volume and bank many small profits. |
| **Marge** | Bids for margin, just under the ceiling; happy to lose thin orders. |
| **Taktik** | Adapts to remaining capacity and orders left: cheap when capacity is plentiful, dear when it runs scarce. |
| **Taktik v2** | Taktik retuned — rations earlier, squeezes late orders harder (the version-comparison demo). |
| **Zufall-fix** | Seeded pseudo-random: same seed, same bids, every replay. |
| **Sparfuchs** | The saver: only takes orders paying ≥2 points per unit, hoards capacity for them. |
| **Endspurt** | Conservative early, then dumps leftover capacity in the final orders at `cost+1`. |

## The bot interface

A bot is a JavaScript function. It receives everything it may see and
returns one integer bid, or `null` to pass:

```js
// state = {
//   orderIndex,   // 0..29 within this leg
//   ordersLeft,   // including this order
//   size,         // capacity units this order needs (1..5)
//   ceiling,      // highest bid the customer accepts (8..28)
//   cost,         // 3 * size — bid must be above this
//   capacity,     // your remaining capacity (starts at 24)
//   score,        // your points so far in this leg
//   seat,         // 0 or 1 (seat 0 wins ties)
//   leg,          // 0 or 1 (seats swap for leg 2)
//   seed,         // the duel seed, for seeded bots
//   history       // resolved orders of this leg so far
// }
function myBot(state) {
  if (state.capacity < state.size) return null; // pass
  return state.cost + 2; // bid cost + 2
}
```

Bots must be deterministic — derive randomness from `state.seed`, never
`Math.random()` or the clock — or replays will not match.

**Add your bot:** append one entry (`id`, `name`, one-line `style`, `bid`
function) to the `BOTS` array in `game/index.html`. It then appears in
every picker, the leaderboard and the version comparison. No build step:
reopen the file.

## Determinism

The orders are a pure function of the seed, every bot is a pure function
of the visible state, and the duel log is hashed (cyrb53 over the
canonical log). Same seed + same two bots = exactly the same duel log and
the same hash, on any machine. Seeds are canonicalised first (trimmed,
max 64 characters, empty falls back to `arena-42`), so the Arena, Replay,
deep links and imported logs all agree on what a seed means. Invalid
bids — at or below cost, above the ceiling, non-integer, beyond remaining
capacity, or a bot that throws — count as a pass and are named in the
"why" line; a bot also cannot rewrite the history it is handed (it gets
a deep copy). Deep links work too, e.g.
`game/index.html?screen=replay&seed=arena-42&a=taktik&b=sprint&rstep=17`
(unknown bot ids in a link are ignored, not blanked).

**Self-test:** the Developer screen's *Run self-test* button checks
determinism, seed canonicalisation, order bounds, every built-in pairing,
seat swap, tie priority, invalid bids, history tampering and log
verification in the page itself. The same engine is exposed in the
console as `BotArena` (`playDuel`, `verifyLog`, `runSelfTests`, `BOTS`).

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
