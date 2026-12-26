# Steam Catalog Dataset — State of Steam 2026

Open aggregate data behind [**The State of Steam 2026**](https://crawlora.net/blog/state-of-steam-2026?utm_source=github&utm_medium=referral&utm_campaign=state-of-steam-2026),
a study of the **top 10,000 Steam games by owner estimate**. Every field is a public storefront /
third-party-estimate fact — no personal data.

Built by [Crawlora](https://crawlora.net?utm_source=github&utm_medium=referral&utm_campaign=state-of-steam-2026) by dogfooding its own APIs: the game universe is seeded from
SteamSpy's owner-ranked `all` pages and enriched with the public Steam storefront (`appdetails`). The full
dataset is queryable live at `https://api.crawlora.net/api/v1/datasets/steam-games/search` (and via the
`datasets_steam_games_*` MCP tools).

## Correction (2026-12-26): use only the files ending in `-v3`

The files published before, the ones **without a suffix** (versions 1 and 2), have three faults.
They are kept unchanged for reference; do not use or cite these columns.

1. **Free-to-play was overcounted.** A game whose price did not come back was stored as free, so paid
   games and games withdrawn from sale were counted as free-to-play: 2,050 (version 1) and 2,023
   (version 2) of the 10,000. The right count is **1,368**. Another 703 games are not free and have no
   price on Steam any more. Affected: `free_share`, the `free` price tier, and `is_free` for 13 of the
   200 games in `sample.jsonl`.
2. **Prices were not list prices.** They were the prices on the day of the pull, and many were
   discounted. Affected: every median and mean price, and the price tiers. The median list price of a
   paid game is **$14.99**, not $6.99.
3. **Some median review scores were rounded up to 1.** For a genre with an even number of games, the
   median was rounded to a whole number. Affected: `median_review_score` in `review-by-genre.csv` and
   `summary.json`, wherever it reads `1`.

**Withdrawn figures:** free-to-play peaking at about 32% of new releases and falling to about 8%, and
the median new-game price rising from $4.99 to $9.99. Both trends keep their direction; the corrected
figures are under [Headline findings](#headline-findings).

## What's inside

| File | Description |
|---|---|
| `data/summary-v3.json` | The full aggregate rollups behind the study — pricing by year, review-tier & price-tier distributions, top genres, ownership concentration (Pareto), platform-support trends by year, review sentiment by genre. |
| `data/sample-v3.jsonl` | 200 sample game records (top by owner estimate), one JSON object per line — the shape of the queryable dataset. |
| `data/pricing-by-year-v3.csv` | Titles, free-to-play share, median/mean list price of paid games by release year (2006–2026). |
| `data/platform-by-year-v3.csv` | Native Linux and Mac support share by release year. |
| `data/review-tiers-v3.csv` | Games per Steam review tier (Overwhelmingly Positive … Very Negative). |
| `data/genres-v3.csv` | Games carrying each Steam genre tag (multi-tag; shares add past 100%). |
| `data/categories-v3.csv` | Games carrying each Steam category (Family Sharing, Single-player, …). |
| `data/price-tiers-v3.csv` | Games per list-price tier (free, under $5, … over $60), plus `no_price`: not free, but Steam shows no price. |
| `data/release-years-v3.csv` | Games per release year. |
| `data/review-by-genre-v3.csv` | Titles, median review score, free share per genre. |
| `data/ownership-concentration-v3.csv` | Owner share held by the top 1/5/10/25% of games. |

The CSVs are flat cuts of the same rollups in `data/summary-v3.json` — pick JSON for programmatic use,
CSVs for a quick load into a spreadsheet or `pandas.read_csv`.

### Sample record fields

`appid`, `name`, `developer`, `publisher`, `is_free`, `price_cents`, `initial_price_cents`, `discount_pct`,
`price_tier`, `owners_min`/`owners_max`/`owners_midpoint` (SteamSpy estimate range), `owners_bucket`, `ccu`
(peak concurrent), `positive`/`negative`/`total_reviews`, `review_score`, `review_tier` (Steam's
volume-gated bands), `average_forever_min`/`median_forever_min` (playtime), `genres`, `categories`,
`metacritic`, `recommendations`, `required_age`, `release_date`/`release_year`, `coming_soon`,
`platform_windows`/`platform_mac`/`platform_linux`, `language_count`.

In `sample-v3.jsonl` an unknown price or free flag is left out, never stored as 0 or free. `price_cents` is the price on
the day of the pull, which was during a Steam sale; `initial_price_cents` is the list price. **Playtime is different:**
SteamSpy sends 0 when it has no figure, so read a playtime of 0 as unknown.

## Headline findings

- **Ownership is wildly concentrated.** The top 1% of games hold 34.4% of all estimated owners, the top 10%
  hold 66.6%, the top 25% hold 81.8% — of ≈10.06 billion estimated owner-copies.
- **Newer games list higher and free-to-play is retreating.** The median list price of a paid game is $9.99 for
  2012–2016 releases and $16.99 for 2024 releases; free-to-play's share of new releases peaked at about 22.8%
  (2019–2020) and fell to 6.6% (2024). *(2025–2026 have small samples and are caveated in the study.)*
- **Native Mac and Linux support is falling despite the Steam Deck.** Among top games, native Linux support fell
  from 44.0% (2013 releases) to 10.5% (2024) and Mac from 51.9% to 20.2%.
- **Top games skew positive.** 75.7% land in a positive review tier, only 1.9% negative.
- **Indie dominates.** 59.0% of top games carry the Indie genre.

## Methodology & caveats

- **Universe:** the top 10,000 games by SteamSpy owner estimate (of 356,002 records at capture, which
  include DLC and other non-game items). The head of Steam, not the long tail.
  5 of the 10,000 entries are demos or DLC, and 16 have no type.
- **Owner counts are SteamSpy public *estimates* (ranges), not exact sales.** We keep min/max/midpoint;
  concentration figures use midpoints. For version 3, estimates that were missing for 335 games were
  filled in, so do not read the rise from 8.88B owner-copies in version 2 as growth.
- **Prices are today's USD list prices**, before any discount. An older game may have launched at another price.
  136 games withdrawn from sale keep their last known list price.
- **`review_tier`** follows Steam's own volume-gated algorithm ("Very Positive" needs 50+ reviews,
  "Overwhelmingly" 500+), so it matches the store label rather than raw ratio.
- Recent release years (2025–2026) have small samples; the robust price/platform trends run 2012→2024.
- Snapshot date: **2026-12-26** (version 3). All 10,000 games were looked up on the Steam store that day: every list
  price that both sides had was the same.

## Versions

| Version | Snapshot | Notes |
|---|---|---|
| 3 | 2026-12-26 | **Correction**, files ending in `-v3`. Records read again from Steam. Free-to-play 1,368 of 10,000 (was 2,023), list prices instead of prices on the day, median review scores no longer rounded, new `sample-v3.jsonl`. |
| 2 | 2026-09-07 | **Free-to-play, price and some review-score figures are wrong (see the correction).** Aggregates re-pulled from the same top-10,000-by-owners universe (304,450 live records). Top 1% hold 32.8% of 8.88B estimated owner-copies (v1: 32.9% of 9.22B); free-to-play 2,023 of 10,000; 2024 median new-game price still $9.99. `data/sample.jsonl` is unchanged from v1. |
| 1 | 2026-07-11 | **Free-to-play, price and some review-score figures are wrong (see the correction).** The aggregate the [State of Steam 2026](https://crawlora.net/blog/state-of-steam-2026) article is written against. |

## License

[**CC BY 4.0**](LICENSE) — free to use with attribution. Cite as:

> Crawlora (2026). *Steam Catalog Dataset — State of Steam 2026.* https://github.com/Crawlora-org/steam-catalog-data

See [`CITATION.cff`](CITATION.cff).
