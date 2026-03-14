# Value Investing Autoresearch

Autonomous AI research loop for value investing, adapted from Karpathy's [autoresearch](https://github.com/karpathy/autoresearch).

Karpathy's original runs ML training experiments in 5-minute loops, optimizing `val_bpb`. This version runs **value investing research sessions** in 3-minute loops, refining a DCF valuation and tracking **Margin of Safety (MOS)** over time.

## How It Works

1. The agent reads `program.md` — its sole operating manual
2. It sets up a baseline DCF from assumptions in `dcf_model.md`
3. It enters an autonomous loop (~20 sessions over 1 hour):
   - Picks a new research angle
   - Searches the web and reads filings
   - Updates DCF assumptions with evidence
   - Recalculates intrinsic value and MOS
   - Logs everything to `research_log.md` and `results.tsv`
   - Commits after every session
4. At the end, `analysis.ipynb` visualizes MOS evolution

## Key Differences from Karpathy's Original

| Karpathy (ML) | This (Value Investing) |
|----------------|----------------------|
| Edits .py files | Edits dcf_model.md assumptions |
| 5-min training runs | 3-min research sessions |
| Optimizes val_bpb | Tracks MOS (truth-seeking, not optimizing) |
| git reset on bad runs | All findings kept (no revert) |
| results.tsv untracked | results.tsv tracked (it's the audit trail) |

## Running It

1. Place any input documents (10-K transcripts, filings) in `data/input/`
2. Start Claude Code in this directory
3. Tell it: "Read program.md and execute the research loop. Run tag: `<tag>`"
4. Walk away for an hour

## Files

| File | Purpose |
|------|---------|
| `program.md` | Agent operating manual |
| `dcf_model.md` | Living DCF model with assumptions + arithmetic |
| `research_log.md` | Human-readable research journal |
| `results.tsv` | Machine-readable session data (created by agent) |
| `analysis.ipynb` | MOS visualization notebook |
| `data/input/` | User-provided filings and transcripts |

## Credits

Inspired by Andrej Karpathy's [autoresearch](https://github.com/karpathy/autoresearch). The core idea — an autonomous agent loop with fixed time budgets, `program.md` as the operating manual, and `results.tsv` logging — is directly borrowed. Adapted for fundamental equity analysis instead of ML experimentation.
