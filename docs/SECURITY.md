# SIH26182 — Security Policy

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. Security Model

This is a **read-only blockchain intelligence tool**. It does not:
- Execute transactions
- Hold private keys
- Store user accounts or passwords
- Transmit data to third parties (except upstream blockchain APIs)

The system processes pseudonymous wallet addresses and returns analytical results. No personal identifiable information (PII) is collected or stored.

---

## 2. Secrets Management

### 2.1 API Keys

| Key | Purpose | Required | Storage |
|---|---|---|---|
| `ETHERSCAN_API_KEY` | Etherscan v2 API (ETH/BSC/Polygon) | Optional (live mode) | `backend/.env` (gitignored) |
| `TRONGRID_API_KEY` | TronGrid API (TRON) | Optional | `backend/.env` (gitignored) |

**Rules:**
- API keys are loaded via `os.getenv()` from `.env`
- `.env` is gitignored and must never be committed
- `.env.example` contains only placeholders (`YOUR_ETHERSCAN_API_KEY_HERE`)
- Keys are never logged, printed, or included in API responses
- The `/api/health` endpoint reports only whether a key is configured (`true`/`false`), never the key value

### 2.2 Environment Files

```
backend/.env           # Actual secrets — DO NOT COMMIT
backend/.env.example   # Template — safe to commit
```

---

## 3. Input Validation

All user-facing inputs are validated before processing:

### 3.1 Wallet Address Validation

| Chain | Pattern | Validator |
|---|---|---|
| Ethereum / BSC / Polygon | `0x` + 40 hex chars | `validate_address()` in `chains.py` |
| TRON | `T` + 33 alphanumeric chars | `validate_address()` in `chains.py` |
| Bitcoin | 25–62 alphanumeric chars | `validate_address()` in `chains.py` |

Invalid addresses return HTTP 400 with a descriptive error message.

### 3.2 Query Parameter Bounds

| Parameter | Validation | Default |
|---|---|---|
| `max_hops` | Clamped to 1–6 | `3` |
| `max_tx_per_wallet` | Positive integer | `200` |
| `limit` | Positive integer | `50` |

---

## 4. CORS Policy

CORS is restricted to localhost origins only:

```python
allow_origins=["http://localhost:8000", "http://127.0.0.1:8000"]
allow_methods=["GET", "POST", "OPTIONS"]
allow_headers=["*"]
allow_credentials=True
```

**Production change required:** Update `allow_origins` to actual deployment domain(s).

---

## 5. Probe Suppression

The `SilentProbeMiddleware` (in `main.py`) intercepts automated scanner/probe requests at the ASGI level and returns HTTP 204 No Content silently. This prevents:
- Automated security scanners from logging noisy 404s
- Browser extension probes from hitting application code
- Unnecessary error tracking for non-existent paths

Paths suppressed:
- `/api/v1/*` (except explicitly allowed paths)
- `/favicon.ico`, `/robots.txt`, `/.well-known/*`, etc.

---

## 6. Bounded Traversal

The BFS tracer enforces hard limits to prevent resource exhaustion:

| Limit | Default | Config | Purpose |
|---|---|---|---|
| `max_hops` | `3` | `.env` or query param | Max graph depth |
| `max_nodes_to_expand` | `20` | `.env` | Max wallets to fetch transactions for |
| `max_tx_per_wallet` | `200` | `.env` | Max transactions fetched per address |
| `MAX_EDGES` | `300` | Hardcoded in `tracer.py` | Max edges in response |
| Evidence cap | `20` | Hardcoded in `tracer.py` | Max evidence entries |

**Early-stop optimization:** BFS halts expansion beyond the shortest hop to any VASP match once a match is found.

---

## 7. Safe Error Handling

### 7.1 API Errors

- No stack traces returned to clients
- No internal file paths exposed
- Generic error messages for blockchain API failures
- `HTTPException` used for all client errors (400, 404)
- `BlockchainClientError` caught and converted to 502

### 7.2 PDF Generation

- `reportlab` exceptions caught in `build_pdf_report()`
- API endpoint returns 500 with descriptive message if PDF fails
- Server process does not crash on PDF errors

---

## 8. Frontend Security

| Check | Status | Implementation |
|---|---|---|
| No innerHTML with user data | PASS | Evidence badges use `innerHTML` only with escaped/sanitized strings |
| No eval() or unsafe JS | PASS | Vanilla JS only, no dynamic code execution |
| No external CDN scripts | PASS | vis-network served locally from `static/` |
| Addresses treated as data | PASS | Wallet addresses displayed as text, never executed |
| CORS enforced | PASS | Backend middleware restricts origins |

---

## 9. Data Privacy

| Data Type | Stored? | Retention | Notes |
|---|---|---|---|
| Wallet addresses | In-memory only | Session | Cleared on server restart |
| Transaction data | Not stored | Runtime only | Fetched and discarded per request |
| API keys | `.env` file | Persistent | Gitignored, never transmitted |
| User IPs | Not logged | — | No access logging in MVP |
| Case history | In-memory | Session | Cleared on server restart |

---

## 10. Known Security Limitations

1. **No authentication:** Single-user, no login system
2. **No rate limiting:** Application-level rate limiting not implemented
3. **In-memory storage:** Case data lost on restart; no audit trail
4. **No HTTPS in dev:** Development server runs on HTTP only
5. **CORS wildcard for headers:** `allow_headers=["*"]` is permissive
6. **No request signing:** API calls to Etherscan/TronGrid are unsigned

---

## 11. Reporting Security Issues

For the SIH demo context, security concerns should be reported to the project maintainers. In a production deployment, this would include:
- Responsible disclosure process
- Security contact in README
- Dependency vulnerability scanning (e.g., `pip audit`)
