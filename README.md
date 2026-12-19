# AlphaForge: public snapshot

**Live page: https://rajvardhan19.github.io/alphaforge/**

AlphaForge is an autonomous research office. Twelve AI roles share one open-weight Llama model and propose, challenge and audit trading ideas on S&P 500 stocks. Fixed statistical gates, not the model, decide what is eligible to trade. A deterministic engine runs two independent $100,000 **paper** accounts and benchmarks them against SPY. The forward record started on December 18, 2026.

The page is a read-only snapshot, rebuilt every hour from the running firm. It shows the paper portfolio, daily market scans, AI meeting transcripts and rejected ideas. Raw historical price series are left out, so the interactive sandbox from the private dashboard is not included.

## Ledger heads

Each daily ledger record includes the SHA-256 hash of the one before it. [`ledger-heads.csv`](ledger-heads.csv) gets one line per new head, pushed as soon as the firm records it. Compare a later export of the ledger against this file to check that past days were not rewritten after they were published.

Paper trading only: no broker, no real money, and nothing here is investment advice. The `gh-pages` branch holds only the built site and is replaced on every update.
