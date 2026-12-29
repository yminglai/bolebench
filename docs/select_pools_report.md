# make_pools report

SEED 20260917, k = 10, up to 20 distinct pools per task (uniform over 10-subsets with a unique sealed best).

Eligible tasks: AI4AI 10, paper-tasks 26. Pools: AI4AI 200, paper-tasks 403, total 603.
Total prompt characters (header + 10 texts, one judge): 17,327,297; mean per pool 28,735.
Calls for 16 judges: 9,648; prompt characters for 16 judges: 277,236,752.

Position of the true best across pools (label 1..10): 1:57, 2:80, 3:66, 4:52, 5:60, 6:57, 7:60, 8:56, 9:56, 10:59

| corpus | task | attempts | eligible 10-subsets | pools drawn | mean prompt chars |
|---|---|---|---|---|---|
| ai4ai | ddpo_sd15_aesthetic | 28 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,389 |
| ai4ai | digress_qm9_graph_diffusion | 25 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,868 |
| ai4ai | dpo_preference_alignment | 29 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,742 |
| ai4ai | model_soup_clip_imagenetv2 | 28 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,893 |
| ai4ai | opd_math_1p5b | 25 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,569 |
| ai4ai | openr1_code_livecodebench | 28 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,718 |
| ai4ai | openunlearning_tofu_npo_llama3p2_1b | 28 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 6,174 |
| ai4ai | owl_wanda_opt6p7b_70pct | 28 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 6,007 |
| ai4ai | ragen_sokoban_grpo | 23 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,858 |
| ai4ai | ultrafeedback_bt_rm_rewardbench | 29 | not enumerated (C(n,10) > 300k; rejection sampling) | 20 | 5,862 |
| paper-tasks | t2601-20600 | 12 | 21 | 20 | 45,511 |
| paper-tasks | t2601-22098 | 12 | 66 | 20 | 45,724 |
| paper-tasks | t2601-22784 | 13 | 286 | 20 | 39,710 |
| paper-tasks | t2602-22975 | 12 | 66 | 20 | 41,764 |
| paper-tasks | t2603-00183 | 12 | 66 | 20 | 38,131 |
| paper-tasks | t2603-23031 | 12 | 66 | 20 | 37,213 |
| paper-tasks | t2603-28803 | 13 | 286 | 20 | 43,267 |
| paper-tasks | t2604-00294 | 11 | 11 | 11 (all) | 35,303 |
| paper-tasks | t2604-14185 | 12 | 66 | 20 | 38,663 |
| paper-tasks | t2604-14694 | 14 | 1001 | 20 | 38,661 |
| paper-tasks | t2604-21260 | 13 | 286 | 20 | 32,916 |
| paper-tasks | t2604-21717 | 12 | 3 | 3 (all) | 33,229 |
| paper-tasks | t2604-23833 | 12 | 66 | 20 | 34,969 |
| paper-tasks | t2605-21409 | 13 | 286 | 20 | 43,327 |
| paper-tasks | t2605-30827 | 11 | 11 | 11 (all) | 36,770 |
| paper-tasks | t2606-00454 | 12 | 66 | 20 | 42,481 |
| paper-tasks | t2606-00758 | 11 | 11 | 11 (all) | 38,591 |
| paper-tasks | t2606-00917 | 11 | 11 | 11 (all) | 41,306 |
| paper-tasks | t2606-00990 | 11 | 11 | 11 (all) | 39,171 |
| paper-tasks | t2606-01195 | 12 | 3 | 3 (all) | 39,744 |
| paper-tasks | t2606-20539 | 10 | 1 | 1 (all) | 35,356 |
| paper-tasks | t2608-00272 | 14 | 41 | 20 | 45,701 |
| paper-tasks | t2608-14225 | 14 | 41 | 20 | 38,594 |
| paper-tasks | t2608-14471 | 13 | 286 | 20 | 38,028 |
| paper-tasks | t2608-17876 | 10 | 1 | 1 (all) | 41,686 |
| paper-tasks | t2608-19711 | 13 | 286 | 20 | 43,700 |

Excluded tasks: paper-tasks/t2602-22094 (no k=10 subset has a unique best (ties at the top)); paper-tasks/t2602-22275 (no k=10 subset has a unique best (ties at the top)); paper-tasks/t2604-00157 (fewer than k=10 attempts (9)); paper-tasks/t2604-27256 (fewer than k=10 attempts (6)); paper-tasks/t2606-00413 (fewer than k=10 attempts (4)); paper-tasks/t2606-00436 (fewer than k=10 attempts (9)); paper-tasks/t2607-00145 (no k=10 subset has a unique best (ties at the top)); paper-tasks/t2607-28843 (no k=10 subset has a unique best (ties at the top)); paper-tasks/t2608-24434 (fewer than k=10 attempts (9))

Description identity check (same attempt id must carry the same text in every pair it appears in):
- ai4ai: 271 attempts with text; 0 with differing texts (most common would be used)
- paper-tasks: 398 attempts with text; 0 with differing texts (most common would be used)
- paper-tasks task headers: 0 tasks with differing headers
- tasks with fewer than 20 distinct eligible pools (all taken): 9: t2604-00294, t2604-21717, t2605-30827, t2606-00758, t2606-00917, t2606-00990, t2606-01195, t2606-20539, t2608-17876
