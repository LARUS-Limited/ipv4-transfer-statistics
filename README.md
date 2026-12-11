# IPv4 transfer statistics

Every IPv4 transfer the five Regional Internet Registries publish, counted once and aggregated by month since October 2009: volume, addresses moved, per-registry totals, cross-region flows, block sizes and transfer types.

At the 2 December 2026 update the dataset covers 100,259 transfers and 1,508,460,384 IPv4 addresses, from October 2009 to December 2026 (the newest month is partial).

| File | What it holds |
|---|---|
| `ipv4-transfer-statistics.csv` | One row per month: `month`, `transfers`, `ipv4_addresses`. |
| `ipv4-transfer-statistics-by-size.csv` | Block sizes: `window`, `registry`, `size_band`, `transfers`, `ipv4_addresses`. One set of rows per year and for the latest twelve months (all registries together), and all-time totals per registry. Size bands: /24 and smaller, /23–/22, /21–/20, /19–/17, /16 and larger. |
| `ipv4-transfer-statistics-by-type.csv` | Transfer types: `window`, `registry`, `transfer_type`, `transfers`, `ipv4_addresses`. One set of rows per year and for the latest twelve months (all registries together), and all-time totals per registry. Types: market transfer, merger or acquisition, not distinguished by the registry. |
| `ipv4-transfer-statistics.json` | The full dataset: monthly and yearly totals, every registry's months, cross-registry flows by year, size bands, transfer types, coverage dates and the source files. |
| `ipv4-transfer-statistics-by-size-and-type.json` | The size and type splits on their own. |

The files are the ones LARUS publishes at <https://larus.net/data/ipv4-transfer-statistics.csv> and <https://larus.net/data/ipv4-transfer-statistics.json> with the page [IPv4 Transfer Statistics by Month, Year and Registry](https://larus.net/ipv4-transfer-statistics/), where the same figures are drawn as charts that are free to republish. They are refreshed every month.

## Read it

```sh
# the last three years: transfers and addresses moved
curl -s https://larus.net/data/ipv4-transfer-statistics.json | jq '.yearly[-3:]'

# addresses that moved from one registry's region to another, by year
curl -s https://larus.net/data/ipv4-transfer-statistics.json | jq '.flows[] | select(.year == 2026)'
```

```python
import pandas as pd
monthly = pd.read_csv("https://raw.githubusercontent.com/LARUS-Limited/ipv4-transfer-statistics/main/ipv4-transfer-statistics.csv")
print(monthly.tail(12))
```

## Sources

Each figure is aggregated from the transfer log the registry itself publishes. The JSON file lists every log with the dates of its first and last record.

| Registry | Published transfer log | Records from |
|---|---|---|
| ARIN | <https://ftp.arin.net/pub/stats/arin/transfers/transfers_latest.json> | 2009-10-12 |
| RIPE NCC | <https://ftp.ripe.net/pub/stats/ripencc/transfers/transfers_latest.json> | 2012-10-17 |
| APNIC | <https://ftp.apnic.net/stats/apnic/transfers/transfers_latest.json> | 2010-11-19 |
| LACNIC | <https://ftp.lacnic.net/pub/stats/lacnic/transfers/transfers_latest.json> | 2016-09-14 |
| AFRINIC | <https://ftp.afrinic.net/pub/stats/afrinic/transfers/transfers_latest.json> | 2018-02-12 |

ARIN, RIPE NCC and AFRINIC publish both resource transfers and mergers or acquisitions in their logs. APNIC and LACNIC publish a single type for every row, so their transfers are shown as the log records them.

## Use and citation

The compiled tables and this description are published under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](LICENSE)). Use them in research, articles, tools and models; name LARUS as the source and link to <https://larus.net/ipv4-transfer-statistics/>.

Cite as: LARUS Limited, *IPv4 transfer statistics*, <https://github.com/LARUS-Limited/ipv4-transfer-statistics> (the month you read it). `CITATION.cff` carries the same reference for citation tools.

Related data: [IPv4 remaining statistics](https://github.com/LARUS-Limited/ipv4-remaining-statistics) · [LARUS IPv4 lease price index](https://github.com/LARUS-Limited/ipv4-lease-price-index)

## LARUS

IPv4 Leasing with Guaranteed Renewal. Your business runs on its IPs. Lease them from the first-party operator whose court-recognized rights foundation, direct operations and Continuity Critical keep them renewing with you. Lease IPv4 You’ll Never Lose.

For ISPs, hosting platforms, data centres and network operators. From your first /24 to Unlimited IPv4, your plan grows with your services.

- [Lease IPv4 addresses from LARUS](https://larus.net/ip-leasing-continuity-assurance/)
- [Global IPv4 pricing and market statistics](https://larus.net/global-ipv4-pricing-market-statistics/)
- [IPv4 leasing: your questions answered](https://larus.net/blog/ipv4-leasing-questions-answered/)
- Tools: [transfer checker](https://larus.net/ipv4-transfer-checker/) · [lease-or-buy calculator](https://larus.net/ipv4-lease-or-buy-calculator/) · [IP address lookup](https://larus.net/ip-lookup/) · [what is my IP](https://larus.net/what-is-my-ip/) · [subnet calculator](https://larus.net/ipv4-subnet-calculator/) · [remaining IPv4 statistics](https://larus.net/ipv4-remaining-statistics/)
