# SIH26182 — Testing Guide

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. Test Strategy

The project uses a **two-tier testing approach**:

1. **Offline unit tests** — No network calls, deterministic results using `FakeClient`
2. **API integration tests** — Live HTTP calls against running server

All tests are designed to run without an API key (demo mode compatible).

---

## 2. Test Files

| File | Purpose | Type |
|---|---|---|
| `backend/test_tracer.py` | 12 offline unit tests | Unit / Integration |
| `backend/_test_api.py` | API endpoint smoke tests | Integration |

---

## 3. Running Tests

### 3.1 Offline Tests (No Server Required)

```bash
cd backend
python test_tracer.py
```

**Expected output:** All 12 tests pass.

### 3.2 API Integration Tests (Server Required)

```bash
# Terminal 1: Start server
cd backend
uvicorn main:app --reload --port 8000

# Terminal 2: Run API tests
python _test_api.py
```

---

## 4. Test Suite Details

### 4.1 `test_tracer.py` — 12 Offline Tests

| # | Test Name | What It Verifies |
|---|---|---|
| 1 | `test_vasp_attribution` | 2-hop VASP match, confidence score, component scores present, relationship type |
| 2 | `test_risk_scoring` | Risk level HIGH/MEDIUM for mixer-linked wallet, mixer flag present |
| 3 | `test_wallet_classification` | Classification type and label returned |
| 4 | `test_wallet_features` | Feature vector keys present, tx count, total ETH, mixer exposure |
| 5 | `test_sahyog_routing` | Routing action, disclosure note, VASP name correct |
| 6 | `test_chain_validation` | Valid ETH/TRON addresses pass, invalid ones fail, 5 chains supported |
| 7 | `test_app_loads` | FastAPI app loads, all required routes registered |
| 8 | `test_empty_wallet` | Zero-tx wallet returns LOW risk, no matches, unknown_wallet |
| 9 | `test_invalid_addresses` | Various malformed addresses rejected |
| 10 | `test_api_failure_handling` | Tracer continues after `BlockchainClientError` |
| 11 | `test_evidence_section` | Evidence list present with correct fields (tx_hash, direction, counterparty, value, timestamp) |
| 12 | `test_demo_trace_endpoint` | Demo fixture returns deterministic results with Binance match |

**Test Infrastructure:**
- `FakeClient` — Simulates blockchain API with in-memory graph data
- `KNOWN_VASPS` — 1-entry test dict (`0x1111...aaaaaa: TestExchange`)
- No network calls, runs in <1 second

### 4.2 `_test_api.py` — API Smoke Tests

| Endpoint | Test |
|---|---|
| `GET /api/health` | Returns 200 with `api_key_configured`, `known_vasp_count`, `supported_chains` |
| `GET /api/chains` | Returns 5 chains with metadata |
| `GET /api/trace` | Returns 200 with full trace result (demo or live) |
| `GET /api/risk/{wallet}` | Returns 200 with risk report after trace |
| `GET /api/history` | Returns case history array |
| `GET /api/vasps` | Returns VASP list |
| `GET /api/report/{wallet}` | Returns PDF (Content-Type: application/pdf, valid PDF header) |
| `GET /api/alerts/high-risk` | Returns alerts array |

---

## 5. Manual Testing Checklist

### 5.1 Demo Mode (No API Key)

1. Ensure `ETHERSCAN_API_KEY` is NOT set in `.env`
2. Start server: `uvicorn main:app --reload --port 8000`
3. Open `http://127.0.0.1:8000`
4. Confirm "DEMO MODE" indicator appears in sidebar
5. Enter wallet: `0xd8da6bf26964af9d7eed9e03e53415d37aa96045`
6. Select chain: `Ethereum`
7. Click **Start Investigation**
8. Verify:
   - Risk banner shows `HIGH RISK` (red)
   - Score shows `85`
   - Typologies: "Layering via Mixer", "Proximity to Sanctioned Entity"
   - VASP match: Binance Hot Wallet at ~65% confidence
   - Graph renders with 3 nodes, 3 edges
   - Evidence table shows 3 transactions
   - SAHYOG routing says "URGENT: Freeze request"
   - PDF report downloads successfully

### 5.2 Live Mode (With API Key)

1. Set `ETHERSCAN_API_KEY` in `backend/.env`
2. Restart server
3. Confirm sidebar shows "LIVE" mode
4. Enter a real wallet with known activity
5. Verify trace completes with real transaction data
6. Verify VASP matching works against loaded registry

---

## 6. Test Data

### 6.1 Demo Wallets

| Address | Expected Risk | Expected Match |
|---|---|---|
| `0xd8da6bf26964af9d7eed9e03e53415d37aa96045` | HIGH (85) | Binance Hot Wallet (~65%) |

### 6.2 Known VASP Addresses (demo_vasps.csv)

| Address | Name |
|---|---|
| `0x28c6c06298d514db089934071355e5743bf21d60` | Binance Hot Wallet |
| `0x503828976d22510aad0201ac7ec88293211d23da` | Coinbase |
| `0x2910543af39aba0cd09dbb2d50200b3e800a63d2` | Kraken Exchange |
| `0x7a250d5630b4cf539739df2c5dacb4c659f2488d` | Uniswap V2 Router |
| `0x7d2768de32b0b80b7a3454c06bdac94a69ddc7a9` | Aave V3 Pool |
| `0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2` | WETH |
| `0xdac17f958d2ee523a2206206994597c13d831ec7` | USDT |
| `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48` | USDC |
| `0x6b175474e89094c44da98b954eedeac495271d0f` | DAI |
| `0x514910771af9ca656af840dff83e8264ecf986ca` | ChainLink |

### 6.3 High-Risk Addresses (high_risk_addresses.py)

| Address | Category | Description |
|---|---|---|
| `0x722122df12d4e14e13ac3b6895a86e84145b6967` | mixer | Tornado Cash Proxy |
| `0x098b716b8aaf21512996dc57eb0615e2383e2f96` | sanctions | Lazarus Group / DPRK |
| `0xb2934c73eb6165b7e5b8e01ffb3c4a61d1eb5e5d` | ransomware | Ronin Bridge Hacker |
| `0x59abf3837fa962d6853b4cc0a19513aa031fd32b` | fraud | FTX Exchange Hacker |

---

## 7. Known Test Gaps

| Gap | Impact | Mitigation |
|---|---|---|
| No live API tests in CI | Live mode not verified automatically | Manual testing with API key |
| No frontend E2E tests | UI regressions undetected | Manual browser testing |
| No PDF content validation | Report correctness not verified | Manual PDF inspection |
| No performance benchmarks | Trace speed regressions undetected | Manual timing |
| No concurrent request tests | Race conditions undetected | Not applicable for MVP |

---

## 8. Continuous Verification

After any code change, verify:

```bash
# 1. Unit tests pass
cd backend && python test_tracer.py

# 2. Server starts clean
uvicorn main:app --reload --port 8000

# 3. Health endpoint responds
curl http://127.0.0.1:8000/api/health

# 4. Demo trace works
curl "http://127.0.0.1:8000/api/demo/trace?wallet=0xd8da6bf26964af9d7eed9e03e53415d37aa96045&chain=ethereum"

# 5. PDF generates
curl "http://127.0.0.1:8000/api/report/0xd8da6bf26964af9d7eed9e03e53415d37aa96045?chain=ethereum" --output test.pdf
```
