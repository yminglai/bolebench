# BoleBench data release

Data and judge predictions for *Do LLMs Have Research Taste? An Analysis Using BóLèBench* (arXiv:2612.35887).

Each item shows two blinded, outcome-free descriptions (A and B) of attempts at the same task. The answer key says which attempt scored higher when it was actually run.

Project page: <https://ymingl.com/bolebench/>

**License:** not set yet. Until one is added, please ask before redistributing; see "Sources" for the attribution owed to AI4AI-Bench.

## Contents

| Path | What | Size |
|---|---|---|
| `data/pooled/items.jsonl` | the pooled bank: 4,059 pairs from four corpora | 4,059 rows |
| `data/pooled/answers.jsonl` | answer key for the pooled bank (`winner`, `gap`, `gap_stratum`) | 4,059 rows |
| `data/pooled/combined_stats.json` | per-judge accuracy by corpus, as reported in `docs/COMBINED.md` | |
| `data/ai4ai/items.jsonl` | AI4AI bank v1.0, every rendering: 3,555 pairs at four information levels (gist, full, explore, identity) and 271 beat-the-baseline items at three levels | 15,033 rows |
| `data/ai4ai/answers.jsonl` | AI4AI answer key with scores and attempt ids; 1,842 of the 3,555 pairs are scored, the rest are flagged near-ties | 3,826 rows |
| `data/ai4ai/sample600.json`, `reps200_ids.json` | item ids of the 600-pair stratum-balanced sample and the 200-pair repeat sample | |
| `data/paper_tasks/items.jsonl` | arXiv-task pairs with structured descriptions and task metadata | 1,897 rows |
| `data/paper_tasks/answers.json` | answer key keyed by item id (`w` is the winner), with attempt and harness ids | 1,897 items |
| `data/paper_tasks/items_idea_only.jsonl` | the same pairs with constants and identifiers masked | 1,897 rows |
| `data/select/` | best-of-ten selection: 603 pools and the prompts shown to judges | 603 rows each |
| `data/cot300/items300.jsonl` | the 300-pair subset used for the rationale condition | 300 rows |
| `predictions/` | one JSONL file per judge and condition (see below) | 150 files |
| `docs/COMBINED.md` | how the pooled bank was assembled, with the per-corpus accuracy table | |
| `MANIFEST.sha256` | checksum of every data, prediction and docs file | |
| `index.html`, `bole-quiz-*.html` | the project page and the human-baseline exam | |

Pooled bank by corpus: `ai4ai` 1,842, `paper-tasks` 1,897, `rsi-exam` 221, `arxiv-ablations` 99. Pooled item ids are `<corpus>/<original id>`.

## Predictions

| Folder | Bank | Judges | Notes |
|---|---|---|---|
| `predictions/ai4ai/grid/` | `data/ai4ai` | file name gives judge and level: `pick_<judge>_<level>.jsonl`, `kill_<judge>_full.jsonl` | some judge and level combinations cover only a sample or an unfinished run; check the row count |
| `predictions/ai4ai/labels/` | `data/ai4ai` | model-written boldness scores and direction-of-evidence labels used by the analyses | |
| `predictions/ai4ai/reps/` | 200-pair sample | three repeat runs | |
| `predictions/paper_tasks/normal`, `swap` | `data/paper_tasks` | 14 judges, both A/B orders | `swapped` marks the order shown; `choice` is always in the original labels |
| `predictions/paper_tasks_idea_only/` | idea-only items | 13 files | |
| `predictions/pooled_extended/` | `data/pooled` | 7 judges, both orders | |
| `predictions/select_direct/` | `data/select` | 16 judges | `best_label` is the chosen candidate |
| `predictions/cot300/` | `data/cot300` | 9 judges, both orders | |

A pick row has `item_id`, `choice` (`A` or `B`) and `conf`; later runs also record the model route, token counts and a timestamp.

Rows left by failed API calls (rate limits, timeouts, unparseable replies) were removed from the prediction files: 2,328 rows in total. Every row that carries an answer is unchanged. Items a judge never answered are simply absent from its file.

## Checking the release

Accuracy recomputed from these files matches `docs/COMBINED.md`, for example claude-opus-5: 0.704 on the 1,842 AI4AI pairs (full level) and 0.677 on 1,895 arXiv-task pairs.

```python
import json
ans = {r["item_id"]: r["winner"] for r in map(json.loads, open("data/pooled/answers.jsonl"))}
picks = {"ai4ai/" + r["item_id"]: r["choice"]
         for r in map(json.loads, open("predictions/ai4ai/grid/pick_claude-opus-5_full.jsonl"))}
scored = [i for i in picks if i in ans]
print(sum(picks[i] == ans[i] for i in scored) / len(scored), len(scored))
```

## Known limits of this release

- Predictions of the nine canonical judges on the `rsi-exam` and `arxiv-ablations` pairs are not included; only the seven extended judges cover those two corpora here.
- The human-baseline submissions are not included.
- The construction and scoring scripts are not included yet.
- The AI4AI bank v1.0 has documented display defects (a model-name redaction that also hits ordinary words, and a leak filter that reduces some descriptions to a stub). All judges saw the same text.
- The answer keys are public in this release, so models trained after it may have seen them.

## Sources

AI4AI items derive from the published AI4AI-Bench trajectory reports (Chi et al., arXiv:2608.20318). Attribution is required.
