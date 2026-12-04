# Environment audit for the RAG notebooks

This is a static audit of the saved notebook source and outputs. Values below are what the notebooks recorded; they are not a guarantee that every cell ran in the same runtime. The notebooks have blank execution counters, and the original Google Drive artifacts were not supplied.

## Partial Exp001 validation on 2026-12-05

This was a new partial check in the isolated `maxmin_research_repro` Drive tree, not the October run. Python/package imports passed; 459 frozen queries, 8,973 native passages, and 31,792 sentences loaded; Qwen loaded on a Tesla T4 with 1,024-dimensional embeddings; and 18,171 Fixed-2 chunks were constructed. GPU embedding, retrieval evaluation, fresh score generation, and comparison with the saved October results were not performed. The date-based Qwen revision used in this check is still unconfirmed as the October revision. See [`environment/exp001_partial_validation.json`](environment/exp001_partial_validation.json) for the exact observed values.

## Values recoverable from saved outputs

| Notebook | Recorded values | Missing or uncertain |
|---|---|---|
| `exp001_clean.ipynb` | PyTorch `2.11.0+cu130`; CUDA available; Tesla T4; 14.56 GB reported GPU memory. A later setup check printed Sentence Transformers `6.1.0`, Datasets `5.0.1`, and PyArrow `23.0.1`. Model ID: `Qwen/Qwen3-Embedding-0.6B`. | Python version and Transformers version were not printed. The install cell upgrades Sentence Transformers and Datasets without exact pins. An earlier pip warning reports PyArrow `25.0.1` before a later `<24` constraint; the explicit later version check reports `23.0.1`, so there was package churn within the notebook history. Exact model commit was not saved. |
| `exp002_clean.ipynb` | PyTorch `2.11.0+cu130`; CUDA `13.0`; Tesla T4. Model ID: `BAAI/bge-m3`. | Python and Python package versions were not printed. Exact model commit was not saved. |
| `003exp_clean.ipynb` | Python `3.13.15`; PyTorch `2.11.0+cu130`; CUDA available; Tesla T4. Model ID: `BAAI/bge-m3`. The notebook constrains `huggingface_hub` to `>=0.25.0,<2.0` but does not record the installed version. | Transformers and other package versions were not printed. Exact model commit was not saved. |

All three notebook metadata records say `gpuType: T4`, and the saved runtime outputs also report Tesla T4. Treat that as a historical observation, not a requirement or a guarantee about a future Colab session.

The model-loading calls use repository IDs without a pinned `revision`. That means the exact model snapshot used for the original scores cannot be recovered from these notebooks alone. A future reproducibility run should record the resolved full commit hash and pin that revision in every model/tokenizer load. Hugging Face accepts a full commit hash as a revision. See the [Hugging Face download guide](https://huggingface.co/docs/huggingface_hub/main/guides/download).

## Capture a fresh runtime for your repository

Run this cell in each notebook after its package-install cell and after Google Drive is mounted. Replace `EXPERIMENT_ID` with a distinct value for each notebook. It writes a JSON snapshot under the existing Drive results folder; copy that JSON into your repository under `environment/` after checking it.

```python
from datetime import datetime, timezone
from importlib.metadata import PackageNotFoundError, version
from pathlib import Path
import json
import platform
import sys
import torch

EXPERIMENT_ID = "replace_with_exp001_qwen"  # use a different name per notebook
packages_to_record = [
    "sentence-transformers",
    "transformers",
    "datasets",
    "pyarrow",
    "huggingface-hub",
    "numpy",
    "pandas",
    "scikit-learn",
    "scipy",
]
packages = {}
for package in packages_to_record:
    try:
        packages[package] = version(package)
    except PackageNotFoundError:
        packages[package] = None

environment = {
    "experiment_id": EXPERIMENT_ID,
    "captured_at_utc": datetime.now(timezone.utc).isoformat(),
    "python": sys.version,
    "platform": platform.platform(),
    "torch": torch.__version__,
    "torch_cuda_build": torch.version.cuda,
    "cuda_available": torch.cuda.is_available(),
    "gpu": torch.cuda.get_device_name(0) if torch.cuda.is_available() else None,
    "gpu_memory_bytes": (
        torch.cuda.get_device_properties(0).total_memory
        if torch.cuda.is_available()
        else None
    ),
    "packages": packages,
}

output_dir = Path("/content/drive/MyDrive/maxmin_research/results/environment")
output_dir.mkdir(parents=True, exist_ok=True)
output_path = output_dir / f"{EXPERIMENT_ID}.json"
output_path.write_text(json.dumps(environment, indent=2), encoding="utf-8")
print(json.dumps(environment, indent=2))
print(f"Saved: {output_path}")
```

## Pin the model snapshot too

After loading a model, print and save its resolved commit:

- `SentenceTransformer` model: `print(model[0].auto_model.config._commit_hash)`
- Transformers `AutoModel`: `print(model.config._commit_hash)`

Use the printed full commit hash as `revision="..."` in the corresponding `SentenceTransformer.from_pretrained` / `SentenceTransformer(...)` or `AutoModel.from_pretrained` and tokenizer calls. Record the model ID and hash in the environment JSON or a small `model_revisions.json`. For `exp002`, the loaded SentenceTransformer variable may be named `bge_model`; use that variable in the first check. For the other notebooks, check the variable used by the actual model-loading cell.

Do not replace historical values with a fresh runtime snapshot. Keep the old values labeled as historical, then commit the new snapshot with the release whose results it describes. If an exact old model commit cannot be recovered from the original Colab cache or logs, state that limitation and use a pinned revision for any new rerun.
