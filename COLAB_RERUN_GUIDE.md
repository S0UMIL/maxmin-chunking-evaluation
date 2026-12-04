# Colab rerun guide

## Current checkpoint

The author verified the copied Drive inputs and prepared a separate run folder:

- Original data/results root: `/content/drive/MyDrive/maxmin_research`
- Isolated run root: `/content/drive/MyDrive/maxmin_research_repro`
- Previous results copied to `results_reference/`; the new `results/` and `cache/` folders began empty.
- Exp001 partial validation passed environment imports, loaded the frozen benchmark/corpus/sentence files, loaded Qwen on a Tesla T4, and constructed 18,171 Fixed-2 chunks.
- The run stopped before GPU embedding, retrieval evaluation, or generation of new scores.

The exact environment and checkpoint are recorded in [`environment/exp001_partial_validation.json`](environment/exp001_partial_validation.json). This partial check is not a full rerun and does not validate the reported October metrics.

## Safe full-rerun procedure

1. Keep the original Drive root and `results_reference/` unchanged. Work only in a separate copy with fresh `cache/` and `results/` directories.
2. Before running a notebook, search its cells for every Drive path. Verify inputs point to the intended frozen artifact tree and every generated cache/result points to the isolated run tree.
3. Do not run `Run all` until the paths and required artifacts are confirmed. Some early Exp001 cells download a date-based Hugging Face candidate and write over the Hindi frozen input; use the existing frozen input when validating the saved experiment.
4. Run one experiment at a time. Save the package/GPU environment, model and dataset commit hashes, artifact checksums, and fresh results alongside one another.
5. Compare fresh per-query results and summary metrics against the preserved reference files. Keep both versions and investigate differences before changing paper results.

## Known artifact limits

The checksum manifest covers files that were present in the author's Drive on 2026-12-04; it does not include their contents. The MLDR raw corpus and DEV/TEST query files were in temporary Colab storage during the original run and were missing from the persistent Drive preflight. Restore those files at a pinned revision before attempting a complete Exp003 rerun.

The listed Hugging Face commit hashes are date-based candidates, not verified historical revisions. A fresh run using them should be labeled as a new candidate run unless the original cache/logs confirm those commits.
