# Where a case can stop

I kept three records so a reviewer can trace an error back to the stage that introduced it. The same document identifier follows the source through the pipeline.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/databricks-caseops-lakehouse/13de8c05faeb483dd965d6eca724d7a353c45d06/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/databricks-caseops-lakehouse/13de8c05faeb483dd965d6eca724d7a353c45d06/docs/visuals/workflow.svg" alt="Bronze, Silver and Gold keep the source traceable. Eligible records can leave the lakehouse. Exceptions go to review.">
</picture>

| Stage | What it preserves | Question to ask |
| --- | --- | --- |
| [Bronze](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/src/pipelines/ingest_bronze.py) | Source metadata, parsed content and the Bronze record identifier | Did the parser recover the relevant section? |
| [Silver](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/src/pipelines/extract_silver.py) | Extracted fields, the previous record identifier and validation results | Does each field agree with the source? |
| [Gold](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/src/pipelines/classify_gold.py) | Classification, routing, references to the earlier records and export eligibility | Should another team receive this case? |

The [evaluation plan](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/docs/evaluation-plan.md) checks parsing, extraction, classification and traceability separately. A correct route can still carry an inaccurate field.

## Follow a document through review

The [quarantine example](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/quarantine_gold_record.json) shows what happens to an unknown document. Its Gold record remains available with `export_ready` set to false and `export_path` set to null.

A separate set of examples shows what a reviewer can do next.

1. Find the document and the reason it stopped in the [review queue](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/expected_review_queue.json).
2. In the [review decision](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/expected_review_decision.json), the reviewer recognises an FDA warning letter and requests another extraction.
3. Match the decision identifier to `linked_decision_id` in the [reprocessing request](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/expected_reprocessing_request.json). The request supplies a document type hint and retains the original run identifier. A later result would be needed to confirm that the second extraction worked.

## What delivery checks establish

| Evidence | Scope |
| --- | --- |
| [Local delivery validation](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/docs/delivery-runtime-validation.md) | The pipeline prepares an event and a proposed Delta Share. The local validation status is `not_provisioned`. |
| [Personal Databricks workspace](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/ROADMAP.md) | The producer passed 21 of 21 runtime checks, including share visibility and source-table queries. |
| [Bedrock input example](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/tests/fixtures/databricks_gold/sample_gold_payload.json) | The receiver expects a versioned batch with a `records` array, a retrieval query and linked source identifiers. It rejected the unchanged single-document incident export in a local check. |

The next test would map one export into the receiving format, verify that the source identifiers survive, and read back a case brief from the receiving system. That would supply evidence of delivery across the two projects.

[Home](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki) · [Run the incident example](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Walkthrough)
