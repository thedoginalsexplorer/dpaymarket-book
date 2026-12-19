# What are Doginals?

## Dogecoin in one minute

Dogecoin is a cryptocurrency that started in 2013 as a joke and became one of the best-known coins in the world. A new block is added to its chain about **once a minute**, and every block records who paid whom. Nobody runs it: thousands of computers keep identical copies of the chain.

## Inscriptions

In early 2023, people found a way to write **files** into Dogecoin transactions: images, text, HTML pages, sound, even small games. The idea came from Bitcoin's *Ordinals*, so these Dogecoin inscriptions are called **Doginals**.

An inscription is written into the chain once and stays there for as long as Dogecoin exists. Nobody can edit it or delete it, the market included.

Each inscription has:

* an **id**, the transaction that created it plus `i0`, for example `4d78…5a77i0`;
* a **number**, its place in line (#1 was the first Doginal ever, #180,000,000 came much later);
* a **content type**: `image/png`, `text/plain`, `text/html` and so on.

## Who owns an inscription?

Dogecoin keeps money as **coins**: separate amounts of DOGE, each sitting at an address (Chapter 2 explains this). An inscription is attached to one coin. **Whoever holds that coin owns the inscription.** Send the coin, and the inscription goes with it.

That's the most important idea in this book. Everything about buying, selling and staying safe follows from it:

* A wallet has to know which of its coins carry inscriptions, or it might spend one as ordinary money by accident.
* Selling an inscription means handing over its coin.
* Your inscriptions are only as safe as your wallet's keys.

## What you can find on DPAYMARKET

| What | In a sentence |
|---|---|
| **Doginals** | Any inscription: art, text, HTML, audio and more. |
| **Collections** | Groups of Doginals made as a set, such as a series of pixel dogs. |
| **DRC-20** | Tokens made with small text inscriptions (deploy, mint, transfer), modelled on Bitcoin's BRC-20. |
| **TAP and DMT** | Another token protocol. DMT collections draw art from Dogecoin blocks, like Moon Dogs. |
| **Dunes** | Tokens stored in the coins themselves, modelled on Bitcoin's Runes. |
| **Dogemaps** | Claims on Dogecoin block numbers, each shown as art drawn from that block. |
| **.doge names** | Names like `kabosu.doge`. The first inscription of a name owns it. |
| **@handles** | Short social handles like `@doge`. The first inscription wins. |
| **Ðalkanes** | Smart-contract tokens on Dogecoin, such as DogePay. |
| **Ðatomicals** | The Atomicals protocol on Dogecoin. Mint them here; trading opens once it's fully tested. |
| **Bones** | The Relics protocol on Dogecoin. View and send them here; trading isn't open yet. |

## Tips

* **Inscription numbers are only a place in line.** A low number can be prized, but the art or the name is usually what gives an item its value.
* **Ownership follows the coin, not a website.** If a market disappears tomorrow, your Doginals are still in your wallet.
* **Two inscriptions can look identical.** Check the collection name, and look for the ✓ verified badge, before you pay for something because of how it looks.
