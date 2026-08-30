# SIH26182 — Development Rules

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. AI Assistant Rules

These rules apply to any AI tool (Kilo, Claude, etc.) assisting with this codebase.

### 1.1 Do Not Modify Without Context
- Always read the relevant file(s) before editing
- Understand the module's responsibilities before changing logic
- Check for existing patterns, naming conventions, and imports

### 1.2 Do Not Break Existing Functionality
- All 12 tests in `test_tracer.py` must pass after every change
- All API endpoints must remain functional
- Demo mode must continue to work without API keys

### 1.3 Do Not Add Unnecessary Dependencies
- Use existing libraries (FastAPI, reportlab, requests, vis-network)
- Do not add new packages without explicit user request
- Avoid pandas, numpy, or other heavy dependencies

### 1.4 Do Not Expose Secrets
- Never log API keys, tokens, or credentials
- Always load secrets from `.env` via `os.getenv()`
- Never commit `.env` to version control

### 1.5 Do Not Make Legal Claims
- The system provides "investigative leads" only
- Never assert ownership of wallets by VASPs without explicit evidence
- Default attribution is `interacts_with`, not `controlled_by`

### 1.6 Keep the Frontend Simple
- Vanilla HTML/CSS/JS only — no React, Vue, or build tools
- No CDN dependencies (except Google Fonts)
- All assets served locally from `static/`

### 1.7 Follow Existing Code Style
- 4-space indentation
- Type hints on function signatures
- Docstrings on all public functions/classes
- No comments unless explicitly requested

---

## 2. Development Boundaries

### 2.1 What to Build
- Core trace pipeline (BFS → VASP matching → scoring)
- Risk engine signals
- Wallet classifier archetypes
- Dashboard UI panels
- PDF report generation
- API endpoints defined in `main.py`

### 2.2 What NOT to Build (MVP)
- User authentication / login system
- Database persistence (SQLite/PostgreSQL)
- Real SAHYOG portal integration (stub only)
- Mobile app
- ML-based ranking (XGBoost/LightGBM)
- Graph embeddings (node2vec)

### 2.3 What Requires User Approval
- Adding new Python dependencies
- Changing the scoring formula weights
- Modifying the VASP registry format
- Adding new blockchain chains
- Changing the frontend framework

---

## 3. Error Handling Rules

### 3.1 Blockchain API Failures
- Catch `BlockchainClientError` in tracer
- Skip failed wallets, continue BFS with remaining nodes
- Log warning, do not crash
- Return partial results if available

### 3.2 Missing Data
- Gracefully handle empty transaction lists
- Return zeroed feature vectors for wallets with no txs
- Return "Unknown Wallet" classification when no pattern matches

### 3.3 Frontend Errors
- Wrap API calls in try/catch with user-friendly messages
- Show loading spinners during async operations
- Display empty states ("No cases traced this session")

### 3.4 PDF Generation
- Catch reportlab exceptions
- Return 500 with descriptive error if PDF fails
- Never crash the API endpoint

---

## 4. Performance Rules

### 4.1 Tracing Speed
- Default `max_nodes_to_expand` = 20 (capped at 60)
- Default `max_tx_per_wallet` = 200
- EVM API delay = 0.15s between requests
- Tron API delay = 0.20s between requests
- Bitcoin API delay = 0.50s between requests

### 4.2 Graph Rendering
- Cap nodes at 150, edges at 200 for vis-network
- Priority: root + VASPs + high-risk first
- Disable physics after stabilization

### 4.3 API Response Size
- Cap evidence list at 20 entries
- Cap edges in response at 300
- Cap matches displayed at 8 in frontend

---

## 5. Testing Rules

### 5.1 Test Requirements
- All changes must pass `python test_tracer.py`
- All API routes must pass `python _test_api.py`
- Test with demo mode (`demo_mode=true`) to avoid API key dependency

### 5.2 Test Structure
- 12 offline tests using FakeClient
- No network calls in unit tests
- Deterministic results for reproducibility

### 5.3 Demo Data
- Demo wallet: `0xd8da6bf26964af9d7eed9e03e53415d37aa96045`
- Expected: risk=HIGH, score=85, Binance match at 65.8% confidence
- All demo data is synthetic (prefixed with `0xdemo_`)

---

## 6. File Organization Rules

### 6.1 Backend
- One module per concern (tracer, risk, classifier, etc.)
- No circular imports
- Lazy imports only when necessary (e.g., `high_risk_addresses` in `tracer.py`)

### 6.2 Frontend
- `index.html` — structure only, minimal inline styles
- `style.css` — all visual styling
- `app.js` — all logic, no inline scripts in HTML
- No external JS libraries except vis-network (local copy)

### 6.3 Data
- `demo_vasps.csv` — fallback VASP dataset
- `verified_vasp_addresses.csv.example` — template for user additions
- No large binary files in git

---

## 7. Git Rules

### 7.1 What to Commit
- Python source files
- Frontend source files
- Documentation
- Configuration templates (`.env.example`)

### 7.2 What NOT to Commit
- `.env` (contains API keys)
- `__pycache__/`, `*.pyc`
- `venv/`
- Large data files (`accounts.csv`)
- IDE configuration files

### 7.3 Commit Messages
- Format: `type: description`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Example: `fix: demo fixture risk=HIGH for mixer wallet`

---

## 8. Communication Rules

### 8.1 For AI Assistants
- Be concise — no unnecessary explanations
- Show file paths and line numbers when referencing code
- State what changed and why in 1–2 sentences
- Never ask permission for trivial fixes (typos, formatting)
- Always suggest `/review` after non-trivial changes

### 8.2 For Human Users
- Report errors with exact file paths and line numbers
- Show test output when debugging
- Provide curl commands for API verification
- Keep status updates brief and factual
