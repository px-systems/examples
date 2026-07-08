# python-sha256sum-images

Hash NASA Artemis II images in parallel: locally across CPU cores, then on a cluster.
Zero deps, stdlib Python.
Runs on GCP or AWS: pick your cloud via the matching `--spec-file`.

New to PX?
The [Quick Start](https://px.app/docs/quick-start) walks through installing the CLI, authenticating with your cloud, and running your first parallel job.

## What this does

`sha256sum.py` reads file paths (from argv or stdin), computes the SHA-256 of each file, and prints `<hex>  <path>` lines in `sha256sum`-compatible format.
We run it across 50 high-resolution Artemis II images that NASA released to the public domain.
Locally, you'll see parallelism across your CPU cores.
On a cluster, the same command spreads the work across worker nodes.

## Before you start

- PX installed.
- To bring up a cluster, configure your cloud credentials: `gcloud` with an active project (GCP), or the AWS CLI with credentials and a default region (AWS).
- Downloading the sample data needs no credentials (the bucket is public).

## Get the data locally

Download the sample into `./images/`. Pick your cloud:

### GCP

```bash
mkdir -p images && gsutil -m cp 'gs://px-public-examples-dev/artemis-2-sample/*' images/
```

The glob (`*`) drops every object into `images/` without nesting an `artemis-2-sample/` subdir locally.

If you prefer `rclone` (cross-cloud workflows):

```bash
rclone copy :gcs,anonymous=true:px-public-examples-dev/artemis-2-sample/ images/
```

### AWS

```bash
mkdir -p images && aws s3 sync s3://px-systems-public-examples-dev/artemis-2-sample/ images/ --no-sign-request
```

`--no-sign-request` reads the public bucket anonymously, no credentials needed.

If you prefer `rclone` (cross-cloud workflows):

```bash
rclone copy :s3,provider=AWS,region=us-east-2:px-systems-public-examples-dev/artemis-2-sample/ images/
```

## Run locally

Hash everything in `./images/` across four parallel tasks:

```bash
find images/ -type f | px run -p 4 'python3 sha256sum.py'
```

The output is in `sha256sum`-compatible format, so you can pipe it through `sha256sum -c` to verify later.

## Run on a cluster

This example ships a spec file per cloud (`px.gcp.yaml`, `px.aws.yaml`) because it needs `file_mounts` to access the image bucket.
Run the commands from this directory so `px` finds the spec file.

### GCP

Spin up the cluster:

```bash
px cluster up gcp-sha256sum-images --spec-file px.gcp.yaml
```

Submit the job:

```bash
find images/ -type f | sed 's|^images/|/px-public-examples-dev/artemis-2-sample/|' | px job submit -c gcp-sha256sum-images -p 8 'python3 sha256sum.py'
```

Tear it down when you're done:

```bash
px cluster down gcp-sha256sum-images
```

### AWS

Spin up the cluster:

```bash
px cluster up aws-sha256sum-images --spec-file px.aws.yaml
```

Submit the job:

```bash
find images/ -type f | sed 's|^images/|/px-systems-public-examples-dev/artemis-2-sample/|' | px job submit -c aws-sha256sum-images -p 8 'python3 sha256sum.py'
```

Tear it down when you're done:

```bash
px cluster down aws-sha256sum-images
```

### What the submit command does

The cluster mounts the public bucket at the path defined in the spec file's `file_mounts` block.
The `sed` rewrite swaps the local `images/` prefix for the cluster mount path, so the job reads from the bucket instead of your laptop.
The `-p 8` distributes work across both workers (`num_nodes: 3` = 1 head + 2 workers, so 4 parallel tasks per worker).

## How the spec files work

Two important blocks in each spec file:

- `file_mounts` mounts the public Artemis II bucket read-only on every node.
  GCP mounts `gs://px-public-examples-dev` (`store: gcs`); AWS mounts `s3://px-systems-public-examples-dev` (`store: s3`).
  Since `sha256sum.py` only reads, no write access is needed.
- `setup:` runs once per node at cluster bring-up.
  The base image already ships `python3`, but we install it explicitly so the pattern is visible.
  For any real workload, this is where your system deps go.
