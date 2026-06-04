# Packrift Procurement Readiness Index

Public source package for the Packrift Procurement Readiness Index.

- Canonical index: https://packrift-procurement-readiness-index.vercel.app/
- Intended source repo: https://github.com/Packrift/packrift-procurement-readiness-index
- Generated from: Packrift Merchant Center product export snapshot
- Generated at: 2026-05-31T19:33:09.780Z
- Public SKU pages: 1,200
- Product-type pages: 19
- Price-band pages: 4
- Sitemap URLs: 1,242

This package publishes public catalog-readiness signals for packaging procurement review: SKU, title, public product URL, product type, availability, GTIN coverage, public price band, shipping-weight band, and readiness score.

## Public Boundary

Included:

- Crawlable HTML pages for the index, data directory, SKU records, product-type rollups, and price-band rollups.
- Public JSON, JSONL, CSV, field dictionary, stats, sitemap, robots, checksums, OpenAPI, AI-plugin, Agent Manifest, Data Package, DCAT, DataCite, CFF, metadata, and `llms.txt` files.
- IndexNow key files already published on the public host.

Excluded:

- Vercel deployment state, deployment config, and local build scripts.
- Local verifier/probe output, IndexNow submission receipts, and status notes.
- Credentials, secrets, API tokens, customer/order/cart/payment data, supplier costs, margins, private freight quotes, carrier accounts, and private feed state.
- Local filesystem paths and source machine paths.

The static records are read-only discovery evidence. They are not live inventory promises, checkout commitments, freight quotes, or buyer-specific pricing.
