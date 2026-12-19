# Coins, fees and blocks

A few ideas about how Dogecoin works explain almost every message the market shows. They're worth learning once.

## Your balance is a pile of coins

A Dogecoin wallet doesn't hold one balance. It holds **coins**, separate amounts of DOGE received in separate payments. (Developers call them *UTXOs*, unspent transaction outputs.) If someone sends you 100 DOGE and later 50 DOGE, you hold two coins, not one 150 DOGE balance.

To pay, your wallet spends whole coins and sends the difference back to you as a new coin, called **change**, the same way you pay with a banknote and get coins back.

## Plain coins and coins that carry something

An inscription, a DRC-20 transfer, a Dune or a Bone sits on a specific coin. So your wallet holds two kinds:

* **Plain DOGE**: ordinary money, safe to spend.
* **Carrying coins**: coins holding something valuable. Spending one as money would give that thing away.

DPAYMARKET checks every coin against The Doginals Explorer's index and **only ever spends plain DOGE** for payments and fees. A carrying coin moves only when you send or sell exactly that item.

> **Why are inscriptions on tiny coins?** It keeps them cheap and easy to move. An inscription normally sits alone on a coin of **0.001 DOGE**. If yours sits inside a bigger coin (for example 5 DOGE), the market asks you to send it to yourself first: it moves onto a small coin of its own and the rest comes back to you as plain DOGE.

## Blocks, confirmations and the index

A transaction is **unconfirmed** until a miner puts it in a block, about one minute on Dogecoin. After that the explorer's **index** reads the block and updates who owns what.

At the bottom of every page you'll see:

* **Block**: the newest block on the chain.
* **Index**: how far the index has read.

When the two numbers match, the market is up to date. Something you just bought or minted shows up once its block is indexed, usually within a minute or two.

> **The 25-transaction limit.** Dogecoin lets one wallet chain at most 25 unconfirmed transactions in a row. After many quick trades the market may ask you to wait for the next block. Nothing is lost: wait a minute and try again.

## Two kinds of fee

| Fee | Who gets it | Who pays |
|---|---|---|
| **Network fee** | Dogecoin miners | Whoever sends the transaction (the buyer, in a purchase) |
| **Market fee** | DPAYMARKET | The seller, taken out of the sale price |

The network fee is usually a small fraction of a DOGE. [Fees and the DPAY perk](../part-5-reference/fees-and-dpay.md) lists every market fee.

## Tips

* **Keep some plain DOGE.** Buying, listing and minting all need a little plain DOGE for network fees, even when the item itself is paid for already.
* **Don't panic if something hasn't shown up yet.** Compare Block and Index at the bottom of the page. If Index is behind, it's catching up.
* **Fewer, bigger trades beat many tiny ones in a hurry.** You'll hit the 25-transaction limit less often.
