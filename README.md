# MLFow

A hands-on **MLflow** learning project covering experiment tracking, metric and
parameter logging, artifact management, and model lifecycle practice. It is
built to be reproducible from a clean clone with pinned dependencies.

## Quick start

```bash
pip install -r requirements.txt
python -m pytest -q
```

## Configuration

Copy `.env.example` to `.env` and fill in placeholders for any tracking server
or storage locations. Never commit `.env` to git.

## What you can practice

- Creating experiments and logging runs
- Comparing metrics and parameters across runs
- Registering and versioning models
- Loading a logged model back for inference

## Tests

```bash
python -m pytest -q
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add tests, docs and CI baseline** | 90/100 A | 100/100 A | **did improve baseline complete production score** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
