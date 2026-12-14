# Craft

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Craft (Craft Docs Ltd.) is a consumer and team productivity app that combines notes, documents, tasks, and daily planning in a single cross-platform workspace for macOS, iOS, iPadOS, Windows, and web. Beyond the end-user app, Craft exposes a developer surface through its "Imagine" platform: an official eXtension API (a TypeScript/JavaScript SDK, @craftdocs/craft-extension-api, for building extensions that run inside Craft), a Craft Connect REST API that exposes a user's Space, Daily Notes, tasks, and selected documents, and an official remote MCP server that connects Craft to Claude, ChatGPT, Cursor, and other MCP clients. Documentation is published on a Mintlify help center with a machine-readable llms.txt, and the company states SOC 2, ISO 27001, and GDPR compliance.

**Areas:** Company · Consumer · Productivity · Notes · Documents · Note Taking · Task · Collaboration · Writing · Artificial Intelligence · MCP · Extensions

## Craft on APIs.io

Everything profiled for Craft is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/craft/](https://apis.io/providers/craft/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Craft Connect API](https://apis.io/apis/craft/craft-connect-api/) — Craft Connect exposes a user's Craft Space, Daily Notes, tasks, and selected documents over REST as part of the Imagine platform, so tools like Apple…
- [Craft eXtension API](https://apis.io/apis/craft/craft-extension-api/) — The Craft eXtension API is an official TypeScript/JavaScript SDK (@craftdocs/craft-extension-api) for building extensions that run inside the Craft app to…
- [Craft API](https://apis.io/apis/craft/craft-api/) — Craft API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-13); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [craft](https://apis.io/servers/craft/craft/)

#### JSON Schema (4)

The data models the API reads and writes.

- [GetCollectionsResponse](https://apis.io/schemas/craft/craft-get-collections-response/)
- [PostDocumentsRequest](https://apis.io/schemas/craft/craft-post-documents-request/)
- [PostFoldersRequest](https://apis.io/schemas/craft/craft-post-folders-request/)
- [PutDocumentsMoveRequest](https://apis.io/schemas/craft/craft-put-documents-move-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Craft Context](https://apis.io/jsonld/craft/craft-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Craft API Rules](https://apis.io/rules/craft/craft-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Craft Domain Security](https://apis.io/security/craft/craft-domain-security/)
- [Craft Trust Center](https://apis.io/security/craft/craft-trust-center/)
- [Craft Vulnerability Disclosure](https://apis.io/security/craft/craft-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Craft Plans Pricing](https://apis.io/plans/craft/craft-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.craft.do/)
- [Documentation](https://support.craft.do/)
- [Getting started](https://www.craft.do/getting-started)
- [API reference](https://connect.craft.do/api-docs)
- [Pricing](https://www.craft.do/pricing)
- [Support](https://support.craft.do/)
- [Changelog](https://www.craft.do/whats-new)
- [Blog](https://www.craft.do/blog)
- [Security](https://www.craft.do/security/responsible-disclosure)
- [Compliance](https://www.craft.do/security)
- [Terms of service](https://www.craft.do/terms)
- [Privacy policy](https://www.craft.do/privacy)
- [GitHub](https://github.com/craftdocs)
- [Status](https://craftdocs.statuspage.io/)

## API Evangelist rating

**Kin Score 36.3** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 0.0 |
| Contract governance | 18.2 |
| Operational transparency | 42.9 |
| Developer ergonomics | 40.5 |
| Access clarity | 57.4 |

**Agent readiness 4.1** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 27.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/craft/](https://apis.io/providers/craft/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Craft: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/craft/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
