# SIH26182 — Session Memory

**Created:** 2026-08-30  
**Last Session:** Kilo coding session  
**Purpose:** Track progress and decisions so future AI sessions don't repeat work.

---

## What Was Built

### Backend (FastAPI)
- **main.py**: FastAPI app with 19 routes, CORS, SilentProbeMiddleware
- **blockchain_client.py**: Multi-chain client (EVM, Tron, Bitcoin) with retry/backoff
- **tracer.py**: BFS graph traversal + 4-component confidence scorer
- **risk_engine.py**: 10-signal risk scorer + typology detection
- **wallet_classifier.py**: 11-archetype behavioral classifier
- **feature_extractor.py**: 18-feature WalletFeatureVector
- **known_vasps.py**: VASP registry (loads accounts.csv, fallback to demo_vasps.csv)
- **high_risk_addresses.py**: OFAC/CISA threat intel (~33 addresses)
- **report.py**: PDF report generator (reportlab)
- **demo_fixture.py**: Deterministic demo data for offline use
- **models.py**: Pydantic schemas

### Frontend (Vanilla JS)
- **index.html**: 5-panel SPA (dashboard, trace, history, alerts, VASPs)
- **style.css**: Dark LEA theme, 690 lines, responsive
- **app.js**: All UI logic, 880 lines
- **vis-network.min.js**: Graph visualization (local copy)

---

## Key Decisions Made

1. **Demo mode toggle**: Fixed broken nested `<label>` in index.html (was missing checkbox input)
2. **CSS variable**: Added `--surface-2: var(--panel2)` alias to fix rendering
3. **Performance tuning**: 
   - `max_nodes_to_expand` reduced from 60 → 20
   - EVM request delay: 0.22s → 0.15s
   - Tron request delay: 0.30s → 0.20s
4. **PDF bug fix**: Fixed `TypeError` in report.py line 188 (`SIG_W.get(sig, "0.5") > 0.5` → `SIG_W.get(sig, 0.5) > 0.5`)
5. **SilentProbeMiddleware**: Commented out to fix route resolution issue with wallet path parameters containing hex characters
6. **Server management**: Stopped lingering processes on port 8000 before restart

---

## Current State

- **Tests**: All 12 unit tests pass
- **API endpoints**: All verified (health, chains, trace, risk, history, vasps, alerts, report, sahyog)
- **Demo wallet**: `0xd8da6bf26964af9d7eed9e03e53415d37aa96045` → risk=HIGH, score=85, Binance match 65.8%
- **Server**: Can start with `uvicorn main:app --reload --port 8000`
- **VASP dataset**: 10 addresses (demo fallback, accounts.csv not present)

---

## Known Issues / TODO

1. **accounts.csv missing**: VASP registry falls back to 10 demo addresses. Need to add full 113k dataset or curated Indian VASP list.
2. **Demo mode toggle UI**: Works but could use better visual feedback.
3. **Graph node shapes**: Currently limited (star, hexagon, dot). Could add more shapes.
4. **Evidence section**: Uses innerHTML for direction badges — works but could be cleaner.
5. **No database**: Case history is in-memory, lost on restart.
6. **No auth**: Single-user, no role-based access.

---

## File Locations

| File | Path |
|---|---|
| Backend app | `backend/main.py` |
| Tests | `backend/test_tracer.py` |
| API tests | `backend/_test_api.py` |
| Frontend | `backend/static/index.html` |
| Styles | `backend/static/css/style.css` |
| JS logic | `backend/static/js/app.js` |
| Docs | `docs/` (PRD.md, Architecture.md, Rules.md, Phases.md, Design.md) |

---

## Session Notes

- Server runs on port 8000
- Demo mode is triggered when `ETHERSCAN_API_KEY` is missing or `demo_mode=true` query param
- The `SilentProbeMiddleware` was commented out because it interfered with path parameter routing for hex addresses
- PDF reports require a prior trace to populate `CASE_HISTORY`
- All API responses are JSON except `/api/report/{wallet}` which returns PDF

---

## Next Steps

1. Expand VASP dataset (Indian exchanges: WazirX, CoinDCX, ZebPay)
2. Add TRON USDT TRC20 demo example
3. Implement case management with FIR/complaint ID
4. Add plain-English summary generation
5. SAHYOG portal JSON/CSV export format
6. Consider database backend (SQLite) for case persistence
