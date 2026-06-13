# reproduce-distilbert-sst2

A **standalone experiment repo** owned by one team. It reproduces DistilBERT's
SST-2 result by depending on a pinned version of the shared standard
([`eval-lib`](https://github.com/dream-ai-lab/eval-lib)) — it does not fork or
copy it, and nothing here is PR'd back to a central code repo.

```bash
pip install -r requirements.txt          # pulls eval-lib @ v0.1.0 + torch + transformers
python reproduce.py
```

Expected: `accuracy ≈ 0.9106` (paper reports 0.913), `target_passed=True`.

To log to the team's shared MLflow server instead of a local `./mlruns`:

```bash
export MLFLOW_TRACKING_URI=http://<server>:5000     # $env: on Windows
python reproduce.py
```

## How this fits the org

```
eval-lib (central package, pinned)  ──pip install──▶  THIS repo (team-owned)
                                                          │ logs golden record
                                                          ▼
                                                  shared MLflow server
```

- The team writes only `model_fn` in `reproduce.py`.
- The contract lives in `eval_spec.yaml` (pinned dataset + model).
- A **proposal** adds `proposal.py` here and forks the baseline run — still no
  central PR.
- The only time this team touches a central repo is to **add a new metric**
  (PR to `eval-lib`) or **register a new paper spec** (PR to `paper-registry`).
