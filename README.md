# Tally shared card list

`cards.json` holds credit card terms: annual fee, statement credits and perks, how each resets, end dates, earning rates and announced changes. Every copy of Tally downloads it once a day to track each card's benefits against its fee.

- **Only card terms are stored here.** Nothing about anyone's accounts, spending or cards. Tally downloads this file and sends nothing back.
- **Kept current once a month.** A scheduled Claude Code task re-checks each card against the issuer's pages and reviews, adds cards people asked for, and opens a pull request. Changes reach every Tally after a person reviews and merges that pull request.

## Ask for a card, or report a mistake

[Open an issue](../../issues/new?labels=card-request&title=Add%20card%3A%20) titled `Add card: <full card name>` or `Fix card: <card name>`. In Tally, the "ask for it on the shared card list" link fills this in for you, with only the card's name.

## The file

```json
{ "version": 1, "updatedOn": "YYYY-MM-DD", "cards": [ ... ] }
```

Each card follows Tally's `CardProductData` shape (`src/lib/card-product-data.ts` in Tally). Money is in whole cents. `checkedOn` is the date the card was last checked, and `sources` lists the pages it was checked against. Cards are sorted by `key`. Keys are lowercase with underscores and never change once published, because each Tally remembers a card's key.

Every card must pass Tally's own checks before it is merged:

```bash
pnpm cards check ../tally-card-data/cards.json   # run in a Tally checkout
```

A Tally skips any card that fails its checks and keeps the rest.

## Using your own list

Fork this repository and set `CARD_DATA_REPO=<you>/tally-card-data` in your Tally's environment. Set `CARD_DATA_REPO=off` to turn the shared list off.
