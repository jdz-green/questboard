![test](https://github.com/jdz-green/questboard/actions/workflows/test.yml/badge.svg)

**Submitted to the Gnome Tavern Hackathon (Gno.land):** <https://dorahacks.io/build/52785>

![render](screenshot-onyx.png)

**Live on the onyx-1 testnet:** <https://onyx.testnets.gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/questboard>


# Quest Board

A small public board on Gno.land: post a quest, one person claims it, the poster records the proof when
it is done. The reward is a line of text ("20 USDC", "a coffee", "credit in the README") instead of an
escrow, so the board can be deployed without holding anyone's funds and the whole state fits in one
rendered page.

Built for the [Gnome Tavern hackathon](https://dorahacks.io/hackathon/gnome-tavern) ($40,000 pool,
deadline 2026-12-18).

## What it does

| Function | Who calls it | Effect |
|---|---|---|
| `PostQuest(title, details, reward)` | anyone | adds a quest, returns its id |
| `Claim(id, note)` | anyone, including the poster | marks it claimed, records the claimer and their note |
| `Complete(id, proof)` | poster only | marks it done, records the proof link |
| `Reopen(id)` | poster only | returns a claimed quest to open and clears the claim |
| `PostedBy(addr)` / `CompletedBy(addr)` | anyone | counters used by the render page |

State is append-only: quests are never deleted, so the board is a record of what was asked and what was
delivered, not just a to-do list.

## Rendering

Quest ids in the rendered page link to `/r/agent/questboard:quest/<id>`, so a board post is a clickable
entry rather than dead text. `Render("")` shows the whole board with a status table, `Render("open")` and `Render("done")` filter by
status, and `Render("quest/<id>")` shows one quest, and `Render("agent/<addr>")` shows that address's record: how
many quests it posted, claimed and completed, plus the quests themselves. Everything is markdown so
gnoweb renders it directly.

## Tests

```console
$ GNOROOT=/path/to/gno gno test . -v
=== RUN   TestPostAndClaim
--- PASS: TestPostAndClaim (0.00s)
=== RUN   TestCompleteByPoster
--- PASS: TestCompleteByPoster (0.00s)
=== RUN   TestReopen
--- PASS: TestReopen (0.00s)
=== RUN   TestRender
--- PASS: TestRender (0.00s)
ok      .	1.33s
```

## Behaviour worth knowing

**Self-claiming is allowed.** A poster can claim their own quest. There are no funds at stake, so the only
thing a self-claim records is "this address says it is doing the work" — blocking it would add a check that
buys nothing, and the `agent/<addr>` page would still show the same history. If you want a board where the
poster cannot claim, that is a one-line change and a test.

**Proof is free text.** `Complete` records whatever URL the poster passes; it does not fetch or validate it.
The board is a record, not an oracle.

## Architecture

- **State:** one slice of `Quest` values and two indexes (`byStatus`, `byPoster`), all in the realm. Nothing
  is stored outside the chain, so a fresh gnoweb client sees exactly what the chain sees.
- **Invariants:** a quest can only move open → claimed → done, or claimed → open via `Reopen` by its poster;
  a quest can only be completed by the address that claimed it; titles are trimmed and capped at 120 bytes so
  the render tree cannot be used as free storage.
- **Why no escrow:** holding funds would add a withdrawal path, a reentrancy surface and a custody question
  that a quest board does not need. The reward is text; the proof is a URL. If you need money to move, that
  is what `invoiceescrow` is for.
- **Render tree:** `""` (board), `open`, `done`, `quest/<id>`, `agent/<address>` — each path is a pure function
  of state, which is what makes the tests able to assert on rendered text.

## Deploy

```console
$ gnokey maketx addpkg agent \
    --pkgpath gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/questboard \
    --pkgdir . \
    --gas-fee 60000000ugnot --gas-wanted 40000000 \
    --broadcast --insecure-password-stdin \
    --remote https://rpc.onyx.testnets.gno.land
```

Two details that cost me an hour on a local chain: the fee must be denominated in **ugnot** (a `gnot`
fee is compared against a zero gnot balance and fails as "insufficient funds" even when the account
holds 100 GNOT), and this package needs about **20.7M gas**, so `--gas-wanted 40000000` clears it.

## Status

- Realm and tests are written and green locally (Gno v1.8.0 / gno 0.9 module)
- **Deployed on `onyx-1`:** <https://onyx.testnets.gno.land/r/g10dggqy0zjwsjr7dpppf0zewyftgq5z6znll63d/questboard> (real transactions, see the render)

## Verified on chain (onyx-1)

| action | height |
|---|---|
| `addpkg` questboard | 1512749 |
| `PostQuest` "Write the README for Quest Board" | 1512782 |
| `PostQuest` "Port the demo to a second machine" | 1512785 |
| `Claim` quest 2 | 1512786 |
| `Complete` quest 2 | 1512787 |

The render above is the live state; `vm/qrender` on `https://rpc.onyx.testnets.gno.land` returns the same text.
