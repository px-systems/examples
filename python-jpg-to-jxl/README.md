# python-jpg-to-jxl

Convert NASA Artemis II images in parallel: locally across CPU cores, then on a cluster.
Runs on GCP or AWS: pick your cloud via the matching `--spec-file`.

New to PX?
The [Quick Start](https://px.app/docs/quick-start) walks through installing the CLI, authenticating with your cloud, and running your first parallel job.

## What this does

`jpg-to-jxl.py` reads file paths (from argv or stdin), converts them to jxl, and prints a structured log line like `in=... | out=... | log=...`.
We run it across 50 high-resolution Artemis II images that NASA released to the public domain.
Locally, you'll see parallelism across your CPU cores.
On a cluster, the same command spreads the work across worker nodes.

## Before you start

- PX installed.
- To bring up a cluster, configure your cloud credentials: `gcloud` with an active project (GCP), or the AWS CLI with credentials and a default region (AWS).
- Downloading the sample data needs no credentials (the bucket is public).

## Get the data locally

You can run with local data using PX's public bucket with NASA Artemis II images.
Download the samples into `./images/`. Pick your cloud:

### GCP

```bash
mkdir -p images && gsutil -m cp 'gs://px-public-examples-dev/artemis-2-sample/*' images/
```

If you prefer `rclone` (cross-cloud workflows):

```bash
rclone copy :gcs,anonymous=true:px-public-examples-dev/artemis-2-sample/ images/
```

### AWS

```bash
mkdir -p images && aws s3 sync s3://px-systems-public-examples-dev/artemis-2-sample/ images/ --no-sign-request
```

If you prefer `rclone` (cross-cloud workflows):

```bash
rclone copy :s3,provider=AWS,region=us-east-2:px-systems-public-examples-dev/artemis-2-sample/ images/
```

## Run locally

Convert everything in `./images/` across four parallel tasks:

```bash
# Install System Dependencies
apt-get install libmagickwand-dev
# Install python Dependencies
uv sync
# Find and convert images
find images/ -type f | px run -p 4 './.venv/bin/python3 jpg-to-jxl.py'
```

## Run on a cluster with your images

This example runs against your own bucket. Fill in `<REPLACE-WITH-YOUR-BUCKET-NAME>` in the spec file for your cloud, `px.gcp.yaml` or `px.aws.yaml`.

### GCP

Spin up the cluster:

```bash
px cluster up gcp-jpg-to-jxl --spec-file px.gcp.yaml
```

Submit the job:

```bash
# Generate an argument list of the files you want to convert. The cluster
# mounts the bucket as defined inside your file_mounts section in the spec file.
ssh gcp-jpg-to-jxl 'find /<REPLACE-WITH-YOUR-BUCKET-NAME> -name "*.jpg"' > jpg-to-jxl-args
# Submit the job
px job submit -c gcp-jpg-to-jxl -a jpg-to-jxl-args -p 4 '.venv/bin/python3 jpg-to-jxl.py'
```

Tear it down when you're done:

```bash
px cluster down gcp-jpg-to-jxl
```

### AWS

Spin up the cluster:

```bash
px cluster up aws-jpg-to-jxl --spec-file px.aws.yaml
```

Submit the job:

```bash
# Generate an argument list of the files you want to convert. The cluster
# mounts the bucket as defined inside your file_mounts section in the spec file.
ssh aws-jpg-to-jxl 'find /<REPLACE-WITH-YOUR-BUCKET-NAME> -name "*.jpg"' > jpg-to-jxl-args
# Submit the job
px job submit -c aws-jpg-to-jxl -a jpg-to-jxl-args -p 4 '.venv/bin/python3 jpg-to-jxl.py'
```

Tear it down when you're done:

```bash
px cluster down aws-jpg-to-jxl
```
