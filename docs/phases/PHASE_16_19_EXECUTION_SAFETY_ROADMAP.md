# Phases 16–19 — Security, Validation, Forward Testing & Live-Readiness Roadmap

**Repository:** `Ajay-NooB143/exchange_gateway`  
**Baseline branch:** `main`  
**Planning branch:** `phase16-19-safety-roadmap`  
**Baseline commit inspected:** `6e51e1ae964fe48cad47c617a8a864cca366773d`  
**Status:** Roadmap created; implementation and certification NOT started.

## Mission and non-negotiable boundaries

This roadmap is for the AJAY XAUUSD trading path that may connect TradingView/Pine signals, the AJAY execution boundary, Diehard Trader, and hosted MT5. The existing AJAY AI Trading System, deterministic execution governors, account policies, and project baselines must be preserved.

- AI/strategy components may propose a signal; they must not override deterministic authorization or risk governors.
- Fail closed: missing, malformed, stale, ambiguous, unauthenticated, or unverifiable inputs must not result in an order.
- No production broker calls, live orders, live account changes, credential rotation, or governor changes are part of this roadmap commit.
- Phase 18 is demo-account-only and requires a separately approved, explicitly allowlisted demo terminal.
- Phase 19 is a certification review, not permission to turn live trading on. Live activation requires a separate explicit operator authorization after every gate passes.
- No credentials, webhook secrets, account IDs, or private account data belong in source, fixtures, logs, or reports.

## Repository evidence inspected (read-only)

The repository already contains related modules, but their existence is not proof that the controls are complete:

- `execution_ready/webhook_bridge.mjs` and `execution_ready/test_bridge.mjs`
- `production/alert_contract.py`
- `production/risk_manager.py`
- `production/ai_risk_governor.py`
- `production/execution_precision.py` and `production/execution_quality.py`
- `production/auto_backtester.py`
- `production/monte_carlo_lab.py`
- `xauusd_sniper/strategy.pine`

### Initial findings requiring Phase 16 attention

1. In `execution_ready/webhook_bridge.mjs`, signature validation is conditional on a signature being present. Authentication must be mandatory and fail closed; unsigned requests must be rejected.
2. No durable idempotency/deduplication mechanism was observed in the inspected webhook validator. Retries/replays must not create duplicate orders, including across process restarts and concurrent requests.
3. The inspected validator has no quote timestamp/age or broker-side current-price revalidation. Stale signals must be rejected.
4. The inspected price checks are broad sanity checks, not full tick-size, tick-value, contract-size, stop-distance, freeze-level, margin, or volume-step validation.
5. The inspected `BrokerExecutor.placeOrder()` contains a simulated-success response and a placeholder broker API block. It is not a real broker execution integration and must never be represented as one.
6. The inspected test file includes tests named as valid long/short orders, but those tests exercise a simulated executor, not a real broker/demo fill.
7. `production/risk_manager.py` contains fallback minimum-lot behavior and simplified XAUUSD pip-value assumptions. Broker contract metadata and the approved risk policy must govern sizing; never force a minimum lot when calculated size is below broker minimum.
8. `production/auto_backtester.py` has simplified outcome evaluation: it does not establish stop-loss-versus-take-profit first-touch ordering and has a score-to-entry fallback. Its outputs are not certification-grade historical evidence.
9. `production/monte_carlo_lab.py` samples PnL values but does not use the supplied `trade_rrs` in its simulation. It needs a validated return/risk model, deterministic seed support, and explicit assumptions before its outputs can support risk decisions.
10. No walk-forward validation harness was confirmed in the inspected files. It must be added and tested rather than assumed present.

These are source-review findings, not runtime test results. A complete audit of all repository call paths, deployment configuration, and the MT5/Diehard boundary remains required.

---

## Phase 16 — Security & Execution Boundary

**Goal:** prevent unauthorized, duplicated, malformed, out-of-policy, or stale orders before they can reach an execution adapter.

### Work packages

- **P16.1 Authentication and authorization**
  - Require strong request authentication on every webhook request.
  - Verify signatures using constant-time comparison; reject missing, invalid, expired, or replayed authentication material.
  - Bind authorization to an explicit account/license, strategy, symbol, direction, and permitted action.
  - Keep secrets outside source and redact them from logs/errors.
- **P16.2 Replay and duplicate protection**
  - Require a unique signal/order intent ID and bounded creation/expiry timestamps.
  - Persist idempotency state durably; enforce uniqueness atomically under concurrent requests.
  - Define safe retry semantics and reconcile uncertain broker responses before retrying.
- **P16.3 Strict payload and price validation**
  - Validate schema, types, finite numeric values, allowed symbol, side, SL/TP geometry, and mandatory fields.
  - Reject NaN, infinity, zero/negative values, unknown fields where policy requires strict schemas, and impossible prices.
  - Validate quote timestamp, maximum quote age, bid/ask spread, price deviation, and market/session state immediately before authorization.
- **P16.4 Broker instrument constraints**
  - Load authoritative broker symbol metadata: digits, tick size/value, contract size, min/max volume, volume step, stop level, freeze level, margin requirements, and trading status.
  - Calculate risk using actual XAUUSD contract/tick economics; no generic Forex pip assumptions.
  - Round only according to broker rules; never round volume upward or force minimum volume if it exceeds approved risk.
- **P16.5 Deterministic risk authorization**
  - Run the existing risk governors as a mandatory final gate: account allowlist, session, spread/volatility, daily loss, equity drawdown, consecutive-loss state, exposure, position count, and kill switch.
  - Bind the authorization decision to the exact order intent and revalidate quote/account/risk state immediately before dispatch.
  - AI confidence or a Pine alert must never authorize or enlarge risk by itself.
- **P16.6 Audit trail and emergency controls**
  - Record immutable decision IDs, rejection reasons, policy version, quote age, and broker response without secrets.
  - Define kill-switch semantics and safe handling of pending orders/open positions; verify broker acknowledgement rather than reporting success optimistically.

### Required hostile-input tests

Missing/invalid signature; expired timestamp; replayed nonce; duplicate intent; concurrent duplicate requests; altered payload; unknown symbol; wrong account/strategy; wrong side; NaN/infinity; zero/negative/oversized volume; off-step volume; invalid tick price; invalid SL/TP geometry; too-close stops; stale quote; excessive spread; quote jump; insufficient margin; market closed; governor halted; daily loss/drawdown breached; stale account snapshot; broker timeout with unknown order outcome; duplicate retry after restart.

### Phase 16 exit gate

All mandatory hostile-input tests pass; duplicate/replay tests pass under concurrency and restart; every invalid or uncertain case fails closed; no live broker adapter is enabled; security review and traceable evidence are complete.

## Phase 17 — Backtesting & Stress Testing

**Goal:** establish statistically credible strategy and risk evidence without changing live execution policy.

### Work packages

- **P17.1 Historical data integrity**
  - Verify XAUUSD source, timezone, session boundaries, missing bars, duplicate bars, bid/ask availability, spread, commissions, swaps, and broker contract metadata.
  - Record dataset hashes, provenance, timeframe, coverage, and known gaps.
- **P17.2 Event-driven backtest**
  - Model entries, SL/TP, partial exits, trailing stop, break-even, spread, slippage, commissions, swap, rejected orders, and latency.
  - Resolve SL/TP same-bar ambiguity conservatively or with lower-timeframe/tick data.
  - Prevent lookahead, repainting, survivorship, and data leakage.
  - Separate in-sample, validation, and untouched out-of-sample windows.
- **P17.3 Walk-forward validation**
  - Use chronological rolling/anchored train-validation-test windows.
  - Freeze each window's parameters before its out-of-sample segment.
  - Report parameter stability and degradation; do not select settings using the final holdout.
- **P17.4 Monte Carlo and stress testing**
  - Correct the simulation model so supplied trade returns/R-multiples are used consistently.
  - Add reproducible random seeds, bootstrap assumptions, trade-order reshuffling, block/bootstrap alternatives, gap/slippage shocks, spread widening, latency, missed fills, and loss-cluster scenarios.
  - Report risk of ruin, drawdown percentiles, tail loss, losing streaks, and confidence intervals with assumptions.
- **P17.5 Governor regression**
  - Verify every approved governor limit remains unchanged and is enforced in simulated execution.
  - Compare strategy performance with and without execution costs; never optimize away risk controls.

### Phase 17 exit gate

Reproducible datasets and runs; no leakage; historical, walk-forward, Monte Carlo, and stress suites pass; results are independently reviewable; no automatic promotion or risk increase from backtest recommendations.

## Phase 18 — Demo / Forward Testing

**Goal:** validate the complete signal-to-demo-terminal path under real-time market and connectivity conditions.

### Preconditions

- Phase 16 exit gate passed.
- Phase 17 exit gate passed.
- A dedicated broker demo account and terminal are explicitly identified and allowlisted.
- Demo-only routing is enforced server-side; no fallback to live accounts.
- Operator approves the exact test window, symbol, maximum volume/risk, and stop conditions.

### Test matrix

- End-to-end alert receipt, authentication, validation, authorization, order acknowledgement, fill, SL/TP, partial close, modification, and journal reconciliation.
- XAUUSD spread regimes, slippage, requotes, partial fills, delayed fills, market closure, price gaps, and volatility spikes.
- Network loss before dispatch, during dispatch, after broker acceptance, and during response; restart and state recovery.
- Duplicate webhook delivery, duplicate order response, unknown broker outcome, delayed/reordered alerts, stale prices, and clock drift.
- Governor behavior: session gate, spread cap, volatility state, daily loss, drawdown, consecutive losses, exposure cap, kill switch, and manual stop.
- Reconcile every intent with broker order/deal/position records and local journal; unexplained divergence blocks further tests.

### Phase 18 exit gate

A predeclared minimum sample and duration are completed; all orders are demo-only; every order is reconciled; slippage/spread/latency metrics stay within approved thresholds; disconnect recovery and kill switch are proven; no unexplained duplicate or unauthorized order exists. Any critical incident resets the gate after remediation and retest.

## Phase 19 — Live Readiness Certification

**Goal:** produce an evidence-backed decision on whether the system is eligible for a separately authorized live pilot.

### Certification checklist

- Phase 16 security and execution-boundary evidence signed off.
- Phase 17 historical, walk-forward, Monte Carlo, and stress evidence signed off.
- Phase 18 demo forward-test evidence and broker reconciliation signed off.
- Actual broker XAUUSD contract specifications and account constraints verified.
- Every deterministic governor and emergency stop tested; no bypass path exists.
- Secrets management, access control, deployment hardening, monitoring, alerting, backups, recovery, and incident runbooks reviewed.
- Versioned source, dependency inventory, reproducible build, test artifacts, policy/config hashes, and rollback plan recorded.
- Independent reviewer sign-off and explicit operator approval captured.

### Certification outcomes

- **NOT READY:** any critical control/evidence missing or any unresolved severity-1/critical finding.
- **CONDITIONAL:** non-critical gaps remain; demo-only operation continues.
- **READY FOR SEPARATE LIVE-PILOT APPROVAL:** all gates pass. This is not an activation command and does not itself enable live trading.

## Cross-phase deliverables

- Threat model and trust-boundary diagram.
- Versioned execution-intent and authorization contract.
- Broker instrument-spec adapter and deterministic risk decision record.
- Hostile-input, concurrency, restart, and fault-injection test suites.
- Reproducible backtest/walk-forward/Monte Carlo reports.
- Demo forward-test and reconciliation report.
- Final certification dossier with explicit NOT READY / CONDITIONAL / READY outcome.

## Current status and next safe sequence

| Phase | Status at roadmap creation |
|---|---|
| 16 Security & Execution Boundary | Not implemented; critical gaps identified |
| 17 Backtesting & Stress Testing | Partial modules exist; methodology and validation gaps identified |
| 18 Demo / Forward Testing | Not started; requires Phase 16/17 gates and demo authorization |
| 19 Live Readiness Certification | Not started; evidence-dependent |

**Next implementation sequence:** Phase 16.1–16.3 in an isolated test-first change set, then broker constraint and governor integration. Do not begin Phase 18 until Phase 16 and 17 exit gates pass. Do not certify or enable live trading until Phase 19 is independently reviewed and separately approved.

**This document is a plan only. No production code, broker settings, account configuration, webhook, or trading state was changed.**
