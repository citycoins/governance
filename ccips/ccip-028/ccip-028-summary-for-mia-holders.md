# CCIP-028 Summary for MIA Holders

This is a plain-language summary of
[CCIP-028: MiamiCoin Fair Redemption with sBTC Rewards](./ccip-028-miamicoin-fair-redemption.md).
If this summary and the CCIP disagree, the CCIP applies.

## In short

- Redeeming MIA through the DAO does not work at the moment.
- CCIP-028 opens a new way out. You put your MIA in one of 50 price pools,
  from par down to 51% of par. Once a week the DAO buys MIA from the cheapest
  pools first, using the treasury's staking rewards, and pays everyone it
  buys from the same price.
- The DAO never pays more than par, and there is no limit on how many people
  can offer MIA. Nobody can push your offer out, but cheaper offers are bought
  first.
- Every MIA the DAO buys is burned, except the first 20 million, which pay
  the two developers. Every burn raises par for those who keep their MIA.
- There is no fixed redemption rate any more, and how much is bought depends
  on how many rewards come in.

## Why a change is needed

The CCIP-026 burn-to-exit contract pays a fixed 1,710 STX per 1,000,000 MIA.
Two things went wrong with it:

1. **It stopped working.** It pays out of the STX in the DAO's rewards
   treasury. Since CCIP-027 staked the treasury, rewards arrive there as sBTC,
   not STX, so there is nothing for it to pay.
2. **The rate became too low.** Every redemption burned MIA while the treasury
   stayed the same, so each remaining MIA is now backed by more STX than 1,710
   per million. The rate cannot be changed in that contract.

The treasury itself, about 10.24 million STX, is staked and locked until
around June 2030. Only the staking rewards, which arrive as sBTC, can be used
to pay holders before then.

CCIP-028 turns the old contract off, so the new book is the only way to
redeem.

## What par is

Par is the STX in the treasury divided by all MIA in existence (v1 and v2):

```
par = 10,241,497 STX / 5,014,205,754 MIA = 2,042.50 STX per 1,000,000 MIA
```

These are the figures from 2026-11-06. When the proposal is executed, par is
set from the figures at that moment. After that, par changes only when a later
DAO proposal refreshes it, and a refresh always uses the same formula. Nobody
can choose the number.

## How the weekly auction works

There are 50 pools. Pool 0 asks par, pool 1 asks 99% of par, and so on down
to pool 49 at 51% of par. At par of 2,042.50 STX per million, for example:

| Pool | Price          | STX per 1,000,000 MIA |
| ---- | -------------- | --------------------- |
| 0    | par            | 2,042.50              |
| 5    | 95% of par     | 1,940.38              |
| 10   | 90% of par     | 1,838.25              |
| 49   | 51% of par     | 1,041.68              |

Each week (1,008 Bitcoin blocks) has one auction:

1. The STX the book holds is spent on the cheapest pool first, then the next
   cheapest, and so on, until the STX runs out.
2. The last pool reached sets the price. **Everyone whose MIA is bought gets
   that price**, even sellers in cheaper pools. If the STX runs out in the
   middle of a pool, everyone in that pool sells the same share of their MIA.
3. You collect your STX with `claim`. Anyone can also claim for you, and a
   bot is planned that does this after every auction. The STX only ever goes
   to you.

A safe choice is the pool that matches the lowest price you would really
accept. You are never paid less than that, and if the auction ends at a higher
price, you get the higher price. It is not always the choice that sells the
most: if the STX runs out in your pool, someone one pool cheaper sells all of
their MIA and you sell only a part.

## How to sell your MIA

1. **Cancel any offer on the existing book.** Offers on the current fair book
   do not move to the new one. Cancelling returns your MIA.
2. **Convert MIA v1 to v2.** The new book accepts only MIA v2. Use
   `convert-to-v2` on the MIA v2 token contract
   (`SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.miamicoin-token-v2`).
3. **Deposit into one pool.** The rules:
   - You need at least 10,000 MIA in the pool. One deposit can be at most
     10,000,000 MIA.
   - One position per address, in one pool. You can add any amount to it later.
4. **Wait for the auction.** It runs once the week has closed. Anyone can
   start it, including you.
5. **Claim your STX.** Your bought MIA is burned (or, for the first 20 million
   MIA the book ever buys, sent to the developers).
6. **Change your mind.** You can move to another pool or withdraw your MIA at
   any time, except in the last day before the auction (see below). If you
   withdraw only a part, at least 10,000 MIA must stay.

### Example

You hold 1,000,000 MIA v2 and put it in pool 5 (95% of par, 1,940.38 STX per
million).

- The book's STX buys all of pools 49 down to 4, and runs out in pool 3 (97%
  of par). You sell all your MIA at pool 3's price and receive 1,981.23 STX.
- The STX runs out in pool 5, your own pool, after buying 40% of it. You sell
  400,000 MIA for 776.15 STX. The other 600,000 MIA stays in pool 5 for the
  next week.
- The STX runs out before it reaches pool 5. Nothing of yours is sold, and
  your MIA waits for the next week. You can stay, move to a cheaper pool, or
  withdraw.

### Things to know

- **The last day is frozen.** In the last 144 Bitcoin blocks (about a day)
  before the auction, you can still add MIA or move to a cheaper pool, but you
  cannot withdraw or move to a more expensive pool. This stops people from
  showing cheap offers to scare others away and pulling them at the last
  moment. The freeze ends with the auction, which anyone can start.
- **Late offers count.** Until the auction runs, others can still add MIA to
  cheaper pools. Those are bought first, so you may sell less than you expected,
  or nothing, that week. A small offer in a more expensive pool can also raise
  the price for everyone, up to par.
- **Sales are not guaranteed.** The book can spend only the STX that staking
  rewards bring in. The proposal does not estimate how much that will be.
- **You are paid weekly.** STX arrives only through the weekly auction, and
  must be claimed (by you or a bot).
- **Claiming late costs you nothing.** One claim covers up to 50 sales, about a
  year of weekly auctions. If you have missed more, claim again until you have
  caught up. Until then you cannot add, move or withdraw MIA.
- **Prices move with par.** Pool prices are a percentage of par. If a later
  proposal refreshes par, every pool's price moves with it. Because burns
  raise par, a refresh will normally move prices up.
- **Pause.** The DAO can pause the book by proposal. While paused there are no
  deposits, no moves and no auctions, but you can withdraw and claim. After a
  pause, the next auction is at least 288 Bitcoin blocks (about two days) away.
- **Someone has to make the calls.** Every step, from collecting rewards to
  running the auction, can be triggered by anyone, but nobody is assigned to
  do it.

## Developer pay

The first 20,000,000 MIA the book buys are not burned. They go to a small
contract that, from Bitcoin block 1,006,600 (about mid-June 2027), pays them
half to rapha.btc and half to friedger.btc, the two developers of this
proposal.

- Sellers are paid exactly the same either way.
- The DAO's rewards buy these MIA like any others: about 40,850 STX at
  today's par, or about 20,830 STX if they are all bought at 51% of par.
- 20,000,000 MIA is 0.4% of all MIA. Because they are not burned, par rises
  a little less than it would otherwise.
- Once the proposal is executed, the DAO cannot cancel or redirect the pay. Each
  developer can move their own half to a new address, but not the other's.

## Where the STX comes from

```
staking rewards (sBTC)
  -> MIA rewards treasury
  -> swap vault: sells sBTC for STX
  -> new book: weekly auction, at or below par
  -> MIA burned (the first 20 million: developer pay)
```

The swap vault sells the sBTC in batches. For the first two days of each
batch, it offers the sBTC at the market price. After that, any unsold sBTC is
sold in small amounts on decentralized exchanges, never more than 1% below the
market price. Prices are checked against two independent price feeds; only a DAO
proposal can skip that, in an emergency. No caller can choose the price or where
the STX goes: it goes to the book. Only a DAO proposal can send what is in the
vault back to the rewards treasury instead.

The STX in the treasury itself is never touched. The book pays STX only to
sellers. STX it has not spent can only go back to the rewards treasury, and
only by a DAO proposal; STX owed to sellers can never be taken back.

## Why selling below par helps those who stay

A burned MIA had a claim of par on the treasury, but the seller is paid at
most par, and that payment comes from staking rewards rather than from the
treasury. The treasury stays the same while the number of MIA shrinks, so
every remaining MIA is backed by more STX. The lower the auction price, the
more MIA each week of rewards retires.

## Who decides

CCIP-028 is not put to a token-holder vote. It takes effect when 3 of the 5
approvers of the DAO's Direct Execute contract approve it, as with CCIP-026
and CCIP-027. Questions and objections can be raised on the CCIP-028 pull
request in the CityCoins governance repository before the approvers decide.

Executing the proposal does not move any funds or make any trade. It enables
the swap vault, turns the old burn-to-exit contract off, sets the limits,
sets par and opens the book. The first auction can run one week later.

## Safety checks

The contracts were tested against a copy of the live network, including a
full run from activation through a weekly auction to a seller's claim. They
have been through several audit bounties and automated property testing. The
bounties found cases in earlier versions in which sellers were paid too little,
so the book's accounting was replaced. For the new accounting, a
computer-checked proof shows that the book can always pay every seller what it
owes them. An independent review of it is still open before the approvers
decide. The details are in the
[Reference Implementation](./ccip-028-miamicoin-fair-redemption.md#reference-implementation)
section of the CCIP.
