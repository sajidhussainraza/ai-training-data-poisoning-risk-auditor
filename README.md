<p align="center">
  <img src="assets/banner.svg" alt="AI Training Data Poisoning Risk Auditor banner" width="1280">
</p>

<h1 align="center">AI Training Data Poisoning Risk Auditor</h1>

<p align="center"><strong>Audit declared training-data pipelines for poisoning risk: source provenance, label integrity, deduplication, anomaly screening and dataset versioning. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Poison the data, own the model. Audit the supply line. This tool turns a declared data pipeline posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ai_training_data_poisoning_risk_auditor.py examples/sample-hardened.json
python3 ai_training_data_poisoning_risk_auditor.py examples/sample-exposed.json --format json
python3 ai_training_data_poisoning_risk_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 ai_training_data_poisoning_risk_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "data_pipelines": [
    {"id": "data-pipeline-1", "criticality": "critical",
     "source_provenance_tracked": true, "label_integrity_checked": false}
  ]
}
```

Each data pipeline declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `source_provenance_tracked` | critical | 20 | Dataset source provenance not tracked |
| `label_integrity_checked` | critical | 16 | Label integrity not checked |
| `anomaly_screening_applied` | high | 14 | No poisoning anomaly screening |
| `deduplication_done` | high | 10 | Deduplication not done |
| `dataset_versioning` | high | 12 | Datasets not versioned |
| `contributor_access_controlled` | medium | 10 | Contributor access uncontrolled |
| `holdout_canary_tests` | medium | 12 | No canary or holdout tests |
| `lineage_to_model_recorded` | low | 6 | Data-to-model lineage not recorded |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
