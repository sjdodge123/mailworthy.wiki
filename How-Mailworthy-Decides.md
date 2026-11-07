# How Mailworthy Decides

For every item in your bags, Mailworthy asks one question: **is it worth clearly more on the auction house (or disenchanted) than at a vendor, after every fee?** If yes, it's mailed. If not, it stays for the vendor.

All the stacks of one item count together, so you never get "mail 20 Linen Cloth, keep 3".

## The money math, in plain words

1. **Vendor value:** what a vendor would pay for the whole lot.
2. **Auction value:** Auctionator's price, minus everything it costs to sell there:
   - the **AH cut** (5%),
   - **half the deposit**, because the game gives the deposit back when the item sells and raw materials do sell (the deposit grows with the listing length you chose, 24h by default, and is never under 1 silver per listing on Forever),
   - **postage**: 30 copper for each stack attached.
3. **Disenchant value** (green, blue and purple gear, if you have a disenchant addon): what its enchanting materials sell for, minus postage.
4. The best of auction and disenchant, minus the vendor value, is the **gain**.
5. The item is mailed when the gain is at least the **minimum gain** you set: **1 silver and 25% more than the vendor price**, both, by default.

**Example:** 20 Linen Cloth, vendor 10c each, auction 15c each.
- Vendor: 2s.
- Auction: 3s, minus the 5% cut, minus half of a 1s 20c deposit, minus 30c postage, leaves 1s 95c.
- Gain: less than nothing, so it **stays** (sell it to a vendor).
- At 40c each the auction leaves 6s 70c: a gain of 4s 70c, over 1s and over 25% of 2s, so it's **mailed**.

## Prices you can trust

- **A three-day median.** Mailworthy uses the middle of Auctionator's last three scanned days, so one undercutter or one empty scan can't flip a decision.
- **Old prices don't count.** Prices older than 7 days are ignored, and items that only have an old price stay. From 3 days the window starts nudging you to rescan.
- **Gluts.** When the auction house is flooded (at least ten times what you have listed, and the price down 25% or more on last week), the item is valued at the floor of the market and the deposit counts in full.
- **Inexact prices.** When Auctionator could only match a similar name, 10% is taken off to be safe.

## The realm's age matters

Mailworthy knows when Forever launched (November 4, 2026) and plays the realm's economy accordingly:

| Realm age | What changes |
|---|---|
| **Days 0-13** (launch) | Almost nothing has a price yet. Unpriced **white trade goods** (cloth, ore, herbs, leather) are mailed anyway, because they always sell on a fresh realm. |
| **Before day 35** (first raids, December 9) | **Enchanting materials, herbs past the starter ones, elementals and Mithril and up** are tagged **Bank**: hold them on the alt, raiders pay more for them soon. |
| **Until day 60** | A flooded item whose price used to be much higher is also banked until the market recovers. |
| **After day 35** | The minimum gain slowly rises with the realm's gold supply (vendor prices never change, gold does), up to twice your setting. |

## No Auctionator?

Without a price source there's nothing to compare. So Mailworthy keeps it simple: it mails every unlocked, tradeable **white** item and keeps grey junk ("sell it at a vendor") and anything green or better ("needs Auctionator prices").

With Auctionator but no price for one particular item, that item stays. Missing data never means "mail it" (the only exception is launch-week white trade goods, above).

## Before any of this

Some items never even get this far. They always stay: see [[What Stays in Your Bags]] and [[Profession Materials]].
