# Vendor Delivery Tracker

Tracking vendor deliveries on a multi-vendor program usually lives in spreadsheets
and status meetings. This project systematizes it: who owes what, by when, whether
it was accepted — and what the program will actually cost by the end.

> Status: in active development. All data is synthetic — no employer or vendor
> information. Built as a portfolio project for technical program management.

## What it does (planned)
- **Deliverables** — vendors, due dates, status (planned / delivered / accepted /
  rejected / late), with an acceptance workflow and automatic late flagging
- **Budget** — planned vs actual spend per vendor, by month
- **Forecast** — burn rate, forecast at completion (EAC), variance, CPI/SPI
- **Dashboard** — due soon, late items, vendor health, program health at a glance
- **API-first** — FastAPI backend with auto-generated OpenAPI docs, so it can
  integrate with tools like Jira or finance systems

## Stack
Python 3.12 · FastAPI · SQLAlchemy · SQLite · Pytest · GitHub Actions CI

## Roadmap
- [x] Repo setup
- [ ] Data model + synthetic seed data (5 vendors, ~40 deliverables)
- [ ] Core API: CRUD, status transitions, filters
- [ ] Pytest suite + CI on every push
- [ ] Forecast module: EAC, variance, CPI/SPI with hand-checked tests
- [ ] Dashboard: program overview, vendor detail, late/at-risk list
- [ ] Docker Compose one-command run + screenshots

## Why I built this
Coordinating deliveries from multiple vendors taught me where programs actually
slip: unclear acceptance, late items found in meetings instead of systems, and
forecasts nobody trusts. This is how I would systematize all three.
