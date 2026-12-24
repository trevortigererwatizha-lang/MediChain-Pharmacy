# MediChain Pharmacy - e-commerce for a pharmacy, with blockchain traceability, AI/ML and analytics

Django + PostgreSQL (SQLite fallback). Runs in VS Code on Windows, macOS and Linux.

> **Honest status:** 22 automated tests pass on SQLite and PostgreSQL 16, the demo data loads, and the main pages were
> checked in a browser. Not verified: Windows specifically, and any real payment, courier or regulatory integration.
> This is a demo shop: **payments are simulated and the app handles no card or mobile-money details.** Before real use a
> pharmacy needs its own legal/regulatory review (licensing, prescription rules, data protection) - see "Limits".

## Run it in VS Code
1. Install Python 3.10+ and PostgreSQL (or `docker compose up -d db`). Open this folder in VS Code.
2. Terminal: `python -m venv .venv`, activate it (`.venv\Scripts\activate` on Windows), then `pip install -r requirements.txt`.
3. `python scripts/setup_local.py --seed` - creates `.env` (with fresh secret key), the database, migrations, demo data.
   Open `.env` first if your PostgreSQL password is not `postgres`. Leave `POSTGRES_DB=` blank to use SQLite instead.
4. Press **F5** (Django: run server) or `python manage.py runserver`, then open http://127.0.0.1:8000.

Demo logins (password `Demo@12345`): **pharmacist** (staff console, analytics) and **customer**.
Tests: `pytest`. Verify the ledger any time: `python manage.py verify_ledger`.

## What is in it
| Area | What it does |
|---|---|
| Shop | Catalog with search/filters, general-sale / pharmacy-only / prescription-only products, basket, checkout, order tracking, reviews (after delivery) |
| Safety | Rx items need an uploaded prescription (PDF/JPG/PNG, checked by file signature, max 5 MB) approved by a pharmacist; pharmacy-only items limited to 2; max 10 per line; stock expiring within 30 days is never sold; basket warns about duplicate ingredients and a few known interactions |
| Stock | Batches/lots with expiry, sold first-expiry-first-out inside a database transaction (no overselling), cancellations return stock |
| Blockchain | Append-only SHA-256 hash chain with Merkle roots (`ledger/chain.py`). Records batch received, recall, order placed, prescription decision, dispensed lots, delivered, cancelled. Customers get a receipt with a Merkle proof; anyone can look up a lot number. Recalls list exactly which orders got units from the lot |
| AI assistant | `/assistant/` - transparent rule-based guide for common minor symptoms: self-care, OTC ingredients mapped to shop products, when to see a doctor. Emergency/self-harm phrases always get an emergency message. No doses, no diagnosis, nothing saved |
| Machine learning | Item-to-item collaborative filtering ("customers also bought", personalised picks - never prescription items); weekday-adjusted exponential-smoothing demand forecast with reorder quantities and expiry-risk; robust (median/MAD) outlier screening plus prescription-reuse detection that flags orders for a pharmacist |
| Big-data analytics | Staff dashboard: revenue and order trends vs previous period, 7-day average, top products, categories, weekdays, ABC/Pareto, repeat rate, prescription share and review time. Aggregation is done in SQL (GROUP BY) |
| Staff console | Prescription queue, order fulfilment (pack → out → delivered), batch receiving, recalls, AI flags |

## How the blockchain part works (and what it is not)
It is a **permissioned ledger kept by the pharmacy**, not a public cryptocurrency network. Each block holds the hash of the
previous block and a Merkle root of its entries, so editing history changes hashes and `verify_ledger` reports it
(`tests/test_shop.py` proves this by editing a row). This gives tamper-**evidence**, not tamper-prevention: someone with
database admin rights can still rewrite everything unless block hashes are also published elsewhere (e.g. posted to a
public chain or a third party periodically). Privacy: names, addresses, order numbers and prescription contents are never
written to it; orders appear only under a salted HMAC reference. The Django admin cannot edit ledger tables.

## Limits (be aware)
- **Not medical software.** The assistant and the interaction checker are small curated rule sets that miss many cases. "No warning" never means "safe".
- Real deployments need: a real payment provider, a licensed pharmacist workflow, courier integration, controlled-drug rules, data-protection compliance, encrypted storage for prescription files (they are stored unencrypted in `media/`, access-checked), a production web server and HTTPS.
- "Big data": designed so analytics are SQL aggregations and tables are indexed; the demo has ~400 orders. It has not been load-tested at scale.
- ML needs history: with little data, recommendations fall back to popular products and forecasts to simple averages.
- Prices are integer cents in one currency (`SHOP_CURRENCY*` in `.env`).

## Layout
`catalog` products/batches · `orders` cart, checkout, prescriptions, fulfilment · `ledger` chain + views · `intelligence` assistant, recommend, forecast, anomaly, interactions · `analytics` dashboard · `staffconsole` pharmacist tools · `accounts` users · `scripts/setup_local.py`.
