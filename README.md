# Open Charge Map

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

Open Charge Map is the global public registry of electric vehicle charging locations, established in 2011 as a non-commercial, community-driven project. The platform maintains a crowdsourced dataset of 300,000+ charging points worldwide, combining manually entered data with imported open data from government registries and charging networks. The REST API enables developers to search and retrieve POI (Points of Interest) data on EV charging stations, including location details, equipment specifications, connection types, operator information, and user-submitted check-ins and photos. Data can be filtered by geographic coordinates, bounding box, country, operator, connection type, charging level, and operational status. The API is free to use with an API key registration and supports both read (GET) and write (POST) operations for contributing new charging location data.

**Areas:** Electric Vehicles · EV Charging · Charging Stations · Points of Interest · Open Data · Geospatial · Transportation · Clean Energy · Crowdsourced · Registry

## Open Charge Map on APIs.io

Everything profiled for Open Charge Map is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/openchargemap/](https://apis.io/providers/openchargemap/)** — or go straight to one of the APIs or properties below.

### APIs (18)

- [Open Charge Map POI API](https://apis.io/apis/openchargemap/open-charge-map-poi-api/) — Primary REST API for searching and retrieving EV charging station data (Points of Interest) from the Open Charge Map global registry. Supports geographic…
- [Open Charge Map Reference Data API](https://apis.io/apis/openchargemap/open-charge-map-reference-data-api/) — REST API endpoint returning core reference data used for interpreting POI results, including connection types, charging levels, operators, countries, status…
- [Open Charge Map POI Submit API](https://apis.io/apis/openchargemap/open-charge-map-poi-submit-api/) — REST API endpoint for contributing new EV charging station data or updating existing POI records in the Open Charge Map global registry. Requires an…
- [Open Charge Map Comment API](https://apis.io/apis/openchargemap/openchargemap-comment-api/) — The Comment API from Open Charge Map — 1 operation(s) for comment.
- [Open Charge Map Mediaitem API](https://apis.io/apis/openchargemap/openchargemap-mediaitem-api/) — The Mediaitem API from Open Charge Map — 1 operation(s) for mediaitem.
- [Open Charge Map Poi API](https://apis.io/apis/openchargemap/openchargemap-poi-api/) — The Poi API from Open Charge Map — 1 operation(s) for poi.
- [Open Charge Map Profile API](https://apis.io/apis/openchargemap/openchargemap-profile-api/) — The Profile API from Open Charge Map — 1 operation(s) for profile.
- [Open Charge Map Cdrs Controller API](https://apis.io/apis/openchargemap/openchargemap-cdrs-controller-api/) — The cdrs-controller API from Open Charge Map, for cdrs-controller.
- [Open Charge Map Charging Profiles Controller API](https://apis.io/apis/openchargemap/openchargemap-charging-profiles-controller-api/) — The charging-profiles-controller API from Open Charge Map, for charging-profiles-controller.
- [Open Charge Map Commands Controller API](https://apis.io/apis/openchargemap/openchargemap-commands-controller-api/) — The commands-controller API from Open Charge Map, for commands-controller.
- [Open Charge Map Credentials Controller API](https://apis.io/apis/openchargemap/openchargemap-credentials-controller-api/) — The credentials-controller API from Open Charge Map, for credentials-controller.
- [Open Charge Map Locations Controller API](https://apis.io/apis/openchargemap/openchargemap-locations-controller-api/) — The locations-controller API from Open Charge Map, for locations-controller.
- [Open Charge Map Sessions Controller API](https://apis.io/apis/openchargemap/openchargemap-sessions-controller-api/) — The sessions-controller API from Open Charge Map, for sessions-controller.
- [Open Charge Map Tariffs Controller API](https://apis.io/apis/openchargemap/openchargemap-tariffs-controller-api/) — The tariffs-controller API from Open Charge Map, for tariffs-controller.
- [Open Charge Map Tokens Controller API](https://apis.io/apis/openchargemap/openchargemap-tokens-controller-api/) — The tokens-controller API from Open Charge Map, for tokens-controller.
- [Open Charge Map Versions Controller API](https://apis.io/apis/openchargemap/openchargemap-versions-controller-api/) — The versions-controller API from Open Charge Map, for versions-controller.
- [Open Charge Map Open API](https://apis.io/apis/openchargemap/openchargemap-open-api-api/) — The Open API API from Open Charge Map, for open api.
- [Open Charge Map Reference Data API](https://apis.io/apis/openchargemap/openchargemap-reference-data-api/) — The Reference Data API from Open Charge Map, for reference data.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Open Charge Map Agentic Access](https://apis.io/agentic-access/openchargemap/openchargemap-agentic-access/)

#### JSON Schema (59)

The data models the API reads and writes.

- [AddressInfo](https://apis.io/schemas/openchargemap/AddressInfo/)
- [AuthenticationResult](https://apis.io/schemas/openchargemap/AuthenticationResult/)
- [CheckinStatusType](https://apis.io/schemas/openchargemap/CheckinStatusType/)
- [ConnectionInfo](https://apis.io/schemas/openchargemap/ConnectionInfo/)
- [ConnectionType](https://apis.io/schemas/openchargemap/ConnectionType/)
- [CoreReferenceData](https://apis.io/schemas/openchargemap/CoreReferenceData/)
- [Country](https://apis.io/schemas/openchargemap/Country/)
- [DataProvider](https://apis.io/schemas/openchargemap/DataProvider/)
- [LevelType](https://apis.io/schemas/openchargemap/LevelType/)
- [MediaItem](https://apis.io/schemas/openchargemap/MediaItem/)
- [OperatorInfo](https://apis.io/schemas/openchargemap/OperatorInfo/)
- [POI](https://apis.io/schemas/openchargemap/POI/)
- [StatusType](https://apis.io/schemas/openchargemap/StatusType/)
- [SubmissionStatusType](https://apis.io/schemas/openchargemap/SubmissionStatusType/)
- [SupplyType](https://apis.io/schemas/openchargemap/SupplyType/)
- [UsageType](https://apis.io/schemas/openchargemap/UsageType/)
- [UserComment](https://apis.io/schemas/openchargemap/UserComment/)
- [UserCommentType](https://apis.io/schemas/openchargemap/UserCommentType/)
- [UserInfo](https://apis.io/schemas/openchargemap/UserInfo/)
- [UserProfile](https://apis.io/schemas/openchargemap/UserProfile/)
- [ActiveChargingProfile](https://apis.io/schemas/openchargemap/openchargemap-active-charging-profile/)
- [CDR](https://apis.io/schemas/openchargemap/openchargemap-cdr/)
- [ChargingPreferences](https://apis.io/schemas/openchargemap/openchargemap-charging-preferences/)
- [CommandResult](https://apis.io/schemas/openchargemap/openchargemap-command-result/)
- [Connector](https://apis.io/schemas/openchargemap/openchargemap-connector/)
- …and 34 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Openchargemap Context](https://apis.io/jsonld/openchargemap/openchargemap-context/)

#### Examples (4)

Example requests and responses.

- [Authenticate](https://apis.io/examples/openchargemap/authenticate/)
- [Geo Bounding Box Search](https://apis.io/examples/openchargemap/geo-bounding-box-search/)
- [Poi Search](https://apis.io/examples/openchargemap/poi-search/)
- [Reference Data](https://apis.io/examples/openchargemap/reference-data/)

#### Collections (6)

Postman and Open Collection request collections.

- [Open Charge Map Comment API](https://apis.io/collections/openchargemap/open-openchargemap-comment-api/)
- [Open Charge Map Comment Mediaitem API](https://apis.io/collections/openchargemap/open-openchargemap-mediaitem-api/)
- [Open Charge Map Comment Openapi API](https://apis.io/collections/openchargemap/open-openchargemap-openapi-api/)
- [Open Charge Map Comment Poi API](https://apis.io/collections/openchargemap/open-openchargemap-poi-api/)
- [Open Charge Map Comment Profile API](https://apis.io/collections/openchargemap/open-openchargemap-profile-api/)
- [Open Charge Map Comment Referencedata API](https://apis.io/collections/openchargemap/open-openchargemap-referencedata-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Open Charge Map — jsonschema rules](https://apis.io/rules/openchargemap/openchargemap-jsonschema-spectral-rules/)
- [Open Charge Map API Rules](https://apis.io/rules/openchargemap/openchargemap-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Open Charge Map Authentication](https://apis.io/security/openchargemap/openchargemap-authentication/)
- [Open Charge Map Domain Security](https://apis.io/security/openchargemap/openchargemap-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Open Charge Map Plans](https://apis.io/plans/openchargemap/openchargemap-plans/)

#### Rate limits (1)

Published request limits.

- [Open Charge Map Rate Limits](https://apis.io/rate-limits/openchargemap/openchargemap-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Open Charge Map Finops](https://apis.io/finops/openchargemap/openchargemap-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://openchargemap.org/)
- [Documentation](https://openchargemap.org/site/develop/api)
- [API reference](https://openchargemap.org/develop/api)
- [Sign up](https://openchargemap.org/loginprovider/register)
- [Terms of service](https://openchargemap.org/site/about/terms)

## API Evangelist rating

**Kin Score 27.5** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 56.7 |
| Contract governance | 9.8 |
| Operational transparency | 11.9 |
| Developer ergonomics | 16.7 |
| Access clarity | 12.8 |

**Agent readiness 25.1** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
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
| Pagination Ratio | paginated |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 4.9** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/openchargemap/](https://apis.io/providers/openchargemap/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Open Charge Map: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/openchargemap/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
