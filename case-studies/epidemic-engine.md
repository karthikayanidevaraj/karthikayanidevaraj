[← Karthikayani Devaraj](../README.md)

# The Epidemic Engine

**How do you keep a stream moving when a record fails validation?**

Our three-person team at Boston University built a pipeline for six types of public health events. I designed the event contracts, defined how to identify duplicates and implemented the reusable Python validation logic. My teammates handled routing, enrichment, duplicate suppression and pipeline integration.

## From one input stream to six output topics

```mermaid
flowchart TD
    A[Kafka input] --> B{Python validation}
    B -->|Invalid| C[Quarantine with reason and source position]
    B -->|Valid| D[Validated events]
    D --> E[Enrich and check for duplicates]
    E -->|Unique within run| F[Route by event type]
    F --> G[Six Kafka topics]
```

Each event type needed its own rules. A visit and a symptom report can belong to the same person without representing the same event. I specified which fields identify an event for each type, so our pipeline could distinguish repeat deliveries from distinct observations.

## A missing timestamp

Consider two synthetic clinic visits. Both pass the same field checks except for the timestamp.

| Input | Decision | Downstream effect |
| --- | --- | --- |
| Visit A has a timestamp with a time zone | Forward for enrichment | The routing stage can send it to the clinic visit topic. |
| Visit B has no timestamp | Quarantine the record | The failure reason and original Kafka position identify where to investigate. |

Substituting the processing time would place a visit in the wrong reporting window if it arrived late. Quarantining the record keeps that uncertainty visible. The tradeoff is that downstream counts exclude the visit until it is corrected and reprocessed.

## What the team tested

| Test | Observed outcome |
| --- | --- |
| Run the validation and routing pipeline twice with Tekton | Both runs completed successfully. |
| Repeat the Spark analytics job over the same source offsets | Both runs produced identical results. |
| Interrupt Redis during an analytics run | The job failed and the previously published snapshot stayed active. A fresh run succeeded after recovery. |

The last test mattered because our analytics results were stored across PostgreSQL and Redis. We staged each new snapshot and checked Redis before making it active. Readers could continue using the previous snapshot during the outage.

## Limits

Duplicate suppression applied within a run. Replaying a stream across runs requires a separate strategy for persistent event identity. A next step would be to test replay after a restart and check that valid events are counted exactly once.

This case study uses illustrative examples. The team's course code and data remain private.
