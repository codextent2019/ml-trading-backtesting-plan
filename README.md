# ML Trading Strategy Backtesting — Architecture & Delivery Blueprint

> **Current Stage:** Phase 1 — Parallel Architecture Evaluation  
> **Next Stage:** Unified Final Blueprint (will replace the root landing page upon completion)

---

## Project Objective
Design a reproducible, leakage-free machine-learning trading backtest in Python (VS Code) that maximizes research rigor within a **£750 budget cap** by building on proven open-source quant infrastructure rather than writing an execution engine from scratch.

---

## Repository Layout

```text
ml-trading-backtesting-plan/
├── README.md                          # Project overview & comparative roadmap
├── index.html                         # [Upcoming] Unified Final Plan (default view)
└── research/
    ├── research-plan-1/index.html     # Parallel Proposal A: Lean QSTrader + scikit-learn route
    └── research-plan-2/index.html     # Parallel Proposal B: Dual-engine PyBroker + vectorbt + AFML route