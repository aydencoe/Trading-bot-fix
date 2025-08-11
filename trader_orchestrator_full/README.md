
# Trader Orchestrator — Phase Next (Full Build)

Multi-strategy trading orchestrator with iPad-friendly UI.
Profiles: Balanced Trend (15m), Small-Cap Scalper (2m), Aggressive Momentum (5m).

Includes:
- Start/Stop + PANIC CLOSE
- Shared Data Hub (Alpaca market data)
- Order Router with split-bracket entries (partial take + runner)
- Risk: daily DD stop, cooldowns, per-symbol uniqueness, sector caps
- Strategies panel with Start/Stop per profile and Shadow mode
- Logs tail on page
- Env-driven config; safe defaults; paper-first

## Quickstart (local)
```
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\Activate
pip install -r requirements.txt
cp .env.example .env   # fill Alpaca PAPER keys
python app.py
# open http://localhost:8080
```

## Render deploy
- Build: `pip install -r requirements.txt`
- Start: `python app.py`
- Add env vars in dashboard (see .env.example).
