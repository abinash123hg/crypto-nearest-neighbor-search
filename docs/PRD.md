# SIH26182 — Product Requirements Document (PRD)

**Version:** 1.0  
**Status:** Active  
**Author:** SIH26182 Team  
**Last Updated:** 2026-08-30

---

## 1. Product Vision

A multi-dimensional blockchain intelligence system that automates the attribution of unknown cryptocurrency wallets to Virtual Asset Service Providers (VASPs), providing investigators with explainable confidence scores, risk assessments, and SAHYOG-ready routing recommendations.

---

## 2. Problem Statement

When law enforcement agencies (I4C, state cyber cells) receive a suspicious crypto wallet from a scam complaint, they currently:

- Manually trace through Etherscan/TronScan hop-by-hop (30–45 minutes per wallet)
- Cannot determine which VASP holds the KYC data for the wallet owner
- Produce inconsistent results across investigators
- Generate ad-hoc, unstructured evidence for legal requests

---

## 3. Target Users

| Role | Use Case | Priority |
|---|---|---|
| Cybercrime Investigator | Trace suspicious wallets, identify target VASP, generate report | Primary |
| I4C Analyst | Review high-risk alerts, prioritize cases | Primary |
| Supervisory Officer | Approve freeze/disclosure requests, review SAHYOG routing | Secondary |
| Developer | Extend VASP registry, add chains, tune risk signals | Secondary |

---

## 4. Core Features (MVP)

### 4.1 Multi-Chain Wallet Tracing
- **Input:** Wallet address + chain selection (Ethereum, BSC, Polygon, Tron, Bitcoin)
- **Process:** BFS graph traversal outward from root wallet
- **Config:** Max hops (1–6), max nodes to expand, max transactions per wallet
- **Output:** Transaction graph with nodes and edges

### 4.2 VASP Attribution Engine
- **Registry:** Known VASP addresses with labels (exchange, hot wallet, deposit wallet, etc.)
- **Scoring:** 4-component confidence model:
  - Graph Proximity (40%) — inverse hop distance + path count bonus
  - Interaction Strength (30%) — volume fraction toward VASP
  - Temporal Recency (20%) — exponential decay on days since last tx
  - Evidence Quality (10%) — provenance of VASP label (high/medium/low)
- **Relationship Types:** `interacts_with`, `controlled_by`, `laundered_through`
- **Output:** Ranked VASP candidates with component score breakdown

### 4.3 Risk Assessment Engine
- **10 Independent Signals:** mixer interaction, sanctions link, ransomware link, darknet link, fraud link, structuring, peel chain, cross-chain bridge, high velocity, self-is-high-risk
- **Weighted Aggregation:** Each signal scored 0–100, combined with severity weights
- **Multi-Signal Boost:** More active signals increase confidence (+5 per signal, max +20)
- **Risk Levels:** HIGH (≥60), MEDIUM (≥25), LOW (<25)
- **Typology Detection:** Layering via Mixer, Peel Chain, Structuring/Smurfing, Sanctions Evasion, Ransomware Payment, Cross-Chain Obfuscation, Darknet Activity, High-Velocity Rapid Movement

### 4.4 Wallet Classification
- **11 Archetypes:** exchange, hot_wallet, deposit_wallet, mixer, defi_bridge, cross_chain_swap, darknet, sanctioned, ransomware, fraud, unknown_wallet
- **Priority-Based:** Explicit registries first (sanctions, ransomware, etc.), then VASP lookup, then behavioral patterns

### 4.5 Investigator Dashboard
- **5 Panels:** Dashboard, New Investigation, Case History, Risk Alerts, Known VASPs
- **Real-time Stats:** Cases traced, high-risk count, VASPs loaded, chains supported
- **Visual Graph:** vis-network with node shapes/colors by wallet type, directional arrows, hover tooltips, click-to-highlight
- **Evidence Table:** Direction badges, counterparty labels, values, timestamps
- **Score Breakdown:** Per-signal contribution cards with weighted bars

### 4.6 SAHYOG Portal Integration
- **Routing Recommendation:** Action type (URGENT freeze / disclosure / inquiry)
- **Disclosure Note:** Plain-language explanation with relationship type and confidence
- **Submission Stub:** Simulated POST to `/api/sahyog/submit` with reference ID
- **Legal Disclaimer:** Reports clearly state "investigative lead only, not proof of ownership"

### 4.7 PDF Case Report
- **Contents:** Case summary, risk assessment, score breakdown, VASP attribution table, fund flow path, wallet behavioral features, SAHYOG routing, scoring methodology, legal disclaimer
- **Format:** A4, professional dark-themed layout via reportlab
- **Filename:** `SIH26182_report_{wallet[:10]}.pdf`

---

## 5. Non-Functional Requirements

| NFR | Requirement |
|---|---|
| Performance | Trace + render in <10 seconds (demo mode instant) |
| Scalability | BFS capped at 20 nodes by default; configurable up to 60 |
| Reliability | Graceful fallback to demo data when API keys missing |
| Explainability | Every score component returned and displayed |
| Security | No secrets logged; API keys from env vars only |
| Offline Support | Deterministic demo fixture for offline demos |
| Browser Support | Modern browsers (Chrome, Firefox, Edge); no IE11 |

---

## 6. Technical Constraints

- **Backend:** Python 3.10+, FastAPI, uvicorn
- **Frontend:** Vanilla HTML/CSS/JS (no build step, no CDN dependencies except Google Fonts)
- **Graph Library:** vis-network (local copy in static/)
- **PDF:** reportlab
- **Blockchain APIs:** Etherscan v2, TronGrid, Blockstream.info (all public/free tier)
- **Data Storage:** In-memory (session-scoped); no database in MVP
- **Deployment:** Single server process; static files served by FastAPI

---

## 7. Success Metrics

| Metric | Target |
|---|---|
| Trace completion time | <10 seconds |
| VASP match rate (known wallets) | >80% within 3 hops |
| Risk detection accuracy (demo) | HIGH risk flagged for mixer-linked wallets |
| Report generation | <1 second |
| UI responsiveness | Graph render <2 seconds |
| Test coverage | 12 core tests passing |

---

## 8. Post-MVP Roadmap

| Feature | Priority | Complexity |
|---|---|---|
| Indian VASP labels (WazirX, CoinDCX, ZebPay) | High | Medium |
| SQLite/PostgreSQL backend | High | Medium |
| Case management (FIR/complaint ID) | High | Low |
| SAHYOG portal JSON/CSV export | Medium | Low |
| Plain-English trace summary | Medium | Low |
| India-specific threat intel feeds | Medium | Medium |
| User authentication & RBAC | Medium | High |
| ML-based VASP ranking (XGBoost) | Low | High |
| Graph embeddings (node2vec) | Low | High |

---

## 9. Out of Scope (MVP)

- Criminality determination (system only traces flows, does not judge guilt)
- Legal ownership proof (attribution ≠ ownership without explicit evidence)
- Real-time blockchain indexing (uses on-demand API polling)
- Multi-user collaboration
- Mobile application
