# Ultimate Data Pipeline

This repository preserves the original Mastodon, Kafka, Flink and Ollama experiment.
For the maintained support-ticket project, start with the
[public walkthrough](https://ultimate-data-pipeline-realtime.pages.dev/walkthrough/).

The successor repositories are private. Access is required to run the code.

- `ultimate-data-pipeline-realtime` covers ingestion, validation, decisions, alerts and change data capture.
- `ultimate-data-pipeline-batch` turns those events into daily reports. It can also run independently with synthetic data.

The [batch guide](https://ultimate-data-pipeline-realtime.pages.dev/v2-batch/)
explains how the two projects share data. The original code and diagram remain
here for historical reference.

## Original workflow

![Original pipeline from Mastodon through streaming and analytics services](resources/Project%20DE%20-%20Workflow.png)
