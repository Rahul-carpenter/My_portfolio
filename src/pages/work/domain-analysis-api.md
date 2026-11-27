---
layout: ../../layouts/CaseStudy.astro
title: An API gateway with 8 microservices
summary: Checking one suspicious domain takes many lookups. I containerized the API gateway and its 8 services, set up their deployment, and made the parked-domain check faster and more accurate.
metric: 8 services
metricLabel: behind one API gateway
stack: [Python, FastAPI, Docker Compose, GitHub Actions, asyncio]
order: 3
---

## The problem

To judge whether a domain is dangerous, an analyst needs its WHOIS record, blacklist status, SSL certificate, history, page content and whether it is just a parked page. Each of those is its own service behind one API gateway.

## What I did

- **Containerized the whole API.** I wrote the Docker images for the gateway and its 8 services and run them with Docker Compose on their own server.
- **Deploys you can trust.** CI builds only the service that changed, tags the image with its commit, checks its health after starting and rolls back automatically on failure.
- **Live SSL certificate data.** I added a live SSL certificate lookup to the full analysis and to the hosting report.

<div class="flow"><span>client</span>→<span>API gateway</span>→<div class="group"><span>full analysis</span><span>WHOIS</span><span>blacklist</span><span>SSL certificate</span><span>history</span><span>web intel</span><span>deep intel</span><span>parking</span></div></div>

## The parked-domain check

A parked domain is registered but shows only ads or a "for sale" page. Phishing sites often start out parked, so this check runs on a lot of domains. I own this service (async Python) and made it:

- **Faster:** identical requests that arrive at the same time now share one lookup (single-flight), even across server workers.
- **Steadier:** every outside call has a bounded timeout, and errors are cached briefly so one slow site cannot pile up work.
- **More accurate:** I fixed rules that mislabelled sites both ways (live login pages marked parked, parking marketplaces marked live) and added the signatures of common parking providers.

## What I learned

With many small services, the boring parts matter most: one way to build, one way to deploy, and a health check that decides whether a release stays.
