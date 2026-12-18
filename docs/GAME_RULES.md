# GAME_RULES.md — Teang Len Complete Game Specification

> **Single source of truth for the game rules.**
> This document describes the game *as it is actually implemented in this project* (frontend engine + backend sync layer), independent of the source code. Another team can implement the same game from scratch using only this document.
>
> Where the source `rules.ts` configuration and the engine code disagree, **this document follows the engine behaviour** and flags the inconsistency in [§18 Implementation Review](#18-implementation-review).

---

## Table of Contents

1. [Game Overview](#1-game-overview)
2. [Deck](#2-deck)
3. [Hand Types](#3-hand-types)
4. [Comparison Rules](#4-comparison-rules)
5. [Bomb Rules](#5-bomb-rules)
6. [Fulu (Full House) Rules](#6-fulu-full-house-rules)
7. [Straight Rules](#7-straight-rules)
8. [Double Sequence Rules](#8-double-sequence-rules)
9. [Turn Flow](#9-turn-flow)
10. [Match Lifecycle](#10-match-lifecycle)
11. [Ranking](#11-ranking)
12. [Timeout Rules](#12-timeout-rules)
13. [Multiplayer Rules](#13-multiplayer-rules)
14. [Configurable Rules](#14-configurable-rules)
15. [API Expectations](#15-api-expectations)
16. [Edge Cases](#16-edge-cases)
17. [Sequence Diagrams](#17-sequence-diagrams)
18. [Implementation Review](#18-implementation-review)

---

## 1. Game Overview

**Teang Len** (ទាំងឡែន) is a real-time multiplayer Cambodian shedding-type card game in the "Big Two / Tiến Lên" family. Players race to empty their hands by playing progressively stronger card combinations. The last player still holding cards loses.

| Property | Value |
|---|---|
| Genre | Climbing / shedding card game |
| Player count | 2, 3, or 4 real connected players (no AI, no bots, no fill) |
| Cards per player | 13 dealt |
| Objective | Be the **first** to get rid of all your cards |
| Match outcome | Every player is ranked 1st → last, in the order they empty their hands |

### Objective

Empty your hand before everyone else. The first player to discard their last card finishes **1st**. Play continues (the match does **not** stop at the first winner) until only one player still holds cards; that final player is automatically assigned the last place.

### Winning order

Players are ranked in the exact order they finish:

- **1st** — first to empty their hand (the winner; takes the pot on staked tables).
- **2nd / 3rd** — subsequent players as they empty their hands.
- **Last (3rd or 4th)** — the single remaining player, auto-ranked without having to play out their remaining cards.

The number of ranks equals the number of seated players (2–4).

### Multiplayer flow (summary)

```
Login → Home → Room List → Create/Join Room → Waiting Table → Host Starts →
Deal → Gameplay (play / beat / skip) → All ranked → Results → Room resets to Waiting → repeat
```

Full detail in [§10 Match Lifecycle](#10-match-lifecycle) and [§17 Sequence Diagrams](#17-sequence-diagrams).

---

## 2. Deck

A standard 52-card deck is used.

### Ranks (weakest → strongest)

```
3  4  5  6  7  8  9  10  J  Q  K  A  2
```

- `3` is the **lowest** rank.
- `2` is the **highest** (strongest) rank — it beats every other single card.

### Suits (weakest → strongest)

```
♠ (Spades)  <  ♣ (Clubs)  <  ♦ (Diamonds)  <  ♥ (Hearts)
```

### Rank order vs. suit tie-breaker

A card's **rank** is compared first. When two cards share the same rank, the **suit** breaks the tie using the order above (♠ lowest, ♥ highest).

> Example: `7♥` beats `7♦`; `7♦` beats `7♣`; `7♣` beats `7♠`. Across ranks, `8♠` beats `7♥` (rank dominates suit).

### Numbers

| Quantity | Value |
|---|---|
| Total cards in deck | 52 (13 ranks × 4 suits) |
| Cards dealt per player | 13 |
| Cards dealt total | `13 × numPlayers` (26 for 2p, 39 for 3p, 52 for 4p) |
| Undealt cards | Remaining cards are unused/hidden (only relevant for 2–3 player games) |

### The "3s discard" rule (start of match)

Before play begins, **every `3` is removed from every hand and discarded.** All four 3s leave play entirely. After discarding, players hold fewer than 13 cards (each 3 they were dealt is gone).

### Starting player

- The player who was **dealt the `3♠`** opens the very first trick.
- Because all 3s are discarded, the starter does **not** have to (and cannot) lead with `3♠` — they may open with **any legal combination**.
- If the `3♠` was not dealt to any seat (possible in 2–3 player games where part of the deck is unused), the starter defaults to **seat 0**.

---

## 3. Hand Types

A "hand" (also called a play or combination) is a set of cards played together in one turn. The engine classifies a selected set of cards into exactly one type, or rejects it as invalid.

Cards are always sorted ascending (weakest → strongest) internally; the **top card** = the highest card in the combination.

| Type | Card count | Requirement |
|---|---|---|
| Single | 1 | Any one card |
| Pair | 2 | Two cards of the same rank |
| Triple | 3 | Three cards of the same rank |
| Quad (Square) | 4 | Four cards of the same rank — also a bomb (see §5) |
| Straight | ≥ 3 | Consecutive ranks, mixed suits, no `2` |
| Flush Straight | ≥ 3 | Consecutive ranks, **all same suit**, no `2` — also a bomb at exactly 5 cards (see §5) |
| Double Sequence | ≥ 4 (even) | ≥ 2 consecutive pairs, no `2` — also a bomb at ≥ 8 cards (see §5) |
| Fulu (Full House) | exactly 5 | One triple + one pair |

### Classification priority

When a set of cards could match more than one type, the engine tests in this fixed order and returns the **first** match:

```
flush_straight → quad → double_sequence → full_house → straight → triple → pair → single
```

> This matters mostly for 5-card same-suit consecutive runs, which classify as **flush_straight** (never as a plain straight), and for 4-of-a-kind which classifies as **quad** before anything else.

---

### 3.1 Single

- **Count:** 1
- **Requirement:** any card.
- **Comparison:** higher rank wins; equal rank → higher suit wins.
- **Example:** `9♦` beats `9♣`; `2♠` beats any non-2 single.

### 3.2 Pair

- **Count:** 2, same rank.
- **Comparison:** compare the two pairs by their **top card** (rank first, then suit).
- **Example:** `KK` (containing `K♥`) beats `KK` (top `K♦`). `AA` beats `KK`.

### 3.3 Triple

- **Count:** 3, same rank.
- **Comparison:** by rank (all three share a rank; effectively rank-only since suits within one rank are all present at most once).
- **Special:** `2 2 2` (**Triple 2**) is **unbeatable** — no play, including any bomb, can beat it. See [§5](#5-bomb-rules) and [§16](#16-edge-cases).
- **Example:** `999` beats `888`.

### 3.4 Quad (Square)

- **Count:** 4, same rank.
- **Comparison (as a normal play vs. another quad):** by rank.
- **Bomb role:** a quad can also be played out-of-type to **cut a single `2`** (see §5).
- **Example:** `7777` beats `6666`; `5555` cuts a lone `2♥`.

### 3.5 Straight

- **Count:** ≥ 3 consecutive ranks.
- **Requirements:** consecutive by rank order (`3 4 5 …`), suits may be mixed, **no `2` allowed**.
- **Comparison:** only against a straight of the **same length**; compare by **top card**.
- **Example:** `5 6 7` beats `4 5 6`. `10 J Q K A` beats `9 10 J Q K`.

### 3.6 Flush Straight

- **Count:** ≥ 3 consecutive ranks, **all the same suit**, no `2`.
- **Comparison:**
  - A flush straight **beats a normal straight of the same length** automatically.
  - Flush straight vs. flush straight (same length): compare by top card.
- **Bomb role:** a flush straight of **exactly 5 cards** can cut a single `2` (see §5).
- **Example:** `4♥ 5♥ 6♥` beats `4♣ 5♦ 6♠` (same length straight). `5♠6♠7♠8♠9♠` cuts a lone `2`.

### 3.7 Double Sequence (Consecutive Pairs)

- **Count:** even, ≥ 4 (minimum 2 consecutive pairs).
- **Requirements:** pairs of consecutive ranks, no `2`.
- **Comparison:** only against a double sequence of the **same length**; compare by **top card**.
- **Bomb role:** ≥ 8 cards (≥ 4 consecutive pairs) can cut a **pair of `2`s** (see §5).
- **Example:** `5 5 6 6` beats `4 4 5 5`. `7 7 8 8 9 9` (6 cards) can only be beaten by a higher 6-card double sequence.

### 3.8 Fulu (Full House)

- **Count:** exactly 5 — a triple + a pair.
- **Comparison:** **triple rank first**, pair rank as tie-breaker. Fulu beats only another Fulu.
- **Example:** `77755` beats `66688` (triple 7 > triple 6). `77755` beats `77744` (same triple, pair 5 > pair 4).
- Full detail in [§6](#6-fulu-full-house-rules).

---

## 4. Comparison Rules

Every play after the trick opener must **beat** the current hand on the table. The rules for "beats":

### General principle

```
To beat the current hand, the challenger must be:
  (a) the same TYPE and same CARD COUNT, and strictly higher, OR
  (b) a valid BOMB against the current hand (out-of-type override), OR
  (c) (flush straight only) a flush straight beating a same-length normal straight.
The current hand is NEVER beatable if it is Triple 2.
```

### Evaluation order (how `canBeat(challenger, current)` decides)

1. **Triple 2 guard** — if `current` is `2 2 2`, nothing beats it → `false`.
2. **Bomb override** — if the challenger is a valid bomb for this `current` (see §5) → `true`.
3. **Type match** — if types differ (and it wasn't a bomb) → `false`.
4. **Count match** — same type but different card count → `false`.
5. **Flush-beats-straight** — challenger `flush_straight` vs. current `straight`, same length → `true`.
6. **Fulu** — both full houses → compare triple rank, then pair rank.
7. **Default** — compare **top cards** (rank, then suit); challenger wins if strictly higher.

### Per-type comparison summary

| Type | Compared by | Length rule |
|---|---|---|
| Single | top card (rank, then suit) | n/a |
| Pair | top card | n/a |
| Triple | top card (effectively rank) | n/a |
| Quad | top card (rank) | n/a |
| Straight | top card | must be **equal length** |
| Flush Straight | beats equal-length straight; else top card vs. flush straight | must be **equal length** |
| Double Sequence | top card | must be **equal length** |
| Fulu | triple rank, then pair rank | always 5 cards |

### Tie-breaking

- Two plays never "tie" for winning a trick — the challenger must be **strictly** higher. Equal-strength plays cannot beat each other, so equal full houses / equal straights do **not** beat.
- **Suit tie-breaker** applies only when comparing top cards of equal rank (singles, pairs whose top card ranks decide, straights ending on the same rank, etc.).

### Length comparison / restrictions

- Straights, flush straights, and double sequences **can only be beaten by the same length**. A longer or shorter run does **not** beat a different-length run of the same family.
- A normal straight can **never** beat a flush straight (type mismatch, not a bomb).

---

## 5. Bomb Rules

A **bomb** is a special combination that beats ("cuts") a specific target out of the normal type-matching rules. Bombs exist to neutralize the otherwise-dominant `2`.

All bombs are individually toggled by feature flags (see [§14](#14-configurable-rules)).

| Bomb | Combination | Cuts | Flag |
|---|---|---|---|
| **Square (Quad) bomb** | 4-of-a-kind | a **single `2`** | `allowSquareBomb` |
| **Flush Straight bomb** | flush straight of **exactly 5 cards** | a **single `2`** | `allowFlushStraightBomb` |
| **Four-Pair bomb** | double sequence of **≥ 8 cards** (≥ 4 consecutive pairs) | a **pair of `2`s** (`2 2`) | `allowFourPairBomb` |

### What each bomb can cut

- **Square bomb** → only a lone `2` (any suit) played as a single.
- **Flush straight bomb (5 cards)** → only a lone `2` played as a single.
- **Four-pair bomb (≥ 8 cards)** → only a `2 2` pair.

### What cannot be cut

- **Triple 2 (`2 2 2`) is immune to every bomb.** The Triple-2 guard is checked *before* bomb logic, so no bomb — square, flush straight, or four-pair — can beat it.
- Bombs only cut the specific targets listed above. They do **not** cut arbitrary high plays (e.g., a quad cannot cut a random pair of Kings; it can only cut a single `2`, or beat another quad normally).

### Priority between bombs

- There is **no bomb-vs-bomb hierarchy** encoded. Each bomb targets a distinct combination (single 2, or pair of 2s), so they don't contest the same target. Once a `2` is cut by a bomb, the bomb becomes the current hand and subsequent plays must beat *it* under normal type rules (e.g., a quad on the table is then beaten only by a higher quad).

### Note on classification vs. bombs

Because `quad` and `flush_straight` are ordinary hand types too, they can also be led or played *in-type* (quad beats quad; 5-card flush straight beats a same-length straight). The "bomb" behaviour is specifically the **out-of-type cut of a `2` / `2 2`**.

---

## 6. Fulu (Full House) Rules

Fulu is the Cambodian full house: **exactly 5 cards = one triple + one pair.** Controlled by `allowFulu` (default **on**). When disabled, a triple+pair set is not a legal combination at all (classifies as `null`).

### Structure

```
[ triple of rank X ] + [ pair of rank Y ]     (X ≠ Y)
```

### Valid examples

| Cards | Triple | Pair | Valid? |
|---|---|---|---|
| `555 66` | 5 | 6 | ✅ |
| `666 77` | 6 | 7 | ✅ |
| `888 AA` | 8 | A | ✅ |
| `777 44` | 7 | 4 | ✅ — see note below |

### Invalid examples

| Cards | Why invalid |
|---|---|
| `333 45` | triple + two **different** singles — not a pair |
| `333 444` | two triples (6 cards) — not 5 cards, not 3+2 |
| `3333 4` | quad + single (classifies as quad, not full house) |
| Any 4- or 6-card triple/pair mix | wrong card count — Fulu is exactly 5 |

### Comparison

1. **Triple rank is primary.** Higher triple wins regardless of the pair.
   - `88833` beats `777KK` (triple 8 > triple 7, even though pair 3 < pair K).
2. **Pair rank breaks ties** when triples are equal.
   - `77755` beats `77744` (same triple 7, pair 5 > pair 4).
3. **Equal full houses do not beat each other** (challenger must be strictly higher).

### Restrictions

- A full house beats **only** another full house. It cannot beat a triple, and a triple cannot beat it.
- It is exactly 5 cards — no "double full house" or larger variants exist.

### ⚠️ Important: the "`77744` is invalid" expectation is NOT enforced

The specification request assumed `77744` should be **invalid**, presumably under a stricter Cambodian house rule requiring the pair rank to be adjacent to / higher than the triple. **This implementation does not enforce any such constraint.** Any triple + any pair (of a different rank) is a legal Fulu, so **`77744` is a fully valid full house** here (triple 7, pair 4) and is even used as a comparison case in the engine's own tests. See [§18](#18-implementation-review) for the flagged inconsistency.

---

## 7. Straight Rules

| Property | Rule |
|---|---|
| Minimum length | **3** cards |
| Maximum length | **No maximum** (bounded only by available consecutive non-2 ranks; the longest possible is `3 4 5 6 7 8 9 10 J Q K A` = 12) |
| Is `2` allowed? | **No** — `2` is forbidden in any straight |
| Can different lengths compare? | **No** — only equal-length straights can beat each other |
| Ranks | Must be strictly consecutive by rank order, no gaps |

### Flush straight behaviour

- A **flush straight** (all same suit) of the **same length** automatically **beats a normal straight**.
- A normal straight can **never** beat a flush straight.
- Flush straight vs. flush straight (same length): compare by **top card**.
- A 5-card flush straight additionally acts as a **bomb** that cuts a single `2` (see §5).

### Tie-breaking

- Straights are compared by their **top (highest) card**: rank first, then suit.
- Example: `4♣5♦6♥7♠8♦` and `4♠5♠6♠7♥8♣` both top out at `8`; the one with the higher-suited `8` wins.

---

## 8. Double Sequence Rules

A double sequence is a run of **consecutive pairs**.

| Property | Rule |
|---|---|
| Minimum length | **4 cards** (2 consecutive pairs) |
| Composition | Even count; every rank in the run appears exactly as a pair |
| Consecutive | Pair ranks must be strictly consecutive (e.g., `5 5 6 6 7 7`) |
| Is `2` allowed? | **No** — forbidden in double sequences |
| Comparison | Only **equal length** can beat; compare by **top card** |
| Length restriction | **Different lengths cannot beat each other** — a longer run does not beat a shorter one |

### Bomb role

- A double sequence of **≥ 8 cards** (≥ 4 consecutive pairs) can cut a **pair of `2`s** (`2 2`). See §5.

### Examples

- `5 5 6 6` beats `4 4 5 5` (equal length, higher top).
- `7 7 8 8 9 9` (6 cards) can be beaten **only** by another 6-card double sequence with a higher top — never by `5 5 6 6 7 7 8 8` (8 cards), which is a different length.
- `3 3 4 4 5 5 6 6` (8 cards, 4 consecutive pairs) can cut a `2 2` pair.

---

## 9. Turn Flow

### Turn order

- Seats are numbered `0…3`. Play proceeds **clockwise** (`seat → (seat+1) mod n`), skipping over players who have already finished (been ranked).

### Trick lifecycle

A **trick** is one round of play that begins when a player leads and ends when everyone else passes.

1. **Open (lead):** The current player leads any legal combination. They **cannot skip** when opening — leading is mandatory for the trick owner.
2. **Beat:** Each subsequent active player must either play a combination that **beats** the current hand, or **skip**.
3. **Skip (pass):** A player who skips is **locked out for the rest of the current trick** (`skipped = true`). Turn advances to the next active, non-skipped player.
4. **Trick ends** when only **one** active (non-finished) player remains who has not skipped — i.e., everyone else has passed. That last remaining player **wins the trick**.
5. **New trick:** All skip flags reset. The **trick winner leads** the next trick (opening a fresh hand). If the winner has already finished (emptied their hand this trick), leadership passes to the next active player clockwise.

### Locked / skipped players

- Once you skip in a trick, you may not play again until the next trick, even if the play comes back around.
- Skip flags are cleared for all still-active players when a trick resolves.

### Turn ownership rules (multiplayer enforcement)

- Only the player whose turn it is (`game.currentPlayer === localSeatIndex`) may play or skip.
- The trick opener cannot skip (the engine rejects a skip when there is no current hand to beat).

---

## 10. Match Lifecycle

A **room** is persistent and hosts repeated matches. One match = one deal played to completion.

### Full lifecycle

1. **Create room** — a host creates a room with a name, `maxPlayers` (2–4), and a `betCoin` stake. The host is seated at seat 0 and pays the stake immediately. Room status = `waiting`.
2. **Players join** — other players join open (`waiting`) rooms by clicking a room card. Each joiner is assigned the next free seat and pays the stake. `player:ready` is auto-emitted on join.
3. **Host starts** — only the host may start, and only with **≥ 2 players**. The host's client runs `dealGame()` and sends the initial `GameState`. Room status = `playing`.
4. **Deal** — 13 cards per seated player; all 3s discarded; `3♠` holder (or seat 0) leads.
5. **Play** — players take turns per §9 until players finish one by one.
6. **Ranking** — each player is ranked as they empty their hand; the last remaining is auto-ranked.
7. **End** — when all players are ranked, the match ends (`game_over`). The pot is settled to the 1st-place finisher on staked tables. Results are shown.
8. **Reset** — the room returns to `waiting`, `gameState` cleared, ready for the next match. Queued departures are processed here.
9. **Restart** — the host can start a new match with whoever remains.

### Continuous room lifecycle & host transfer

- Rooms persist across matches until empty.
- **Host transfer:** if the host leaves, host status transfers to a remaining player (the original host if still present, else the first remaining seat).
- **Leaving during a match** is **queued**: the player is not removed mid-game; their departure is applied when the match ends (`pendingLeavePlayerIds`).
- **Leaving while waiting** removes the player immediately.
- A room is **destroyed** when the last player leaves (either immediately while waiting, or after end-of-match departure processing).

---

## 11. Ranking

Players are ranked in finishing order:

| Rank | How earned |
|---|---|
| **1st** | First player to empty their hand — the winner (takes the pot on staked tables). |
| **2nd** | Next to empty their hand. |
| **3rd** | Next to empty their hand. |
| **Last (3rd/4th)** | The single remaining player, **auto-ranked** — see below. |

### Key ranking rules

- **The game does not stop after the first winner.** Play continues so everyone earns a placement.
- **The game ends when only one player still holds cards.** That last player is **automatically assigned the final rank** — they do **not** need to manually play out their remaining cards.
- Ranks are assigned in order (`rankedOrder`), so rank `= position in that array + 1`.

---

## 12. Timeout Rules

Each turn has a countdown timer. Source of truth: `rules.turnTimer` (`enabled: true`, `secondsPerTurn: 15`).

### Countdown

- Default **15 seconds per turn**.
- The backend starts/restarts a server-side timer on every `game:start`, `game:play`, and `game:skip`, recording `turnStartedAt`. Clients compute remaining time locally from `turnStartedAt` (polled ~every 250 ms for smooth display).
- The UI shows the remaining seconds and flags **urgent** when ≤ 5 seconds remain.
- On page refresh, the client recovers the countdown from the room snapshot's `turnStartedAt` / `turnDurationMs`.

### On expiry (server emits `turn:timeout`)

The active player's client performs an automatic action:

- **If the player is opening a trick** (no current hand to beat): **auto-play** their lowest single card (`hand[0]`). UI shows "Auto Played".
- **If a hand is on the table**: **auto-skip / auto-pass**. UI shows "Auto Passed".

### Auto-action on behalf of a disconnected player

- If the active player is **disconnected**, the **host's client** executes the timeout action on their behalf (auto-play lowest card when opening, otherwise auto-skip). This keeps the game progressing when a disconnected player's turn times out.

### Timer configuration & bounds

- The host's client sends `secondsPerTurn` with `game:start`. The backend clamps any override to **[5, 120] seconds**.
- If `turnTimer.enabled` is false (or `secondsPerTurn` resolves to 0), no timer runs and no auto-actions occur.
- The backend clears the timer on game over.

---

## 13. Multiplayer Rules

### Authority model

- The **frontend engine is authoritative** for all game logic. It computes the move, then emits the resulting `GameState` to the backend.
- The **backend is a blind relay**: it stores the `GameState` opaquely and broadcasts it. It never validates or interprets game content.

### Socket synchronization

- Move flow: active client runs the engine → emits `game:play` / `game:skip` with the full `GameState` → backend stores + broadcasts `game:update` → other clients call `syncFromServer(gameState)`.
- Clients **ignore their own echo**: apply an incoming `game:update` only when `triggeredBy !== myPlayerId`.
- Each room-state change carries an incrementing `version` for ordering / out-of-order discard.

### Reconnect

- On socket `connect`, a client with a known identity + room re-emits `room:join`.
- If the player is already seated, the backend treats the join as a **reconnect** (restores their seat and socket, marks them online again). The seat is preserved during disconnection.

### Refresh (page reload)

- The client fetches `GET /api/rooms/:roomId` and restores the `GameState` from the room snapshot, plus the turn countdown from `turnStartedAt` / `turnDurationMs`.

### Host migration

- If the host disconnects / leaves, host role transfers to a remaining player (see §10).

### Late-join restriction

- A room with status `playing` **cannot be joined** ("Game already started"). Players can only join `waiting` rooms.
- A full room (`players.length >= maxPlayers`) cannot be joined ("Room is full" / "No seats available").

### Disconnection

- A disconnect marks the player `disconnected` and `socketId = null`, and broadcasts `player:disconnected`. The seat is retained (reclaimed only if the room is destroyed). On timeout, the host acts on the disconnected player's behalf (§12).

---

## 14. Configurable Rules

All configuration lives in `frontend/src/game/rules/rules.ts` (the single source of truth for rule logic). Feature flags are typed as `boolean` so they can be toggled at runtime / in tests.

### Feature flags

| Rule | Default | Description / effect when toggled |
|---|---|---|
| `features.allowFulu` | `true` | Enables Fulu (5-card full house) as a legal combination. When `false`, triple+pair sets are **not** a valid hand (classify as `null`). |
| `features.allowSquareBomb` | `true` | Enables the quad bomb (4-of-a-kind cuts a single `2`). When `false`, a quad can only beat another quad in-type. |
| `features.allowFlushStraightBomb` | `true` | Enables the 5-card flush straight bomb (cuts a single `2`). When `false`, a flush straight only beats same-length straights / flush straights. |
| `features.allowFourPairBomb` | `true` | Enables the four-pair bomb (≥ 8-card double sequence cuts a `2 2` pair). When `false`, a double sequence only beats same-length double sequences. |
| `features.enableGameLog` | `false` | When `true`, the engine appends human-readable log lines to `GameState.log` and the log UI is shown. When `false`, no log entries are produced. |

### Deck / rank configuration

| Rule | Default | Description |
|---|---|---|
| `deck.ranks` | `3…2` | Rank list (also defines rank order). |
| `deck.suits` | `♠ ♣ ♦ ♥` | Suit list (also defines suit order). |
| `deck.playerCount` | `4` | Nominal player count. **Note:** the engine actually supports 2–4 via `dealGame(numPlayers)`; this constant is not authoritative for seating (see §18). |
| `deck.cardsPerPlayer` | `13` | Cards dealt per player. |
| `startingCard` | `3♠` | Card whose holder opens the first trick. |

### Threes / Twos rules

| Rule | Default | Description |
|---|---|---|
| `threes.discardAtStart` | `true` | All 3s are discarded from hands at match start. |
| `threes.starterHoldsThreeOfSpades` | `true` | The `3♠` holder opens (else seat 0). |
| `twos.strongestSingle` | `true` | `2` is the strongest single. |
| `twos.forbiddenInSequence` | `true` | `2` cannot appear in straights. |
| `twos.forbiddenInDoubleSequence` | `true` | `2` cannot appear in double sequences. |
| `twos.tripleIsUnbeatable` | `true` | Triple 2 cannot be beaten by anything, including bombs. |

### Hand sizes

| Rule | Default |
|---|---|
| `handSizes.single / pair / triple / quad` | 1 / 2 / 3 / 4 |
| `handSizes.straight.min` | 3 |
| `handSizes.flush_straight.min` | 3 |
| `handSizes.double_sequence.min` | 4 |

### Straight / trick / win / timer

| Rule | Default | Description |
|---|---|---|
| `straights.twoForbidden` | `true` | No `2` in straights. |
| `straights.flushBeatsNormal` | `true` | Flush straight beats same-length normal straight. |
| `trick.skipLocksUntilNextTrick` | `true` | A skip locks the player out until next trick. |
| `trick.endsWhenAllButOneSkip` | `true` | Trick ends when all but one active player have skipped. |
| `win.continueUntilAllRanked` | `true` | Match continues until everyone is ranked. |
| `turnTimer.enabled` | `true` | Enables the per-turn countdown. |
| `turnTimer.secondsPerTurn` | `15` | Seconds per turn (host override clamped to [5, 120] on the backend). |

---

## 15. API Expectations (conceptual, gameplay perspective)

Described conceptually — not as endpoint docs.

- **Player / Identity:** A player has a stable identity (account / UUID) and a display name. This identity is what seats, rankings, and wallet operations reference.
- **Wallet:** Each player has a coin (and gem) balance. Creating or joining a staked table **debits** the entry fee (`betCoin`) from coins up front; insufficient funds block the action. At match end, the **entire pot** (`betCoin × number of seated players`) is **credited to the 1st-place finisher**. Free tables (`betCoin = 0`) skip all wallet movement.
- **Room:** Server-owned lifecycle object: name, host, stake, seats (0–3), status (`waiting` / `playing` / `finished`), an opaque `gameState`, a monotonically increasing `version`, and turn-timer bookkeeping. Rooms persist across matches.
- **Start:** Host-only; requires ≥ 2 players and `waiting` status. The client supplies the initial dealt `GameState`; the server flips the room to `playing` and starts the turn timer.
- **Play:** Only the active player. The client runs the engine, then sends the new `GameState` (plus optional `playerFinished` / `finishedRank` / `gameOver` / `rankings` signals). Server stores it opaquely, restarts the timer, and broadcasts.
- **Skip:** Only the active player, and only when a hand is on the table. Same store-and-broadcast flow.
- **Turn:** Represented inside `GameState.currentPlayer`. The server tracks `turnStartedAt` for the countdown and emits `turn:timeout` on expiry.
- **Restart:** After `game:end`, the room resets to `waiting` (state cleared) and the host can start again.
- **Leave:** While `waiting`, immediate removal. While `playing`, queued until match end. Empty room ⇒ destroyed. Host role transfers if the host leaves.
- **Reconnect:** Re-joining an already-seated room restores the seat and marks the player online; state is recovered from the room snapshot.

---

## 16. Edge Cases

Every special-case behaviour discovered in the implementation:

| Edge case | Behaviour |
|---|---|
| **Last player auto-ranked** | When only one player remains unranked, they are auto-assigned the final rank without playing out their cards. Triggered inside the play action after a player finishes. |
| **Triple 2 immunity** | `2 2 2` cannot be beaten by anything — checked before bomb logic, so no bomb cuts it. |
| **Bomb immunity of Triple 2** | Even quad / flush-straight / four-pair bombs fail against Triple 2. |
| **Bombs only cut 2s** | Square & 5-card flush-straight bombs cut only a single `2`; four-pair bomb cuts only a `2 2` pair. They never cut other combinations. |
| **All 3s discarded** | Every `3` is removed at deal time; no `3` is ever playable. |
| **3♠ undealt (2–3 players)** | If `3♠` is in the undealt portion, the starter defaults to seat 0. |
| **Opener cannot skip** | Skipping is rejected when there is no current hand (you must lead). |
| **Empty trick / trick reset** | When a trick resolves, all skip flags reset and the winner leads next; if the winner already finished, lead passes to the next active player. |
| **Winner already finished mid-trick** | Trick leadership skips ranked players and passes to the next active clockwise. |
| **Invalid hand** | A card set that matches no type is rejected ("Invalid hand combination"). |
| **Invalid move (too low / wrong type / wrong count)** | Rejected with a specific reason (must match type, match count, or "too low"). |
| **Playing out of turn** | Enforced client-side (only the active seat may act); the backend broadcasts blindly. |
| **Host leaves** | Host transfers to a remaining player (original host if present, else first remaining). |
| **Player disconnects** | Marked `disconnected`, seat retained; broadcast `player:disconnected`; host may auto-act on their behalf at timeout. |
| **Leave during game** | Queued (`pendingLeavePlayerIds`) and applied at match end, not mid-game. |
| **Countdown expiration** | Opener ⇒ auto-play lowest card; otherwise ⇒ auto-skip. Host covers disconnected active players. |
| **Join a running game** | Rejected ("Game already started"). |
| **Join a full room** | Rejected ("No seats available" / "Room is full"). |
| **Re-join (already seated)** | Idempotent; no double charge of the entry fee; treated as reconnect on the socket. |
| **Free table (betCoin 0)** | No wallet debit on entry; no pot payout at end. |
| **Empty room** | Destroyed (deleted) when the last player leaves. |

---

## 17. Sequence Diagrams

### Player lifecycle

```
Login
   ↓
Home
   ↓
Room List  ────────────────┐
   ↓                       │ (leave / match end)
Join / Create Room         │
   ↓                       │
Waiting Table              │
   ↓                       │
Game (Play / Beat / Skip)  │
   ↓                       │
Results / Rankings ────────┘
   ↓
Restart (host) → Waiting Table
```

### Game lifecycle

```
Deal  (13 each, discard 3s, 3♠ holder leads)
  ↓
Play  (lead a legal combination)
  ↓
Beat  (higher same-type / bomb)  ⇄  Pass (skip, locked out this trick)
  ↓
New Trick  (all but one passed → winner leads, skips reset)
  ↓
Rank  (each empty hand ranked in order; last remaining auto-ranked)
  ↓
Game Over  (all ranked → settle pot → results)
  ↓
Restart  (room resets to waiting; host starts next match)
```

### Multiplayer move flow

```
Active client:
  1. Verify it's my turn (game.currentPlayer === localSeatIndex)
  2. Run engine: playCards() / skipTurn()
  3. Update local gameStore
  4. Emit game:play / game:skip  (full GameState + optional finish/gameover signals)
        ↓
Backend:
  5. Store snapshot opaquely, bump version, (re)start turn timer
  6. Broadcast game:update to the room  (+ player:finished / game:end if signalled)
        ↓
Other clients:
  7. Receive game:update; if triggeredBy !== myId → syncFromServer(gameState)
```

---

## 18. Implementation Review

Findings from comparing this specification against the actual implementation.

### Inconsistencies between configuration and engine

1. **`deck.playerCount: 4 as const` is misleading.** The engine (`dealGame(numPlayers)`) and the backend (`maxPlayers` 2–4) fully support **2–4 players**. The `4 as const` constant is not used to gate seating and does not reflect the real supported range. Prefer the engine behaviour: 2–4 players.
2. **Fulu pair constraint absent.** The spec request expected `77744` to be *invalid* (a stricter Cambodian rule). The implementation enforces **no relationship between the pair rank and triple rank** — any triple + any pair is a legal Fulu, so `77744` is valid. If the intended house rule is stricter, it is **not implemented** and would need to be added to `isFullHouse` + comparison.
3. **Turn duration duplicated.** `rules.turnTimer.secondsPerTurn = 15` (frontend) and `roomFactory`'s `turnDurationMs = 15_000` (backend) are two independent sources of the same 15-second default. They agree today but can drift. The host's `game:start` override (clamped [5, 120] s) is the runtime authority.
4. **Four-pair bomb threshold wording.** `rules.ts` describes the four-pair bomb as "4 consecutive pairs (8 cards)", but the engine accepts **≥ 8 cards** (i.e., 4 *or more* consecutive pairs) to cut a `2 2`. Behaviour is a superset of the comment.

### Dead / unused code

5. **AI engine code is dead in networked play** — `aiPlayTurn`, `findBestPlay`, `getSubsets` in `engine.ts` exist for local testing only and must never run in multiplayer (per project rules). Consider isolating or removing to avoid accidental use.
6. **Unused `GamePhase` variants.** `GameState.phase` only ever takes `'playing'` and `'game_over'`; `'idle'` and `'trick_end'` are declared but never assigned.
7. **`enableGameLog` is off by default**, so all `log()` calls and the `log: string[]` field are effectively inert. The logging paths are maintained but produce nothing.
8. **Possibly-unused exports** — `isGameOver` (engine), `compareHandsByTopCard` and `handSuitStrength` (hands) appear to have no runtime callers; verify before relying on them.

### Rules implemented outside `rules.ts`

9. **Turn-timeout auto-action policy** (auto-play lowest single when opening, else auto-skip; host acts for disconnected players) lives in the frontend hook `useTurnTimer.ts`, not in `rules.ts`. This is genuine game-rule behaviour that is not centralized.
10. **Timer clamp [5, 120] s** lives in the backend `gameHandlers.ts`, separate from the `rules.ts` timer config.
11. **Pot settlement rule** (winner takes `betCoin × players`) lives in the backend (`settlePot` in `gameHandlers.ts` + `walletService`), which is appropriate (money is a backend concern) but is a gameplay-relevant rule not reflected in `rules.ts`.

### Duplicate logic

12. **Bomb detection exists twice**: `hands.ts::isBombPlay` (authoritative, decides legality) and `bombs.ts::findBombCardIds` (UI highlight of bomb-capable cards). They must stay in lockstep; a change to one bomb rule requires editing both.
13. **Triple-2 immunity is checked in two places**: `hands.ts::canBeat` (authoritative) and `validation.ts::validatePlay` (UI messaging). Consistent today but duplicated.

### Suggestions to improve maintainability

- Make `dealGame` read the supported player range from a single config value and remove / repurpose `deck.playerCount: 4 as const`.
- Centralize the turn-duration default so frontend and backend derive it from one constant.
- Decide explicitly whether the stricter Fulu pair rule (`77744` invalid) is wanted; either implement it in the engine or document that it is intentionally *not* enforced (this document currently records the latter).
- Move the timeout auto-action policy constants into `rules.ts` (or a shared config) so all rule behaviour is discoverable in one place.
- Gate or remove the AI helper functions from the production bundle to guarantee they cannot run in networked play.
- Unify the two bomb-detection code paths behind a single source (e.g., derive UI highlighting from the same predicates `canBeat` / `isBombPlay` use).
```
