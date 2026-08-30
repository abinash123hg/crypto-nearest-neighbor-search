# SIH26182 — Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Documentation suite: `Architecture.md`, `Rules.md`, `Phases.md`, `Design.md`, `API.md`, `SECURITY.md`, `TESTING.md`, `DEPLOYMENT.md`
- `docs/Memory.md` for session handoff tracking
- `docs/deliverables/SRS.md`, `DATASETS.md`, `TEST_WALLETS.md`, `PRD.md`, `README_PROJECT.md`

### Changed
- README.md: Added frontmatter and project structure section

---

## [2.0.0] — 2026-08-30

### Added
- **Multi-chain tracing:** Ethereum, BSC, Polygon, Tron, Bitcoin support
- **BFS graph traversal:** Configurable hop depth (1–6), node expansion cap (20), early-stop optimization
- **4-component confidence scoring:** Graph proximity (40%), interaction strength (30%), temporal recency (20%), evidence quality (10%)
- **Risk engine:** 10-signal weighted scoring with 9 laundering typology detections
- **Wallet classifier:** 11-category behavioral archetype classification
- **Feature extractor:** 18-feature WalletFeatureVector (graph, value, temporal, exposure, structuring)
- **VASP registry:** 33 curated addresses (demo_vasps.csv) + 113k+ address support (accounts.csv)
- **High-risk registry:** ~33 addresses (mixers, sanctions, ransomware, darknet, bridges)
- **PDF report generation:** reportlab-based A4 reports with score breakdown, attribution table, legal disclaimer
- **Investigator dashboard:** 5-panel SPA (Dashboard, Investigation, History, Alerts, VASPs)
- **Transaction graph:** vis-network visualization with node shapes/colors, directional edges, hover tooltips, click-to-highlight
- **SAHYOG routing:** Automated freeze/disclosure recommendation with urgency levels
- **Demo mode:** Deterministic offline fixture for no-API-key demonstration
- **Evidence section:** Transaction evidence table with direction badges and counterparty labels
- **Score breakdown:** Per-signal contribution cards with weighted bars
- **Test suite:** 12 offline tests using FakeClient
- **API smoke tests:** `_test_api.py` for endpoint verification
- **SilentProbeMiddleware:** ASGI-level probe suppression for automated scanners
- **Exponential-backoff retry:** Blockchain API client with configurable timeouts

### Security
- CORS restricted to localhost origins
- Input validation on all user-facing endpoints (chain-specific address format checks)
- Bounded traversal (`max_hops`, `max_nodes`) preventing runaway queries
- No API keys in responses or logs
- `.env` gitignored, `.env.example` contains only placeholders

### Documentation
- `CONTEXT.md` — Session handoff context for AI assistants
- `PROJECT_CONTEXT.md` — Canonical project context, architecture, data sources
- `PROTOTYPE_STATUS.md` — Verification status and known limitations
- `PROJECT_TRACKER.md` — Detailed task tracking with evidence
- `TASK_TRACKER.md` — Session-level task history
- `presentation_content.md` — SIH pitch deck content
- `docs/deliverables/` — SRS, PRD, DATASETS, TEST_WALLETS, README_PROJECT

---

## [1.0.0] — 2026-08-28

### Added
- Initial commit: SIH-26182 Wallet-to-VASP Attribution System
- FastAPI backend with 11 core endpoints
- Multi-chain blockchain client (Etherscan v2, TronGrid, Blockstream)
- BFS graph traversal engine
- VASP registry loader with CSV support
- 4-component confidence scorer
- 10-signal risk engine
- 11-category wallet classifier
- 18-feature behavioral feature extractor
- PDF report generator
- Demo mode toggle
- Frontend dashboard (HTML/CSS/JS)
- vis-network graph integration
- 12-test offline test suite

---

## Versioning

| Version | Date | Description |
|---|---|---|
| 2.0.0 | 2026-08-30 | Production-ready prototype with full documentation |
| 1.0.0 | 2026-08-28 | Initial SIH submission |
