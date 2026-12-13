# TradeStation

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

TradeStation is a financial brokerage and trading platform offering a collection of RESTful brokerage and market data services for building trading applications for stocks, options, futures, and cryptocurrency. The API provides endpoints for account management, order placement and execution, real-time and historical market data, option chains, symbol information, and HTTP streaming for live market feeds. TradeStation supports advanced order types including bracket, OCO, OSO, and multi-leg options orders with OAuth2 authentication.

**Areas:** Brokerage · Cryptocurrency · Finance · Futures · Market Data · Options · Stocks · Trading · Financial Services

## TradeStation on APIs.io

Everything profiled for TradeStation is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tradestation/](https://apis.io/providers/tradestation/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [TradeStation Streaming API](https://apis.io/apis/tradestation/tradestation-streaming/) — The TradeStation Streaming API provides real-time HTTP streaming endpoints using chunked transfer encoding with newline-delimited JSON for market data and…
- [TradeStation Accounts API](https://apis.io/apis/tradestation/tradestation-accounts-api/) — Retrieve account information including account details, balances, beginning-of-day balances, positions, orders, historical orders, and cryptocurrency wallets.
- [TradeStation Market Data API](https://apis.io/apis/tradestation/tradestation-market-data-api/) — Access real-time and historical market data including quotes, bar charts, symbol information, symbol lists, and cryptocurrency pairs.
- [TradeStation Options API](https://apis.io/apis/tradestation/tradestation-options-api/) — Retrieve options-related market data including expirations, strike prices, spread types, and risk/reward calculations.
- [TradeStation Order Execution API](https://apis.io/apis/tradestation/tradestation-order-execution-api/) — Place, confirm, modify, and cancel orders for stocks, options, and futures. Includes support for group orders such as bracket and OCO orders.
- [TradeStation Reference Data API](https://apis.io/apis/tradestation/tradestation-reference-data-api/) — Access reference data for order execution including activation triggers and available routing destinations.
- [TradeStation Brokerage API](https://apis.io/apis/tradestation/tradestation-brokerage-api/) — Access to bank accounts, order transactions, and market positions for the given user account.
- [TradeStation Marketdata API](https://apis.io/apis/tradestation/tradestation-marketdata-api/) — Snapshots and live streams of market data from supported exchanges.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [TradeStation Streaming API](https://apis.io/asyncapis/tradestation/tradestation-streaming-asyncapi/)

#### Event channels (9)

Individual events and webhooks the provider emits.

- [/v3/brokerage/stream/accounts/{accountId}/wallets](https://apis.io/channels/tradestation/v3-brokerage-stream-accounts-accountid-wallets/)
- [/v3/brokerage/stream/accounts/{accountIds}/orders](https://apis.io/channels/tradestation/v3-brokerage-stream-accounts-accountids-orders/)
- [/v3/brokerage/stream/accounts/{accountIds}/orders/{orderIds}](https://apis.io/channels/tradestation/v3-brokerage-stream-accounts-accountids-orders-orderids/)
- [/v3/brokerage/stream/accounts/{accountIds}/positions](https://apis.io/channels/tradestation/v3-brokerage-stream-accounts-accountids-positions/)
- [/v3/marketdata/stream/barcharts/{symbol}](https://apis.io/channels/tradestation/v3-marketdata-stream-barcharts-symbol/)
- [/v3/marketdata/stream/marketdepth/aggregates/{symbol}](https://apis.io/channels/tradestation/v3-marketdata-stream-marketdepth-aggregates-symbol/)
- [/v3/marketdata/stream/options/chains/{underlying}](https://apis.io/channels/tradestation/v3-marketdata-stream-options-chains-underlying/)
- [/v3/marketdata/stream/options/quotes](https://apis.io/channels/tradestation/v3-marketdata-stream-options-quotes/)
- [/v3/marketdata/stream/quotes/{symbols}](https://apis.io/channels/tradestation/v3-marketdata-stream-quotes-symbols/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [TradeStation Agentic Access](https://apis.io/agentic-access/tradestation/tradestation-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [AccountBalancesDefinition](https://apis.io/schemas/tradestation/tradestation-account-balances-definition/)
- [AccountOrdersDefinition](https://apis.io/schemas/tradestation/tradestation-account-orders-definition/)
- [AccountPositionsDefinition](https://apis.io/schemas/tradestation/tradestation-account-positions-definition/)
- [BarchartDefinition](https://apis.io/schemas/tradestation/tradestation-barchart-definition/)
- [TradeStation Order](https://apis.io/schemas/tradestation/tradestation-order/)
- [QuoteDefinition](https://apis.io/schemas/tradestation/tradestation-quote-definition/)
- [SymbolDefinition](https://apis.io/schemas/tradestation/tradestation-symbol-definition/)
- [SymbolListDefinition](https://apis.io/schemas/tradestation/tradestation-symbol-list-definition/)
- [SymbolSearchDefinition](https://apis.io/schemas/tradestation/tradestation-symbol-search-definition/)
- [SymbolSuggestDefinition](https://apis.io/schemas/tradestation/tradestation-symbol-suggest-definition/)
- [UserAccountsDefinition](https://apis.io/schemas/tradestation/tradestation-user-accounts-definition/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [TradeStation Order Structure](https://apis.io/json-structure/tradestation/tradestation-order-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tradestation Context](https://apis.io/jsonld/tradestation/tradestation-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [TradeStation API Vocabulary](https://apis.io/vocabularies/tradestation/tradestation-vocabulary/)

#### Examples (2)

Example requests and responses.

- [TradeStation Get Quotes Example](https://apis.io/examples/tradestation/tradestation-get-quotes-example/)
- [TradeStation Place Order Example](https://apis.io/examples/tradestation/tradestation-place-order-example/)

#### Collections (6)

Postman and Open Collection request collections.

- [TradeStation Accounts API](https://apis.io/collections/tradestation/open-tradestation-accounts-api/)
- [TradeStation API](https://apis.io/collections/tradestation/open-tradestation-api/)
- [TradeStation Accounts Market Data API](https://apis.io/collections/tradestation/open-tradestation-market-data-api/)
- [TradeStation Accounts Options API](https://apis.io/collections/tradestation/open-tradestation-options-api/)
- [TradeStation Accounts Order Execution API](https://apis.io/collections/tradestation/open-tradestation-order-execution-api/)
- [TradeStation Accounts Reference Data API](https://apis.io/collections/tradestation/open-tradestation-reference-data-api/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [TradeStation — asyncapi rules](https://apis.io/rules/tradestation/tradestation-asyncapi-spectral-rules/)
- [TradeStation — jsonschema rules](https://apis.io/rules/tradestation/tradestation-jsonschema-spectral-rules/)
- [TradeStation API Rules](https://apis.io/rules/tradestation/tradestation-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [TradeStation Authentication](https://apis.io/security/tradestation/tradestation-authentication/)
- [TradeStation Domain Security](https://apis.io/security/tradestation/tradestation-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [TradeStation Scopes](https://apis.io/scopes/tradestation/tradestation-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [TradeStation Plans Pricing](https://apis.io/plans/tradestation/tradestation-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [TradeStation Rate Limits](https://apis.io/rate-limits/tradestation/tradestation-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [TradeStation Finops](https://apis.io/finops/tradestation/tradestation-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.tradestation.com)
- [Documentation](https://api.tradestation.com/docs/)
- [Getting started](https://api.tradestation.com/docs)
- [Pricing](https://www.tradestation.com/pricing)
- [Changelog](https://www.tradestation.com/whats-new/23-5-equities-trading/)
- [Blog](https://www.tradestation.com/insights/feed/)
- [Terms of service](https://www.tradestation.com/important-information/)
- [Privacy policy](https://www.tradestation.com/important-information/privacy-notice)

## API Evangelist rating

**Kin Score 37.5** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 68.4 |
| Contract governance | 27.3 |
| Operational transparency | 11.9 |
| Developer ergonomics | 23.8 |
| Access clarity | 14.9 |

**Agent readiness 32.3** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 28.7** — Securities & Market Data

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tradestation/](https://apis.io/providers/tradestation/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for TradeStation: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tradestation/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
