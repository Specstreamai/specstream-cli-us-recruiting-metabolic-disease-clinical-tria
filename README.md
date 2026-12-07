# US Recruiting Metabolic Disease Clinical Trials CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Clinical Trial Registry v2 Directory** (18,316 total rows across US ClinicalTrials.gov interventional and observational trial lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Recruiting Metabolic Disease Clinical Trials"
```

## Sample Schema

Columns: `nct_id`, `study_title`, `sponsor`, `sponsor_label`, `area_label`, `condition_label`, `phase_label`, `status_label`, `enrollment`, `start_date`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-clinical-trial-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
