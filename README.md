# Stablecoin Flows Through OFAC-Sanctioned Wallets

When OFAC adds a crypto address to the SDN list, US persons must block it. But USDT and USDC only stop moving when the issuer (Tether or Circle) freezes the address on-chain. This project measures what happens around that gap, on Ethereum and Tron.

Open the notebook: [`stablecoin_ofac_sanctioned_wallets.ipynb`](stablecoin_ofac_sanctioned_wallets.ipynb)

## Questions

1. How much USDT/USDC moved through sanctioned wallets, before and after the OFAC listing?
2. How fast did the issuer freeze each address, and were some frozen before OFAC listed them?
3. Do Tether and Circle respond differently to the same listings?
4. Before the listing, where did the money go: exchanges, OTC desks, bridges, or other sanctioned wallets?

## Data

| Source | Used for |
|---|---|
| [OFAC SDN list (advanced XML)](https://sanctionslistservice.ofac.treas.gov/api/PublicationPreview/exports/SDN_ADVANCED.XML) | Sanctioned addresses, entity names, programs, listing dates |
| [0xB10C/ofac-sanctioned-digital-currency-addresses](https://github.com/0xB10C/ofac-sanctioned-digital-currency-addresses) | Daily snapshots of the address list. The git history gives address-level listing and delisting dates |
| Etherscan API v2 | Tether and Circle freeze and unfreeze events on Ethereum, plus second-hop transfers |
| Google BigQuery `crypto_ethereum` public dataset | Ethereum USDT/USDC transfers to and from sanctioned addresses |
| TronGrid API | Tron USDT freeze events and transfer history |
| [eth-labels](https://github.com/dawsbot/eth-labels) and Tronscan public tags | Labels for counterparties (exchanges, bridges, DeFi) |

Scope: 571 sanctioned addresses (219 on Ethereum, 352 on Tron), USDT and USDC only.

## Method

1. Build one row per sanctioned address with its listing date and a date-quality flag (`exact`, `address`, `entity`, `upper_bound`). Timing results only use addresses whose listing date is known to the day.
2. Pull every freeze and unfreeze event from the Tether and Circle contracts. Freeze state is tracked per token, so a USDT freeze does not count as a USDC freeze.
3. Pull USDT/USDC transfers for each address and tag each one: before listing, leakage window (listed but not yet frozen), frozen, or after delisting.
4. Compare freeze times with listing dates. OFAC dates are Washington dates, so on-chain times are converted to US Eastern time before taking the day.
5. For money that left before the listing, label the 150 largest recipients per chain. For the largest unlabeled recipients, follow one more hop: if at least half of a recipient's outflow went to one tagged exchange, it is counted as a likely deposit address of that exchange.

## Main findings

- **The leakage window is close to zero.** About $0.1M on Ethereum and $0.9M on Tron moved after listing but before a freeze. That is under 1% of the roughly $16.9B that moved through these wallets before listing.
- **Freezes are fast.** On Tron, 97 of 348 well-dated addresses were already frozen when OFAC listed them, and 99% were frozen by the next day. On Ethereum, 65% of 150 were frozen by the next day.
- **Tether vs Circle.** Both issuers froze all 219 Ethereum addresses. Circle froze first on 187, Tether on 10, and 22 were within an hour of each other. Most of the gap comes from Tether's old policy: for addresses listed before December 2023, Tether waited until 9 Dec 2023, when it began freezing every SDN address. Since then the two issuers usually act on the same day, a few hours apart at most, with Circle slightly ahead (median gap under an hour).
- **Before the listing, the picture differs by chain.**
  - Ethereum: about $388M left these wallets before listing, and about 79% went to exchanges (mostly Binance, OKX and KuCoin). Almost all of it moved more than 90 days before the listing.
  - Tron: about $7.8B left before listing. Only about 4% can be traced to a tagged exchange, and 45% went to other sanctioned wallets. In the last 90 days before listing, 86% went to other sanctioned wallets. Most of that is one network, Xinbi Guarantee, moving about $2.9B between its own wallets before OFAC listed them together on 9 Sep 2026.
- **Takeaway:** the risk is not the gap between listing and freezing. It is the money that moves before an address is listed.

All numbers above come from the notebook run in November 2026. Rerunning later will change them as new listings and transfers are added.

## Limitations

- Listing dates are day-level, so "same day" cannot say whether a freeze came before or after the OFAC announcement.
- Ethereum transfers are scanned from 2023-01-01, so totals for older wallets are lower bounds. 14 very busy Tron addresses hit the API page cap, so their pre-listing totals are also lower bounds.
- Only USDT and USDC, only Ethereum and Tron. The same EVM addresses on BSC or Arbitrum are not covered.
- Counterparty labels are public and community-maintained. Tronscan tags only well-known wallets, so the Tron exchange share is a floor. The deposit-address rule is a heuristic: treat its matches as leads, not confirmed attribution.
- Freezes are not only about OFAC. Issuers also freeze for law-enforcement requests and hacks, and on-chain data cannot show why an issuer acted early.
- Amounts are token units treated as USD.

The notebook's Limitations section has the full list.

## How to run

1. Open the notebook in Google Colab.
2. Add these Colab secrets (key icon in the left sidebar) and turn on notebook access:
   - `ETHERSCAN_API_KEY` (free at etherscan.io)
   - `TRONGRID_API_KEY` (optional, makes Tron pulls faster)
   - `TRONSCAN_API_KEY` (free at tronscan.org, used for Tron labels)
3. Set `PROJECT_ID` to your own Google Cloud project with BigQuery enabled.
4. Run all cells. Intermediate results are cached in `data/`, so later runs are fast. Set `REFRESH = True` only to pull everything again.

Cost note: the Ethereum transfer scan reads about 675 GB in BigQuery (from 2023 onward). The free tier is 1 TB per month.

## Disclaimer

This is a student research project. It is not legal or compliance advice, and wallet labels may be wrong.
