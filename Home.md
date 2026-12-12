# Databricks CaseOps Lakehouse

**An incident report names four affected systems. A local extraction returned ten. The file still passed validation.**

I built this pipeline to follow a document from the source file to the record another team receives. When the result looks plausible, a reviewer needs a way to ask where each value came from. The extra six entries in this sample were lines from the incident timeline.

## Follow one document

| Source | Extracted record | Routing decision |
| --- | --- | --- |
| [Read the payment incident](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/incident_report_sample.md) | [Check the four expected systems](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/expected_silver_incident_report.json) | [Inspect the expected incident route](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/expected_gold_incident_report.json) |

Those two JSON files are reference examples. The [walkthrough](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Walkthrough) runs the local extractor so you can compare its actual output with the references.

## What happens when the source is unclear?

An unknown document goes to review. Its [quarantine record](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/blob/main/examples/quarantine_gold_record.json) has no export path. A reviewer can request another extraction and preserve the original decision.

The [architecture guide](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Architecture) explains the three retained records, how to trace a review and which delivery checks ran in Databricks. It also shows where the file format differs from the one the companion Bedrock project accepts.

[Repository](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse) · [Walkthrough](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Walkthrough) · [Architecture](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse/wiki/Architecture)
