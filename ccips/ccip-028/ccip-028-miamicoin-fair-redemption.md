# CCIP-028

## Preamble

| CCIP Number   | 028                                            |
| ------------- | ---------------------------------------------- |
| Title         | MiamiCoin Fair Redemption with sBTC Rewards    |
| Author(s)     | Rapha (github.com/Rapha-btc)                   |
|               | Friedger Müffke mail@friedger.de               |
| Consideration | Governance, Economic, Technical                |
| Type          | Standard                                       |
| Status        | Draft                                          |
| Created       | 2026-08-13                                     |
| License       | BSD-2-Clause                                   |
| Supplements   | CCIP-026, CCIP-027                             |

## Introduction

MIA holders currently have no working way to redeem. The burn-to-exit contract
from CCIP-026, `ccd013-burn-to-exit-mia`, pays a fixed 1,710 STX per 1,000,000
MIA out of the STX held by `ccd002-treasury-mia-rewards-v3`. Since CCIP-027
the treasury is staked and its rewards arrive in that treasury as sBTC, not
STX, so `ccd013` has nothing to pay out. Its fixed rate is also out of date and
cannot be changed.

The treasury is staked in Proof of Transfer under PoX-5, the Stacks staking
mechanism. Its rewards arrive as sBTC, while holders are paid in STX. Until the
two are connected, sBTC accumulates in the rewards treasury and no MIA is
retired.

This CCIP connects them. A swap vault converts the sBTC rewards to STX at
prices checked against independent price feeds, with no operator who can set
the price or redirect funds. That STX goes only to a new redemption book. Once
a week the book buys MIA from holders at or below par in a single auction at
one price, and burns it. The first 20,000,000 MIA the book buys are not burned
but pay the two developers of this proposal (see Developer Pay).

The backing behind each MIA is the STX in the treasury. As of 2026-11-06 there
is 2,042.50 STX per 1,000,000 MIA. The ratio of STX/MIA is referred to as par.
The book never pays more than par.

Compared with the current setup, five things change:

1. There is no fixed-rate redemption any more. A holder exits by offering MIA
   in a price pool at or below par. Offers fill only as staking rewards fund
   the book, once a week.
2. Par is recomputed from the current treasury and supply, which accounts for
   the MIA already burned.
3. The DAO is the only buyer. There is no settler and no retained spread. MIA
   bought is burned, except the first 20,000,000 MIA, which go to the
   developers.
4. The book is a new contract with a new design: price pools without a limit
   on the number of sellers, and a weekly uniform-price auction. Resting
   offers on the existing fair book do not migrate.
5. `ccd013-burn-to-exit-mia` is turned off, so the new book is the only
   redemption path.

## Problem Statement

### The rewards cannot reach holders

CCIP-027 staked the treasury: 10,241,497.066794 STX moved from
`ccd002-treasury-mia-mining-v3` into `ccd014-pox5-staking-mia`, locked until
reward cycle 237 (around June 2030) unless a later DAO proposal ends it
earlier. Until then only the staking rewards can be paid out to holders.

The rewards already reach the DAO without anyone's permission:

```
pox-5 -> ccd014-pox5-staking-mia -> forward-rewards -> ccd002-treasury-mia-rewards-v3
```

But they arrive as sBTC, and holders are paid in STX. Nothing converts one to
the other. CCIP-027 allowed sBTC on the rewards treasury so that a later
proposal could withdraw it. This is that proposal.

### The redemption ratio is stale

`ccd013-burn-to-exit-mia` pays a fixed 1,710 STX per 1,000,000 MIA. Every
redemption since it was set has burned MIA while the treasury stayed the same,
so each remaining MIA is now backed by more. Measured on 2026-11-06 (Bitcoin
block 974,810):

| Input                                | Value                    |
| ------------------------------------ | ------------------------ |
| MIA v1 + v2 supply                   | 5,014,205,754.491373 MIA |
| Treasury (mining treasury + staked)  | 10,241,497.066794 STX    |
| Ratio by the DAO's formula           | 2,042.50 STX per 1M MIA  |
| Ratio paid by ccd013                 | 1,710 STX per 1M MIA     |

Holders are paid 16.3% less than the formula gives. The figure moves with
every burn, so what should be ratified is the formula, not the number.

`ccd013` cannot be fixed: its ratio is final once initialized, and it pays
first come, first served from whatever STX the rewards treasury holds. A
corrected par needs a new contract, and `ccd013` has to be turned off so that
STX returned to the rewards treasury is not paid out at the old rate.

## Specification

### Flow of funds

```
  pox-5 rewards (sBTC)
          |
          v
  ccd014-pox5-staking-mia
          |  forward-rewards                 (existing, permissionless)
          v
  ccd002-treasury-mia-rewards-v3  <---------------------------------+
          |  sBTC, whole balance              (new permission)      |
          v                                                         |
  ccd016-swap-vault-mia-v2  <---->  Jing market / smart router      |
          |  STX, whole balance               (sBTC out, STX back)  |
          v                                                         |
  ccd015-redemption-book-mia-stx  --- unspent STX, by proposal -----+
          |  weekly clear: STX to sellers, at or below par
          v
  MIA v2 bought
          |-- first 20,000,000 MIA --> ccd015-dev-pay-mia --> developers
          |                            (from Bitcoin block 1,006,600)
          +-- everything after ------> burned
```

Every arrow is a fixed destination. No caller chooses where funds go, and no
caller chooses an amount: each step moves the whole available balance, or a
bounded chunk of it.

The staked treasury in `ccd014-pox5-staking-mia` is not touched. Only staking
rewards flow through this path. Nothing is ever sent to the mining treasury.

### Contracts and permissions

| Contract                          | New | DAO extension              | Holds                                  |
| --------------------------------- | --- | -------------------------- | -------------------------------------- |
| `ccd002-treasury-mia-rewards-v3`  | no  | yes (exists)               | sBTC rewards                           |
| `ccd013-burn-to-exit-mia`         | no  | turned off by this CCIP    | nothing                                |
| `ccd016-swap-vault-mia-v2`        | yes | yes (enabled by this CCIP) | sBTC being sold, STX proceeds          |
| `ccd015-redemption-book-mia-stx`  | yes | no                         | STX budget, sellers' unclaimed STX, MIA v2 offered by sellers |
| `ccd015-dev-pay-mia`              | yes | no                         | MIA v2 for the developers, until paid  |

A DAO extension is a contract the DAO has authorized to act on its behalf, for
example to withdraw from its treasuries. The swap vault is the only contract
that gains extension rights. It needs them to withdraw sBTC from the rewards
treasury. Extension rights are not limited to one token or one treasury, so the
vault's code is part of what is being ratified. That code uses the rights only
to withdraw sBTC from `ccd002-treasury-mia-rewards-v3`.

The book and the developer-pay contract are not extensions. They can spend
only what they hold.

Functions marked "DAO" below can be called only by `base-dao` (the DAO's core
contract) or an enabled extension, which in practice means an executed
proposal.

### The Book: `ccd015-redemption-book-mia-stx`

The book replaces the slot-based fair book
(`SPV9K21TBFAK4KNRJXF5DFP8N7W46G4V9RCJDC22.mia-fair-faktory-v2`, see Related
Work) with price pools and a weekly uniform-price auction.

**Pools.** There are 50 pools. Pool `t` asks `par × (100% − t%)`: pool 0 asks
par, pool 49 asks 51% of par. Prices are relative to par, so a par refresh
reprices every pool, and no pool is ever above par. Any number of sellers
share a pool. Each address has one position, in one pool.

**Epochs.** Activation opens epoch 1, which closes 1,008 Bitcoin blocks (about
a week) later. Each later epoch closes 1,008 blocks after the previous clear.

**Freeze.** From 144 Bitcoin blocks (about a day) before the close until the
clear, sellers may still deposit more MIA and move to a cheaper pool, but may
not withdraw (unless the book is paused) or move to a more expensive pool. What
is in the pools when the freeze starts is committed to the auction.

**Clearing.** Once the epoch has closed, anyone can call `clear`:

1. The clear first pulls the swap vault's STX into the book. The budget is then
   the book's STX minus the STX sellers have not claimed yet. A budget under
   1 STX buys nothing.
2. Pools are filled cheapest first (49 down to 0). The clearing pool is the
   most expensive pool the budget reaches. It may fill only partly, in which
   case every seller in it is filled by the same share of their deposit.
   Pools holding less than 1 MIA are skipped.
3. **Every filled seller is paid the clearing pool's price**, which is never
   below their own pool's price and never above par.
4. The first 20,000,000 MIA the book ever buys go to `ccd015-dev-pay-mia`;
   everything after that is burned.
5. The STX is credited to the filled sellers, who claim it. Anyone can claim
   on a seller's behalf; the STX only goes to the seller.

A clear that buys nothing still succeeds and opens the next epoch, so the
freeze always ends. A seller who wants their MIA back after the close can call
`clear` themselves.

With one price for everyone, offering at one's real minimum is safe: a seller is
never paid less than their own pool's price, and gets the full clearing price
when it is higher. It is not always the best strategy. The clearing pool may
fill only partly, so a seller one pool cheaper can sell more. A seller with a lot
of MIA can raise the price by offering part of it in a more expensive pool from
a second address.

Two effects of small or late offers are accepted:

- Until the clear, a deposit or a move into a cheaper pool can use part of the
  budget. Sellers already in the book may then sell less, or nothing, that week.
  Unsold MIA stays theirs.
- When the budget is more than enough for all cheaper MIA at the higher price,
  even a small offer in a more expensive pool raises the price for everyone, to
  par at most.

**Funds in.** STX from the swap vault. MIA v2 from sellers.

**Funds out.**

- STX to sellers whose MIA was bought, at the clearing price, through `claim`.
- The unspent budget, never sellers' unclaimed STX, back to
  `ccd002-treasury-mia-rewards-v3` by proposal (`dao-recall-stx`).
- MIA back to its owner on withdrawal; MIA bought to `ccd015-dev-pay-mia` (the
  first 20,000,000) or into a burn. Fractions of a MIA that rounding leaves in a
  pool after its last seller has left are burned too.

STX that the auction cannot spend stays in the book for the next epoch.

**Main functions.**

| Function          | Who    | Effect |
| ----------------- | ------ | ------ |
| `deposit`         | anyone | Deposits MIA v2 into a pool, or adds to an existing position in the same pool. |
| `move`            | owner  | Moves the whole unsold position to another pool. In the freeze only to a cheaper pool. The MIA is sent out and back, so the seller's MIA post-condition protects a move too. |
| `withdraw`        | owner  | Returns unsold MIA, all of it or down to the minimum. Not in the freeze, unless the book is paused. |
| `claim`           | owner  | Pays the owner the STX earned, for up to 50 sales of their pool per call. |
| `claim-for`, `claim-many` | anyone | The same for one owner, or up to 50. The STX only goes to the owners. |
| `clear`           | anyone | Pulls the vault's STX and runs the weekly auction, once the epoch has closed. |
| `update-par`      | DAO    | Writes par from the formula below. Takes no value as input. |
| `set-paused`      | DAO    | Pauses or resumes deposits, moves and clearing. Withdrawals and claims stay open. After an unpause the close is at least 288 blocks away. |
| `set-min-deposit` | DAO    | Sets the minimum deposit. |
| `dao-recall-stx`  | DAO    | Returns the unspent budget to the rewards treasury. |

**Limits.** A position must reach the minimum (10,000 MIA at activation, which
about 44% of MIA v2 holder wallets meet, against 24% at 100,000 MIA), so adding
to one can take less. A single deposit is at most 10,000,000 MIA. There is no
limit on the number of sellers and no eviction. Only MIA v2 is accepted, so v1
holders must convert to v2 before depositing. Par counts the v1 supply as well.

**Accounting.** Each time a pool sells, the book stores one record: the pool's
MIA before and after, and the STX paid. A seller's share of each sale is worked
out from these records when they claim or change their position, so a clear costs
the same whatever the number of sellers. All rounding is down, so sellers can
never claim more MIA or STX than the book holds for them. It costs a seller less
than a millionth of a STX and a millionth of a MIA per sale.

One call applies up to 50 records. A pool sells at most once per epoch, so only a
seller who has missed more than 50 sales, about a year of weekly ones, needs
another claim before they can deposit, move or withdraw. They are paid the same,
and anyone can send those claims for them.

A clear that fills all 50 pools uses 0.71% of a Stacks tenure's write limit, its
largest cost. Claiming for 50 sellers at once uses 1.02%, or 9.18% if each of
them is 50 sales behind.

### Par

Par is the DAO's backing per MIA, stored in the book as a snapshot:

```
par = STX held by ccd002-treasury-mia-mining-v3 and ccd014-pox5-staking-mia
      (locked and unlocked)
      / (MIA v1 supply + MIA v2 supply)
```

Only the DAO can update par, and the update takes no value: it writes whatever
the formula returns at that moment. A proposal decides **when** par moves,
never **what** it moves to.

Par is set once at activation. Each later refresh is a separate Direct Execute
proposal (approved by the `ccd001-direct-execute` approvers, see Activation),
ideally right after a clear, so that pool prices stay fixed while sellers
choose their pools.

Each MIA burned had a claim of `par` on the treasury, but the seller is paid
at most par, and that payment comes from staking rewards, not from the
treasury. The treasury `T` therefore stays the same while supply `S` shrinks,
so par rises for every holder who keeps their MIA:

```
par_before = T / S           par_after = T / (S - burned)
```

The retired claim accrues to the holders who did not sell. Lower clearing
prices retire more MIA per STX of rewards. The 20,000,000 MIA paid to the
developers are not burned and stay in supply, so par rises a little less than
it would with a full burn.

### Developer Pay: `ccd015-dev-pay-mia`

The first 20,000,000 MIA the book buys are sent to `ccd015-dev-pay-mia`
instead of being burned. From Bitcoin block 1,006,600 (about mid-June 2027)
anyone can call its `pay-devs`, which pays its whole MIA balance, half to each
developer. Their addresses at deployment are rapha.btc
(`SP3PG1594FP1PS252REV00W2SB08VQ0PTZRJ872SG`) and friedger.btc
(`SP3ESHH5K4RDSN7Z0CE1X4S674FT85HZW7DAR1HT0`).

- The contract has no admin. The cap, the date and the equal split are fixed. The
  cap is enforced by the book.
- Each developer can move their own half to a new address, for example a
  post-quantum one: the current address proposes it (`propose-rapha`,
  `propose-friedger`) and the new address confirms (`confirm-rapha`,
  `confirm-friedger`). Neither can change the other's half.
- Once the proposal executes, the DAO cannot cancel or redirect the pay.
- Sellers are paid the same either way. The DAO's STX buys these MIA like any
  others, at the clearing price: about 40,850 STX at today's par, or about
  20,830 STX if all of it clears at 51% of par.
- 20,000,000 MIA is 0.4% of the 5.01 billion supply.

### The Swap Vault: `ccd016-swap-vault-mia-v2`

The vault converts the sBTC rewards to STX and sends the STX to the book.
No caller can choose the price the vault sells at or where the proceeds go. Every
sale is checked against two independent price feeds, except in an emergency mode
that only the DAO can use.

Terms used below:

- **mid**: the midpoint BTC/STX price reported by the price feeds.
- **bp**: basis point, 0.01%.
- **Pyth Lazer, DIA**: price oracles, services that publish market prices that
  a contract can verify.
- **Jing**: an on-chain sBTC/STX order book. Its **smart router** splits a
  trade across the venues that pay best: the Jing book, a Zest pool, and the
  Bitflow and Velar automated market makers (AMMs, trading pools priced by
  formula).
- **sandwich**: a trader buys just before and sells just after someone else's
  pool trade, profiting from the price move that trade causes.

**Funds in.** sBTC, only from `ccd002-treasury-mia-rewards-v3`.

**Funds out.**

- STX to the book.
- sBTC only to the Jing sBTC/STX market and smart router while selling, or back
  to `ccd002-treasury-mia-rewards-v3` by proposal. sBTC resting on the Jing
  market remains the vault's position and can only be reclaimed to the vault.
- A configurable amount of STX is kept back to pay oracle fees, if any (0 at
  activation).
- By proposal, `sweep` sends all sBTC and STX in the vault to the rewards
  treasury. It is meant for retiring the vault.

**Pricing.** Callers never set a price. Outside the emergency mode, every sale
is bounded by the BTC/STX mid from a signed Pyth Lazer update, which is
verified on-chain and must agree with the DIA on-chain rate within a band (10%
at activation). A caller can only choose when to act.

**Selling.** Funding an empty vault opens a batch with a window of 288 Bitcoin
blocks (about two days). sBTC arriving later joins the batch. It starts a new
window only if it is at least 0.005 sBTC and at least as much as the vault still
holds, or if the window is over and only dust (up to 72 sats) is left.

1. While the window is open, the vault's sBTC can only rest on the Jing order
   book as an ask 1 bp above the mid. It is never sold below the mid in this
   phase, and the ask switches off if the mid falls more than 10% below its
   level at placement.
2. After the window, any unsold sBTC can be reclaimed and sold through the Jing
   smart router at no less than 1% below the mid. Each sale is at most
   0.01 sBTC, with at least one Bitcoin block between sales. Anything no venue
   takes above that floor stays in the vault.

**Main functions.**

| Function             | Who    | Effect |
| -------------------- | ------ | ------ |
| `fund-from-treasury` | anyone | Moves the rewards treasury's whole sBTC balance into the vault. |
| `jing-place`         | anyone | During the window: rests the vault's sBTC on the Jing book at mid + 1 bp. Adds nothing under 10,000 sats to an ask that is already there. |
| `jing-reclaim`       | anyone | After the window: returns sBTC from the Jing market to the vault. |
| `router-swap`        | anyone | After the window: sells one chunk through the smart router at the floor. |
| `fuel-fair-book`     | anyone | Sends the vault's STX to the book, keeping back up to the Pyth fee budget. The book's `clear` calls it too. |
| `close-batch`        | anyone | Clears the batch clock once the vault holds nothing but dust. |
| `dao-recall-sbtc`    | DAO    | Returns all sBTC held by the vault to the rewards treasury. |
| `dao-reclaim`        | DAO    | Returns sBTC from the Jing market to the vault at any time. |
| `sweep`              | DAO    | Returns the vault's sBTC and STX to the rewards treasury, to retire the vault. Clears the batch clock if nothing is left on the Jing market. |
| `jing-refloor`, `jing-take`, `router-swap-split`, `router-swap-split-dia` | DAO | Manual selling tools. None takes a price. `router-swap-split-dia` is the emergency mode: it needs no Pyth update and is priced from DIA, or from the Jing RFQ's native price if DIA fails. |
| `set-*`              | DAO    | Changes window, leeway, slippage, chunk size, spread, DIA band, cooldown and Pyth fee budget, each within a hard-coded maximum. Every change prints an event. |

**Front-running exposure.** The resting ask fills at the oracle mid and cannot
be sandwiched. Router sales do touch AMM pools. The floor caps what a sandwich
can extract at 1% of a 0.01 sBTC chunk, and the attacker pays the venue fee on
both legs, which makes it unprofitable on the Bitflow pools (50 bps a side)
and limits it to about 0.4% of a chunk on Velar (30 bps a side). These bounds
depend on chunk size, slippage and venue fees, and should be revisited if those
change.

## Disclosure

**Developer pay.** The first 20,000,000 MIA the book buys pay the two
developers of this proposal, rapha.btc and friedger.btc, half each, from
Bitcoin block 1,006,600 (see Developer Pay). Approving this CCIP approves that
pay; the DAO cannot cancel or redirect it afterwards. Each developer can change
the address their own half is paid to.

**Venue.** The swap vault trades on the Jing sBTC/STX market and smart router
(`SPV9K21TBFAK4KNRJXF5DFP8N7W46G4V9RCJDC22.markets-sbtc-stx-jing-v6-5` and
`.swap-router-sbtc-stx-jing-v6-1`), deployed from the same principal as the
production fair book. CityCoins volume routed through Jing would help
bootstrap liquidity on that venue.

As a resting maker (an order waiting on the book), the vault pays Jing's
10 bps book fee and collects the 20 bps taker rebate when a taker (the trader
who fills it) does so. In the liquidation phase the router may route to third-party venues
(Zest, Bitflow, Velar).

This is disclosed so the developer pay and the venue choice may be weighed
accordingly. The DAO keeps the ability to recall sBTC and to replace the vault
by proposal.

## Rationale

**Pools instead of a fixed number of slots.** A book with a fixed number of
offer slots lets a seller hold a slot for free with an offer that is never
bought. Honest sellers are crowded out and the STX sits idle. Timing rules on
top of the slots, such as eviction windows, minimum offer ages or closing
times, only move the race. The pool book removes the scarcity: any number of
sellers share a price pool, nobody can be evicted, and price alone decides who
sells.

**One price per auction.** With a uniform clearing price, a seller can offer
their real minimum without giving up a higher price. If each pool were paid its
own price instead, every seller would have to guess the clearing price.
Undercutting and late offers still have some effect (see Clearing), but the DAO
never pays above par and no seller is paid less than their own pool's price.
Prices snap to 1% steps of par, which keeps the auction's cost bounded at 50
pools.

**Weekly epochs and a freeze.** Clearing once a week collects the rewards of
the week into one auction. The freeze stops a seller from showing a cheap
deposit to discourage others and withdrawing it just before the clear. It does
not stop late deposits, which stay open so that nobody is locked out. The cost
of weekly epochs is that sellers are paid at most once a week and must claim, or
have a bot claim for them.

**Par refresh: formula-locked, timed by proposal.** Par is set at activation
and refreshed by separate Direct Execute proposals, ideally right after a
clear. An automatic refresh would move every pool's price during an epoch.
Because the value always comes from the formula, approvers decide the timing
but cannot choose a number.

**Spread: burned.** The DAO is the only buyer. Apart from the developer pay,
it burns all MIA it acquires. Seeding a MIA/sBTC pool instead would create a
second venue for MIA and has real value. It also requires the DAO to hold and
manage a position, decide who supplies the paired side, and accept impermanent
loss. Burning requires no ongoing decision and benefits every holder in
proportion. If the community prefers the liquidity route, it should be
proposed separately.

**Developer pay in MIA bought by the book.** The pay comes from the redemption
flow itself, capped at 20,000,000 MIA and locked until about mid-June 2027. It
requires no separate grant from the treasury, it does not change what sellers
are paid, and it is paid only if the book actually buys MIA. The developers
are paid in the token whose redemption they built.

**Turning ccd013 off.** `ccd013` pays first come, first served from the STX
in the rewards treasury, at the stale 1,710 STX per 1,000,000 MIA. The book's
unspent budget and the vault's leftovers are returned to that treasury. With
`ccd013` still on, that STX would be paid out at the old rate instead of
waiting for the DAO.

**Swap cadence: one batch per funding.** Each funding opens a two-day window in
which the sBTC rests on an order book at the oracle mid, followed by capped
router sales. Later funding joins the batch, unless it is large enough to start a
new window (see Selling).

**Venue: a maker-first order book with a router fallback, not an RFQ desk.** The
earlier draft specified a request-for-quote desk, where the price is committed
before settlement. RFQ needs a market maker to respond to each request, and a
recovery path if none does. Resting at the oracle mid removes that dependency:
any taker can fill it, no keeper key (privileged operator) exists, and no
caller can choose the price. A plain AMM swap of predictable size on a
predictable schedule invites front-running, so AMM pools are used only after
the window, in capped chunks, behind an oracle floor. The venue is fixed in the
vault; changing it needs a new vault and a proposal.

**Why the book is denominated in STX.** Par is not a market price. It is
treasury arithmetic: a known quantity of STX behind a known supply of MIA,
verifiable by anyone. Nothing backs MIA in sBTC, so an sBTC par would have to be
derived from an external price rather than from the treasury.

**Why rewards are not distributed as sBTC directly.** It would require a
MIA/sBTC price at distribution time, which must come from an oracle, and moves
the pricing problem rather than removing it.

## Backwards Compatibility

`ccd013-burn-to-exit-mia` stays deployed and readable, and historical
redemptions are unaffected. Its extension rights are removed, so it can no
longer withdraw from the rewards treasury. A later proposal can turn it back
on. Its ratio is not changed.

Offers currently resting on the existing fair book are unaffected and may be
cancelled by their owners at any time. To use the new book, owners must cancel
and deposit into a pool. Nothing migrates automatically.

## Activation

Execution through `ccd001-direct-execute` with 3 of 5 approver signals, because
this proposal continues CCIP-026 after CCIP-027.

No tokenholder vote is held. The approver set, threshold and sunset of
`ccd001-direct-execute` are not changed.

Activation enables the swap vault as an extension, which allows it to move sBTC
from the MIA rewards treasury, and turns `ccd013-burn-to-exit-mia` off. It
also sets launch parameters for the vault and the book.

Activation does not move any funds and performs no swap.

### What the proposal does when executed

When the third approver signals, `ccd001-direct-execute` executes
`ccip028-activate-mia-fair-redemption` through `base-dao`. In one transaction,
the proposal:

1. Checks that it is being executed by `base-dao` and that the book's par has
   not been set yet. Otherwise it fails and nothing changes.
2. Enables `ccd016-swap-vault-mia-v2` as a DAO extension. This is the only new
   extension.
3. Disables `ccd013-burn-to-exit-mia` as a DAO extension.
4. Allows sBTC on `ccd002-treasury-mia-rewards-v3`. CCIP-027 already did this,
   so this step only confirms it.
5. Shuts off an earlier deployment of this proposal (see
   [Reference Implementation](#reference-implementation)): pauses its book, sets
   that book's par, and sets its vault to disabled. The earlier proposal runs only
   while its book has no par, so it can never run after this one.
6. Sets the swap vault's launch parameters:

   | Setting                                            | Value                                                                   |
   | -------------------------------------------------- | ----------------------------------------------------------------------- |
   | Batch window                                       | 288 Bitcoin blocks                                                      |
   | Lowest price for the resting ask                   | 10% below the mid at placement                                          |
   | Router floor                                       | 1% below the mid                                                        |
   | Router chunk                                       | 0.01 sBTC                                                               |
   | Resting ask spread                                 | 1 bp above the mid                                                      |
   | Pyth / DIA agreement band                          | 10%                                                                     |
   | Router cooldown                                    | 1 Bitcoin block                                                         |
   | Emergency DIA-only floor                           | 10% below the DIA rate (if DIA fails: half the Jing RFQ's native price) |
   | Pyth fee budget per sale (kept back from the book) | 0 STX                                                                   |

7. Sets the book's minimum deposit to 10,000 MIA.
8. Sets par from the formula (2,042.50 STX per 1,000,000 MIA as measured on
   2026-11-06; the value at execution applies). This opens epoch 1, which
   closes 1,008 Bitcoin blocks later.
9. Unpauses the book.

If any step fails, the whole execution is reverted and the proposal can be
executed again. After activation, every step in the flow of funds is a call
anyone can make. Someone still has to submit those calls; the price-bearing
vault calls need a fresh signed Pyth Lazer update. The reference
implementation includes a claim bot that clears the book after each close and
claims for every seller who has earned at least 1 STX (adjustable).

## Related Work

The slot-based fair book has been running in production against
`ccd013-burn-to-exit-mia` since cycle 138. Lifetime figures as of 2026-08-13
(the first measurement; not remeasured since):

| Metric                       | Value             |
| ---------------------------- | ----------------- |
| MIA cleared out of the queue | 42,903,974.60 MIA |
| STX paid to sellers          | 62,167.14 STX     |
| Offers currently resting     | 50                |
| MIA currently on the book    | 49,769,714.87 MIA |

The most recent settlement, on 2026-08-11, cleared 16,239,028 MIA in a single
transaction, paid three sellers at exactly the prices they had posted, and left
the redemption treasury at zero. The settler took no profit, being capped at par
by construction.

That implementation lets a settler buy and retains the spread, and its 50
slots were full. The new book replaces the settler with the DAO, the slots
with price pools, and burns what it buys after the developer pay.

## Reference Implementation

The contracts were first written and reviewed in
[citycoins/protocol#92](https://github.com/citycoins/protocol/pull/92) by Rapha.
That pull request holds the vault's design, audit bounties and review history.

The deployable contracts, their tests and simulations are in the standalone
repository [citycoins/ccip028](https://github.com/citycoins/ccip028), where
the pool book and the developer pay were developed. It holds the exact bytes
to deploy, pinned by SHA-256 in `tests/source-hashes.json`. All four deploy
from the same address, `SP28C2FPGX6QXP828163SCNH67965APA2GATSHM1A`, in this
order. The vault comes before the book because the book's `clear` calls it.
The hashes are those of commit `4dbc31a`, merged with
[citycoins/ccip028#24](https://github.com/citycoins/ccip028/pull/24). Any
later change to a contract changes its hash.

1. `contracts/extensions/ccd015-dev-pay-mia.clar`
   (SHA-256 `04b3dd3733f798ffb6542d36fe214735a7c51665ecd2440ad3c43e92c5cf5fc2`)
2. `contracts/extensions/ccd016-swap-vault-mia-v2.clar`
   (SHA-256 `ebb88f4e2d65d57b3ff7d26ed219426a1908c098950713c42014d1c658d4050c`)
3. `contracts/extensions/ccd015-redemption-book-mia-stx.clar`
   (SHA-256 `1ed608076ed17a8830e1b498451b13521fef487590e41e665b480badfcaea094`)
4. `contracts/proposals/ccip028-activate-mia-fair-redemption.clar`
   (SHA-256 `c18713895a5a14ca12e34c3c058ed6015fff09583b832dbdcf102143dc85f72e`)

`README-ccip028-activation.md` gives the deployment, the approver call and the
operational call sequence; `SPEC-ccd015-pool-book.md` specifies the book. All
four contracts deploy as Clarity 7 (Epoch 4.1, from Bitcoin block 979,500).

**An earlier version is on mainnet and must not be activated.**
`SP287ZSWRHF9NJEM0RE4SC5E9X6MVQCA8DTTQCC1P` has an older vault, book and
proposal under the same names. This CCIP does not describe them. That proposal
already has one of the three signals, and a signal cannot be withdrawn. Approvers
should check that the address in the call is
`SP28C2FPGX6QXP828163SCNH67965APA2GATSHM1A` before they signal. Once the
proposal described here has run, the earlier one fails with `u28001`.

Verification in the repository:

- 153 Clarinet SDK (Clarity test framework) cases on the pinned sources,
  including activation through the real DAO, Direct Execute and rewards
  treasury, with 100% line, branch and function coverage of the book, the vault
  and the developer pay (`npm test`)
- `clarinet check` (Clarinet 4.3.0 or later) against the live mainnet contracts
- Rendezvous (property-based fuzzing) runs of the book (10 invariants, 4
  properties) and the developer pay (1 invariant, 3 properties), with 5 seeds ×
  1,000 runs each and no runtime errors. Among them: MIA and STX are conserved,
  sellers' STX is always covered, sellers are not paid too little, and the
  developers get at most 20,000,000 MIA. The vault has its own invariant and
  property runs.
- Machine-checked proofs (Lean 4, in
  [`proofs`](https://github.com/citycoins/ccip028/tree/main/proofs), with their
  assumptions):
  - each pool's MIA and STX always cover all its sellers, and a claim for any
    seller succeeds and pays exactly their rounded share;
  - outside the freeze, or while the book is paused, every seller can get back
    their unsold MIA;
  - `clear` works once the epoch has closed, unless the book is paused, and no
    seller can block it. It never pays above par;
  - calls that break the book's rules fail and change nothing, and only the DAO
    or an enabled extension can use the DAO functions of the book and the vault;
  - the developers get at most the first 20,000,000 MIA, half each, and not before
    Bitcoin block 1,006,600.

  They do not cover execution cost, or whether the vault sells at a good price.
- Mainnet-fork (stxer) simulations of these sources against the live DAO, Direct
  Execute, tokens, Jing market and router, on 2026-12-31: 1,843 of 1,844 checks in
  23 runs. These include a full activation with simulated signals from three of
  the real approver principals, followed by a vault cycle, the first weekly clear
  and a claim ([80/80](https://stxer.xyz/simulations/mainnet/11247ffe7af1147e9d2d22c2e4ace3c9)).
  That run deploys from the address above. In it, the earlier proposal gets its third
  signal after the activation, and fails. The one failing check (in the Zest run)
  assumes a state of a live pool that mainnet no longer has; it does not fail on
  the sources.
- Several aibtc audit bounties on the book and vault. Findings and verdicts
  are recorded in citycoins/protocol#92 and in the ccip028 repository. Rounding
  findings in the book's earlier accounting (the product/sum scheme of Liquity's
  stability pool) led to replacing it with one record per sale.

Rapha, co-author of this CCIP, has reviewed the new accounting, which was added in
citycoins/ccip028#16. The epoch length (1,008 blocks), the freeze (144 blocks) and
the pool step (1% of par, 50 pools down to 51%) are final.
