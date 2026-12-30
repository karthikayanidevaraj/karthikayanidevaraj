# Karthikayani Devaraj

I’m a data science master’s student and research assistant at Boston University. I work with speech recordings to study cognitive aging. Before BU, I investigated network incidents at Sify Technologies.

I’m interested in full-time data engineering and applied machine learning roles. My projects explore what happens when data arrives malformed, changes hands or needs to be deleted.

[LinkedIn](https://www.linkedin.com/in/karthikayani/) · [Data engineering case study](#the-epidemic-engine)

## Selected work

### [ForgetMeRAG](https://github.com/karthikayanidevaraj/ForgetMeRAG) · Python, ChromaDB

Can a chatbot repeat something it was asked to forget? Athila Koli and I traced documents through embeddings, metadata and cached answers. In our synthetic tests, both baselines returned the deleted fact on every repeated cached question. Our system returned it on none of those trials and recovered all 60 interrupted deletions.

[Experiments and limitations](https://github.com/karthikayanidevaraj/ForgetMeRAG#headline-results) · [Local demo](https://github.com/karthikayanidevaraj/ForgetMeRAG#live-demo)

### [Amyloid PET quantification](https://github.com/JimmyToluene/MYGO-Centiloid) · 3D ResNet-18

**First place, amyloid PET challenge at BU’s MedAI Hackathon.** Our team estimated amyloid burden from 3D brain scans collected with different radiotracers. Our model achieved the lowest mean absolute error on the challenge leaderboard, **11.79 Centiloids**.

### The Epidemic Engine

**Apache Kafka · Python · Tekton**

Our three-person team built a streaming pipeline for six types of public health events. I defined the event schemas, identity rules and duplicate handling policy, and implemented the reusable Python validation logic.

The central design question was how to keep a malformed record from interrupting downstream processing while preserving enough information to investigate it. Our pipeline sent valid records on for enrichment and routing. Invalid records went to a separate Kafka topic with the reason for rejection and their original location.

| Illustrative input | Decision | Why it matters |
|---|---|---|
| A clinic visit with all required fields and a valid timestamp | Forward for enrichment and routing | Consumers can rely on a consistent event structure. |
| The same visit with a missing timestamp | Quarantine with a reason and source position | An operator can trace the record without searching the entire stream. |

Our team completed two end-to-end pipeline runs. This summary uses illustrative examples and keeps the shared course repository private.

### [Skin tone representation in dermatology images](https://github.com/karthikayanidevaraj/dermatology-ai-bias-analysis) · pandas, Matplotlib

I compared diagnosis labels across **656 images**. Each Fitzpatrick group represented about a third of the dataset, yet the proportion labeled malignant varied by **7.5 percentage points**. The analysis shows how that difference can affect group-level accuracy even for a classifier that makes the same prediction every time.
