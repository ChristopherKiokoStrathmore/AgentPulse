# AgentPulse

Prepared by Christopher Nguu Kioko.

AgentPulse is a decision-support MVP for a Nairobi mobile-money agent network of 30 outlets. It includes a FastAPI service (`services/api`), a web dashboard (`apps/web`), a simulated outlet-day analysis of float-allocation policy (`analysis/decision_analysis.py`), and the final DSA 8402 consultancy report in `report/`.

Live dashboard: https://agentpulse-nairobi-mvp.vercel.app/

All data in this repository is simulated (seed 8402) at the client's request, for privacy. No real client records are in the repo. Nothing in the app represents actual Airtel customer, employee, location, balance, transaction or commission data. The app does not connect to Airtel Money APIs or move money.

## Final report

- [Full capstone submission](report/AgentPulse_DSA8402_Capstone_Submission.pdf)
- [Client pack](report/AgentPulse_Client_Pack.pdf)
- [Consultation record](report/AgentPulse_Consultation_Record.pdf)
- [Overleaf source](report/overleaf/) — compile instructions are in [report/README.md](report/README.md)

## Headline finding

The study uses 2,760 simulated outlet-days (30 outlets from 1 August to 31 October 2026). August is warmup. Each rule is scored on the same 1,830 September–October outlet-days. Eighteen sensitivity scenarios vary demand, capital and information lag.

`analysis/decision_analysis.py` labels the two rules **Current practice proxy: equal allocation** and **Proposed: trailing-demand allocation**. The equal split is a benchmark with the same daily capital, not a verified record of the client's judgement-based practice. The proposed rule shares that capital in proportion to each outlet's previous 14 days of need.

| | Current-practice proxy (equal allocation) | Proposed (trailing 14-day demand) |
| --- | ---: | ---: |
| Outlet-days with any shortage | 960/1,830 = 52.46% | 981/1,830 = 53.61% |
| Simulated unmet liquidity | KES 66.48 million | KES 36.36 million |

The proposed rule is 1.15 percentage points worse on the primary KPI (the share of outlet-days with any shortage) and lower on simulated unmet liquidity. Unmet liquidity is unserved need in the simulation, not revenue or profit. The same direction is in the consultancy report.

## Recommendation

Do not roll the proposed allocation out yet. Measure real refusals first and run a shadow test. The report's next step is to keep current allocation practice, log verified refusals at all 30 outlets from 7 December 2026, then shadow-test the rule on paper for four weeks before any decision to pilot.

## What works
* Nine clickable views: Overview, Outlets, Liquidity, Transactions, Commissions, Reconciliation, GeoIntelligence, Decision Centre, Reports.
* Thirty simulated outlet profiles with searchable tables, status filters, balances and an interactive geographic display.
* Eight illustrative candidate sites on a Nairobi OpenStreetMap tile layer.
* Six configurable expansion factor weights; candidate scores and rankings recalculate immediately using normalized weights.
* Save a weight configuration to this browser's local storage; reset to defaults. When the API is connected, the same scenario can also be saved there.
* Transaction explorer and CSV exports.
* A deterministic 36 month illustration covering November 2023 through October 2026.

## Run
Node 22+:
```bash
cd apps/web
npm install
npm run dev
```
`apps/web` uses that deterministic client-side demo dataset when `NEXT_PUBLIC_API_URL` is unset, and the FastAPI service in `services/api` when the variable is set. It does not connect to real Airtel Money APIs or execute payments or transfers.

## Scoring
`score(site) = sum(weight[i] / sum(weights) * site_feature[i])`.
All site features are hypothetical 0–100 values. The rankings do not represent real site predictions, and the illustrative coordinates do not identify actual agency premises.

## Presentation sequence
1. Overview: monitor simulated cash, electronic float, commissions and risks.
2. Liquidity: investigate critical outlet balances.
3. Outlets: compare 30 outlet profiles.
4. Transactions: filter and export a sample.
5. GeoIntelligence: alter sliders, watch the top candidate change, filter by rent and save.
6. Decision Centre: explain transparent liquidity and expansion scenarios.
7. Reports: acknowledge which data and conclusions are simulated.

## Roadmap
The FastAPI service is already in `services/api` and can persist the synthetic demo in PostgreSQL. Still ahead: PostGIS, consolidating frontend and backend fixtures, licensed geographic datasets, secure owner accounts, and validation against authorized real business data before operational use.
