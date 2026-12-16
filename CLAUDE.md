# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Internal PANW account research for **Lambda AI** (GPU cloud), used by a sales engineer for technical enablement and firewall positioning.

**Deployed publicly:** pushed to the public repo `github.com/mvu-panw/lambda_research` (branch `main`). `.github/workflows/pages.yml` publishes only `site/` to GitHub Pages on every push to `main`. The repo itself (including `corpus/` and `CLAUDE.md`) is public too, so the user chose to publish knowing the positioning is visible to anyone. One-time manual step: Settings → Pages → Source = "GitHub Actions".

`Palo Alto Networks Resources/` (1.4 GB of public PANW PDFs) is gitignored as local reference only. Adding it would need Git LFS, because some files are close to GitHub's 100 MB limit.

`fortinet resources/` (FortiOS 7.6.8 Admin Guide, Fortinet product matrix, `fortibleed.pdf`) is also gitignored and kept as local competitive reference for the FortiGate incumbent. The admin guide is 148 MB, which is over GitHub's limit, so never commit it. Use `pdftotext` or the `pages` parameter instead of reading it whole.

## Layout

| Path | What |
|---|---|
| `.github/workflows/pages.yml` | GitHub Pages deploy (copies `site/` → `_site`) |
| `site/` | Static 11-page front end: `index`, `global-strategy`, `architecture`, `nvidia-gear`, `identity`, `estate-mapping`, `positioning`, `xdr-pov`, `production-ngfw`, `resources`, `easm-report`. `easm-report` and `production-ngfw` each embed an access-restricted Drive PDF (`/preview` URL); `estate-mapping` and `positioning` each embed an access-restricted Google Sheet (`/edit?rm=minimal`). Every embed has an open-in-new-tab fallback |
| `corpus/research/*.md` | Hand-collected evidence the crawler can't get (DNS, Ashby job posts, SafeBase trust-portal control text), dated in the filename |
| `corpus/{docs,blog,site}/*.md` | Plain-text crawl of docs.lambda.ai and lambda.ai (from sitemaps). Grep this before searching the web. |
| `corpus/github/<org>.json` | Repo listings for `lambdal` and `LambdaLabsML` (stars, description, last push) |
| `corpus/sources.csv` | url, title, local file, fetched_at for every crawled page |
| `tools/crawl.py` | Stdlib-only crawler (robots.txt respected, 1 req/s) |
| `Lambda *.pdf` | Mike's own topology diagrams. Copies and PNG renders live in `site/assets/diagrams/`. |
| `Lambda_PANW_Security_Overview.pptx` | Untracked deck. Not linked from `site/`. The repo is public, so ask before committing it. |
| `Red_Hat_OpenStack_Platform-16.1-Networking_Guide-en-US.pdf` | Untracked, not gitignored (2 MB public Red Hat doc). Source for the section numbers cited in the Architecture page's OVN analysis. Use `pdftotext -layout` to search it. Ask before committing it. |
| `xdr_pov/` | **Gitignored, internal.** Cortex XDR POV working files (plan and internal progress tracker). Never copy their content into `site/`, `corpus/`, or this file: the repo is public. `site/xdr-pov.html` holds only a "Launch XDR POV tenant" button and access-restricted embeds of two POV sheets (Drive-hosted `.xlsx` files, so they embed via `/preview`). |

## Commands

```bash
python3 -m http.server 8080 --directory site    # preview the site
python3 -I tools/crawl.py --github              # refresh corpus (skips files that already exist; delete a file to refetch it)
pdftoppm -png -r 150 "Lambda 1-Click Clusters.pdf" site/assets/diagrams/1cc   # re-render a diagram after editing the PDF
```

To crawl a new source, add its sitemap to `SITEMAPS` or an org to `GITHUB_ORGS` at the top of `tools/crawl.py`.

`crawl.py` sends a generic User-Agent; set `CRAWL_CONTACT` in the shell if a site needs a contact address (never hard-code one: the repo is public). It skips existing files, so to check cited pages for changes, re-fetch them to a scratch dir and diff.

`crawl.py` fetches with `curl` via subprocess on purpose: the python.org Python on this Mac has no CA bundle, so `urllib` fails TLS verification. Don't "fix" this by disabling verification.

## Site conventions

- **The UI is copied from `~/ai_sec_by_design`** (Prisma AIRS look: cyan/purple gradient, Inter font). `site/assets/css/styles.css` is that file unchanged, plus a block at the end marked "Lambda account site additions" (`.tag-*` confidence pills, `.prose`, `.two-col`, `.link-grid`/`.link-card`, `.table-wrap`, mobile nav wrap, and `.stat-row`/`.timeline` ported from `~/nebius` for the Global Strategy page). Tables reuse the template's `.scoreboard-table`.
- **No templating:** nav and footer are copy-pasted into all 11 pages. Edit all 11 files when changing nav. Top-level `.nav-links` lists the *other* pages (Home appears on every page except `index.html`). The **Current Architecture and Estate** dropdown (`.nav-dropdown`, CSS-only: opens on `:hover`/`:focus-within`) always lists all four subpages (`architecture`, `nvidia-gear`, `identity`, `estate-mapping`). On a subpage, its own link gets `class="active" aria-current="page"` and the `.nav-dropdown` gets `active`.
- Stylesheet is linked as `styles.css?v=3`. Bump it on every page together after CSS edits.
- **Every factual claim carries a source link and a confidence tag**: `tag-confirmed` (Lambda-owned page, Lambda job post, or a primary regulatory filing such as an SEC S-1), `tag-reported` (third-party or secondhand), `tag-inferred` (our reasoning). PANW performance numbers come from reseller-hosted datasheet mirrors and are flagged as needing confirmation against official datasheets.

## Key account facts (verified in corpus, Oct 2026)

- Private Cloud perimeter/VPN is **Fortinet FortiGate** with FortiClient SSL-VPN (`corpus/docs/docs.lambda.ai__private-cloud__accessing-private-cloud.md`). Job posts corroborate it (Senior Network Engineer: NGFW "e.g. Fortigate"; SDN role automates NGFW policy).
- 1CC: 16–512 H100/B200, Quantum-2 400G IB (3,200 Gb/s per node), 2×100G Ethernet per node, shared DIA (`docs.lambda.ai__public-cloud__1-click-clusters.md`).
- Lambda Cloud's own firewall is L3/L4 port/CIDR only, 100 global rules per workspace (`docs.lambda.ai__public-cloud__firewalls.md`).
- Vera Rubin NVL72 (H2 2026) ships with BlueField-4, Spectrum-6, ConnectX-9 (`corpus/site/lambda.ai__vr-200.md`).
- Lambda runs BlueField DPUs in zero-trust mode and owns them; its provisioning runs on the DPU (`corpus/blog/lambda.ai__blog__lambda-bare-metal-instances.md`). Any AIRS-on-DPU pitch is a platform sale to Lambda.
- Private Cloud product page now redirects to `lambda.ai/superclusters`; Lambda also sells air-gapped Superclusters to DoD (`lambda.ai/government`).
- Positioning logic: firewalls go north-south only (DIA edge, mgmt, OOB) and never in the IB/RoCE GPU fabric. Current picks (`site/positioning.html`, mirrored in `index.html`): PA-5580 for Private Cloud perimeter and shared cloud edge, PA-5540 for Lambda Management Networks (LMN) Large, PA-5510 for LMN Small, PA-1410 for OOB, PA-3430 for in-band management, Prisma AIRS on BlueField-4 for the GPU host edge. PA-5510 (launched Oct 16, 2026; 2RU, 6×100G, PAN-OS 12.2.2+) hardware specs come from the public PA-5500 Hardware Reference; its throughput is not yet published. AIRS on BlueField-4 is roadmap; today's BlueField-3 version is designed for ~1–5 Gbps, so position it for inference and head nodes, not training.
- Identity (`site/identity.html`, evidence in `corpus/research/identity-2026-11.md` and `refresh-2026-11-16.md`): Google Workspace is confirmed (MX/SPF). **Okta is confirmed** as the workforce IdP by the Oct 2026 Workday Integration Architect post (Workday → Okta JML, access provisioning through Lumos; stack also lists NetSuite, Workato, BigQuery). Which tenant (`lambda.okta.com` IE vs `lambdal.okta.com` Classic) is production is still `tag-inferred`. Trust-portal SOC 2 text confirms MFA on the IAM platform, HR-driven provisioning, and only *annual* access reviews. The Enterprise Security job post (Sep 2026) lists contractor/BYOD access, AI-agent data controls, and privileged access as the roadmap.
- Lambda Cloud IAM/RBAC launched Nov 4, 2026 (`corpus/blog/lambda.ai__blog__lambda-cloud-iam-rbac.md`): roles, groups, service identities with expiring keys. Before that every API key had its owner's full access; the docs still say so, and legacy personal keys stay live until deleted. Console SSO (SAML/OIDC) is 1CC-only, by invitation, with JIT provisioning and no documented SCIM.
- Global (`site/global-strategy.html`, evidence in `corpus/research/global-2026-11-16.md`): Lambda is North America-first. Non-US sites with Lambda's own staff are a live 142 MW Quebec campus (10k+ Blackwell Ultra on CPO; the operator is unnamed and possibly QScale Q01, which is `tag-inferred`) and a Querétaro, Mexico colo fit-out. The On-Demand docs list 5 non-US regions (Tokyo, Osaka, India, Germany, Israel) with no disclosed scale. All security roles are US-based. Mubadala-led rounds are `tag-reported` only. This page mirrors the Nebius `us-strategy.html` structure. As of the Dec 3 refresh (`corpus/research/refresh-2026-12-03.md`): there are 15 On-Demand regions (us-west-4 S. California added) and 105 Ashby roles, 3 of them non-US (Quebec 1, Querétaro 2). The Dublin optical role was re-posted to Bellevue/SF under the same posting ID, so Dublin is no longer a signal.
- Tenant SDN (`site/architecture.html` "Tenant SDN: OVN and the edge", evidence in `corpus/research/ovn-edge-2026-12-01.md`): the SDN job post names "OpenStack Neutron, OVN, or similar" only as example experience, so "Lambda runs OVN" is `tag-inferred`. The page's OVN analysis cites the RHOSP 16.1 Networking Guide by section number. OVN provides security groups and gateway NAT, not edge inspection, so never present it as Lambda's edge security. The edge is FortiGate.
- Anthropic (`corpus/research/refresh-2026-12-03.md`): Anthropic's S-1/A (Nov 10, 2026) is the primary source. It discloses ~$41.3B of Lambda commitments through 2034. The Aug 2026 piece (~$34.9B) is terminable by either party because Lambda missed the facility-lease date, though no notice has been given. Linking it to Hut 8's Beacon Point (~350 MW, Nueces County TX, NVIDIA lessee) is `tag-reported` only. The $4B round at $14.5B pre-money (Blackstone/Coatue, Oct 2026) is `tag-reported`, with no close as of Dec 3.
- Incident check (`corpus/research/incident-check-2026-11-30.md`): as of Nov 30, 2026 there is no public Lambda security incident. Fireworks AI's Oct 2026 breach came through an *unnamed* cloud provider. Never attribute it to Lambda; the site and repo are public.
- Lambda moved to `lambda.com` on Nov 5, 2026; `lambda.ai`, `docs.lambda.ai`, `cloud.lambda.ai`, and `trust.lambda.ai` redirect. Official domains list: `corpus/site/lambda.ai__site-and-email-domains.md`. Sitemaps now list `lambda.com` URLs; `crawl.py`'s `slug()` maps them back to `lambda.ai__` filenames so the corpus doesn't duplicate. Corpus filenames and site links still use the `.ai` URLs; they redirect. The trust portal is SafeBase; its Auth0/Drata strings belong to SafeBase, not Lambda.

## Research tooling

**PANW fact-checking.** `/panw <question or claim>` (`.claude/skills/panw/`) validates PANW product facts, and the `panw-researcher` subagent (`.claude/agents/`) handles multi-page questions. Both use the shared search engine in `~/palo_guide/expert` (SQLite FTS5 over ~47k crawled docs.paloaltonetworks.com and cortex-docs pages plus the palo_guide PDFs). The corpus is not copied here: it is ~575 MB and this repo is public. `.mcp.json` registers the Cortex GitBook MCP server (`cortex-docs`) as a live fallback. To refresh the XDR slice of the corpus:

```bash
cd ~/palo_guide/expert
.venv/bin/python crawl.py --site cortex --product cortex-xdr,cortex-xdr-agent,linux-kernel-versions,xdr-api --refresh
.venv/bin/python index.py
```


Lambda's job board is readable without JS at `https://api.ashbyhq.com/posting-api/job-board/lambda` (`descriptionPlain` per job). Okta tenant existence: `https://<name>.okta.com/.well-known/okta-organization` returns JSON only for real tenants.

For larger or JS-heavy crawls, use Firecrawl or crawl4ai. `gh` is not installed, so use the GitHub REST API (`api.github.com/orgs/<org>/repos`). Use WebSearch/WebFetch for press, funding, and PANW datasheets.
