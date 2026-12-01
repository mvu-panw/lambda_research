# Lambda security-incident check (Nov 30, 2026)

Question: has Lambda (GPU cloud) had a security incident in the last few days? Sources: Lambda status RSS, web search for news, trackers and Reddit. Result: **no public report of a Lambda security incident** in November 2026 or earlier in the year.

## Lambda status feed (https://status.lambda.com/history.rss, read Nov 30, 2026)

Incidents since Nov 1. None is security-related.

- **Nov 30:** "Egress network connectivity disruption in US-South-3 region." High severity, status Monitoring: a fix has been implemented and Lambda is watching the results.
- **Nov 30:** "Update external routing in LAX01 datacenter." Low severity, Resolved: planned maintenance with no incident.
- **Nov 18:** "Power event impacting us-southeast-1 connectivity." Medium severity, Resolved.
- **Nov 7:** "Service disruption in us-east-3." Medium severity, Resolved: a network equipment fault from about 15:31 to 16:27 UTC.

The only key-related item in the feed is from Sep 10, 2026, "Issue with Cloud Services API Keys": users could not view or create keys, and existing keys were not affected.

## Web search

Searches covered security incidents, breaches, leaked API keys and compromised instances, plus Reddit. Nothing names Lambda Inc. as breached. Most "Lambda" hits are AWS Lambda, Lambda Energy Resources or LambdaTest (now TestMu AI), which are different companies.

## Nearest leads (none tied to Lambda)

### Fireworks AI: breach through a third-party cloud provider (Oct 23-24; disclosed Nov 9-12)

- A third-party cloud provider that hosted Fireworks' R&D machines had a security incident on Oct 23. On Oct 24 the intruder used it to reach Fireworks development machines.
- Exposed data: billing information, resource metadata, and some customers' datasets and incomplete model weights. Notion AI chat transcripts were exposed for <1% of workspaces.
- Fireworks attributes the attack to a financially motivated LLMjacking group.
- **Fireworks has not named the provider.** No outlet links it to Lambda, CoreWeave, Crusoe or Nebius. Do not attribute it to Lambda.
- Sources:
  - https://www.bleepingcomputer.com/news/security/fireworks-ai-discloses-new-breach-after-cloud-provider-hack/
  - https://www.theregister.com/cyber-crime/2026/11/10/fireworks-ai-gets-burned-twice-as-customer-data-exposure-widens/5308722
  - https://techcrunch.com/2026/11/12/cyberattack-on-fireworks-ai-allowed-hackers-to-access-notion-customers-chat-transcripts/

### NVIDIA DCGM Exporter exposure, CVE-2026-47483 (NVIDIA bulletin Jul 28; press Oct 2026)

- Lava scanned the internet between March and May 2026 and found about 2,100 internet-facing DCGM Exporter hosts reporting more than 12,000 GPUs. It also found more than 12,000 exposed node_exporter hosts, which is a separate exposure.
- The exposed hosts are "customer infrastructure across ... Nebius, Voltage Park, Lambda, Northern Data and DigitalOcean." These are tenant-side exposures, not a Lambda breach.
- The CVE is an unauthenticated denial of service through Go `/debug/pprof/` endpoints that crashes GPU monitoring. NVIDIA rates it 8.2 (High). Fixed in DCGM Exporter 4.8.2. Lava tested only in a lab, and no public proof-of-concept has been confirmed.
- Sources:
  - https://www.csoonline.com/article/4233081/exposed-nvidia-gpu-monitors-can-reveal-ai-infrastructure-secrets.html
  - https://helpnetsecurity.com/2026/10/09/nvidia-dcgm-exporter-vulnerability-cve-2026-47483
  - https://nvd.nist.gov/vuln/detail/CVE-2026-47483

### Background

- Invictus IR published an incident-response guide for Lambda Cloud. It notes that an API key gives full programmatic control and that any Member can launch or terminate any instance. This predates or ignores the IAM/RBAC launch of Nov 4, 2026 (see `refresh-2026-11-16.md`).
  - https://www.invictus-ir.com/research/incident-response-in-the-neocloud---lambda-cloud-part-2

## Limits

This check could not see private customer notices, paywalled outlets (The Information) or posts from the last 24-48 hours that are not yet indexed.
