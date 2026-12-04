# RAG Retrieval Experiments

Cleaned Google Colab notebooks and provenance notes for three retrieval experiments:

- `exp001_clean.ipynb` — multilingual MSMARCO-XI retrieval with Qwen, including native, Fixed-2, and Max–Min methods.
- `exp002_clean.ipynb` — MSMARCO-XI retrieval with BGE-M3, including the random boundary-matched control.
- `003exp_clean.ipynb` — Hindi MLDR retrieval with BGE-M3.

The notebook output cells are retained as the record of the reported runs. The experiment manifests, checksum list, and environment audit are under `configs/` and in this directory.

## Reproduction status

The original run outputs and frozen artifacts remain in the author's Google Drive. A partial Exp001 validation was performed on 2026-12-05 in an isolated Drive folder. It confirmed that the imports worked, the frozen MSMARCO-XI files loaded, the Qwen model loaded on a Tesla T4, and the Fixed-2 chunk corpus was constructed. It stopped before embedding, retrieval, or metric evaluation. No fresh scores were generated, and the October results have not been independently reproduced by this check. See [`environment/exp001_partial_validation.json`](environment/exp001_partial_validation.json) for the observed environment and checkpoint.

The Hugging Face revision hashes in `configs/` are date-based candidates. They do not confirm which commits produced the October results. Do not describe the partial validation as an exact reproduction of those results.

## Data and result artifacts

`configs/artifact_checksums.json` records SHA-256 hashes for 58 frozen/result files that were present in the author's Drive. It contains hashes, not the file contents. The frozen data and per-query result JSON files are not bundled in this repository. Readers will need access to the artifact files or will need to reconstruct them from the upstream datasets; the original dataset revisions are not confirmed.

The raw MLDR corpus and query files were stored in temporary Colab storage during the old run and are absent from the persistent Drive artifact set. The MLDR manifest includes hashes for the available derived chunk files and qrels copy, but that is not a complete raw-data package.

## Running the notebooks

Read [`COLAB_RERUN_GUIDE.md`](COLAB_RERUN_GUIDE.md) before running cells. The canonical notebooks contain paths to `/content/drive/MyDrive/maxmin_research`, which is where the original artifacts live. Use an isolated copy of the Drive tree and update all input/output paths before a full run; do not run the notebooks against the original results directory.

The additional `exp001_repro_candidate_pinned.ipynb` used for the partial validation is excluded from the release set. It is an unfinished run copy, not a verified end-to-end notebook.
