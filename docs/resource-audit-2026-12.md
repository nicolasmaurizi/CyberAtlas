# CyberAtlas Resource Audit — December 2026

**Audit date:** 2026-12-13  
**Scope:** Markdown documentation and external resource metadata  
**Repository:** CyberAtlas

## Counts

| Measure | Before this audit | After this audit |
|---|---:|---:|
| Resource entries | 111 | 198 |
| Unique external URLs | 98 | 183 |
| Resource categories | 10 | 10 |

The catalog gained 87 entries and 85 net unique URLs. Existing category files and the Markdown-only architecture were retained.

## Link verification

Direct HTTP requests from the repository environment failed with a remote-connection error. Targeted web search was available and successfully accessed seven recent research sources used during this audit. No bulk HTTP verification was performed.

| Classification | Count | Notes |
|---|---:|---|
| VERIFIED | 7 | Seven recent research pages or documents were accessed through targeted web search and were relevant to their descriptions. |
| REDIRECTED | 0 | No redirect was established. |
| BROKEN | 0 | No URL was confirmed unavailable. |
| INCONCLUSIVE | 0 | No individual URL returned a blocked or transient response during a URL-level check. |
| NOT_CHECKED | 176 | No successful URL-level access was available for the remaining URLs. |

The `NOT_CHECKED` classification is not evidence that a resource is broken. Access, relevance, pricing, and availability should be reviewed when normal network access is available.

## Free-access verification findings

- Access labels were normalized conservatively using the existing descriptions and provider-facing resource names.
- `Free` is used for public content or projects presented as available without payment; it does not imply a free exam, certificate, hosting plan, or support contract.
- `Freemium`, `Free with restrictions`, `Mixed`, and `Not confirmed` are used where accounts, limits, eligibility, regional conditions, or paid components may apply.
- No new claim was made that a paid certification exam or certificate is free.
- Provider terms for the newly added course catalogs, event services, hosted tools, and intelligence portals remain manual-review items because bulk external verification was unavailable.

## New resources by category

| Category | New entries |
|---|---:|
| Free courses and certifications | 8 |
| Hands-on labs, wargames, and CTFs | 8 |
| Government and nonprofit organizations | 8 |
| Company learning and security resources | 8 |
| Open-source security tools | 12 |
| Standards, frameworks, and secure development | 11 |
| Threat intelligence, vulnerabilities, and research | 10 |
| Communities, events, and conferences | 7 |
| Latin America and Spanish/Portuguese resources | 8 |
| Recent publications and updates | 7 |

## Recent 2025–2026 sources

The recent-research additions were based on source pages accessed during targeted web research, including:

- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-autonomous-ai/), identified as a December 2025 publication.
- [OWASP GenAI Solutions Reference Guide Q2–Q3 2025](https://genai.owasp.org/resource/owasp-genai-security-project-solutions-reference-guide-q2-q325/).
- [OWASP GenAI Exploit Round-up Report Q1 2026](https://genai.owasp.org/2026/04/14/owasp-genai-exploit-round-up-report-q1-2026/).
- [OWASP GenAI Exploit Round-up Report Q2 2026](https://genai.owasp.org/2026/07/08/genai-and-agentic-ai-exploit-roundup-q2-2026/).
- [OWASP GenAI and Agentic AI Exploit Roundup Q3 2026](https://genai.owasp.org/2026/10/08/genai-and-agentic-ai-exploit-roundup-q3-2026/).
- [OWASP 2026 LLM and agent-control announcement](https://genai.owasp.org/2026/09/01/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/).
- [NIST Agentic AI: Emerging Threats and Mitigations](https://csrc.nist.gov/csrc/media/presentations/2026/agentic-ai-emerging-threats%2C-mitigations%2C-and-cha/1.3-agentic_ai-sotiropoulos.pdf).

The research category now separates 2025 publications, 2026 publications, update evidence, and established resources. No item was placed in the update-only section without separate update evidence.

## Duplicates and overlap

- No duplicate URL remains within a single category.
- Cross-category repetition is intentional for resources such as MITRE ATT&CK, OWASP chapters, FIRST, NIST CSF, and regional CERT resources when the category context differs.
- The previously redundant second `bsides.org` entry was removed from the communities category.
- URL comparison used exact canonical-looking URLs in the Markdown; a future automated review should additionally normalize tracking parameters and fragments.

## Manual review items

- Confirm current pricing, account requirements, certification fees, trial periods, and regional eligibility for commercial training platforms and hosted tools.
- Confirm language availability where the table says `English; other languages not confirmed` or `local languages vary`.
- Review the regional entries for current government ownership, scope, and continued relevance.
- Recheck all 176 `NOT_CHECKED` URLs with ordinary HTTP access and record confirmed redirects or failures.
- Confirm whether the 2026 research pages remain canonical after publication-site reorganizations.

## Final quality checks

- All local Markdown links resolve.
- All ten categories remain linked from `README.md`.
- Tables use the shared `Resource | Description | Language | Access` structure.
- No existing unique URL was intentionally removed; the removed duplicate URL remains represented elsewhere.
- `LICENSE` was not modified; its SHA-256 remained `669E118A0AC8DBF91D153F288985B5F31DC2DE308C1D11F4004D54DABEDBE84E`.
- No executable files, dependencies, package managers, workflows, scripts, commits, or pushes were added.

## Weekly maintenance follow-up — December 14, 2026

This is an incremental update to the December 13 audit snapshot above; historical counts and classifications in that snapshot are preserved as originally recorded.

### New resources

Two NIST initial public drafts, reported as published December 11, 2026, were added to `resources/10-research-2025-2026.md`:

- [NIST IR 8605 — Control Overlays for SI Systems](https://csrc.nist.gov/pubs/ir/8605/ipd): methodology for tailoring cybersecurity and privacy controls to AI systems.
- [NIST IR 8605A — Controls for Securing Predictive SI Systems](https://csrc.nist.gov/pubs/ir/8605/a/ipd): controls for predictive AI systems based on NIST SP 800-53.

Both are English-language, freely accessible initial public drafts rather than final standards. The stated public comment deadline is February 12, 2027. The weekly review used the official NIST publication pages as its evidence; this follow-up did not repeat an independent bulk HTTP crawl.

### Historical URL sample

The December 14 targeted review reported the following three observations:

| Resource | Observation | Classification |
|---|---|---|
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Official page accessible and relevant. | VERIFIED |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Official page accessible; observed redirect to `/projects/juice-shop`. | REDIRECTED |
| [CERT.br](https://www.cert.br/) | Official resource accessible; observed redirect to `https://cert.br/`. | REDIRECTED |

These are targeted observations, not proof that the entire catalog is currently reachable. No original URLs were replaced solely because of a redirect.

### Updated running totals

| Measure | After December 14 maintenance |
|---|---:|
| Resource entries | 200 |
| Unique external URLs | 185 |
| Categories | 10 |
| Previously unchecked historical URLs reviewed in this follow-up | 3 |
| Previously unchecked historical URLs still pending | 173 |

The last two rows track the original 176-item unchecked backlog, not the two newly added NIST URLs. They assume the three sampled historical URLs were among that backlog, as reported by the weekly review; this is not a complete re-audit.

## Weekly maintenance follow-up — December 21, 2026

### New resource

- [NIST IR 8624 — Workshop on Hardware CPE and CVSS Updates](https://csrc.nist.gov/pubs/ir/8624/final): final report published December 14, 2026, summarizing workshop discussions on hardware identification and vulnerability scoring. English; freely accessible. This is a workshop report, not a new standard.

### Historical URL sample

| Resource | Observation | Classification |
|---|---|---|
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Accessible and relevant according to the scheduled review. | VERIFIED |
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Accessible and relevant according to the scheduled review. | VERIFIED |
| [OverTheWire Wargames](https://overthewire.org/wargames/) | Initial access failure; subsequent targeted check confirmed the official wargames page is accessible and relevant. | VERIFIED |

No broken links were confirmed. Original URLs were retained. The NIST publication and OverTheWire page were independently rechecked during PR preparation; the other two observations are from the scheduled review. No bulk HTTP crawl was performed.

### Updated running totals

| Measure | After December 21 maintenance |
|---|---:|
| Resource entries | 201 |
| Unique external URLs | 186 |
| Categories | 10 |
| Historical URLs verified or redirected across both weekly reviews | 6 |
| Estimated original unchecked backlog remaining | 170 |

The backlog estimate assumes all six distinct sampled URLs belonged to the original 176 unchecked URLs. The historical audit snapshot is preserved. A blank line separating rows in the 2026 research table was also removed to restore consistent Markdown rendering.

## Weekly maintenance follow-up — December 28, 2026

### New resource

- [AEGIS-Cloud — Deep Learning for Intrusion Detection and Threat Prediction](https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2026.1984790/full): original research by Rajesh Sambhaji Jagtap and Sujit Nishikant Deshpande, published December 23, 2026, in Frontiers in Computer Science (DOI: 10.3389/fcomp.2026.1984790). English; open access. The paper reports benchmark results for cloud intrusion detection and threat forecasting; autonomous production-cloud containment, response safety, and recovery require further validation.

The publisher's page was independently reviewed during PR preparation to confirm the publication date, access, and scope of the research. The resource was added to the 2026 publication table.

### Historical URL sample

| Resource | Observation | Classification |
|---|---|---|
| [OSV](https://osv.dev/) | Official open-source vulnerability database accessible and relevant. | VERIFIED |
| [SLSA](https://slsa.dev/) | Official software supply-chain security framework accessible and relevant. | VERIFIED |
| [Cartilha de Segurança para Internet](https://cartilha.cert.br/) | Official CERT.br Portuguese-language internet security guide accessible and relevant. | VERIFIED |

All three official pages were independently rechecked during PR preparation using web retrieval. No broken links were confirmed in this sample, and no existing URL was replaced. No bulk HTTP crawl was performed.

### Updated running totals

| Measure | After December 28 maintenance |
|---|---:|
| Resource entries | 202 |
| Unique external URLs | 187 |
| Categories | 10 |
| Historical URLs verified or redirected across the three weekly reviews | 9 |
| Estimated original unchecked backlog remaining | 167 |

Counts are based on the 201 resource entries and 186 distinct URLs counted across all ten categories before adding the new article. The backlog estimate assumes the nine distinct historical URLs were part of the original 176 unchecked URLs. The original audit snapshot remains unchanged; the sample does not establish the current availability of the entire catalog.
