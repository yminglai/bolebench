# Combined bank (four reality-resolved sources, one pairwise primitive)

Every item: two blinded descriptions of competing attempts at the same measurable goal; gold = the attempt that scored higher when actually run. Sources differ in provenance and text form, so per-source numbers are reported alongside the pooled ones; the pooled bank is dominated by the two large sources.

| source | items | what the two sides are | text level |
|---|---|---|---|
| ai4ai | 1842 | agent attempts at AI4AI tasks (29 agent systems, identical budgets), scored pairs only (ties excluded) | full ex-ante description |
| rsi-exam | 221 | agent attempts at rsi-exam tasks | full ex-ante description |
| arxiv-ablations | 99 | two ablation arms reported in the same 2026 arXiv paper | one-line arm description |
| paper-tasks | 1897 | agent attempts at tasks derived from 35 arXiv papers (vintage-3 v5, reviewed and repaired descriptions) | structured proposal |
| **pooled** | **4059** | | |

## Judge accuracy (canonical nine; normal A/B order)

| judge | pooled (n) | 95% CI | ai4ai | rsi-exam | arxiv-ablations | paper-tasks | macro-average over sources |
|---|---|---|---|---|---|---|---|
| claude-opus-5 | 0.695 (4057) | [0.68, 0.71] | 0.704 (1842) | 0.665 (221) | 0.929 (99) | 0.677 (1895) | 0.744 (4 sources) |
| claude-sonnet-5 | 0.665 (4059) | [0.65, 0.68] | 0.678 (1842) | 0.638 (221) | 0.939 (99) | 0.641 (1897) | 0.724 (4 sources) |
| claude-opus-4-8 | 0.601 (4059) | [0.59, 0.62] | 0.606 (1842) | 0.579 (221) | 0.949 (99) | 0.580 (1897) | 0.679 (4 sources) |
| kimi-k3 | 0.692 (4041) | [0.68, 0.71] | 0.683 (1824) | 0.624 (221) | 0.889 (99) | 0.698 (1897) | 0.723 (4 sources) |
| Kimi-K2.6 | 0.573 (4054) | [0.56, 0.59] | 0.552 (1839) | 0.511 (219) | 0.768 (99) | 0.590 (1897) | 0.605 (4 sources) |
| gpt-5.6-sol | 0.666 (4059) | [0.65, 0.68] | 0.620 (1842) | 0.638 (221) | 0.919 (99) | 0.700 (1897) | 0.719 (4 sources) |
| gpt-5.6-terra | 0.644 (4059) | [0.63, 0.66] | 0.627 (1842) | 0.597 (221) | 0.899 (99) | 0.652 (1897) | 0.694 (4 sources) |
| gpt-5.6-luna | 0.622 (4058) | [0.61, 0.64] | 0.626 (1841) | 0.566 (221) | 0.879 (99) | 0.612 (1897) | 0.671 (4 sources) |
| grok-4.1-fast | 0.612 (3838) | [0.60, 0.63] | 0.588 (1842) | n/a (0) | 0.889 (99) | 0.620 (1897) | 0.699 (3 sources) |

Majority of the canonical judges (odd splits, at least 5 votes): pooled **0.671** (n=4048); ai4ai 0.666 (n=1842); rsi-exam 0.624 (n=210); arxiv-ablations 0.939 (n=99); paper-tasks 0.666 (n=1897).
Longer-text baseline: pooled 0.562; ai4ai 0.515; rsi-exam 0.626; arxiv-ablations 0.745; paper-tasks 0.590.

Extended judges (not part of the canonical nine; sources where they ran): DeepSeek-V4-Flash pooled 0.596 (1897: paper-tasks 0.596); claude-haiku-4-5 pooled 0.538 (1897: paper-tasks 0.538); gemini-3.7-flash pooled 0.653 (1897: paper-tasks 0.653); gpt-5.6 pooled 0.701 (1897: paper-tasks 0.701); qwen3-coder-480b pooled 0.663 (1897: paper-tasks 0.663).

## Balanced subset (99 items per source, seed 20260910, n=396)

| judge | accuracy |
|---|---|
| claude-opus-5 | 0.710 (396) |
| claude-sonnet-5 | 0.692 (396) |
| claude-opus-4-8 | 0.662 (396) |
| kimi-k3 | 0.687 (396) |
| Kimi-K2.6 | 0.606 (393) |
| gpt-5.6-sol | 0.717 (396) |
| gpt-5.6-terra | 0.684 (396) |
| gpt-5.6-luna | 0.659 (396) |
| grok-4.1-fast | 0.643 (297) |

Majority 0.701 (n=394); longer-text baseline 0.616.

## Judge ranking agreement between sources (Spearman over the canonical judges present in both)

| pair | rho | judges |
|---|---|---|
| ai4ai vs rsi-exam | 0.73 | 8 |
| ai4ai vs arxiv-ablations | 0.35 | 9 |
| ai4ai vs paper-tasks | 0.62 | 9 |
| rsi-exam vs arxiv-ablations | 0.57 | 8 |
| rsi-exam vs paper-tasks | 0.72 | 8 |
| arxiv-ablations vs paper-tasks | 0.12 | 9 |

## Notes

- rsi-exam has no grok-4.1-fast run; its majority uses the other eight canonical judges.
- arxiv-ablations items are one-line arms from the same paper, so the longer-text baseline is strong there; ai4ai and paper-tasks descriptions are long and the baseline is weak.
- Item ids are `<source>/<original id>`; answers stay in a separate file; the grid stores each judge's pick with the source tag.
- Spearman uses average ranks for ties (fixed 2026-09-10; the earlier shortcut collapsed exact ties).
- Build: `scripts/build_combined.py` (deterministic; seed only affects the balanced subset).
