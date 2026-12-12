# Find the six extra systems

In the [sample incident](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/incident_report_sample.md), 42 minutes pass between detection at 09:42 UTC and service restoration at 10:24 UTC. A reviewer needs to know which systems were affected. Read the four names under **Affected Systems** before running the example.

## 1. Run one report locally

Start in a fresh checkout of [the repository](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse) with Python 3.10 or later. These shell commands use a local virtual environment and the rule-based extractor. The pipeline writes to `output/` and needs no Databricks account.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python src/pipelines/ingest_bronze.py \
  --input examples/incident_report_sample.md \
  --document-class-hint incident_report --source-system local_dev
.venv/bin/python src/pipelines/extract_silver.py --input-dir output/bronze
.venv/bin/python src/pipelines/classify_gold.py \
  --input-dir output/silver --bronze-dir output/bronze \
  --report-dir output/reports --bundle-dir output/reports \
  --delivery-dir output/delivery --review-queue-dir output/review_queue
```

## 2. Compare the source, extraction and export

Use the same checkout. This read-only check expects exactly one run. It stops if it encounters multiple records rather than silently choosing one.

```bash
.venv/bin/python - <<'PY'
import json
from pathlib import Path

def read_one(folder):
    path, = Path(folder).glob("*.json")
    return json.loads(path.read_text())

bronze = read_one("output/bronze")
silver = read_one("output/silver")
gold = read_one("output/gold")
export = read_one("output/gold/exports/incident_management")
reference = json.loads(Path("examples/expected_silver_incident_report.json").read_text())

assert len({r["document_id"] for r in (bronze, silver, gold, export)}) == 1
assert bronze["bronze_record_id"] == silver["bronze_record_id"] == gold["bronze_record_id"]
assert silver["extraction_id"] == gold["extraction_id"]
assert export["extracted_fields"]["incident_id"] == "INC-2025-042"

expected = reference["extracted_fields"]["affected_systems"]
actual = silver["extracted_fields"]["affected_systems"]
assert actual == export["extracted_fields"]["affected_systems"]
print("Expected", len(expected), "Extracted", len(actual))
print("Validation", silver["validation_status"], "Export ready", gold["export_ready"])
for item in actual:
    if item not in expected:
        print("Unexpected entry", item)
PY
```

## 3. Locate the first wrong value

| In the reviewed local run | What this tells us |
| --- | --- |
| Four expected systems, ten extracted | Six entries crossed the section boundary. The first starts with a 09:42 UTC timestamp. |
| The same list in Silver and the export | The error was already present before routing. |
| Silver status `valid`, Gold export ready | The list satisfied the existing checks. A timeline sentence is also a string. |

Look for `_extract_affected_systems` in the [local extractor](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/src/pipelines/extract_silver.py). It skips headings while collecting entries, so the following section can still contribute text. The collection stops at ten items.

My regression test would require the four exact names from the reference, in order, and reject any timeline text. The local result describes this rule-based implementation. Databricks AI Functions use a different extraction path.

[Home](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki) · [Follow a review decision](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Architecture)
