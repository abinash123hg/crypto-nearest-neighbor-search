# SIH26182 — Implementation Phases

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## Phase 1: Foundation (Complete ✅)

**Goal:** Working trace pipeline with demo data and basic dashboard.

| Task | Status | Notes |
|---|---|---|
| Project structure setup | ✅ | FastAPI backend + vanilla JS frontend |
| Multi-chain blockchain client | ✅ | Etherscan v2, TronGrid, Blockstream |
| BFS graph traversal engine | ✅ | Configurable hops, node cap, early-stop |
| VASP registry loader | ✅ | 113k+ addresses from accounts.csv + fallback demo |
| 4-component confidence scorer | ✅ | Graph proximity, interaction strength, recency, evidence |
| Risk engine (10 signals) | ✅ | Mixer, sanctions, ransomware, darknet, fraud, structuring, etc. |
| Wallet classifier (11 archetypes) | ✅ | Exchange, hot wallet, deposit, mixer, bridge, etc. |
| Feature extractor (18 features) | ✅ | Graph, value, temporal, exposure, structuring |
| Dashboard UI (5 panels) | ✅ | Dashboard, trace, history, alerts, VASPs |
| Transaction graph (vis-network) | ✅ | Node shapes/colors, directional edges, tooltips |
| PDF report generator | ✅ | Case summary, risk, attribution, features, disclaimer |
| Demo mode toggle | ✅ | Deterministic offline fixture |
| Test suite (12 tests) | ✅ | All passing |

**Deliverable:** Fully functional MVP that can trace wallets, score risk, and generate reports.

---

## Phase 2: Polish & Demo Readiness (Current 🔧)

**Goal:** Fix bugs, optimize performance, prepare for SIH demo.

| Task | Status | Notes |
|---|---|---|
| Fix demo mode toggle HTML | ✅ | Broken nested label fixed |
| Fix CSS variable references | ✅ | `--surface-2` alias added |
| Optimize tracer speed | ✅ | `max_nodes_to_expand` 60→20, delays reduced |
| Fix PDF report bug | ✅ | TypeError in signal weight comparison |
| Verify risk banner shows HIGH | ✅ | Demo wallet returns HIGH risk |
| Verify all API endpoints | ✅ | health, trace, risk, history, vasps, alerts, report |
| Populate demo VASP data | 🔧 | 10 addresses — expand to 33+ for demo |
| Add test wallet reference | ✅ | `data/TEST_WALLETS.md` |
| Tune risk thresholds | 🔧 | Adjust weights for demo wallets |
| Add demo mode indicator | ✅ | Yellow banner when using synthetic data |

**Deliverable:** Demo-ready system with fast, reliable traces and clear UI.

---

## Phase 3: Enhanced Features (Post-SIH)

**Goal:** Production-ready capabilities for law enforcement deployment.

| Task | Priority | Complexity | Notes |
|---|---|---|---|
| Indian VASP labels (WazirX, CoinDCX, ZebPay) | High | Medium | 200–500 verified addresses |
| SQLite/PostgreSQL backend | High | Medium | Persistent case storage, audit trail |
| Case management (FIR/complaint ID) | High | Low | Link traces to specific cases |
| Plain-English trace summary | Medium | Low | Non-technical officer explanation |
| SAHYOG JSON/CSV export | Medium | Low | One-click legal request format |
| India-specific threat intel feeds | Medium | Medium | I4C, state cyber cell flagged addresses |
| User authentication & RBAC | Medium | High | Analyst vs supervisor roles |
| API rate-limit handling | Low | Medium | Paid tier support, backoff tuning |

**Deliverable:** Production system with persistence, auth, and Indian-specific intelligence.

---

## Phase 4: Advanced Intelligence (Future)

**Goal:** ML-powered ranking and multi-chain analysis.

| Task | Priority | Complexity | Notes |
|---|---|---|---|
| ML-based VASP ranking (XGBoost/LightGBM) | Low | High | Level 4 upgrade to scoring |
| Graph embeddings (node2vec/GraphSAGE) | Low | High | Level 6 — semantic wallet similarity |
| Wallet clustering (DBSCAN) | Low | Medium | Level 5 — behavioral grouping |
| Multi-chain cross-chain flow analysis | Low | High | Level 7 — bridge tracking |
| Agentic investigation + RAG | Low | High | Level 8 — AI-assisted case review |

**Deliverable:** Advanced intelligence platform with ML-enhanced attribution.

---

## Phase Dependencies

```
Phase 1 ──► Phase 2 ──► Phase 3 ──► Phase 4
   ✅          🔧          📋          📋
```

**Critical path for SIH demo:**
1. Fix remaining Phase 2 bugs
2. Expand demo VASP dataset
3. Test with documented scam wallets
4. Prepare presentation

**Critical path for production:**
1. Phase 3: Database + Indian VASP labels
2. Phase 3: Auth + case management
3. Phase 3: SAHYOG integration
4. Phase 4: ML ranking (optional)

---

## Timeline Estimates

| Phase | Duration | Target Date |
|---|---|---|
| Phase 1: Foundation | Complete | — |
| Phase 2: Polish | 1–2 days | SIH Demo Day |
| Phase 3: Enhanced | 2–4 weeks | Post-SIH |
| Phase 4: Advanced | 4–8 weeks | Post-SIH |

---

## Risk Mitigation

| Risk | Mitigation |
|---|---|
| API rate limits during demo | Use demo mode toggle |
| VASP dataset too small | Expand to 100+ curated addresses |
| Trace takes too long | Cap nodes, reduce hops, cache results |
| Frontend browser incompatibility | Test on Chrome/Firefox/Edge |
| PDF generation fails | Fallback to JSON export |
