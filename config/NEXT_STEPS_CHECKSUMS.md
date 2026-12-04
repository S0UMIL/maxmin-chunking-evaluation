# Drive artifact checksum status

The author captured a SHA-256 manifest from Google Drive on 2026-12-04. The pasted Colab output listed 59 files; the curated [`artifact_checksums.json`](artifact_checksums.json) retains 58 research inputs/results and records generated Python bytecode separately as excluded. The manifest identifies the artifacts but does not contain their file contents.

The checksum list covers the frozen MSMARCO-XI inputs and saved result files for Experiments 001/002, plus the MLDR-derived chunk files and the saved qrels copy. It does not include the raw MLDR corpus or DEV/TEST query files, which were under temporary `/content/mldr003` storage and absent during preflight.

## For a complete public artifact release

1. Decide where the frozen inputs and per-query result JSON files will be hosted. Keep large data files outside normal Git history; use an appropriate release/archive service and preserve a SHA-256 manifest.
2. Restore the raw MLDR files at an explicit dataset commit, store them persistently, and capture their hashes.
3. Keep the historical October outputs separate from any fresh candidate-run outputs.
4. Record exact model/dataset commits for any new run. The current date-based candidates do not prove the revisions used historically.

The partial Exp001 check recorded in the repository did not create or compare fresh scores. No new checksum capture is needed merely to publish this code-and-documentation package.
