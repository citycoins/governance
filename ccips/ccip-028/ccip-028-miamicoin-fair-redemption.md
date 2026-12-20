# CCIP-028

## Preamble

| CCIP Number   | 028                                            |
| ------------- | ---------------------------------------------- |
| Title         | MiamiCoin Fair Redemption with sBTC Rewards    |
| Author(s)     | Rapha (github.com/Rapha-btc)                   |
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

### The rewards cannot reach the redemption mechanism

CCIP-027 moved 10,241,497.066794 STX from `ccd002-treasury-mia-mining-v3` into
`ccd014-pox5-staking-mia` and staked it from reward cycle 141 for 96 cycles,
unlocking at cycle 237. The treasury is intact and earning.

A reward cycle is 2,100 Bitcoin blocks, about two weeks, so cycle 237 begins
around June 2030. Until then the staked STX itself cannot be paid out to
holders; only the rewards it earns can. The stake can end earlier only through
a separate DAO proposal, and anyone can extend it in the meantime (see
CCIP-027). This is why this proposal pays sellers from rewards and not from the
treasury.

The reward path is already permissionless:

```
pox-5 -> ccd014-pox5-staking-mia -> forward-rewards -> ccd002-treasury-mia-rewards-v3
```

`forward-rewards` takes no arguments, may be called by anyone, and sweeps the
full sBTC balance. CCIP-027 additionally called `set-allowed` for `sbtc-token` on
the rewards treasury, with the stated intent that a future proposal would
withdraw it. This is that proposal.

What is missing is the conversion from sBTC to the STX the redemption ratio is
denominated in.

### The redemption ratio is stale

`ccd013-burn-to-exit-mia` pays 1,710 STX per 1,000,000 MIA. That was correct
when it was set. Every exit round since has burned MIA, shrinking
supply while the treasury is untouched, so the true ratio has risen and holders
redeeming today would receive less than their claim is worth.

Measured on-chain on 2026-11-06 (Stacks block 9,427,614, Bitcoin block 974,810):

| Input                                     | Value                         |
| ----------------------------------------- | ----------------------------- |
| MIA v1 supply                             | 260,130,901 MIA               |
| MIA v2 supply                             | 4,754,074,853.491373 MIA      |
| Combined supply                           | 5,014,205,754.491373 MIA      |
| `ccd002-treasury-mia-mining-v3`           | 0 STX                         |
| `ccd014-pox5-staking-mia` (locked)        | 10,241,497.066794 STX         |
| Treasury, total                           | 10,241,497.066794 STX         |
| Ratio by the DAO's formula                | 2,042.50 STX per 1M MIA       |
| Ratio currently paid by ccd013            | 1,710 STX per 1M MIA          |

The formula gives 19.4% more than holders are currently paid. The inputs are
unchanged from the first measurement on 2026-08-13: no MIA has been burned
since. A mainnet-fork rehearsal on 2026-12-20 computed 2,042.49 STX per
1,000,000 MIA from the same formula. The figure will move with every burn once
this proposal is active, so what should be ratified is the formula, not the
number above.

The ratio cannot be corrected in place. `ccd013.initialize-redemption` sets
`redemptions-enabled` permanently and the contract exposes no setter, so 1,710
STX per 1,000,000 MIA is final there. It also pays first come, first served
from whatever STX the rewards treasury holds. A corrected par therefore needs a
new contract, not a configuration change, and `ccd013` has to be turned off so
that STX returned to the rewards treasury is not paid out at the old rate.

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
not withdraw or move to a more expensive pool. What is in the pools when the
freeze starts is committed to the auction.

**Clearing.** Once the epoch has closed, anyone can call `clear`:

1. The budget is the book's STX minus the STX sellers have not claimed yet.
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

With one price for everyone, offering at one's real minimum is the best
strategy. A late deposit at a lower price only lowers the price for sellers who
would not have accepted it, and splitting MIA across addresses gains nothing.

**Funds in.** STX from the swap vault. MIA v2 from sellers.

**Funds out.**

- STX to sellers whose MIA was bought, at the clearing price, through `claim`.
- The unspent budget, never sellers' unclaimed STX, back to
  `ccd002-treasury-mia-rewards-v3` by proposal (`dao-recall-stx`).
- MIA back to its owner on withdrawal; MIA bought to `ccd015-dev-pay-mia` (the
  first 20,000,000) or into a burn.

STX that the auction cannot spend stays in the book for the next epoch.

**Main functions.**

| Function          | Who    | Effect |
| ----------------- | ------ | ------ |
| `deposit`         | anyone | Deposits MIA v2 into a pool, or adds to an existing position in the same pool. |
| `move`            | owner  | Moves the whole unsold position to another pool. In the freeze only to a cheaper pool. |
| `withdraw`        | owner  | Returns unsold MIA. Not in the freeze, unless the book is paused. |
| `claim`           | owner  | Pays the owner the STX earned so far. |
| `claim-for`, `claim-many` | anyone | Pays one owner, or up to 50, their earned STX. The STX only goes to the owners. |
| `clear`           | anyone | Runs the weekly auction once the epoch has closed. |
| `update-par`      | DAO    | Writes par from the formula below. Takes no value as input. |
| `set-paused`      | DAO    | Pauses or resumes deposits, moves and clearing. Withdrawals and claims stay open. After an unpause the close is at least 288 blocks away. |
| `set-min-deposit` | DAO    | Sets the minimum deposit. |
| `dao-recall-stx`  | DAO    | Returns the unspent budget to the rewards treasury. |

**Limits.** A deposit is between the minimum (10,000 MIA at activation, which
about 44% of MIA v2 holder wallets meet, against 24% at 100,000 MIA) and
10,000,000 MIA. There is no limit on the number of sellers and no eviction.
Only MIA v2 is accepted. Par counts v1 supply as well, so v1 holders must
convert to v2 before depositing.

**Accounting.** Each pool tracks its sellers' shares with the product/sum
scheme of Liquity's stability pool, so a clear costs the same whatever the
number of sellers. All rounding is down, so sellers can never claim more MIA
or STX than the book holds for them. A clear that fills all 50 pools uses
about 1.6% of a Stacks tenure's read limit, its largest cost.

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
anyone can call its `pay-devs`, which pays its whole MIA balance, half to
rapha.btc (`SP3PG1594FP1PS252REV00W2SB08VQ0PTZRJ872SG`) and half to
friedger.btc (`SP3ESHH5K4RDSN7Z0CE1X4S674FT85HZW7DAR1HT0`).

- The contract has no admin and no state. The addresses, the cap and the date
  are constants. The cap is enforced by the book.
- Once the proposal executes, the DAO cannot cancel or redirect the pay.
- Sellers are paid the same either way. The DAO's STX buys these MIA like any
  others, at the clearing price: about 40,850 STX at today's par, or about
  20,830 STX if all of it clears at 51% of par.
- 20,000,000 MIA is 0.4% of the 5.01 billion supply.

### The Swap Vault: `ccd016-swap-vault-mia-v2`

The vault converts the sBTC rewards to STX and sends the STX to the book.
Nobody can choose the price the vault sells at or send the proceeds anywhere
other than the book, and every sale is checked against two independent price
feeds.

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

- STX only to the book.
- sBTC only to the Jing sBTC/STX market and smart router while selling, or back
  to `ccd002-treasury-mia-rewards-v3` by proposal. sBTC resting on the Jing
  market remains the vault's position and can only be reclaimed to the vault.
- A configurable amount of STX is kept back to pay oracle fees, if any (0 at
  activation).
- By proposal, `sweep` returns any sBTC dust and STX kept back to the rewards
  treasury when the vault is retired.

**Pricing.** Callers never set a price. Every sale is bounded by the BTC/STX
mid from a signed Pyth Lazer update, which is verified on-chain and must agree
with the DIA on-chain rate within a band (10% at activation). A caller can only
choose when to act.

**Selling.** Each funding of an empty vault opens a batch with a window of
288 Bitcoin blocks (about two days). sBTC arriving during the window joins the
batch.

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
| `jing-place`         | anyone | During the window: rests the vault's sBTC on the Jing book at mid + 1 bp. |
| `jing-reclaim`       | anyone | After the window: returns sBTC from the Jing market to the vault. |
| `router-swap`        | anyone | After the window: sells one chunk through the smart router at the floor. |
| `fuel-fair-book`     | anyone | Sends the vault's STX to the book, keeping back up to the Pyth fee budget. |
| `close-batch`        | anyone | Clears the batch clock once the vault is empty. |
| `dao-recall-sbtc`    | DAO    | Returns all sBTC held by the vault to the rewards treasury. |
| `dao-reclaim`        | DAO    | Returns sBTC from the Jing market to the vault at any time. |
| `sweep`              | DAO    | Returns the vault's sBTC and STX to the rewards treasury, to retire the vault. |
| `jing-refloor`, `jing-take`, `router-swap-split`, `router-swap-split-dia` | DAO | Manual selling tools, including an emergency mode priced from DIA only. All prices stay oracle-bound. |
| `set-*`              | DAO    | Changes window, leeway, slippage, chunk size, spread, DIA band, cooldown and Pyth fee budget, each within a hard-coded maximum. |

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
pay; it cannot be cancelled or redirected afterwards.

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

**One price per auction.** With a uniform clearing price, a seller's best
strategy is to offer their real minimum. There is no advantage in watching the
book, posting at the last block or undercutting by a small amount. Prices snap
to 1% steps of par, which keeps the auction's cost bounded at 50 pools.

**Weekly epochs and a freeze.** Clearing once a week collects the rewards of
the week into one auction. The freeze stops a seller from showing a cheap
deposit to discourage others and withdrawing it just before the clear. The
cost is that sellers are paid at most once a week and must claim, or have a
bot claim for them.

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
router sales. Funding during an open window joins the batch.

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
5. Sets the swap vault's launch parameters:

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

6. Sets the book's minimum deposit to 10,000 MIA.
7. Sets par from the formula (2,042.50 STX per 1,000,000 MIA as measured on
   2026-11-06; the value at execution applies). This opens epoch 1, which
   closes 1,008 Bitcoin blocks later.
8. Unpauses the book.

If any step fails, the whole execution is reverted and the proposal can be
executed again. After activation, every step in the flow of funds is a call
anyone can make. Someone still has to submit those calls; the price-bearing
vault calls need a fresh signed Pyth Lazer update. The reference
implementation includes a claim bot that clears the book after each close and
claims for every seller.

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
the pool book and the developer pay were developed. It holds the exact bytes to
deploy, pinned by SHA-256 in `tests/source-hashes.json`. All four deploy from
the same address, in this order (candidate hashes: they become final once
every simulation has passed on these bytes and they are pushed to the
repository):

1. `contracts/extensions/ccd015-dev-pay-mia.clar`
   (SHA-256 `bf7bd7f6cbfd43af4c0f30e89a68be8ba9910e427aacd0ae84af8d7aa401b396`)
2. `contracts/extensions/ccd015-redemption-book-mia-stx.clar`
   (SHA-256 `6ede693ce394ec5087505b8b0f45ecd705b153e7bfc87eebd6391114126f276d`)
3. `contracts/extensions/ccd016-swap-vault-mia-v2.clar`
   (SHA-256 `c300ab4a58395cb9564aaaa7c4388314154684d7c00a1b353a7dd23534074601`)
4. `contracts/proposals/ccip028-activate-mia-fair-redemption.clar`
   (SHA-256 `a6adb9a7e7fda118d2e9e558b3345a5afae524c5755109409ecd3286686e2377`)

`README-ccip028-activation.md` gives the deployment, the approver call and the
operational call sequence; `SPEC-ccd015-pool-book.md` specifies the book. All
four contracts deploy as Clarity 7 (Epoch 4.1, from Bitcoin block 979,500).

Verification in the repository:

- 86 Clarinet SDK (Clarity test framework) cases on the pinned sources,
  including activation through the real DAO, Direct Execute and rewards
  treasury, with 100% line, branch and function coverage of the book
  (`npm test`)
- Rendezvous (property-based fuzzing) runs of the book with 8 invariants,
  among them MIA and STX conservation, sellers' STX always covered, and at
  most 20,000,000 MIA to the developers; invariant and property runs of the
  vault
- Mainnet-fork (stxer) simulations against the live DAO, Direct Execute,
  tokens, Jing market and router: 23 runs, 1,754 of 1,767 checks on the
  previous bytes (to be updated after the re-run on the pinned bytes). These
  include a full activation with simulated signals from three of the real
  approver principals, followed by a vault cycle, the first weekly clear and a
  claim (67/67), a week with five sellers in five pools (95/95), and the
  execution cost of a clear across all 50 pools (237/237). The two runs that
  fail (a Zest leg and a partial router sale) assume pool states that live
  mainnet liquidity no longer has; they do not fail on the sources.
- Several aibtc audit bounties on the book and vault. Findings and verdicts
  are recorded in citycoins/protocol#92 and in the ccip028 repository; one of
  them led to a fix that keeps the pool accounting from rounding a seller's
  payment to zero.

Open before approvers signal: an independent review of the book's product/sum
accounting, and a final decision on the epoch length (1,008 blocks), the
freeze (144 blocks) and the pool step (1% of par, 50 pools down to 51%).
