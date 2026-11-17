# CCIP-028 Summary for MIA Holders

This is a plain-language summary of
[CCIP-028: MiamiCoin Fair Redemption with sBTC Rewards](./ccip-028-miamicoin-fair-redemption.md).
If this summary and the CCIP disagree, the CCIP applies.

## In short

- Redeeming MIA through the DAO does not work at the moment.
- CCIP-028 opens a new way out: you offer your MIA to the DAO at a price you
  choose, up to a ceiling called par. The DAO buys the cheapest offers
  first, using the treasury's staking rewards, and burns every MIA it buys.
- Every burn raises par for those who keep their MIA.
- There is no fixed redemption rate any more, and fills depend on how many
  rewards come in.

## Why a change is needed

The CCIP-026 burn-to-exit contract paid a fixed 1,710 STX per 1,000,000 MIA.
Two things went wrong with it:

1. **It stopped working.** It reads the treasury balance from an account that
   CCIP-027 emptied when it staked the treasury. It now sees 0 STX and refuses
   redemptions.
2. **The rate became too low.** Every redemption burned MIA while the treasury
   stayed the same, so each remaining MIA is now backed by more STX than 1,710
   per million. The rate cannot be changed in that contract.

The treasury itself, about 10.24 million STX, is staked and locked until
around June 2030. Only the staking rewards, which arrive as sBTC, can be used
to pay holders before then.

## What par is

Par is the STX in the treasury divided by all MIA in existence (v1 and v2):

```
par = 10,241,497 STX / 5,014,205,754 MIA = 2,042.50 STX per 1,000,000 MIA
```

These are the figures from 2026-11-06. When the proposal is executed, par is
set from the figures at that moment. After that, par changes only when a later
DAO proposal refreshes it, and a refresh always uses the same formula. Nobody
can choose the number.

## How to sell your MIA

1. **Cancel any offer on the existing book.** Offers on the current fair book
   do not move to the new one. Cancelling returns your MIA.
2. **Convert MIA v1 to v2.** The new book accepts only MIA v2. Use
   `convert-to-v2` on the MIA v2 token contract
   (`SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.miamicoin-token-v2`).
3. **Post one offer.** You choose how much MIA to sell and the total STX you
   want for it. The rules:
   - Between 100,000 and 10,000,000 MIA.
   - The total STX may not be more than par times the amount.
   - One offer per address, and at most 50 offers on the book.
4. **Wait for a fill.** When STX arrives in the book, anyone can trigger a
   round. The cheapest offers, measured in STX per MIA, are filled first. You
   receive exactly the STX you asked for, and your MIA is burned.
5. **Change or cancel at any time.** You can lower your price, add MIA, or
   cancel and get your MIA back, even while the book is paused.

### Example

You hold 1,000,000 MIA v2. Par is 2,042.50 STX per million, so you may ask
for up to 2,042.50 STX. You offer 1,000,000 MIA for 1,900 STX.

- If the book has enough STX when your offer's turn comes, you receive
  1,900 STX and your 1,000,000 MIA is burned.
- If only 950 STX is left when your turn comes, you receive 950 STX for
  500,000 MIA. The other 500,000 MIA stays on offer for the remaining 950 STX,
  the same price per MIA.
- If you had asked for the full 2,042.50 STX, you would be paid more per MIA
  but filled only after all cheaper offers.

### Things to know

- **Fills are not guaranteed.** The book can spend only the STX that staking
  rewards bring in. The proposal does not estimate how much that will be.
- **A full book pushes out the most expensive offer.** If 50 offers are
  resting, a new offer must be cheaper per MIA than the most expensive one,
  which is then cancelled and its MIA returned to its owner.
- **A lower par can leave your offer unfilled.** Offers are checked against
  par again when a round runs. If a refresh lowers par below your price, your
  offer is skipped until you lower it. Because burns raise par, a refresh will
  normally move it up.
- **Someone has to make the calls.** Every step, from collecting rewards to
  filling offers, can be triggered by anyone, but nobody is assigned to do it.

## Where the STX comes from

```
staking rewards (sBTC)
  -> MIA rewards treasury
  -> swap vault: sells sBTC for STX
  -> new order book: buys MIA at or below par
  -> MIA burned
```

The swap vault sells the sBTC in batches. For the first two days of each
batch, it offers the sBTC at the market price. After that, any unsold sBTC is
sold in small amounts on decentralized exchanges, never more than 1% below the
market price. Prices are checked against two independent price feeds. Nobody
can choose the price or send the proceeds anywhere other than the book.

The STX in the treasury itself is never touched. The book has no way to pay
STX to anyone except sellers whose offers are filled.

## Why selling below par helps those who stay

A burned MIA had a claim of par on the treasury, but the seller is paid only
their price, and that payment comes from staking rewards rather than from the
treasury. The treasury stays the same while the number of MIA shrinks, so
every remaining MIA is backed by more STX. The cheaper the offers, the more MIA
each round of rewards retires.

## Who decides

CCIP-028 is not put to a token-holder vote. It takes effect when 3 of the 5
approvers of the DAO's Direct Execute contract approve it, as with CCIP-026
and CCIP-027. Questions and objections can be raised on the CCIP-028 pull
request in the CityCoins governance repository before the approvers decide.

Executing the proposal does not move any funds or make any trade. It enables
the swap vault, sets its limits, sets par and opens the book.

## Safety checks

The contracts were tested against a copy of the live network, including a
full run from activation to burning MIA. They have been through several audit
bounties, and an audit bounty on the final code is open until 2026-11-19. The
details are in the [Reference Implementation](./ccip-028-miamicoin-fair-redemption.md#reference-implementation)
section of the CCIP.
