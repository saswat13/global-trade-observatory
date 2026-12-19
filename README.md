# Global Trade Observatory

An interactive, static research dashboard about global trade, regional manufacturing, tariff exposure and supply-chain dependencies, with G20 context. Data snapshot: December 18, 2026.

## Run locally
Open `index.html` in a modern browser. All data and visualization libraries are bundled; no server, API keys, subscriptions, or backend are required. GitHub Pages can serve this repository directly from the root of the main branch.

## Explore
- Animated directional trade map
- Chord diagram of bilateral trade
- Trade network and observed communities
- Upstream dependency Sankey
- Effective tariff exposure heatmap
- Geopolitical event timeline

## Scope and limitations
The default matched trade panel compares January–October 2017–2026, using only corridors with complete observations over the same ten-month window in every year. It is not a complete world network. The broader CEPII BACI historical series ends in 2024; the tariff feed ends June 2026. The upstream view distinguishes observed trade proxies from modeled value-added measures (which have a reporting lag). Nominal trade values and descriptive associations do not establish the causal impact of tariffs or agreements. No 2026 full-year estimate is implied. See the Sources, coverage and method panel in the dashboard for definitions and coverage.

## Data attribution and redistribution
- [CEPII BACI](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37), HS92 V202601. Gaulier, G. and Zignago, S. (2010), *BACI: International Trade Database at the Product-Level*, CEPII Working Paper 2010-23.
- [UN Comtrade](https://comtrade.un.org/), public data API; see [data usage guidance](https://comtrade.un.org/).
- [U.S. Census Bureau and BEA](https://www.census.gov/foreign-trade/), FT-900 and country bilateral trade series.
- [ETRX — US Effective Tariff Rate Index](https://huggingface.co/datasets/etrxindex/etrx-us-effective-tariff-rate), June 2026, public derivative attribution; raw feed excluded.
- [USTR](https://ustr.gov/), published analyses based on OECD TiVA and ADB MRIO.
- [Natural Earth](https://www.naturalearthdata.com/), public-domain map geometry.
- D3 and d3-sankey: see `THIRD_PARTY_LICENSES.txt`.

Only aggregates embedded in the visualizations are included. Raw source feeds, API caches, research downloads, credentials, and private working materials are not published. Underlying sources retain their respective terms and attribution requirements. This is an independent research project, not an official G20 product.
