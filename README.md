<h1 align="center">BoleBench 伯乐</h1>

<p align="center"><b>Do LLMs Have Research Taste? An Analysis Using BoLeBench</b></p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.35887"><img alt="arXiv" src="https://img.shields.io/badge/arXiv-2612.35887-b31b1b.svg"></a>
  <a href="https://ymingl.com/bolebench/"><img alt="Project page" src="https://img.shields.io/badge/project-page-1f6feb.svg"></a>
  <img alt="Pairs" src="https://img.shields.io/badge/pairs-4%2C059-2ea44f.svg">
  <img alt="Judges" src="https://img.shields.io/badge/judges-16-8250df.svg">
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.35887">Paper</a> ·
  <a href="https://ymingl.com/bolebench/">Project page</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#leaderboard">Leaderboard</a> ·
  <a href="#citation">Citation</a>
</p>

> 世有伯乐，然后有千里马。千里马常有，而伯乐不常有。
> There are many swift horses, but very few who can spot them.

BoleBench asks whether a model can tell, before seeing any result, which of two research attempts will pay off. Each item shows two blinded, outcome-free descriptions (A and B) of attempts at the same task under the same baseline and budget. Both attempts were actually run, failures included, and the executed scores are the answer key.

## Highlights

| | |
|---|---|
| **4,059** | blinded pairs from four corpora, each graded by an executed outcome |
| **77.9%** | scored by always picking the bolder attempt on the 1,127 AI4AI pairs with a clear boldness gap, above every judge |
| **70.3%** | best single judge on the 3,960 agent-attempt pairs; a nine-judge majority scores 66.4%, chance is 50% |
| **36.0%** | best judge at naming the top attempt out of ten; chance is 10% |

Pooled bank by corpus: AI4AI agent attempts (1,842), tasks distilled from arXiv papers (1,897), RSI-Exam (221), and paper ablations (99).

## Leaderboard

Select-best accuracy (%) on the full description; chance is 50%. Sorted by accuracy on all available pairs.

| Judge | AI4AI | arXiv tasks | RSI-Exam | Ablations | All |
|---|--:|--:|--:|--:|--:|
| claude-fable-5-1 | 69.5 | 71.6 | 65.6 | 91.7 | **70.8** |
| claude-opus-5 | 70.4 | 67.7 | 66.5 | 92.9 | 69.5 |
| kimi-k3 | 68.3 | 69.8 | 62.4 | 88.9 | 69.2 |
| gpt-5.6-sol | 62.0 | 70.0 | 63.8 | 91.9 | 66.6 |
| claude-sonnet-5 | 67.8 | 64.1 | 63.8 | 93.9 | 66.5 |
| gpt-5.6-terra | 62.7 | 65.2 | 59.7 | 89.9 | 64.4 |
| mistral-large-3 | 66.8 | 59.7 | 63.8 | 90.9 | 63.9 |
| gpt-5.6-luna | 62.6 | 61.2 | 56.6 | 87.9 | 62.2 |
| qwen3-235b-2507 | 57.2 | 64.9 | 61.1 | 84.8 | 61.7 |
| grok-4.1-fast | 58.8 | 62.0 | – | 88.9 | 61.2 |
| claude-opus-4-8 | 60.6 | 58.0 | 57.9 | 94.9 | 60.1 |
| grok-4.6 | 56.3 | 62.1 | 57.0 | 87.9 | 59.8 |
| gemini-3.8-flash | 56.2 | 61.6 | 57.0 | 89.9 | 59.6 |
| glm-5 | 54.3 | 62.6 | 61.1 | 83.8 | 59.3 |
| Kimi-K2.6 | 55.2 | 59.0 | 51.1 | 76.8 | 57.3 |
| DeepSeek-V4-Pro | 51.2 | 58.2 | 57.9 | 84.8 | 55.7 |

grok-4.1-fast was not run on RSI-Exam. Adjacent ranks are not statistically separated; read the table as tiers.

> [!NOTE]
> **The ablation pairs are optional, and we do not recommend them for headline numbers.** Their outcomes are ablation results reported in 37 public arXiv papers from August 2026, so a model whose training data includes those papers may already have seen the answers. Description length alone also predicts the winner on about three of four ablation pairs. The paper reports its headline results on the 3,960 agent-attempt pairs (AI4AI, arXiv tasks, RSI-Exam), and the "All" column above is shown only for completeness.

## Quick start

```bash
git clone https://github.com/yminglai/bolebench.git && cd bolebench
```

```python
import json
ans = {r["item_id"]: r["winner"] for r in map(json.loads, open("data/pooled/answers.jsonl"))}
picks = {"ai4ai/" + r["item_id"]: r["choice"]
         for r in map(json.loads, open("predictions/ai4ai/grid/pick_claude-opus-5_full.jsonl"))}
scored = [i for i in picks if i in ans]
print(sum(picks[i] == ans[i] for i in scored) / len(scored), len(scored))   # 0.704 on 1,842 pairs
```

To score your own judge, write one row per item with `item_id` and `choice` (`A` or `B`) and compare against the answer key in the same way.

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
| `data/cot300/items300.jsonl` | the subset used for the rationale condition: 75 pairs each from AI4AI, arXiv tasks and ablations, 71 from RSI-Exam | 296 rows |
| `predictions/` | one JSONL file per judge and condition (see below) | 150 files |
| `docs/COMBINED.md` | how the pooled bank was assembled, with the per-corpus accuracy table | |
| `MANIFEST.sha256` | checksum of every data, prediction and docs file | |
| `index.html`, `exam/` | the project page and the human-baseline exam (20 item slices) | |

Corpus names in the files are `ai4ai`, `paper-tasks`, `rsi-exam` and `arxiv-ablations`. Pooled item ids are `<corpus>/<original id>`.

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

## Known limits of this release

- The `arxiv-ablations` corpus may be contaminated by model training data and is strongly length-sensitive (see the note under the leaderboard). Six of its 99 answer rows have no `gap` value.
- Two AI4AI grid files (`pick_claude-opus-5_full.jsonl`, `pick_gpt-5.6-sol_full.jsonl`) also hold 300 rows with ids `pickm-v1.0-*`. These are order-swapped showings of the matching `pick-v1.0-*` items, and `choice` is in the labels as shown, so a consistent judge gives the opposite letter. Drop them when computing accuracy against the answer key.
- Predictions of the nine canonical judges on the `rsi-exam` and `arxiv-ablations` pairs are not included; only the seven extended judges cover those two corpora here.
- The human-baseline submissions are not included.
- The construction and scoring scripts are not included yet.
- The AI4AI bank v1.0 has documented display defects (a model-name redaction that also hits ordinary words, and a leak filter that reduces some descriptions to a stub). All judges saw the same text.
- The answer keys are public in this release, so models trained after it may have seen them.

## Sources

AI4AI items derive from the published AI4AI-Bench trajectory reports (Chi et al., arXiv:2608.20318). Attribution is required.

## License

Not set yet. Until one is added, please ask before redistributing.

## Citation

```bibtex
@misc{yang2026llmsresearchtasteanalysis,
      title={Do LLMs Have Research Taste? An Analysis Using BoLeBench},
      author={Minglai Yang and Rethvick Sriram Yugendra Babu and Haris Riaz and Kelvin Luu and Renxiong Wang and Kejian Shi and Corey Hu and Razvan-Gabriel Dumitru and Sunjie Hou and Jingxuan Fan and Utkarsh Tyagi and Reza Sanayei and Mian Zhang and Tong Zhao and Daniel Yue Zhang and Ying Liu},
      year={2026},
      eprint={2612.35887},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2612.35887},
}
```
