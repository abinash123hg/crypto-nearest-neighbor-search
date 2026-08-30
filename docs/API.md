# SIH26182 — API Reference

**Version:** 1.0  
**Last Updated:** 2026-08-30  
**Base URL:** `http://127.0.0.1:8000`  
**Interactive Docs:** `http://127.0.0.1:8000/docs`

---

## 1. Endpoint Summary

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| GET | `/` | Serve frontend dashboard | None |
| GET | `/api/health` | Health check + config status | None |
| GET | `/api/health/detail` | Detailed health diagnostics | None |
| GET | `/api/chains` | List supported blockchains | None |
| GET | `/api/trace` | **Core** — trace wallet, get attribution + risk + graph | None |
| GET | `/api/demo/trace` | Deterministic demo trace (no API key needed) | None |
| GET | `/api/risk/{wallet}` | Risk report for previously traced wallet | None |
| GET | `/api/history` | Session case history (filterable) | None |
| GET | `/api/alerts/high-risk` | HIGH-risk wallets flagged this session | None |
| GET | `/api/vasps` | Known VASP registry (searchable) | None |
| GET | `/api/report/{wallet}` | Download PDF investigation report | None |
| POST | `/api/sahyog/submit` | SAHYOG portal routing stub | None |
| GET | `/api/v1/dashboard/summary` | Aggregated dashboard stats | None |

---

## 2. Core Endpoints

### 2.1 `GET /api/trace`

Run a full investigation on a wallet address.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `wallet` | string | Yes | — | Wallet address to trace |
| `chain` | string | No | `ethereum` | Blockchain: `ethereum`, `bsc`, `polygon`, `tron`, `bitcoin` |
| `max_hops` | integer | No | `3` | Override hop depth (1–6) |
| `demo_mode` | boolean | No | `false` | Force deterministic demo data |

**Example Request:**
```
GET /api/trace?wallet=0xd8da6bf26964af9d7eed9e03e53415d37aa96045&chain=ethereum&max_hops=3
```

**Response:** `TraceResponse`

```json
{
  "wallet": "0xd8da6bf26964af9d7eed9e03e53415d37aa96045",
  "chain": "ethereum",
  "total_transactions_scanned": 6,
  "hops_searched": 3,
  "matches": [
    {
      "address": "0x28c6c06298d514db089934071355e5743bf21d60",
      "vasp_name": "Binance Hot Wallet",
      "hops": 2,
      "confidence": 65.8,
      "path": ["0xd8da...", "0xbbbb...", "0x28c6c..."],
      "volume_eth": 0.45,
      "relationship_type": "interacts_with",
      "evidence_quality": "medium",
      "graph_proximity_score": 50.0,
      "interaction_strength_score": 72.3,
      "temporal_recency_score": 88.1
    }
  ],
  "top_match": { ... },
  "risk": {
    "risk_score": 85,
    "risk_level": "HIGH",
    "flags": ["mixer_interaction", "high_value_flow"],
    "typologies": ["Layering via Mixer", "Proximity to Sanctioned Entity"],
    "details": {"mixer_interaction": 50, "high_value_flow": 35}
  },
  "wallet_classification": {
    "type": "hot_wallet",
    "label": "Hot Wallet",
    "reason": "Regular outbound transactions, narrow counterparty set (<=5 unique)."
  },
  "wallet_features": {
    "unique_counterparties": 4,
    "tx_count": 6,
    "total_value_eth": 1.25,
    ...
  },
  "sahyog_routing": {
    "vasp_name": "Binance Hot Wallet",
    "action": "URGENT: Freeze request recommended to Binance Hot Wallet",
    "disclosure_note": "High-risk wallet with typologies: ..."
  },
  "nodes": [ ... ],
  "edges": [ ... ],
  "evidence": [ ... ],
  "timestamp": "2026-08-30T13:10:40.585913+00:00"
}
```

**Status Codes:**
- `200` — Success (may return synthetic data if demo mode active)
- `400` — Invalid wallet address or unsupported chain
- `502` — Blockchain data source error

---

### 2.2 `GET /api/demo/trace`

Return deterministic demo data. No API key required.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `wallet` | string | Yes | — | Wallet address (any valid format for chain) |
| `chain` | string | No | `ethereum` | Blockchain |

**Response:** Same `TraceResponse` structure as `/api/trace`, but with synthetic data.

---

### 2.3 `GET /api/risk/{wallet}`

Return cached risk report for a previously traced wallet.

**Path Parameters:**

| Parameter | Description |
|---|---|
| `wallet` | Wallet address (lowercased) |

**Query Parameters:**

| Parameter | Type | Required | Default |
|---|---|---|---|
| `chain` | string | No | `ethereum` |

**Response:**
```json
{
  "wallet": "0xd8da...",
  "chain": "ethereum",
  "risk": {
    "risk_score": 85,
    "risk_level": "HIGH",
    "flags": ["mixer_interaction"],
    "typologies": ["Layering via Mixer"],
    "details": {"mixer_interaction": 50}
  }
}
```

**Status Codes:**
- `200` — Found in session cache
- `404` — No trace found for this wallet/chain

---

### 2.4 `GET /api/history`

Return session case history with optional filters.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `chain` | string | No | — | Filter by chain |
| `risk_level` | string | No | — | Filter by risk level: `HIGH`, `MEDIUM`, `LOW` |
| `limit` | integer | No | `50` | Max results |

**Response:**
```json
{
  "count": 5,
  "cases": [ ... ]
}
```

---

### 2.5 `GET /api/alerts/high-risk`

Return all HIGH-risk wallets flagged during this session.

**Response:**
```json
{
  "count": 2,
  "alerts": [
    {
      "wallet": "0xd8da...",
      "chain": "ethereum",
      "risk_level": "HIGH",
      "typologies": ["Layering via Mixer"],
      "vasp_match": "Binance Hot Wallet",
      "timestamp": "2026-08-30T13:10:40.585913+00:00"
    }
  ]
}
```

---

### 2.6 `GET /api/vasps`

Return known VASP registry, optionally filtered.

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `search` | string | No | — | Filter by name/address fragment |
| `limit` | integer | No | `100` | Max results |

**Response:**
```json
{
  "count": 10,
  "vasps": [
    {"address": "0x28c6c...", "name": "Binance Hot Wallet"},
    ...
  ]
}
```

---

### 2.7 `GET /api/report/{wallet}`

Generate and download a PDF investigation report.

**Path Parameters:**

| Parameter | Description |
|---|---|
| `wallet` | Wallet address (must have been traced first) |

**Query Parameters:**

| Parameter | Type | Required | Default |
|---|---|---|---|
| `chain` | string | No | `ethereum` |

**Response:** `application/pdf` streaming response

**Headers:**
```
Content-Disposition: attachment; filename=SIH26182_report_{wallet[:10]}.pdf
```

**Status Codes:**
- `200` — PDF generated successfully
- `404` — No trace found for this wallet/chain

---

### 2.8 `POST /api/sahyog/submit`

Simulate submitting a disclosure/freeze request to SAHYOG portal.

**Query Parameters:**

| Parameter | Type | Required | Default |
|---|---|---|---|
| `wallet` | string | Yes | — |
| `chain` | string | No | `ethereum` |

**Response:**
```json
{
  "status": "submitted",
  "message": "Request successfully routed to SAHYOG Portal (demo mode).",
  "routing": {
    "vasp_name": "Binance Hot Wallet",
    "vasp_address": "0x28c6c...",
    "action": "URGENT: Freeze request recommended to Binance Hot Wallet",
    "disclosure_note": "High-risk wallet with typologies: ..."
  },
  "reference_id": "SIH-0xd8da6bf-20260830131040"
}
```

**Status Codes:**
- `200` — Submitted successfully
- `404` — Trace this wallet first via `/api/trace`

---

### 2.9 `GET /api/health`

Health check endpoint.

**Response:**
```json
{
  "status": "ok",
  "api_key_configured": true,
  "known_vasp_count": 10,
  "max_hops": 3,
  "supported_chains": ["ethereum", "bsc", "polygon", "tron", "bitcoin"]
}
```

---

### 2.10 `GET /api/chains`

List all supported blockchains with metadata.

**Response:**
```json
[
  {
    "key": "ethereum",
    "name": "Ethereum",
    "symbol": "ETH",
    "native_token": "ETH",
    "explorer_url": "https://etherscan.io",
    "color": "#627EEA"
  },
  ...
]
```

---

### 2.11 `GET /api/v1/dashboard/summary`

Aggregated statistics for dashboard header cards.

**Response:**
```json
{
  "total_cases": 5,
  "high_risk_count": 2,
  "medium_risk_count": 1,
  "low_risk_count": 2,
  "vasp_hits": 3,
  "known_vasp_count": 10,
  "supported_chains": ["ethereum", "bsc", "polygon", "tron", "bitcoin"],
  "chains_breakdown": {"ethereum": 5},
  "recent_alerts": [ ... ]
}
```

---

## 3. Data Models

### 3.1 TraceResponse

| Field | Type | Description |
|---|---|---|
| `wallet` | string | Traced wallet address (lowercased) |
| `chain` | string | Blockchain key |
| `total_transactions_scanned` | int | Total txs found across all expanded nodes |
| `hops_searched` | int | Configured max hop depth |
| `matches` | List[VaspMatch] | Ranked VASP candidates |
| `top_match` | VaspMatch \| null | Highest-confidence match |
| `risk` | RiskReport | Risk assessment |
| `wallet_classification` | WalletClassification | Wallet archetype |
| `wallet_features` | WalletFeatureVector \| null | 18-feature behavioral vector |
| `sahyog_routing` | SahyogRouting | SAHYOG recommendation |
| `nodes` | List[GraphNode] | Graph nodes for visualization |
| `edges` | List[GraphEdge] | Graph edges (capped at 300) |
| `note` | string \| null | Warning if no VASP match found |
| `timestamp` | string \| null | ISO-8601 trace timestamp |
| `evidence` | List[Dict] \| null | Transaction evidence (capped at 20) |

### 3.2 VaspMatch

| Field | Type | Description |
|---|---|---|
| `address` | string | VASP wallet address |
| `vasp_name` | string | Display name |
| `hops` | int | Graph distance from root wallet |
| `confidence` | float | 0–100 multi-dimensional score |
| `path` | List[string] | Shortest path from root to VASP |
| `volume_eth` | float | Total ETH volume along path |
| `relationship_type` | string | `interacts_with`, `controlled_by`, `laundered_through` |
| `evidence_quality` | string | `high`, `medium`, `low` |
| `graph_proximity_score` | float | 0–100 component score |
| `interaction_strength_score` | float | 0–100 component score |
| `temporal_recency_score` | float | 0–100 component score |

### 3.3 RiskReport

| Field | Type | Description |
|---|---|---|
| `risk_score` | int | 0–100 final score |
| `risk_level` | string | `HIGH`, `MEDIUM`, `LOW` |
| `flags` | List[string] | Active signal names |
| `typologies` | List[string] | Human-readable laundering patterns |
| `details` | Dict[string, int] | signal_name → sub-score |

### 3.4 WalletClassification

| Field | Type | Description |
|---|---|---|
| `type` | string | Archetype: `exchange`, `hot_wallet`, `deposit_wallet`, `mixer`, `defi_bridge`, `cross_chain_swap`, `darknet`, `sanctioned`, `ransomware`, `fraud`, `unknown_wallet` |
| `label` | string | Human-readable label |
| `reason` | string | Classification rationale |

---

## 4. Error Handling

All errors return JSON with a `detail` field:

```json
{
  "detail": "Error description"
}
```

| Status | Condition |
|---|---|
| `400` | Invalid wallet address or unsupported chain |
| `404` | Wallet not found in case history (for `/api/risk/{wallet}` and `/api/report/{wallet}`) |
| `502` | Blockchain API failure (`BlockchainClientError`) |
| `500` | Internal server error (PDF generation failure, etc.) |

---

## 5. CORS

Allowed origins (development):
- `http://localhost:8000`
- `http://127.0.0.1:8000`

Allowed methods: `GET`, `POST`, `OPTIONS`

---

## 6. Rate Limiting

No application-level rate limiting. Rate limits are enforced by upstream APIs:
- **Etherscan v2:** Free tier ~5 calls/sec
- **TronGrid:** Free tier ~10 calls/sec
- **Blockstream.info:** Public API, no key required

The client implements exponential-backoff retry with configurable delays:
- EVM (Etherscan): 0.15s between requests
- TRON (TronGrid): 0.20s between requests
- Bitcoin (Blockstream): 0.50s between requests
