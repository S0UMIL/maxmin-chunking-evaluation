# Experiment configs

The three JSON files record inputs and protocol settings recoverable from the cleaned notebooks and saved outputs. They are starting manifests, not proof that the old runs are fully pinned.

## Date-based Hugging Face candidates

These came from querying current Hub commit history with the reported run dates as cutoffs. They remain labeled `unverified_date_based_candidate`; the manifests leave `hub_revision` null until an original cache or log confirms a SHA.

| Experiment | Repository | Run-date cutoff | Candidate SHA | Commit date |
|---|---|---|---|---|
| 001 | `ai4bharat/MSMARCO-XI` dataset | 2026-10-12 | `bf5cdc1f26e581e519018e434db14edd1b77602b` | 2025-06-03 |
| 001 | `Qwen/Qwen3-Embedding-0.6B` model | 2026-10-12 | `97b0c614be4d77ee51c0cef4e5f07c00f9eb65b3` | 2026-04-20 |
| 002 | `ai4bharat/MSMARCO-XI` frozen source dataset | 2026-10-12 (inherited from 001) | `bf5cdc1f26e581e519018e434db14edd1b77602b` | 2025-06-03 |
| 002 | `BAAI/bge-m3` model | 2026-10-14 | `5617a9f61b028005a4858fdac845db406aefb181` | 2024-07-03 |
| 003 | `BAAI/bge-m3` model | 2026-10-15 | `5617a9f61b028005a4858fdac845db406aefb181` | 2024-07-03 |
| 003 | `Shitao/MLDR` dataset | 2026-10-15 | `d67138e705d963e346253a80e59676ddb418810a` | 2024-02-06 |

The date lookup finds a plausible commit as of a date; it does not establish that the old run downloaded that commit. Experiment 002 uses frozen inputs from Experiment 001, so its MSMARCO-XI source candidate follows Experiment 001's date.

## Drive artifact checksums captured

The pasted Colab output was parsed into [artifact_checksums.json](artifact_checksums.json). It records 58 frozen/result files with SHA-256 values, captured at `2026-12-04T17:00:26.534332+00:00`. The original output counted 59 files; the curated JSON keeps the generated `frozen/__pycache__/*.pyc` hash separately under `excluded_generated_files` because bytecode is not a research input.

The Experiment 001 and 002 manifests now map their relevant Drive frozen files and saved result files to these checksums. Experiment 003's Drive checksum list does **not** include the raw MLDR corpus or the DEV/TEST query files: the notebook stored those under `/content/mldr003`, outside Drive. Its checksum mapping covers the Drive-resident qrels copy and derived frozen chunk corpora only. The raw MLDR files need to be downloaded again into Drive at a pinned revision and hashed before that experiment is self-contained.
## Remaining fields to confirm

Before tagging a paper release, fill these fields using the original Colab cache or a new documented run:

- `run_date`: the user-reported dates are recorded; exact run times are not known.
- `dataset.hub_revision` and each `models[].hub_revision`: full commit hashes confirmed by the cache/logs, or revisions pinned for a new rerun.
- `dataset.frozen_file_sha256`: checksums of the frozen benchmark, corpus, qrels, and other score inputs.
- Confirm the upstream files and sampling procedure for every MSMARCO-XI language. The Hindi notebook explicitly selects 100 streaming rows; verify whether the other languages used the same rule.

Do not replace an unknown historical hash with today's Hub head and label it as the old run. If the old hash cannot be recovered, keep it unknown, pin explicit revisions for a new rerun, and associate those revisions with the new results.

See [HUGGINGFACE_REVISION_RECOVERY.md](HUGGINGFACE_REVISION_RECOVERY.md) for Colab revision checks and [NEXT_STEPS_CHECKSUMS.md](NEXT_STEPS_CHECKSUMS.md) for the read-only checksum step. Hugging Face APIs support a `revision` argument with a full commit hash: [dataset loading revisions](https://huggingface.co/docs/datasets/v2.16.1/package_reference/loading_methods), [Hub downloads](https://huggingface.co/docs/huggingface_hub/main/en/guides/download).


