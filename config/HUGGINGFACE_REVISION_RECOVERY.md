# Recovering Hugging Face revisions from Colab

## Candidate hashes already found

The date lookup returned candidate hashes; see the table in [README.md](README.md). The manifests store these under `hub_revision_candidate` and leave `hub_revision` unset. The next check is whether the original runtime/cache confirms them.


You do not need the Hugging Face website to download a dataset or model. The code can load the Hub directly. The missing detail is the immutable commit that `main` resolved to when a file was downloaded.

## First try: inspect the original Colab runtime/cache

Open the original notebook in the same Colab runtime, if it still exists. Run this after the model has been loaded. It prints cached Hub snapshot hashes and the hash attached to loaded model objects. It does not download anything.

```python
from pathlib import Path
from huggingface_hub.constants import HF_HUB_CACHE

repos = [
    ("datasets", "ai4bharat/MSMARCO-XI"),
    ("models", "Qwen/Qwen3-Embedding-0.6B"),
    ("models", "BAAI/bge-m3"),
    ("datasets", "Shitao/MLDR"),
]

cache_root = Path(HF_HUB_CACHE)
print("Hub cache:", cache_root)
for kind, repo_id in repos:
    repo_dir = cache_root / f"{kind}--{repo_id.replace('/', '--')}"
    print(f"\n{kind}: {repo_id}")
    main_ref = repo_dir / "refs" / "main"
    if main_ref.exists():
        print("cached refs/main:", main_ref.read_text().strip())
    snapshots = repo_dir / "snapshots"
    if snapshots.exists():
        print("cached snapshots:", [p.name for p in snapshots.iterdir() if p.is_dir()])
    else:
        print("No Hub snapshot directory found")

# SentenceTransformer objects expose the underlying Transformers config.
# Try the variable names used in these notebooks; absent objects are skipped.
for name in ("model", "bge_model", "sentence_model"):
    obj = globals().get(name)
    if obj is None:
        continue
    config = getattr(obj, "config", None)
    if config is None:
        try:
            config = obj[0].auto_model.config
        except Exception:
            pass
    print(f"loaded object {name} commit:", getattr(config, "_commit_hash", None))
```

Save the printed output before closing the runtime. For `exp001`, the relevant model object is the Qwen SentenceTransformer. For `exp002`, it is the BGE SentenceTransformer. For `003exp`, inspect whichever BGE object was loaded in the final run. If a full hash matches a cached snapshot and the model config, record it in that experiment's JSON manifest.

Some data-loading code may not leave a Hub snapshot. In particular, `003exp` downloads MLDR files from direct `/resolve/main/` URLs with HTTP requests, which can bypass the Hub cache. If no snapshot or loaded config reports a hash, the old revision may not be recoverable from that runtime.

## Second try: find a date-based candidate

If the old cache is gone, this Colab cell lists the latest repository commit created on or before each reported last-run date. It only suggests a candidate; it cannot prove which commit the old process used, because the download may have happened earlier or reused a cache.

```python
from datetime import date
from huggingface_hub import HfApi

checks = [
    ("dataset", "ai4bharat/MSMARCO-XI", date(2026, 10, 12)),
    ("model", "Qwen/Qwen3-Embedding-0.6B", date(2026, 10, 12)),
    ("model", "BAAI/bge-m3", date(2026, 10, 14)),
    ("model", "BAAI/bge-m3", date(2026, 10, 15)),
    ("dataset", "Shitao/MLDR", date(2026, 10, 15)),
]

api = HfApi()
for repo_type, repo_id, run_day in checks:
    commits = api.list_repo_commits(repo_id, repo_type=repo_type)
    candidates = [c for c in commits if c.created_at.date() <= run_day]
    print(f"\n{repo_type} {repo_id} by {run_day}")
    if candidates:
        candidate = max(candidates, key=lambda c: c.created_at)
        print("candidate SHA:", candidate.commit_id)
        print("created at:", candidate.created_at)
        print("title:", candidate.title)
        print("STATUS: date-based candidate only; not verified as the revision used")
    else:
        print("No commit found on or before this date")
```

Hub revision arguments accept a full commit hash. A date-based candidate should remain marked `unverified_candidate` in the manifest unless it is corroborated by the old cache or logs. See the [Hugging Face commit-history API](https://huggingface.co/docs/huggingface_hub/package_reference/hf_api) and [revision/download guide](https://huggingface.co/docs/huggingface_hub/main/en/guides/download).

## If neither check finds it

Keep the historical revision as `unknown`; do not label the candidate as certain. For a new reproducibility release, select an explicit dataset and model revision, add it to the notebook loading calls, rerun the experiment, save the new hashes/results together, and label those as the pinned release run. A download date is useful provenance but is not itself an immutable revision.


