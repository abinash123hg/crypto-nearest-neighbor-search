# SIH26182 — Architecture Document

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        INVESTIGATOR (User)                          │
│                     Browser-based Dashboard                         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ HTTPS
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FastAPI Backend (main.py)                      │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────────────┐  │
│  │   Routes    │  │  Middleware   │  │      Static Files         │  │
│  │  /api/trace │  │  CORS, Probe  │  │  /static/* (HTML/CSS/JS)  │  │
│  │  /api/report│  │  suppression  │  │  vis-network.min.js       │  │
│  │  /api/risk  │  └──────────────┘  └───────────────────────────┘  │
│  └─────────────┘                                                    │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐ │
│  │                    Core Engine Modules                        │ │
│  │  tracer.py  →  BFS + multi-dimensional scoring               │ │
│  │  risk_engine.py → 10-signal risk + typologies                 │ │
│  │  wallet_classifier.py → 11 archetype classifier               │ │
│  │  feature_extractor.py → 18-feature WalletFeatureVector        │ │
│  │  blockchain_client.py → Multi-chain API router                │ │
│  │  known_vasps.py → VASP registry (113k+ addresses)             │ │
│  │  high_risk_addresses.py → OFAC/CISA threat intel              │ │
│  └───────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      External Data Sources                          │
│  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────────┐   │
│  │  Etherscan v2   │  │   TronGrid      │  │  Blockstream.info │   │
│  │  (ETH, BSC,     │  │   (TRON)        │  │  (Bitcoin)        │   │
│  │   Polygon)      │  │                 │  │                   │   │
│  └─────────────────┘  └─────────────────┘  └───────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Directory Structure

```
SIH26182/
├── README.md                    # Project overview, setup, API reference
├── run.bat                      # Windows quick-start script
├── run.sh                       # Linux/macOS quick-start script
├── CONTEXT.md                   # Session handoff context for AI assistants
├── TASK_TRACKER.md              # Task progress tracking
├── PROJECT_STATUS.md            # Current build status
│
├── docs/                        # Project documentation
│   ├── PRD.md                   # Product Requirements Document
│   ├── Architecture.md          # This file — system architecture
│   ├── Rules.md                 # Development rules and constraints
│   ├── Phases.md                # Implementation phases
│   ├── Design.md                # Visual design system
│   ├── Memory.md                # Session memory (populated during coding)
│   ├── presentation_content.md  # SIH pitch deck content
│   ├── PROJECT_CONTEXT.md       # Canonical project context
│   ├── PROJECT_TRACKER.md       # Detailed project tracking
│   ├── PROTOTYPE_STATUS.md      # Prototype status
│   └── deliverables/            # Final deliverables
│
├── backend/                     # Python FastAPI backend
│   ├── main.py                  # FastAPI app, all routes, middleware
│   ├── models.py                # Pydantic schemas (VaspMatch, RiskReport, etc.)
│   ├── blockchain_client.py     # Multi-chain API client (EVM, Tron, Bitcoin)
│   ├── chains.py                # Chain metadata + address validation
│   ├── tracer.py                # BFS graph traversal + 4-component scorer
│   ├── risk_engine.py            # 10-signal risk scorer + typology detection
│   ├── wallet_classifier.py      # 11-archetype behavioral classifier
│   ├── feature_extractor.py      # 18-feature WalletFeatureVector extractor
│   ├── known_vasps.py            # VASP registry loader (113k+ addresses)
│   ├── high_risk_addresses.py    # OFAC/CISA/FBI threat intelligence
│   ├── report.py                 # PDF investigation report generator
│   ├── demo_fixture.py           # Deterministic offline demo data
│   ├── requirements.txt          # Python dependencies
│   ├── .env.example              # Environment variable template
│   ├── .env                      # Actual config (not in git)
│   ├── test_tracer.py            # 12-test offline test suite
│   ├── _test_api.py              # API integration tests
│   │
│   ├── data/                     # Data files
│   │   ├── demo_vasps.csv        # Fallback VASP dataset (10 addresses)
│   │   ├── TEST_WALLETS.md        # Test wallet reference
│   │   └── verified_vasp_addresses.csv.example  # Template for custom VASPs
│   │
│   └── static/                   # Frontend static files
│       ├── index.html            # Single-page dashboard
│       ├── favicon.ico
│       ├── css/
│       │   └── style.css         # Dark LEA theme, 690 lines
│       └── js/
│           ├── app.js            # All UI logic, 880 lines
│           └── lib/
│               └── vis-network.min.js  # Graph visualization library
│
└── venv/                         # Python virtual environment (not in git)
```

---

## 3. Request Flow

### 3.1 Trace Request (Primary Path)

```
1. Investigator enters wallet + chain in dashboard
   ↓
2. POST /api/trace?wallet=0x...&chain=ethereum&demo_mode=false
   ↓
3. validate_address() — reject malformed addresses
   ↓
4. Auto-detect mode:
   - If ETHERSCAN_API_KEY missing → auto-fallback to demo mode
   - If demo_mode=true → use demo_fixture.py
   - Else → live trace via tracer.py
   ↓
5. WalletTracer.trace():
   a. Initialize BFS queue (root_wallet, hop=0)
   b. While queue not empty and nodes_expanded < max_nodes_to_expand:
      - Dequeue (current, hops)
      - Skip if visited
      - If current is known VASP → record match, skip expansion
      - If hops >= max_hops → skip
      - Early-stop: if matches found and hops >= min_match_hops → skip
      - Fetch transactions via blockchain_client.get_transactions()
      - Extract neighbors, build edges, enqueue (neighbor, hops+1)
   c. Extract wallet features (feature_extractor.extract_features)
   d. Score VASP matches (multi-dimensional scorer)
   e. Score risk (risk_engine.score_wallet)
   f. Classify wallet (wallet_classifier.classify_wallet)
   g. Build SAHYOG routing recommendation
   h. Build graph nodes/edges for visualization
   i. Build evidence list from root transactions
   ↓
6. Append result to CASE_HISTORY
   ↓
7. If risk_level == HIGH → append to HIGH_RISK_ALERTS
   ↓
8. Return JSON response to frontend
   ↓
9. Frontend renderResults():
   - renderRiskBanner()
   - renderClassification()
   - renderSahyogRouting()
   - renderEvidence()
   - renderMatches()
   - renderGraph()
```

### 3.2 PDF Report Request

```
1. Investigator clicks "Download PDF Report"
   ↓
2. GET /api/report/{wallet}?chain=ethereum
   ↓
3. Look up wallet in CASE_HISTORY
   ↓
4. If not found → 404
   ↓
5. build_pdf_report(match):
   - Case summary table
   - Risk assessment + typologies
   - Score breakdown table
   - VASP attribution table + score breakdown + fund flow path
   - Wallet behavioral features table
   - SAHYOG routing section
   - Scoring methodology + signal weights
   - Wallet classification
   - Legal disclaimer
   ↓
6. Return PDF as StreamingResponse
```

---

## 4. Module Responsibilities

| Module | Responsibility | Dependencies |
|---|---|---|
| `main.py` | FastAPI app, routes, middleware, config | All modules |
| `models.py` | Pydantic schemas for request/response validation | pydantic |
| `blockchain_client.py` | Multi-chain API client with retry/backoff | requests, chains.py |
| `chains.py` | Chain metadata, address validation | None |
| `tracer.py` | BFS traversal, multi-dimensional scoring | blockchain_client, risk_engine, wallet_classifier, feature_extractor, chains |
| `risk_engine.py` | 10-signal risk scoring + typology detection | high_risk_addresses |
| `wallet_classifier.py` | 11-archetype behavioral classification | high_risk_addresses |
| `feature_extractor.py` | 18-feature vector extraction | high_risk_addresses |
| `known_vasps.py` | VASP registry loading (CSV) | None |
| `high_risk_addresses.py` | Threat intelligence registry (hardcoded + CSV) | None |
| `report.py` | PDF generation via reportlab | reportlab |
| `demo_fixture.py` | Deterministic synthetic trace data | None |
| `app.js` | Frontend logic, rendering, API calls | None (vanilla JS) |
| `style.css` | Dark LEA theme, responsive layout | None |
| `vis-network.min.js` | Transaction graph visualization | None (local) |

---

## 5. Data Models

### 5.1 TraceResponse (API Output)

```python
class TraceResponse(BaseModel):
    wallet: str
    chain: str
    total_transactions_scanned: int
    hops_searched: int
    matches: List[VaspMatch]
    top_match: Optional[VaspMatch]
    risk: RiskReport
    wallet_classification: WalletClassification
    wallet_features: Optional[WalletFeatureVector]
    sahyog_routing: SahyogRouting
    nodes: List[GraphNode]
    edges: List[GraphEdge]
    note: Optional[str]
    timestamp: Optional[str]
    evidence: Optional[List[Dict]]
```

### 5.2 VaspMatch (Attribution Candidate)

```python
class VaspMatch(BaseModel):
    address: str
    vasp_name: str
    hops: int
    confidence: float  # 0-100
    path: List[str]
    volume_eth: float
    relationship_type: RelationshipType  # interacts_with | controlled_by | laundered_through
    evidence_quality: EvidenceQuality     # high | medium | low
    graph_proximity_score: float
    interaction_strength_score: float
    temporal_recency_score: float
```

### 5.3 RiskReport

```python
class RiskReport(BaseModel):
    risk_score: int      # 0-100
    risk_level: RiskLevel # HIGH | MEDIUM | LOW
    flags: List[str]      # Active signal names
    typologies: List[str] # Human-readable typology strings
    details: Dict[str, int] # signal_name -> sub-score
```

### 5.4 WalletFeatureVector

18 standardized features across 5 groups:
- **Graph:** unique_counterparties, unique_senders, unique_receivers, tx_count
- **Value:** total_value_eth, avg_value_eth, max_value_eth, in_out_ratio, value_concentration
- **Temporal:** tx_per_day, burst_score, recency_days, activity_span_days
- **Exposure:** mixer_exposure, bridge_exposure, vasp_exposure
- **Structuring:** structuring_ratio, peel_chain_score

---

## 6. Scoring Algorithms

### 6.1 Confidence Score (4-Component)

```
confidence =
    0.40 × graph_proximity_score
  + 0.30 × interaction_strength_score
  + 0.20 × temporal_recency_score
  + 0.10 × evidence_quality_score

Where:
  graph_proximity_score      = max(0, 100 - hops × 25) + min(15, (paths-1) × 5)
  interaction_strength_score = (volume_to_vasp / total_volume) × 100
  temporal_recency_score     = 100 × exp(-0.02 × days_since_last_tx)
  evidence_quality_score     = 100 (high) | 65 (medium) | 35 (low)
```

### 6.2 Risk Score

```
final_score = Σ(signal_score × signal_weight) + boost

boost = min(20, (n_signals - 1) × 5)
clamped to [0, 100]

Risk Levels:
  HIGH   = score ≥ 60
  MEDIUM = score ≥ 25
  LOW    = score < 25
```

---

## 7. Security & Privacy

- **No secrets in code:** API keys loaded from `.env` only
- **No PII logging:** Wallet addresses are pseudonymous; no user accounts in MVP
- **Legal disclaimer:** All reports state "investigative lead only, not proof of ownership"
- **CORS:** Restricted to localhost origins in development
- **Probe suppression:** SilentProbeMiddleware returns 204 for automated scanner probes

---

## 8. Deployment Architecture (MVP)

```
┌─────────────────────────────────────┐
│  Single Server Process              │
│  ┌───────────────────────────────┐  │
│  │  uvicorn main:app --port 8000│  │
│  │                               │  │
│  │  ┌─────────┐  ┌───────────┐  │  │
│  │  │FastAPI  │  │StaticFiles│  │  │
│  │  │Routes   │  │(HTML/CSS) │  │  │
│  │  └─────────┘  └───────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────┐
│  External APIs (Internet Required)  │
│  Etherscan v2, TronGrid, Blockstream│
└─────────────────────────────────────┘
```

**Production path (post-MVP):**
- Reverse proxy (nginx) for HTTPS
- Gunicorn + uvicorn workers
- PostgreSQL for case persistence
- Redis for session cache
- Docker containerization
