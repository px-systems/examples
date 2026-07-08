# px-systems/examples

End-to-end walkthroughs for [PX](https://px.app), the parallel execution CLI.

Each subdirectory is a self-contained project: code, per-cloud spec files, and a README that walks through running it locally and on a cluster.
Every walkthrough runs on **GCP or AWS**: pick your cloud with the matching `--spec-file` (`px.gcp.yaml` or `px.aws.yaml`).
New to PX?
Start with the [Quick Start](https://px.app/docs/quick-start), then come back here for runnable scenarios.

## Walkthroughs

- [`python-sha256sum-images`](python-sha256sum-images/): hash NASA Artemis II images in parallel, locally then on a cluster.
  Stdlib Python, zero deps.
- [`python-jpg-to-jxl`](python-jpg-to-jxl/): convert NASA Artemis II images to JPEG XL in parallel, bring-your-own-bucket on a cluster.

## More coming

More languages on the way (bash, Go, etc.), more clouds, plus use cases like writes to storage, larger datasets, long-running jobs, cron jobs, and stream jobs.

We are just getting started!
