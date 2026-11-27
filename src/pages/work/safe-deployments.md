---
layout: ../../layouts/CaseStudy.astro
title: Deployments that roll themselves back
summary: I moved 12 production services from hand-managed system services to Docker Compose, with CI that deploys only what changed and puts the old version back if a health check fails.
metric: 12 services
metricLabel: health-checked, automatic rollback
stack: [Docker, Docker Compose, GitHub Actions, Google Cloud, Terraform]
order: 2
---

## The problem

Each service ran as its own system service from its own Python environment, so every service was set up and deployed a little differently. A release that failed had no automatic way back to the previous version.

## What I did

- **One image per service.** I wrote Docker images for 15+ services, each pinned to the package versions production already ran, so the move changed nothing for users.
- **One file describes production.** All 12 long-running services live in one Docker Compose file. Changing a setting there is reviewed in a pull request like any code.
- **Deploy only what changed.** GitHub Actions looks at which folders a commit touched and deploys only those services.
- **Every release is a commit.** Images are tagged with the commit they were built from, so the running version is always known.
- **Health check, then keep or roll back.** After starting the new version, the pipeline waits for its health check. If it fails, the previous image is started again automatically.
- **No stored cloud keys.** CI signs in to Google Cloud through Workload Identity Federation and pushes images to Artifact Registry, so no long-lived key sits in GitHub.
- **Infrastructure as code.** The registry, service accounts, storage buckets and firewall rules are in Terraform, with a plan shown on every pull request and a nightly check for drift.

<div class="flow"><span>git push</span>→<span>GitHub Actions</span>→<span>build image :commit</span>→<span>Artifact Registry</span>→<span>start new version</span>→<span class="ok">healthy: keep</span><span class="bad">failed: roll back</span></div>

## Keeping it running

- **One leader per service.** Services that run scheduled jobs take a PostgreSQL advisory lock, so a second copy (for example a test container) serves pages but never runs the jobs twice.
- **Logs and alerts.** Container logs go to Cloud Logging, with an alert if data ingestion stops.
- **Backups that are proven.** I restored the ClickHouse and PostgreSQL backups in isolated test runs to check they actually work.

## What's next

Moving to Kubernetes (GKE) with Argo CD, so the desired state of every service lives in git. The design and the first pilot service are in progress.
