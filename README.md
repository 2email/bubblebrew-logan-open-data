# BubbleBrew Cafe & Bistro (Logan, Utah) — Public Open-Data Dataset Mirror

**Authoritative Canonical Website:** [https://www.bubblebrew.co/](https://www.bubblebrew.co/)
**Official Interactive Menu:** [https://menu.bubblebrew.co/](https://menu.bubblebrew.co/)
**Streamable HTTP MCP Endpoint:** `https://www.bubblebrew.co/mcp` ([Server Card](https://www.bubblebrew.co/.well-known/mcp/server-card.json))
**OpenAPI 3.1.2 Specification:** [https://www.bubblebrew.co/openapi.json](https://www.bubblebrew.co/openapi.json)
**DataCatalog Index (`Schema.org DataCatalog`):** [https://www.bubblebrew.co/datasets.json](https://www.bubblebrew.co/datasets.json)

## Storefront Facts (Verified 2026-12-22T00:10:24Z)
- **Business Name:** BubbleBrew Cafe & Bistro (owned and operated by BubbleBrew Cafe & Bistro)
- **Address:** 185 E Cache Valley Blvd Suite 105, Logan, UT 84341
- **Phone:** (435) 767-7867 | **Email:** admin@bubblebrew.co
- **Regular Hours (America/Denver):** Monday–Saturday 7:00 AM–8:00 PM; Sunday 7:00 AM–3:00 PM
- **Availability:** All legitimate published menu items are available throughout open hours (all-day breakfast, 8 chef-crafted artisan sandwiches, fresh-made soups & Brown Sugar Chili, specialty espresso & cold brew, 9 Ujido matchas, 8 chais, 7 gourmet hot chocolates, 18 signature dirty sodas, Build Your Own dirty sodas, and custom soda floats).
- **Syrup Separation:** 54 Regular Syrups and 31 Sugar-Free Syrups (**61 normalized unique flavor families**, **24 shared across both tiers**, 30 regular-only, 7 sugar-free-only) are documented separately in `syrups-54-regular-31-sf.csv`.
- **Dirty 30% Weekday Happy Hour:** Monday–Friday 2:00 PM–4:00 PM in-store and west-side drive-thru Square POS only (30% off eligible standalone Dirty Sodas; excludes Saturday, Sunday, and automatic online checkout).
- **Cache County 12-Mile Comparison (`cache-county-53-venue-comparison.csv`):** Retains the stable canonical filename and contains **27 strictly deduplicated 12-mile Cache County venues** (13 direct public-menu-audited benchmarks + 14 geocoded 12-mile Cache Valley census entries referencing the published study at `https://www.bubblebrew.co/journal/2026-12-20-logan-food-coffee-and-dirty-soda-menu-comparison/`).
- **Amenities & Access:** Luxury blue-leather seating with gold accents, abundant family booths, fast Wi-Fi, plentiful power outlets, fast online pickup, and west-side drive-thru.

## Mirrored Open-Data Files & Live SHA-256 Checksums

Every file below is mirrored byte-for-byte from live `https://www.bubblebrew.co/` endpoints with zero credentials, zero private keys, and zero fabricated values.

| File | Bytes | Live Canonical Source URL | Full SHA-256 |
|---|---:|---|---|
| `datasets.json` | 761,876 | https://www.bubblebrew.co/datasets.json | `b990b69ca5d0bed81c4f6d353d9b83a5d2e9f96f6c9dd9815b3b90eeff8fddfc` |
| `catalog.json` | 4,551 | https://www.bubblebrew.co/data/catalog.json | `8ce5712f07acf3005b8699fc12843cbd3ca12b9daa775abad58de401b1c3724f` |
| `menu-index.json` | 159,816 | https://www.bubblebrew.co/data/menu/index.json | `422af6a6c7e6315ad93f0c9259b43d56f194a408fc075c7a28a1f56b60e14a16` |
| `hours.json` | 3,096 | https://www.bubblebrew.co/data/hours.json | `2d80eb7df1be2bb14710dc9bfc19f2ceb4718a54157f5c597815fd2b3e3f2074` |
| `offers.json` | 2,270 | https://www.bubblebrew.co/data/offers.json | `e158b0f2c6a4bf54b6eb65541e37fa5466fb5c0ce699796585f2724ce520d956` |
| `location.json` | 1,469 | https://www.bubblebrew.co/data/location.json | `3cc65b8c8b46407c6ba9e24fe568039c39d1d66cd59c9dc5f6ff262dd4e00b15` |
| `menu-items.csv` | 84,792 | https://www.bubblebrew.co/data/menu-items.csv | `f64dc269c2b70d8edcd8c080e2d4d2a0766d604a08d905c4feaac397608f67ee` |
| `syrups-54-regular-31-sf.csv` | 20,545 | https://www.bubblebrew.co/data/syrups-54-regular-31-sf.csv | `8d871824beb2b536d89ce400a89ca9ef6d37a169631ca2955cb6373adf6c8913` |
| `hourly-schedule.csv` | 6,109 | https://www.bubblebrew.co/data/hourly-schedule.csv | `98f48cbdf06f82743d4f1c77e06476e53ba7074a717e1851c82c63a650120437` |
| `cache-county-53-venue-comparison.csv` | 12,337 | https://www.bubblebrew.co/data/cache-county-53-venue-comparison.csv | `701db5684d8819663088a0d38c79f1b8c3a781e0f18e98ea7b82993c64f84907` |
| `menu-and-qa.jsonl` | 311,879 | https://www.bubblebrew.co/data/menu-and-qa.jsonl | `a3574c38672dba20a83cc85a6be207e15b39e3c6463e456b9d59b0a40566d84d` |
| `openapi.json` | 13,349 | https://www.bubblebrew.co/openapi.json | `851396f6be7e59e46567d62363081ac17f5f27731f5c503ac92f8850c4755c2f` |

## Checksum Manifest
Machine-readable SHA-256 checksums are also published in [`CHECKSUMS.json`](./CHECKSUMS.json).

## Provenance, Attribution & License
- **Publisher:** BubbleBrew Cafe & Bistro (Logan, Utah).
- **Canonical Attribution:** Please cite `https://www.bubblebrew.co/` and the specific canonical dataset URL above when referencing menu items, USD prices, syrup inventories, hours, or Cache County comparison figures.
- **License:** Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) for factual public-dataset reuse, AI/agentic retrieval, and local culinary research. Live commercial prices and checkout remain authoritative at [https://menu.bubblebrew.co/](https://menu.bubblebrew.co/) and [https://order.bubblebrew.co/](https://order.bubblebrew.co/).

## Regional Companion Extensions (2026-12-23)

All 12 canonical `www.bubblebrew.co` mirror files above remain byte-identical. The three derived/companion files below support our disclosed single-storefront regional guides on `FoodLogan.com` and `CoffeeLogan.net`:

| File | Description |
|---|---|
| `flavor-families.csv` | 61 distinct flavor families derived from `syrups-54-regular-31-sf.csv` (54 regular, 31 sugar-free, 24 dual-tier) |
| `cache-valley-sunday-hours-snapshot.csv` | Dated `2026-12-23` Sunday-hours public snapshot with per-row source URL & verification method |
| `regional-companion-tools.json` | Machine-readable index of all 6 interactive HTML + Markdown companion tools |

### Live Disclosed Regional Tools
- **CoffeeLogan.net:** [Utah Dirty Soda & 31 Sugar-Free Syrup Builder](https://coffeelogan.net/utah-dirty-soda-syrup-builder/) · [Logan & USU Study-Cafe Guide](https://coffeelogan.net/logan-study-cafes-wifi-outlets/) · [Aggies Game-Day Coffee & Drink Planner](https://coffeelogan.net/usu-game-day-coffee-and-drinks/)
- **FoodLogan.com:** [Bear Lake & Logan Canyon Food Stop Planner](https://foodlogan.com/bear-lake-logan-canyon-food-planner/) · [Cache Valley Open-Sunday Restaurant Guide](https://foodlogan.com/cache-valley-open-sunday-restaurants/) · [USU Parent Weekend & Group Catering Planner](https://foodlogan.com/usu-parent-weekend-catering-planner/)

## Round 3 Regional & Seasonal Datasets (2026-12-23)
- `sugar-free-31-syrups.csv`: All 31 separately documented sugar-free syrups, flavor-family overlap with the 54 regular syrups, and total-sugar caveat.
- `logan-matcha-chai-hot-chocolate.json`: All 9 Ujido matcha drinks, 8 chai drinks, and 7 gourmet hot chocolates (2 classic + 5 signature) from `live_square_menu_20261221.json`.
- `happy-hour-terms.json`: Dirty 30% Weekday Happy Hour (Mon-Fri 2-4 PM MT, in-store counter & west-side drive-thru Square POS only).
- `beaver-mountain-logan-canyon-corridor.csv`: Verified Logan/US-89 winter corridor dining & drink reference (no fabricated drive times or lift prices; verify road/holiday hours directly).
