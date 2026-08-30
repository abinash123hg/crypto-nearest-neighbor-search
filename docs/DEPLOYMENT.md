# SIH26182 — Deployment Guide

**Version:** 1.0  
**Last Updated:** 2026-08-30

---

## 1. System Requirements

| Component | Requirement |
|---|---|
| Python | 3.10+ |
| RAM | 512 MB minimum, 2 GB recommended |
| Disk | 200 MB for dependencies + codebase |
| Network | Internet access for blockchain APIs (Etherscan, TronGrid, Blockstream) |
| OS | Windows, Linux, macOS |

---

## 2. Quick Start

### 2.1 Clone / Extract

```bash
# If from git
git clone https://github.com/subhranshuparh/SIH26182.git
cd SIH26182

# If from archive, extract and navigate to project root
```

### 2.2 Virtual Environment

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
```

### 2.3 Install Dependencies

```bash
cd backend
pip install -r requirements.txt
```

**Dependencies (`requirements.txt`):**
- `fastapi==0.115.0`
- `uvicorn[standard]==0.30.6`
- `requests==2.32.3`
- `python-dotenv==1.0.1`
- `pydantic==2.9.2`
- `reportlab==4.2.5`

### 2.4 Configuration

```bash
cp .env.example .env
```

Edit `backend/.env`:

```env
# Optional: for live blockchain data
ETHERSCAN_API_KEY="your_free_key_here"
TRONGRID_API_KEY="your_free_key_here"

# Optional: override defaults
MAX_HOPS=3
MAX_TX_PER_WALLET=200
MAX_NODES_TO_EXPAND=20
```

**Without API keys:** System runs in **demo mode** using deterministic synthetic data. No configuration required.

### 2.5 Run

```bash
# From backend/ directory
uvicorn main:app --reload --port 8000
```

**Access:**
- Dashboard: `http://127.0.0.1:8000`
- API Docs: `http://127.0.0.1:8000/docs`
- Health: `http://127.0.0.1:8000/api/health`

### 2.6 Alternative: Windows Batch Script

```bash
run.bat
```

This script:
1. Checks for `.env` (copies from `.env.example` if missing)
2. Installs dependencies
3. Starts uvicorn on port 8000

---

## 3. Deployment Modes

### 3.1 Demo Mode (No API Key)

**When:** `ETHERSCAN_API_KEY` is empty or `demo_mode=true` query param is set.

**Behavior:**
- Uses `demo_fixture.py` deterministic data
- No external API calls
- Instant response times
- Synthetic VASP match (Binance, 65.8% confidence)
- Synthetic risk (HIGH, score 85)

**Use case:** Offline demos, SIH presentations, testing without network.

### 3.2 Live Mode (With API Key)

**When:** `ETHERSCAN_API_KEY` is configured.

**Behavior:**
- Fetches real transactions from Etherscan/TronGrid/Blockstream
- Matches against loaded VASP registry
- Real risk scoring based on actual transaction data
- Response time depends on API latency and graph size

**Use case:** Real investigations, production use.

---

## 4. Configuration Reference

### 4.1 Environment Variables

| Variable | Default | Description |
|---|---|---|
| `ETHERSCAN_API_KEY` | `""` | Etherscan v2 API key (required for live ETH/BSC/Polygon traces) |
| `TRONGRID_API_KEY` | `""` | TronGrid API key (optional) |
| `MAX_HOPS` | `3` | Maximum BFS hop depth (1–6 recommended) |
| `MAX_TX_PER_WALLET` | `200` | Max transactions fetched per wallet per API call |
| `MAX_NODES_TO_EXPAND` | `20` | Max wallets to expand in BFS (performance cap) |

### 4.2 VASP Registry

**Primary source:** `backend/data/accounts.csv` (gitignored, 12 MB, 113k+ addresses)

**Fallback:** `backend/data/demo_vasps.csv` (10 curated addresses, always present)

**Custom additions:** Place `verified_vasp_addresses.csv` in `backend/data/` or load via:
```python
from known_vasps import load_from_csv
load_from_csv("path/to/custom.csv")
```

---

## 5. Production Deployment Notes

### 5.1 Current Limitations

| Limitation | Impact | Production Fix |
|---|---|---|
| In-memory case history | Data lost on restart | Add PostgreSQL/SQLite |
| No authentication | Single user only | Add JWT/RBAC |
| No HTTPS | Unencrypted traffic | Reverse proxy (nginx) + TLS |
| Single process | No scaling | Gunicorn + uvicorn workers |
| No logging | No audit trail | Add structured logging |
| CORS localhost-only | Won't work remotely | Update `allow_origins` |

### 5.2 Recommended Production Stack

```
┌─────────────────────────────────────┐
│  nginx (reverse proxy + TLS)        │
│  Port 443 HTTPS                     │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│  Gunicorn + uvicorn workers         │
│  (2–4 workers based on CPU)         │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│  FastAPI App (main.py)              │
│  + PostgreSQL for case persistence  │
│  + Redis for session cache          │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│  External APIs                      │
│  Etherscan v2, TronGrid, Blockstream│
└─────────────────────────────────────┘
```

### 5.3 Docker (Optional)

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 6. Troubleshooting

### 6.1 Server Won't Start

**Symptom:** `Address already in use` on port 8000

**Fix:**
```bash
# Windows
netstat -ano | findstr :8000
taskkill /F /PID <pid>
```

### 6.2 Demo Mode Not Activating

**Check:**
1. `ETHERSCAN_API_KEY` is empty in `.env`
2. No `demo_mode=true` query param being sent
3. Server restarted after `.env` change

### 6.3 VASP Matching Returns Zero Results

**Check:**
1. `accounts.csv` present in `backend/data/` (for 113k dataset)
2. `demo_vasps.csv` present (fallback 10 addresses)
3. Known VASP count in `/api/health` response

### 6.4 Trace Takes Too Long

**Mitigations:**
1. Reduce `MAX_HOPS` to 2
2. Reduce `MAX_NODES_TO_EXPAND` to 10
3. Use demo mode for fast deterministic results
4. Check network latency to Etherscan API

### 6.5 PDF Report Returns 404

**Cause:** Wallet not in `CASE_HISTORY` (session cache)

**Fix:**
1. Run `/api/trace` first to populate cache
2. Or use demo mode which auto-populates

---

## 7. Backup & Data

| Data | Backup Required? | Method |
|---|---|---|
| `.env` | Yes | Manual backup (contains API keys) |
| `accounts.csv` | No | Can re-download |
| Case history | No | In-memory, not persisted |
| Source code | Yes | Git |
