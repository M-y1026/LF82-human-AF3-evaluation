# LF82–human AF3 evaluation

Code, pre-registered analysis rules, and results for an evaluation of a sequence- and
structure-based pipeline for predicting protein–protein interactions between
*Escherichia coli* LF82 (adherent-invasive *E. coli*, AIEC) and human.

**Status:** accompanies a manuscript in preparation. This repository will be updated
and archived on Zenodo at submission. <!-- TODO: add manuscript title, authors, DOI -->

---

## What this study does

The pipeline combines public human PPI databases, homology-based (interolog) mapping of
an LF82 intra-species network, sequence-level interaction prediction with ppIRIS, and
structural screening with pooled AlphaFold 3 (AF3).

Rather than reporting the predicted interactions as findings, this work **evaluates the
pipeline itself**:

1. **External benchmarking** — ppIRIS and D-SCRIPT/Topsy-Turvy are scored against an
   independent IntAct-derived gold standard of bacterial–human interactions, alongside a
   sequence-length baseline and a random baseline.
2. **Interface-confidence tiering** — candidate pairs are filtered at conventional
   AlphaFold-Multimer thresholds to quantify how many survive.
3. **Cross-species homology annotation** — each candidate pair is classified by whether the
   bacterial protein is homologous to its human partner (A), to a direct network neighbour
   of that partner (B), or to neither (C).
4. **Single-pair re-validation** — selected pairs are re-predicted with AF3 outside the
   pooling context, as an intervention test of whether pooling affects the scores.

All analysis rules were written and frozen **before** the corresponding results were
produced. The frozen rule files are included here so that the pre-specification can be
checked (see `rules/`). Deviations and post-hoc analyses are labelled as such in the
reports.

---

## Repository layout

```
rules/        Frozen (pre-registered) analysis rules and their amendments
out_tier/     Interface-confidence tiering and combined_score decomposition
out_homology/ BLAST-based cross-species homology annotation
out_single/   Single-pair (non-pooled) AF3 re-validation
bench_multi/  External benchmark: gold standard, predictions, comparison script
```

### `rules/`

| File | Purpose |
|---|---|
| `PREREG_benchmark.md` | External benchmark: metrics, bootstrap settings, baselines |
| `GOLD_STANDARD_v2.md` (+ addendum) | IntAct extraction rules R1–R7 for the gold standard |
| `TIER_RULES_v1.md` | Interface-confidence tiers, score decomposition, contact cross-check |
| `TIER_RULES_v1_AMENDMENT.md` | Amendment A: corrected input scope; `pae_min` from raw AF3 output |
| `TIER_RULES_v1_AMENDMENT_B.md` | Amendment B: chain-mapping source; scope of the verification gate |
| `HOMOLOGY_RULES_v1.md` | BLAST settings, homology classes A/B/C, statistics, hard checks |
| `SINGLEPAIR_RULES_v1.md` | Pair selection, submission settings, pre-registered read-out criteria |

Amendments are kept as separate files rather than edited into the originals, so that the
order in which decisions were made remains visible.

### `out_tier/`

| File | Contents |
|---|---|
| `REPORT_tier_v1.md` | Full report, including input checks and deviations |
| `tier_table.csv` / `.md` | Pair counts and summary statistics for the 12 frozen tiers |
| `tier_members.csv` | Membership of each tier, with `pool_id` |
| `score_decomposition.md` | Contribution of the interface and pTM terms to `combined_score` |
| `contact_crosscheck.md` | Comparison with ChimeraX all-atom contact analysis |
| `pae_min_extracted.csv` | `chain_pair_pae_min` extracted from AF3 `summary_confidences` |
| `gh_edge_audit.md` | Reconciliation of the human PPI edge count (97 self-loops) |

### `out_homology/`

| File | Contents |
|---|---|
| `REPORT_homology_v1.md` | Full report |
| `pair_homology.csv` | Class (A/B/C) and supporting evidence for all 1,853 pairs |
| `class_summary.md` | Class distribution overall, within tiers, and score distributions |
| `pool_concentration.md` | Per-pool counts of homologous pairs (descriptive only) |
| `blast_raw.tsv` | Unfiltered BLASTp hits, saved before any thresholding |

### `out_single/`

| File | Contents |
|---|---|
| `REPORT_single_v1.md` | Full report, including the pre-registered read-out |
| `selection.csv` | The selected pairs and their pooled-run values |
| `submission_sheet.md` | Exact sequences submitted, as extracted from the pool job requests |
| `single_pair_results.csv` | Pooled vs single-pair metrics and differences |

### `bench_multi/`

| File | Contents |
|---|---|
| `all_seqs.fasta`, `pairs.tsv`, `labels.csv` | Gold standard: 6,800 pairs, 163 positives |
| `preds_*.csv` / `.tsv` | Per-method scores |
| `compare_methods.py` | AUROC/AUPRC with stratified bootstrap CIs |
| `benchmark_results.csv` / `.md` | Comparison table |
| `COLAB_dscript.md` | Steps used to run D-SCRIPT/Topsy-Turvy |

---

## Reproducing the analyses

Inputs are treated as read-only throughout; every script writes to a separate `out_*`
directory.

**Benchmark**

```
cd bench_multi
python compare_methods.py
```

Rebuilds `benchmark_results.csv` / `.md` from `labels.csv` and all `preds_*` files.
The bootstrap uses a fixed seed (recorded in `PREREG_benchmark.md`), so the table is
reproducible.

**D-SCRIPT / Topsy-Turvy predictions**

See `bench_multi/COLAB_dscript.md`. Summary:

```
dscript embed  --seqs all_seqs.fasta -o emb.h5 -d 0
dscript predict_serial --pairs pairs.tsv --embeddings emb.h5 -o preds_DSCRIPT_TT -d 0
```

Note: on a 16 GB GPU, pairs whose predicted contact map (L1 × L2) is large exceed device
memory and are skipped; these were re-run on CPU. See the report for the counts.

**Tiering, homology annotation, single-pair comparison**

These read the AF3 outputs and the human PPI network, which are too large for GitHub and
are deposited separately. <!-- TODO: Zenodo DOI --> Each `out_*/REPORT_*.md` states the
exact input paths, the commands, and any deviation from the frozen rules.

---

## Data not hosted here

The following are archived on Zenodo <!-- TODO: DOI and link -->:

- AF3 pooled predictions: 400 pool jobs (`job_request.json`, `summary_confidences`,
  `model_0` structures)
- Single-pair AF3 predictions
- The integrated human PPI network (18,971 nodes; 2,328,369 edges after removing
  97 self-loops) and the LF82 interolog network (3,178 nodes; 26,485 edges)
- Protein language model embeddings used for D-SCRIPT

---

## Software

| Tool | Version |
|---|---|
| AlphaFold Server | accessed 2026; `modelSeed = 42`, `model_0` used throughout |
| D-SCRIPT / Topsy-Turvy | 0.3.1, model `samsl/topsy_turvy_human_v1` |
| BLAST+ | 2.17.0+ |
| UCSF ChimeraX | 1.11.1 |
| Python | 3.13 (local analyses); Colab Python 3 with NVIDIA T4 (D-SCRIPT) |

<!-- TODO: add ppIRIS commit hash and the pooling parameters used -->

---

## Scope and limitations

- No wet-lab validation was performed. All validation here is computational.
- The gold standard uses randomly sampled negatives rather than experimentally determined
  non-interacting pairs; this is a known source of optimism in PPI benchmarks.
- D-SCRIPT/Topsy-Turvy weights were trained on human data and are not specific to
  cross-species host–pathogen prediction. This is reported as a transfer setting, not as
  a like-for-like comparison.
- Several analyses are explicitly labelled post-hoc or exploratory in the reports; those
  labels should be preserved when the results are cited.

---

## Licence

- Code: MIT (see `LICENSE`)
- Data and documentation: CC BY 4.0

## Citation

<!-- TODO: add manuscript citation and Zenodo DOI when available -->
