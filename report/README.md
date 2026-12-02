# AgentPulse: DSA 8402 consultancy capstone report

Author and consultant: Christopher Nguu Kioko. Client: Vincent Muindi, Nairobi mobile-money (Airtel Money) agent network, 30 outlets.

All analysis uses a privacy-preserving simulated scenario whose demand assumptions were co-designed with the client. No real client records are included here.

| File | What it is |
|---|---|
| `AgentPulse_DSA8402_Capstone_Submission.pdf` | Full marked submission: cover, client pack (charter, audience map, engagement log, data quality report, consultancy report, recommendations and 30-90 day plan, decision aid, owner briefing, staff guide), technical appendix, AI use log, reflection, client confirmation, sources |
| `AgentPulse_Client_Pack.pdf` | Client pack for the business, with no university branding |
| `AgentPulse_Consultation_Record.pdf` | Record of the four in-person consultation sessions (1, 8, 15 and 22 Nov 2026) |
| `overleaf/` | LaTeX source for all three PDFs |

## Compiling

Use pdfLaTeX (Overleaf's default; tested with TeX Live 2024). Compile twice for bookmarks.

```bash
cd overleaf
pdflatex main.tex && pdflatex main.tex                  # full submission
pdflatex client_pack.tex && pdflatex client_pack.tex    # client pack
pdflatex consultation.tex && pdflatex consultation.tex  # consultation record
```

On Overleaf: upload the `overleaf/` folder (or the zip) and choose the main document under Menu > Main document. `preamble.tex` holds the shared styles. `sections/` holds one file per document, and `figures/` holds the charts, drawn from the outputs of `analysis/decision_analysis.py`.

The analysis itself is reproducible from the repository root with `python analysis/decision_analysis.py --out analysis/results` (see `analysis/README.md`).
