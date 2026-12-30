## Public key abuse S1: framing, image hosts, local-only keys, Turnstile (2026-11-03)

Documentation updated: `start/prerequisites`, `start/quickstart`, `integration/products`,
`testing/security`, `testing/journey`, `testing/launch`, `troubleshooting/symptoms`,
`reference/errors` and `troubleshooting/support`, English and `fr/` (ticket public-key-abuse 08).
The heading « Confirm storefront framing approval » became « Check storefront framing »
(fr « Faire approuver l’encadrement de la boutique » → « Vérifier l’encadrement de la boutique »);
`reference/errors`, `testing/security` and `troubleshooting/symptoms` link to the new anchor. New
subsection « Use a local-only key » (fr « Utiliser une clé locale »).

Selected revisions (origin/dev, read with `git show <sha>:<path>`, 2026-11-02T23:53Z): b2b
`939de0cf`, widget `1514a492`, retailer-portal `03d2739f`; widget-documentation `a5c5b49`
(origin/main). Published on the founder's instruction of 2026-11-06, ahead of the widget release.
Measured that day: b2b `5edee480`, `6c53bb45`, `108cbbd4` and `393c52aa` are on origin/main; widget
`6c4405e2`, `dd9ce9bd` and `a53794f5` are not on origin/main at `4f7776ed`. The production widget
document (last modified 2026-10-31T18:21:37Z) still frames from the environment list and has no
Cloudflare source in its CSP, so the framing and Turnstile statements do not hold in production
until that release. The Turnstile paragraphs also need a production Turnstile site key: widget
`infra/targets.json` leaves the production `turnstileSiteKey` empty until ticket 07 step a and
ruling F1.

| Claim family | Owning source |
| --- | --- |
| The key's domain list decides framing, read at each widget load; the same list governs session opening | b2b `backend/src/services/domain_rules.rs:408` (`effective_domains`), `:444` (`frame_ancestor_sources`); widget#557 `tests/browser/key-framing.spec.ts:91`, `:95`, `:102`; `tests/host/entry-policy.test.ts:110`, `:187` |
| A public entry frames only from `https://` (port 443); a local entry from any port; `localhost` does not cover `127.0.0.1` | b2b `domain_rules.rs:444-475`, test `:944`; widget `key-framing.spec.ts:91`, `:95`, `:119` |
| Unlisted page: blocked frame, `frame-ancestors` console line, no API body; API unreachable: no widget | widget `key-framing.spec.ts:95`, `:102`; `entry-policy.test.ts:177` (503, `'none'`); dev check `.agents/backlog/public-key-abuse/runs/04/20261026T082154Z/reports/qa-behavior-dev.md:7-33` |
| Local entries (`localhost`, canonical IPv4 in 127/8, 10/8, 172.16/12, 192.168/16); a key never mixes local and public entries | b2b `domain_rules.rs:249` (`reach`), `:342` rule 4, test `:1182`; b2b#760 `108cbbd4` |
| Image hosts: exact host, no wildcard, no port, no IP; set by FittingMe (no Portal field); a new key has none; rotation keeps them | b2b#668 `backend/src/services/garment_image.rs:110` (`is_listed_host`); retailer-portal grep rc 1 (`runs/08/20261102T234540Z/probes/tdd-analyst-inv/03-portal-grep.log`); b2b#664 rotation copy |
| Unlisted page photos dropped; catalogue product keeps catalogue photos; unknown product gets no Try-On offer (`ineligible`); direct open 404 `not_found` « Product is unavailable » | b2b `tests/journey_session_route_integration.rs:1593`, `:1696`; `journey_tryon_commands_integration.rs:14665`; `backend/src/services/journey_session.rs:624`; widget `foundation/embed-bootstrap.ts:113`; dev probe `runs/05/20261101T120112Z/00-arbitrage.md:65` |
| Turnstile runs inside the widget iframe; the retailer CSP needs no Cloudflare source; a checkbox can show in the drawer | widget#553 `tests/browser/turnstile.spec.ts:299`, `:396`, `:408`, `:439`; dev widget CSP (`probes/tdd-analyst-inv/04-dev-widget-gets.log`); public-site `infra/image/default.conf.tmpl` `frame-src` without Cloudflare |
| `session_limit_reached` 429, title « Limite de la session atteinte », no `Retry-After` | b2b `backend/src/error.rs:642`; `tests/contract/fixtures/widget-api-v2/widget-api-v2.openapi.yaml:113`; `problem_session_limit_reached_429.json` |

Not stated, by decision: how often the Turnstile checkbox shows, a refusal of a missing token,
an `attestation_refused` row, production enforcement, and anything about Cloudflare's data,
cookies, retention or sub-processor status.

## Async loader tag (2026-10-25)

Documentation updated: `start/quickstart`, `integration/react`, `integration/appearance`,
`integration/analytics`, `reference/javascript` and `reference/configuration`, English and `fr/`
(ticket tryon-capacity 25). The 3 loader tags of each edition carry `async`. The appearance,
analytics, React multi-embed and JavaScript reference examples wait up to 15 seconds for
`window.FittingMe`. `reference/configuration` tells the reader to keep `async` on the script.

Selected revision: widget `9951036e`, read with `git show 9951036e:loader/fittingme-loader.js`.
Its `loader/` has the same bytes at widget `origin/main` `ab11308c`:
`git -C widget diff --quiet 9951036e origin/main -- loader/` returns 0 (2026-10-25).

Claim anchors (widget `loader/fittingme-loader.js` at `9951036e`):
- The loader reads its own tag from `document.currentScript`, else the first
  `script[data-container]`: `:1743-1744`.
- It creates `window.FittingMe` before it looks for the container: `:1750` (`getRegistry()`),
  `:1723` (one assignment). An example that reads `window.FittingMe` before the async loader runs
  finds nothing, so the examples wait for it.
- It returns without an error when the container is missing: `:1810-1811`. A second tag on the
  same container is ignored with a warning: `:1817-1823`.
- It boots at the end of the file, with no `DOMContentLoaded`, `readyState` or page `load`
  listener: `:3078` (its only `load` listener is on the iframe, `:2455`).
- `readHostData` refuses only unknown `data-*` names, so `async` passes: `:504-511`.
- The default `data-widget-url` is the production URL: `:284`.

The 2026-09-23 claim anchors below stay: they pin an older revision.

## Client-only rewrite — 2026-10-21

Documentation updated: the 18 pages of `drafts/documentation-design.md` § Navigation, English and
`fr/`. Deleted `integration/direct-embed`, `reference/protocol`, `reference/compatibility` (browser and
layout limits moved to `start/prerequisites`) and `maintenance/releases` (stable loader URL moved to
`maintenance/updates`); merged `integration/product-changes` into `integration/react`; `docs.json`
redirects every removed route and its `fr/` twin. The symptoms heading « A photo is refused or
receives advice » became « A photo is refused » (fr « Une photo est refusée »). Founder rulings
2026-10-21 (ticket retailer-docs-rewrite 01).

Selected revisions: widget `origin/main` `8c8e9c84`; b2b `origin/main` `805ae61e` (production),
measured 2026-10-21T08:35Z. Claims read with `git show <sha>:<path>`.

Corrections against production:
- `/v5/` is served; "unpublished v5" and "confirm availability" notes removed: widget
  `tools/artifacts.ts:29` (`LOADER_DIRS = ['v2', 'v4', 'v5']`), `infra/image/default.conf.template:124`;
  b2b `backend/src/routes/bootstrap.rs:34-43`; `curl` of `/v5/` and `/v4/` loaders on
  `https://widget.fittingme.ai`: 200 at 2026-10-21T08:47Z.
- The "`open()` does not close on Back" limitation removed; the testing pages ask the reader to check
  Back for each opening method they ship: widget `loader/fittingme-loader.js:920-925`
  ("On a host COMMAND, the pusher is the loader"), `loader/test/protocol-command-loader.test.mjs:1565`
  (C14), `tests/browser/retailer-contract.spec.ts:242`; fix `2c0d019d` (#280) is an ancestor of
  `8c8e9c84`. Source and test evidence; browser check: not run.
- Photo refusal before generation, photo advice, `project` mode and the launch HTTP 422 for a refused
  photo removed (photo reading is off outside dev): b2b `.github/workflows/_deploy-env.yml:574-578`,
  `infra/envs/dev/terraform.tfvars:319`, `backend/src/config.rs:659-663`,
  `backend/src/services/try_on_photo.rs:399-407`, `backend/src/services/anchor_lifecycle.rs:1772`.
  Provider refusal after Start kept: `backend/src/services/try_on_collection/dispatch.rs:636-642`,
  `backend/src/models/journey_session.rs:238`.
- `data-trigger-mode="embed"` corrected to `"widget"` on `integration/react`: widget
  `foundation/embed-bootstrap.ts:17` (only `widget`/`encart` give the built-in trigger).
- Category exclusions stated as production behaviour: b2b `backend/src/services/try_on_exclusion.rs:4-9`,
  `backend/src/services/bootstrap.rs:187-193`.
- The singular `data-garment-image-url` stays "deprecated, the plural wins" (widget
  `loader/fittingme-loader.js:526-537`); the "1 December 2026" target removed: no source states it.
- An unknown `data-*` attribute, or the plural attribute on a `/v2/` or `/v4/` loader, stops the mount:
  widget `loader/fittingme-loader.js:505-509`, `:530-532`, `:579`.
- The four `try_on_reference` qualifiers kept, shortened: b2b `infra/modules/delivered_events/README.md:17`
  ("Eight columns, in this order").
- The loader URL is stable and unhashed: widget `tools/build-loader.ts:1-2`.
- Unchanged and not re-verified here: portal labels, the contact address, key-rotation rules.

Measurements: `node scripts/check-loader-parity.mjs --ref 8c8e9c84` rc 0, 36 names compared;
English words (`wc -w` over the navigation pages, lead probe) 19,115 over 23 pages before,
7,068 over 18 after.

## Shown try-on renders — production state, 2026-10-21

Documentation updated: maintenance/releases.mdx and fr/maintenance/releases.mdx
(section « Shown try-on renders », title and availability sentence only);
reference/delivered-events.mdx and fr/reference/delivered-events.mdx (Columns
introduction, `try_on_reference` paragraph, shown try-ons count) and
reference/events.mdx and fr/reference/events.mdx (the `try_on_reference` join
sentence), source b2b `origin/main:infra/modules/delivered_events/README.md:17`
(« Eight columns, in this order: » at `805ae61e`).
Founder ruling 2026-10-21: « We should keep it and update documentation
accordingly. » `reference/delivered-events.mdx` described the nine-column
contract of b2b `dev` and `staging` as if every dataset had it, and
`reference/events.mdx` assumed the column exists; production serves eight
columns, so both pages now say the ninth arrives with the next production
release. `integration/analytics.mdx`, `reference/protocol.mdx` and their French
counterparts state no environment or column and stay true; `tracking/usage` is
a redirect (`docs.json:231`).

Selected sources, read on 2026-10-21 without a new fetch (refs fetched by the
lead at 06:01–06:03 UTC):

| Repository | Revision | Measurement |
| --- | --- | --- |
| widget | `origin/main` `8c8e9c84fb83fb79182743e53b46a29ea1e76971` (widget#448, production promotion of 2026-10-21) | `git merge-base --is-ancestor <c> origin/main` rc 0 for `c2c00f69` (#395, P36 page event), `533e2364` (#401, first display after a close during generation, ticket 04) and `17eccf7c` (#402) |
| b2b | `origin/main` `805ae61e0cd2f806fe4de51b78fd9a7918a834da` | does not contain `6a10129d` (#499, ninth `events_v1` column): rc 1 |
| b2b | `origin/staging` `17cf09554cc310ee846f18f52c7c4cfa4da63397` | contains `6a10129d`: rc 0 |

| Changed claim | Supporting source |
| --- | --- |
| `tryon_result_revealed` with `try_on_reference` is in production since 21 October 2026 | widget `origin/main` `8c8e9c84` contains `c2c00f69`; merge commit dated 2026-10-21T04:59:30+02:00. Served: `https://widget.fittingme.ai/v4/fittingme-loader.js` and `/v5/` HTTP 200, 28090 bytes each, 1 line containing `tryon_result_revealed` (2026-10-21 06:06 UTC) |
| The once-per-try-on rule, including a first display on reopening after a close during generation, is in production | widget `origin/main` contains `533e2364` |
| The ninth `events_v1` column reaches production with the next b2b production release | b2b `origin/main` lacks `6a10129d`; `origin/staging` has it |
| A production dataset has the first eight `events_v1` columns until then (`reference/delivered-events.mdx`, `reference/events.mdx`) | b2b `origin/main` `805ae61e` `infra/modules/delivered_events/README.md:17` « Eight columns, in this order: »; its `main.tf` names `try_on_reference` 0 times |


Documentation updated: `reference/events.mdx`, `integration/analytics.mdx`,
`maintenance/releases.mdx`, `reference/protocol.mdx` (founder ruling
2026-10-16) and their French counterparts. The ticket's
`tracking/usage` route is a redirect to `/integration/analytics` in
`docs.json`; its adapter name map is the analytics adapter, updated here. No
other public page changed. The French events page also regains the
`transport_code` values sentence (`network`, `timeout`, HTTP status strings)
that the English page already carried.

Selected sources, read on 2026-10-16 at 06:00–06:20 UTC:

| Repository | Revision | Note |
| --- | --- | --- |
| widget | `origin/dev` `35a4380ac24551a639dd24abac575c5b8cc932a8` | contains P36, merged as `c2c00f69` (widget#395) |
| b2b | `origin/dev` `d416c7bb63f0c41f2d328e50e0b6e99ced2fc6ef` | contains the ninth column, merged as `6a10129d` (b2b#499) |
| billing | `origin/dev` `efd5941` | Paris month of the reveal |

| Changed claim | Supporting source |
| --- | --- |
| Fifth Page Event `tryon_result_revealed` carrying `embed` and `try_on_reference` | `widget/docs/contracts/loader-widget-protocol-v2.md` P36 (line 3042) and P36.1; `widget/loader/fittingme-loader.js:30`, `:174`, `:2371-2376` |
| Once per try-on at the first display; re-run announces again; already shown renders announce nothing | P36 paragraph 1. The first display after a close during generation is ticket 04 (founder ruling 2026-10-16, ADR-098 D10); the canon's first paragraph is rewritten by that ticket, on widget dev at `533e2364` and checked there on 2026-10-16 (local review, close-during-generation run) |
| Only Try-On embeds; malformed reference dropped | `widget/loader/fittingme-loader.js:2371-2375` (`journey !== 'tryon'`, `TRY_ON_REFERENCE_PATTERN`) |
| Not replayed; ordering before a later `closed`/`completed`; may follow `closed` only when the digest had not settled | P36 paragraph 3 |
| Web Crypto refusal: no event, one console line, never an event without its reference | P36 paragraph 2 |
| `/v4` and `/v5` only; `/v2` never; older `/v4` drops it without a console line | P36 paragraph 4 ("English contracts only") |
| `events_v1` nine columns in order; `try_on_reference` on reveal rows only, `NULL` elsewhere and on reveal rows without a try-on id (prod ≤ 2026-09-11) | `b2b/infra/modules/delivered_events/README.md:16-29`, `:45-46`, `:61-71`; `main.tf:61-66`; `tests/events_v1.tftest.hcl:71` |
| `occurred_at` is server time at ingest | `b2b/infra/modules/delivered_events/README.md:51` |
| A billed try-on belongs to the Paris month of its first display | `billing/billing-metering/src/period.rs:46`; `src/db/mod.rs:150-152`. Exception kept out of public prose: a unit assigned after its display month is final is charged in the assignment month and keeps its display month for audit. The pages promise no invoice match, so the display-month statement stays true |
| Direct hosts on `fittingme/4` receive `tryon_result_revealed` with payload `try_on_reference` | `widget/tests/contract/fixtures/protocole/english_v4.json` (envelope `{"protocol":"fittingme/4","message":"tryon_result_revealed","payload":{"try_on_reference":…}}`); canon P36.1 (line 3092) and P36 paragraph 4 (majors 4 and 5) |
| Indicative; invoices from FittingMe's records only | ADR-098 (Notion) and P36 paragraph 3; `CONTEXT.md` **Page Event** |

The analytics adapter previously mapped `opening_id`, a type the loader never
sends, so opens were never recorded. The fence now maps `opened`; the dev run
below records `fittingme_opened` with `open_origin: tap`.

Deployed availability: dev only. The dev `/v4` loader served 27953 bytes
containing `tryon_result_revealed`, and the dev Try-On bundle was
`tryon-D6vPE0PH.js`, the bundle ticket 02 verified. Staging and production
were not inspected. Production availability is announced separately.

## Analytics adapter opening key — 2026-10-16

The loader publishes `opened` (`widget/loader/fittingme-loader.js:30`,
`"ouverture": "opened"`, widget `origin/dev` `35a4380a`); no public event has
type `opening_id`, which is the optional counter field of the `opened` wire
message (`reference/protocol.mdx`). The adapter key is now `opened`.

## Photo Refusal category policy — local unpublished draft, 2026-10-08

Documentation updated: `integration/products.mdx`, `troubleshooting/symptoms.mdx`
and their French counterparts. These are the current canonical routes; the
ticket's older prepared-catalogue and troubleshooting routes are redirects.
Navigation, public event identifiers and executable examples are unchanged.

Selected backend source: ticket 04 head
`cee74ab1cd6a9caa4384de8aecf272c3bf78c131`, merged to dev as
`8c4f57eac9da6939ff2aef29f101a4d55990c1c7`. The master supplied the measured
merge proof and dev revision read in the workspace campaign's
`evidence/04/merge-proof.json` and `evidence/04/dev-live-read.json`.
The two trees both equal `1171315747fd396edc5b47da10e3576f9b894de2`.
At 2026-10-08 13:39:52 UTC, the dev read recorded 100% traffic on
`fittingme-backend-00245-x4v`, image digest
`sha256:8fbf66c23aae56caf21844ecfd4dc954bef578eb8c8f989fac1ec9975ff97252`,
with exactly one matching merge tag. This documents that read, not a new live
probe or a claim about staging or production.

| Changed claim | Supporting source |
| --- | --- |
| Swimwear, lingerie, underwear, nightwear and children's products are excluded when identified by the catalogue category | `b2b/backend/src/services/try_on_exclusion.rs:4`, `:14`, `:36` |
| Unknown or absent category establishes no exclusion | `b2b/backend/src/services/try_on_exclusion.rs:13`, `:59`, `:125` |
| Supplied imagery does not override the category restriction | `b2b/backend/src/services/garment_image.rs:78`; `b2b/backend/src/services/bootstrap.rs:188` |
| Public bootstrap reports an outcome without a category cause | `reference/events.mdx:15`, `:24`; `fr/reference/events.mdx:15`, `:24`; backend bootstrap availability is a boolean at `b2b/backend/src/services/bootstrap.rs:198` |

The prose qualifies identification through the catalogue category: the current
implementation matches normalized known words, not every possible retailer
label. A missing or unrecognized category remains subject to the other
availability conditions. No cause field is promised in a public event.

Source fingerprint check: `shasum -a 256` on the three named backend sources.

| Source | SHA-256 |
| --- | --- |
| `backend/src/services/try_on_exclusion.rs` | `9f19afe4b6d75595eff90c3dc280fa5868b76b535929067bcc8688cb0643cb5a` |
| `backend/src/services/garment_image.rs` | `ca6a884761e8c0f87b40745bc14c1252a18a03431ea369ece4cb038c7523a985` |
| `backend/src/services/bootstrap.rs` | `ee349c9353f73d5573551cfd4f2eb79f41360ef5ac4dca464d6c2ee5270631a7` |

This companion change is local and unpublished. Desktop/mobile documentation
preview and final source/deployment recheck belong to the master and independent
`feature_browser_tester` before founder review. Publication requires separate
founder approval. See [local review](local-review.md) for measured checks and limits.

## English contract source selection — 2026-09-28

Sources were fetched before implementation. These are the selected starting revisions, not deployed revisions. Each corresponding isolated worktree started clean (0 paths).

| Repository | Selected revision |
| --- | --- |
| widget | `9161fa3af2f7f10061bc116b0f3317da66b6f7b1` |
| b2b | `5bc35a176a731c7855dfd49ec223f4bcc543ea19` |
| public-site | `97188e1e752e4a01544ef91297972c9fd8f5951e` |
| retailer-portal | `fa3c46ab5d38c1e026fb9924b6f5af369a61b686` |
| shopify-app | `40ce051d7f984939f7ef6d9452543ec3af08fa97` |
| widget-documentation | `82b697d9a9c4c82635ef87420074f25d879815ea` |
| workspace | `cc43df31bf9fe6397bd9cda62258ea1e92827543` |

The runtime mapping is normative in widget's existing loader/widget canon, P31; historical French sections and goldens remain unchanged. Canonical examples in both documentation languages use English identifiers. The actual checks and the unresolved real-generation dependency are recorded in [local review](local-review.md). Neither examples at production URLs nor local source success prove that v4 is already deployed.

Current source fingerprints (post-migration, independent of Git commit metadata):

| Source | SHA-256 |
| --- | --- |
| `widget/loader/fittingme-loader.js` | `3b590d1bde4782028a53ef9ad551b3dffe4fdd49a78eff4b5705b4419db0e55c` |
| `widget/foundation/fil.ts` | `3d2b2544ee0d90375daafa13e8044e6dd536f1c0696b5bde40a2f312afeb4ea8` |
| `widget/foundation/retailer-contract.ts` | `82ff15422460d1bacc98be4aa1cb8298cb28bd84d0672ced0497cb63dbff7d99` |
| `widget/docs/contracts/loader-widget-protocol-v2.md` | `5f2e7bab1d8124eeb4f6bc00ba2e694650f03c3ff420d795eb1cddf348520d8a` |
| `public-site/site/src/js/host-trigger.js` | `0a1c20d466ca572963f7bd5570065e5e7eb71973e27136f2e2e56b7dde8f9b09` |
| `public-site/site/src/js/public-demo.js` | `ff2270a20eea897fa58d86a352beaea36a6cf48bccb6816c4e11cf09aca8d85f` |
| `public-site/site/src/js/analytics-core.js` | `89833b04865058d55af055a032e78930705306e92917744e48d49d4bd2b03198` |
| `retailer-portal/portal-service/src/snippets.rs` | `e5bf2ec529a9d669a37a45841e47813dd127ffb00ce6077360ac74b666644e8e` |
| `shopify-app/extensions/fittingme-tryon/blocks/tryon.liquid` | `8aff6da80ca236040369329ca69876ce7172bbc44528bf5f98e7187d3f2a72a3` |

## Public demo snippet alignment — 2026-09-28

The public demo's copyable snippet now uses the shopper locale of its page and
English journey comments. Source: public-site PR [#56](https://github.com/FittingMe-AI/public-site/pull/56),
tested commit `a22a37efe39f056a5627330226f415fbe4b23e51`, squash merge
`3ad29da59aedf9028fb146e6834ee71d24770091`. The merged tree matched the tested
commit tree; dev deploy [36442457345](https://github.com/FittingMe-AI/public-site/actions/runs/36442457345)
completed its build, Terraform apply, and real-demo Chromium smoke.

Claim anchors: `public-site/site/scripts/public-demo-contract.js:438-465`
builds the two v4 journey tags with the page locale and English comments;
`public-site/site/scripts/public-demo-contract.js:840` passes the renderer locale
into the snippet builder. Generator and generated-page guards are in
`public-site/site/scripts/public-demo-contract.test.js:283` and
`public-site/site/scripts/integration-snippet.test.js:226`.

Post-deploy Playwright observations on 2026-09-28: `/demo/` carries `fr`,
`/en/demo/` carries `en`, and `/es/demo/` carries `es`; both embedded frames on
each page carry `loader_major=4`. The sample content changed, but the
documentation's normative API examples and compatibility mapping did not.

## Documentation staging deployment — 2026-09-28

Documentation PR [#10](https://github.com/FittingMe-AI/widget-documentation/pull/10)
was squash-merged to `main` as `dac93c4205e4df086a7ae2f74e51c7cfeaf1e43c`.
GitHub deployment [6714173180](https://github.com/FittingMe-AI/widget-documentation/deployments/6714173180)
reports success in environment `staging`, targeting `https://docs.fittingme.ai`.
The staged route redirected to an “Access Restricted” page in Playwright; the
deployment status is confirmed, but rendered page content could not be
independently inspected without an access code.

---

# Documentation source evidence — 2026-09-23

## French edition — 2026-09-24

The French pages under `fr/` translate the canonical 22-page English edition at
documentation commit `9b885b409aeb7947329796b977ed9f01b8663a45`. They add no
integration, API, protocol, lifecycle, service-availability, or browser-support
claims. Every fenced code example remains byte-for-byte identical to its English
counterpart; locale-specific navigation and links point to the translated route
and translated heading anchor. Validate the language tree and code parity with
`scripts/validate-docs.mjs`. Mintlify's current language navigation format was
checked against its official guide:
https://www.mintlify.com/docs/organize/navigation.

## Selected local revisions

- Documentation isolated checkout: `codex/docs-developer-redesign-20260923`, based on `376bae6`. Starting state: **clean (0 paths)**. Original dirty checkout and other worktrees preserved.
- Widget source: `/Users/ismail/Code/FittingMe.ai/widget/.worktrees/recommencer-review-20260922`, HEAD `52155bf5ff0259023d24b65307d9c9e304791720`.
- b2b source: `/Users/ismail/Code/FittingMe.ai/b2b`, HEAD `19e04182ed7580c153bf48fe3e4ec4681e6d5dd9`.
- Retailer Portal source: `/Users/ismail/Code/FittingMe.ai/retailer-portal`, HEAD `74ee22eb074b062f89b03d21ca0c2d0eb6eed51f`.

These are local source selections, not claims about remote branch currency or deployed revisions. The exact read files are fingerprinted below because an owning checkout may contain local edits. No sibling source was changed by this task.

## Claim anchors

| Documentation claim | Owning source |
| --- | --- |
| Required inputs, closed attribute list, image validation and per-embed major | `widget/loader/fittingme-loader.js:218`, `:320`, `:1162` |
| DOM identity, command verdicts, bootstrap guard | `widget/loader/fittingme-loader.js:133`, `:391`, `:535` |
| `resolve()` state, synchronous bootstrap replay, unsubscribe | `widget/loader/fittingme-loader.js:985`, `:1000` |
| Missing container and duplicate mounting behaviour | `widget/loader/fittingme-loader.js:1130` |
| Events, height, geometry negotiation | `widget/loader/fittingme-loader.js:1519`, `:1530`, `:1578`, `:1643`, `:1663`, `:1693` |
| Image URL and immutable product/image context | `widget/docs/contracts/loader-widget-protocol-v2.md:2532` (P29) |
| Direct message inventory and geometry fields | `widget/docs/contracts/loader-widget-protocol-v2.md:2010`; `widget/foundation/fil.ts:69`, `:225`, `:442` |
| Locale negotiation and French fallback | `widget/foundation/index.ts:452`; `widget/core/i18n.ts:20`; `widget/core/locales.ts:22` |
| Admin key creation, show-once, domains, rotation | `retailer-portal/docs/openapi.yaml:885`, `:935`, `:1005`, `:3071` |
| Actual French portal labels | `retailer-portal/spa/src/i18n/fr.ts:240`, `:273`, `:299` |
| Exact-host/wildcard/apex/localhost distinction | `b2b/backend/src/services/domain_rules.rs:360` (executable matching table) |
| API-key header | `b2b/backend/src/middleware/auth.rs:47` |
| Problem Details and integration-relevant codes | `b2b/backend/src/error.rs:348`, `:395` onwards |

The prose intentionally does not claim a public catalogue-management API, live product setter, size setter, immutable loader release pin, numeric browser-version promise, or account-specific retention/SLA.

## Exact source fingerprints

| Source | Bytes read | SHA-256 |
| --- | ---: | --- |
| `widget/loader/fittingme-loader.js` | 123142 | `c63b6b285811111bb2885498821d82c9094628a2ff54aac8d5df72ecfe5878a1` |
| `widget/loader/lib/embed-protocol.js` | 12618 | `f449afd1b16de6114a3a98f76614e25e42524ffeb1cc833cf2530808e1d8c292` |
| `widget/foundation/fil.ts` | 19396 | `431babc0d4f60b540ae674c11cd5260de5ba4f7b6f6ce40a7dc4780dc3908eea` |
| `widget/foundation/index.ts` | 89428 | `6857ad356cc4c891bbc1206d7c066bca959bc7baecfe4f271081f2b016296db8` |
| `widget/core/i18n.ts` | 5597 | `1a061c1a02765e42089b0706cbb3cbc04a210c67bb91e052cfa87b7596b83065` |
| `widget/core/locales.ts` | 1495 | `d00e09c4cb2429813ef979d7eeffc6858b9f7ff9f63251b5ecbcacecbc88192e` |
| `widget/docs/contracts/loader-widget-protocol-v2.md` | 201086 | `ab3ea514227773fe1e51aea962a67205c77c3623999e70888dd39868199b5c82` |
| `retailer-portal/docs/openapi.yaml` | 149262 | `4dcc3151db0deb94bc1f24a1f0a6be39a8cb6c9765a736ca48e3b34428775bdf` |
| `retailer-portal/spa/src/i18n/fr.ts` | 27735 | `eaf8e612c1c0b5d695b30b84c9a46a5f256126f641dce93ce57c20809f7271f0` |
| `b2b/backend/src/error.rs` | 77740 | `0446179da5c8635f4a18fc8a47adf6339c543eb3da2ba5d0c19c66049d79257c` |
| `b2b/backend/src/middleware/auth.rs` | 28122 | `97eb74ffd05f00f39f77d200c6aa3b2cad8811b58fd7c148bac1f6622a87e393` |
| `b2b/backend/src/services/domain_rules.rs` | 31160 | `510173dcbc7682303368423821957d9859e5a1a1920062f9f052d7b34eb25e7e` |

## External primary references

- React effect setup/cleanup and development remount behaviour: https://react.dev/reference/react/useEffect (checked 2026-09-23; linked from the guide).
- Mintlify navigation schema: https://www.mintlify.com/docs/organize/navigation (checked 2026-09-23; confirmed in the local rendered site).

## Verification scope

See `drafts/local-review.md` for actual runtime observations. Source verification does not replace a completed browser journey or establish service rollout dates.

## Fresh-review corrections — 2026-09-23

The original b2b checkout predates some deployed behavior. For these corrections, selected the already-available immutable commit `9f1cafaa806f45c47d7883d83c1012122a9928f7` (the local `origin/main` ref at inspection), using `git show <sha>:<path>`. No fetch or claim of current remote currency is implied. The widget selection remains the worktree/HEAD above.

| Corrected claim | Evidence |
| --- | --- |
| Separate framing approval | `widget/infra/cibles.json:50-59`; public `https://widget.fittingme.ai/tryon/` HEAD: HTTP 200, `frame-ancestors` permits localhost, FittingMe, Sarenza and Shopify origins, not arbitrary retailers. |
| JPEG/PNG, byte/redirect/dimension bounds | b2b selected commit: `vton-service/src/download.rs:12-15`, `vton-service/src/image.rs:15-19`, `:183-197`; URL structural checks `backend/src/services/garment_image.rs:9-29`. |
| Domain refusal at session opening | b2b selected commit: `backend/src/services/journey_session.rs:112-148`; `backend/src/error.rs` OriginRefused mapping to `origin_not_allowed` and `origin_underivable`. |
| Completion attached to close, order, rearming | `widget/foundation/index.ts:1195-1257`; report's live completion/reload checks. |
| Immediate destroy refusal and scroll lock | Independent staging reproduction in this task, reproduced before replacing the example. |
| Loader-command Back gap | Supplied review's live native/custom comparison; no product fix claimed. |
| Separate capture locale | Current widget source `capture/try-on-handoff.js:249-256`, explicit `lang` when present, otherwise navigator language and fallback. Normal handoff does not inherit loader locale; supplied review observed the difference. An older b2b copy was read first, then superseded by this current owning source. |
| Contact address | https://fittingme.ai/ publishes `contact@fittingme.ai`; public `/contact/` HEAD returned 404. |

Additional b2b source fingerprints at the selected immutable commit:

| Source | Bytes | SHA-256 |
| --- | ---: | --- |
| `vton-service/src/download.rs` | 21024 | `48487308dda5af3d29563a440efe9e6060292ed6dcd5e4f1c326ade713ee46f8` |
| `vton-service/src/image.rs` | 19145 | `4ae8474b510a7fa2ac44d91c4471f1b5a6d5ab1faed6abd89d0d18e1e37e9334` |
| `backend/src/services/garment_image.rs` | 1795 | `ee3469dd7e5a582b96b7c25d818295919a7ae6467ee507cba2e9d929537a4904` |
| `backend/src/services/journey_session.rs` | 86750 | `5a882d211ec971d13c716993e9ada74f8daf2294d5ba2ad9ccc28d718f66912d` |
| `backend/src/error.rs` | 81953 | `9f33b1a81c1f3b9d487cd84ad564921e8f66d5ab9a3dea1f791beda0c3605f06` |

See `review-response.md` for disposition and `local-review.md` for current verification and remaining acceptance limits.

## Audience wording correction — 2026-09-23

Source: the founder's clarification in this task that the reader may be an in-house developer or an external integrator working for the retailer. The retailer is FittingMe's customer and must not be assumed to be the developer's client. Fourteen public pages, the design brief, README and writing guidance were aligned with that instruction. No technical contract or executable example changed; all 15 code fences and `docs.json` match published merge `0ff3b23057d5245cb950d94dc80fe77ca7ee95ff`. See `audience-review.md` for the current verification and content fingerprints.
## Multiple garment pictures — local unpublished draft, 2026-09-29

Selected starting revisions: widget `f1df69bddc21b5616da5d6a73ea47f88be6b1e8f`, b2b `1ecf89748deb6876f1a1c5ef582e70cc8cab466a`, widget-documentation `44ddd427e375217e42748f830bbd10ce6135ed74`. The plural implementation is being edited locally in sibling repositories; these commits alone do not prove the new contract. The approved ticket is the local “Multiple garment pictures as input” PRD and `b2b/docs/intake/multiple-garment-pictures/local-design.md`.

Draft claim anchors under active implementation: widget `loader/fittingme-loader.js` (plural parse and conflict precedence), `foundation/fil.ts` (v5 message recognition), and `foundation/index.ts` (plural bootstrap transport); b2b `backend/src/routes/bootstrap.rs`, `backend/src/services/journey_session.rs`, `backend/src/services/try_on_request.rs`, and `vton-service/src/config.rs` (source and provider boundaries). Recheck final lines, selected revisions, tests and actual environment availability before any documentation commit or publication. The existing published v4 behavior remains described separately in the release and direct-protocol pages.

Affected unpublished pages: English and French quickstart, prerequisites, products, configuration, appearance, browser compatibility and troubleshooting, plus release compatibility; the deprecation notice is in `drafts/garment-image-url-deprecation.md`. Node 24 validation and local review results are recorded in `drafts/local-review.md` below. No real provider, deployment or hosted Mintlify rendering proof is claimed for v5.

## Pull-request source revisions — 2026-09-30

Reviewed implementation: b2b `41049569d5ba8dca053a31158851188390386bbf` and widget `ab677c6a6cebfeb9d023efe8414e418ec188cd7c`.
These branch revisions include the paired plural contracts; they are not deployed
release claims. Live local original-input generation, Gemini preparation and
prepared-cache generation passed using the repository model fixture and two
verified views. Evidence is recorded in b2b's ticket-scoped local-verification.md.
The portal upload interface is not part of this change.

## Accepted garment categories — 2026-10-09

Source: the founder's list of accepted garment categories, given in French in
this task (12 clothing and 8 footwear categories). The French page reproduces it
verbatim; the English page translates it in the site's British spelling and,
at the founder's request, adds the US term in parentheses where it differs
(seven categories, for example Trousers (US: pants), Trainers (US: sneakers)).

Code check: b2b origin/dev `2126f5d6`, `backend/src/services/garment_profile.rs:162`
(`classify`) maps free-text garment types to sizing measurement profiles by
keyword; no repository holds these 20 category labels. The list is therefore
documented as a product-scope statement, not as an enforced validation. The
pages make no claim about how the service treats a product outside the list and
send that case to the FittingMe contact. Measured with
`rg -l -i 'Vestes et manteaux|Joggings et survêtements|Chaussures de ville'`
across b2b, widget, ml, retailer-portal, QA, public-site and shopify-app: 0 files.

Affected pages: `integration/products.mdx` and `fr/integration/products.mdx`,
new section before "Supply garment views". No code fence, link or navigation
changed.
## Photo Refusal publication update — 2026-10-09

The founder explicitly requested the Notion update and publication to
docs.fittingme.ai on 2026-10-09. This supersedes the campaign's earlier
local-only documentation restriction.

Documentation updated: English/French products, symptoms, errors, events,
journey checks and release notes. The 22-page navigation per language and all
32 fenced examples are preserved. Current main's accepted garment-category
list from PR #13 is retained.

Selected b2b dev source: `0adac6cb111d4cc295c8631b192a04b1fc0b214b`.
Fifteen relevant implementation files, 747,124 bytes, match the reviewed owning
worktree byte-for-byte. Selected widget dev source:
`0fd282fb767218c11fbfc3f2ad032511ca2a619e`; a fresh fetch found no change.
The source-binding receipt is a private metadata file; no shopper images or
provider raw messages were read for this documentation update.

| Claim | Current owning source |
| --- | --- |
| Closed refusal/advice values, precedence and fail-open reading | `b2b/backend/src/services/photo_reading.rs:15`, `:54` |
| Optional photo fields, no empty advice, project/enforce projection | `b2b/backend/src/models/journey_session.rs:781`; `b2b/backend/src/services/journey_session.rs:2180` |
| Enforce-only selected-photo gate before generation and collection admission | `b2b/backend/src/services/anchor_lifecycle.rs:1744`; `b2b/backend/src/services/try_on_collection/admission.rs:216` |
| HTTP 422 image_invalid uses the existing public Problem Details contract | `b2b/backend/src/error.rs:783` |
| Garment-unavailable maps to service recovery | `b2b/backend/src/services/vton_api_client.rs:477` |
| Content refusals do not trigger provider fallback | `b2b/vton-service/src/orchestrator.rs:713` |
| Refusal type, eight columns, no additional details | `b2b/infra/modules/delivered_events/main.tf:23`, `:79`; `b2b/crates/tracking-events/src/generated.rs:150` |
| Daily floor of 10 distinct non-null sessions with atomic day replacement | `b2b/infra/modules/tracking/photo_reading_daily.sql.tftpl:1`, `:117` |

Fresh dev traffic read at 15:48 UTC: backend `00257-dt8`, VTON API
`00061-476`, prompt worker `00061-2zn`, widget `00392-bxh`, each 100%.
The backend uses GCS, `PHOTO_READING_MODE=project` and a 3,000 ms outer
budget. Product enforcement remains withheld after both complete instruction-v2
rounds failed p90 latency. No staging/production product promotion was made by
this campaign.

The campaign delivery report supplies the earlier actual dev demo checks:
healthy, no-person, several-person and separate-context phone refusal. Those
checks are dated evidence on the previous backend revision; the new source
comparison preserves the affected behavior. No new paid reading, render or GPU
call was made for prose-only publication. Replaced on 2026-12-18: the no-person refusal no
longer exists (see « Two refusal reasons » below).

## Delivered Events page (2026-10-16)

New page `reference/delivered-events` (+ `fr/`), founder-approved 23rd page;
the former "Delivered Events and photo refusals" section of `reference/events`
moved there and left a pointer. Sources read at b2b `origin/dev` `d416c7bb`,
b2b `origin/main` `805ae61e`, widget `origin/dev` `35a4380a`, widget
`origin/main` `d536cdcd`.

| Claim | Current owning source |
| --- | --- |
| Nine columns, order, types, `FM_` stand-in, filters (journey `tryon`, every session delivered) | `b2b/infra/modules/delivered_events/main.tf:23`, `:106`, `:130`; `README.md:17-29` |
| One dataset `delivered_events_<key>`, one view, read-only grant, location `europe-west1` | `b2b/infra/modules/delivered_events/main.tf:138-145`; `README.md` "Access" |
| Production view has `tryon_photo_refused`, no `try_on_reference` | `bq show` of the production view definition, 2026-10-16 07:00 UTC (metadata only, no rows read); b2b `origin/main` `main.tf` has no `try_on_reference` |
| `occurred_at` is server time | `b2b/backend/src/services/tracking/mod.rs:205-210`, `:275-276` |
| `session_created` once per session, not on resume | `b2b/backend/src/services/journey_session.rs:447-484`; widget `TECHNICAL-GLOSSARY.md:249-252` (anchor scope and 48 h bound) |
| Photo accepted from computer or phone | `b2b/backend/src/routes/tryon.rs:273`; `b2b/backend/src/services/device_handoff/ingest.rs:743` |
| Cart Intent = result-screen main button "Back to product", followed by a Journey Exit | widget `journeys/tryon/declaration.ts:1751-1759`; `journeys/tryon/locales.ts:256`, `:444` (same on `origin/main`) |
| Journey Exit at most once per drawer opening, page leave included | widget `foundation/journey-exit.ts:15-17` |
| Refusal at acceptance or during generation, no reason | `b2b/backend/src/services/tracking/mod.rs:890` |
| 13-month retention (396-day partitions) | `b2b/infra/modules/tracking/main.tf:401`; `variables.tf:65-69` |
| Erasure keeps rows, value becomes NULL, view shows `FM_` | `b2b/scripts/erase-correlation-ids.sh:3-9`; `delivered_events/main.tf:106` |
| `data-correlation-id` on the loader tag, `setCorrelationId`, 1-128 code points, `FM_` refused, console reason | widget `loader/fittingme-loader.js:307`, `:313-317`, `:343`, `:1699`, `:1745` |
| Value taken at drawer opening; can change within a session | widget `foundation/correlation.ts:8-13`; `b2b/infra/modules/tracking/README.md:167-208` |

Not documented on purpose (founder, 2026-10-16): internal environments and
their datasets, project ids, the internal photo-reading mode. Test traffic is
described as a separate test Retailer (founder ruling); a named test key of the
production Retailer is not distinguishable in `events_v1`. The funnel and join
examples passed a BigQuery dry run (no rows read) on the dev view on
2026-10-16; the MERGE example was not run, as it needs a target table.

## Correlation identifier in the loader reference (2026-10-16)

`reference/configuration` gains the optional `data-correlation-id` row and a
validation bullet; `reference/javascript` gains the "Correlation identifier"
section for `window.FittingMe.setCorrelationId(id)` (+ `fr/`). The French
Delivered Events page now says "panneau" for the drawer, like the other
French pages. Sources read at widget `origin/main` `d536cdcd`.

| Claim | Current owning source |
| --- | --- |
| Attribute on the loader tag, read untrimmed, never in a URL | widget `loader/fittingme-loader.js:294-307`, `:464`, `:1745`; `loader/lib/embed-protocol.js:144-159`, `:201` |
| 1-128 code points, `FM_` refused, not-text refused, one console warning | widget `loader/fittingme-loader.js:313-317`, `:343-357` |
| A refusal leaves no value in force; same value twice changes nothing; never throws | widget `loader/fittingme-loader.js:358-384` |
| Page method, no element, no verdict; `""`, `null`, `undefined` clear; exists after the first accepted tag | widget `loader/fittingme-loader.js:1691-1701`, `:405-425` |
| Value taken at drawer opening; a value set while open applies to the next opening | widget `foundation/correlation.ts:1-15` |

## Required page photos (2026-10-18)

Change: every product page supplies `data-garment-image-urls` (catalog-simplification ticket 03,
ADR-102); the pages no longer offer an embed without page photos. English and French:
`start/prerequisites`, `integration/products`, `reference/configuration`, `reference/protocol`,
`testing/security`, `troubleshooting/support`, `troubleshooting/symptoms`.

Selected revisions: widget `5ee50eaa` (origin/dev), b2b `1d711aa9` (origin/dev),
widget-documentation `135bf093` (origin/main).

Anchors: the v5 loader still mounts without either image attribute and then forwards an empty list; the deprecated singular alias alone becomes a one-item list
(widget `loader/fittingme-loader.js:537`, `:564`, `:573`; `loader/test/protocol-host-list.test.mjs:541`;
`loader/AGENTS.md:63`); b2b uses catalogue imagery first and the page list when it has none
(`backend/src/services/bootstrap.rs:177`; `vton-service/src/garment_images/resolver.rs:226`,
`:300`). `scripts/validate-docs.mjs` now refuses a configuration reference that does not list the
attribute exactly once, as a code-formatted row of its required table, and a code-example
`<script>` element that loads `/v5/fittingme-loader.js` without it. It does not check wording,
attribute values or a loader created in JavaScript.

No claim of deployed v5 availability or of b2b reading Product Service in production.

## Desktop QR code only on request (2026-10-26)

Change: the loader reference documents the optional `data-qr-code` attribute (campaign
desktop-qr-code ticket 04, founder rulings 2026-10-26). English and French:
`reference/configuration` (row and validation bullet), `introduction`, `testing/journey`,
`testing/launch`. The phone handoff is no longer presented as always present.

Selected revisions: widget `84f3af9e` (origin/dev, widget#507; not yet in production),
widget-documentation `0c6daac` (origin/main). Unreleased: merge only after widget P37 is live in
production; before that the production loader refuses an embed that carries `data-qr-code`.

| Claim | Current owning source |
| --- | --- |
| Optional loader attribute, forwarded as `qr_code` only when set, trimmed | widget `loader/lib/embed-protocol.js:201`; `loader/fittingme-loader.js:301`; protocol § 2.2 row and decision P37 |
| Only `true` turns the QR code on; missing, empty or `false` keep it off with no message; any other value keeps it off and logs one console error naming `data-qr-code` | widget `foundation/embed-bootstrap.ts:20-28` |
| Try-On only: the Try-On entry reads it; the Sizing entry never does | widget `build/tryon.entry.ts:22`; `foundation/index.ts:1665-1666` |
| Off: no handoff link, no QR code on desktop | widget `foundation/tryon.ts:1159-1160` |

Deviation from the ticket's wording: the validation bullet says "other than `true`, `false` or
empty", because an empty value is silent (`foundation/embed-bootstrap.ts:23-24`). DeepL Write
reviewed the French (2026-10-26): accepted two comma changes; refused capitalising `true`,
dropping code backticks and a full stop in a table cell.

## Photo refusal before Start, back in the public pages (2026-11-05)

Change: `reference/errors`, `troubleshooting/symptoms` and `testing/journey`, English and French,
describe the refusal before Start again. This reverses the removal recorded under "Client-only
rewrite — 2026-10-21", which stood because photo reading was off outside dev. Headings and anchors
are unchanged.

Selected revisions: b2b `32a6ad68` (main, production release b2b#775; the cited b2b files are
byte-identical to b2b#771's `66629dcc`), widget `4f7776ed` (origin/main), widget-documentation
`a5c5b49` (origin/main). Production has served `PHOTO_READING_MODE=project` since that release:
`fittingme-backend-00200-rzk`, read at 2026-11-06T06:52:54Z. No refusal has run in production; the
measurements below come from staging. Publish only on the founder's approval of these pages.

| Claim | Current owning source |
| --- | --- |
| Production reads each new photo and refuses in `project` | b2b `infra/envs/prod/terraform.tfvars:341`; `backend/src/services/photo_reading.rs:106` (`refusal_in_force`: `project` and `enforce` alike) |
| Replaced on 2026-12-18 (see « Two refusal reasons » below). Old claim: refusal causes: no person, a clearly young child, explicit nudity, a blocked reading | b2b `backend/src/services/photo_reading.rs:57` (`decide`); `vton-service/src/photo_reading/mod.rs:50-52`; widget `foundation/photo-verdict.ts:10-15` |
| A refusal asks for another photo and offers no Start | widget `journeys/tryon/declaration.ts:732` and `:1506-1508` (`t1-refus`: the only action is `CHOOSE_OTHER_PHOTO`) |
| A launch of a refused photo returns HTTP 422 `image_invalid` | b2b `backend/src/services/try_on_collection/admission.rs:342-347`; `backend/src/services/anchor_lifecycle.rs:2311-2316` |
| The code covers other unusable images and gives no cause | b2b `backend/src/services/try_on_collection/admission.rs:331,335,352` |
| Advice about several people, framing, blur or darkness keeps Start | b2b `backend/src/services/photo_reading.rs:80-88`; widget `foundation/photo-verdict.ts:31-36`, `journeys/tryon/declaration.ts:418-420` and `:502-508` |
| A slow or unavailable reading keeps the journey | b2b `backend/src/services/anchor_lifecycle.rs:2308-2310` |
| During handoff the refusal shows on the phone and the drawer follows | b2b `backend/src/services/device_handoff/mod.rs:599-616`; widget `foundation/tryon.ts:1096-1110` |

Measured on staging, 2026-11-05 06:29Z and 06:30Z, b2b `209cec50`, backend `fittingme-backend-00106-jjm`,
`PHOTO_READING_MODE=project`. A photo of shoes reached `t1-refus`: the message says no person appears,
"Choisir une autre photo" is the only action, and the event reads `read / refused / no_person / version 2`.
With the refusal hidden from the widget, as in a stale tab, the real launch answered HTTP 422
`application/problem+json` with code `image_invalid`, the widget went back to `t1-refus`, and the Session
has no `tryon_launch`, `vton_started` or `vton_result` event. Replaced on 2026-12-18: a photo of shoes is
no longer refused, and `no_person` is no longer a refusal reason (see « Two refusal reasons » below). Advice, the phone handoff and a slow reading
were not exercised for this change; they rest on the sources above.

Not restated from the old text: "the provider remains the backstop". Gemini requests no longer carry
`personGeneration` (b2b#728), so that sentence is no longer true for a child's photo.

DeepL EN→FR comparison (2026-11-05, formality `more`, glossary "FittingMe widget"): accepted "dès
que" and "également… sans en préciser la cause"; refused "Démarrer", "voyage", "consigne",
"tiroir", "barre d'icônes", "fenêtre contextuelle", "masquée" and "en bas âge", which leave the
product vocabulary or change the meaning. The other French sentences come from the wording removed
in `0c6daac`.

## Ninth `events_v1` column in production (2026-11-06)

Change: `reference/delivered-events` and `reference/events`, English and French, no longer say that
production datasets lack `try_on_reference` or that FittingMe tells the reader when it arrives. This
removes the qualifiers recorded under "Shown try-on renders — production state, 2026-10-21" and kept
under "Client-only rewrite — 2026-10-21". They were true at b2b `805ae61e` and stopped being true with
the next b2b production release. Headings and anchors are unchanged.

Selected revisions: b2b `32a6ad68` (origin/main), widget-documentation `4e0b7551` (origin/main).

| Claim | Current owning source |
| --- | --- |
| `events_v1` has nine columns, `try_on_reference` last | b2b `infra/modules/delivered_events/README.md:17`, `:29`; `main.tf:111` |
| Only `tryon_result_revealed` rows derive a value; other rows have `NULL` | b2b `infra/modules/delivered_events/main.tf:63-69` |
| The value equals the Page Event's reference | b2b `infra/modules/delivered_events/README.md:64-70`; `tests/contract/fixtures/try-on-reference-v1/` |
| The column reached production with b2b#584, merge `9ffad716`, 2026-10-22T00:43:16Z | `git log --first-parent origin/main --format='%h %cI' -S'try_on_reference' -- infra/modules/delivered_events/main.tf` |

Measured in production on 2026-11-06, metadata and aggregates only: `bq show` on the `events_v1` view
lists the nine columns in the order of the page's table, last modified 2026-10-22T01:05:09Z. The column
is set on every reveal row of the view and on no other row. A Page Event was not compared with a row in
production: that comparison ran on dev and staging in October 2026. The live pages are behind an access
code and were not read.

DeepL Write (2026-11-06): no change accepted. It capitalised code spans, changed `tryon_result_revealed`
to `try_on_result_revealed` and lowered the product term « Événements Livrés ».

## Sizing gender preselection (2026-10-28)

Change: the loader reference documents the optional `data-input-gender` attribute (founder
rulings 2026-10-28, Sizing first-step grilling, Q10–Q14). English and French:
`reference/configuration` (row and validation bullet). The guide stays Try-On only; the row
names the one journey that reads it.

Selected revisions: widget `902bd13a` (widget#517, on origin/main at `4f7776ed`),
widget-documentation `a5c5b49` (origin/main). Published on the founder's instruction of
2026-11-06. Measured that day: the production loader at `/v5/` (last modified
2026-10-31T18:21:38Z) lists `input_gender`. The guide's `data-journey` row still names only `tryon`,
so this row names a journey the guide does not offer.

| Claim | Current owning source |
| --- | --- |
| Optional loader attribute, forwarded as `input_gender` only when set, trimmed | widget `loader/lib/embed-protocol.js:202`; `loader/fittingme-loader.js:302`; protocol § 2.2 row and decision P38 |
| Only `male` or `female` preselect; missing or empty preselect nothing with no message; any other value preselects nothing and logs one console error naming `data-input-gender`; the embed still mounts | widget `foundation/embed-bootstrap.ts:30-38` |
| Size recommendation only: the Sizing entry reads it; the Try-On entry never does | widget `build/sizing.entry.ts:77`; `foundation/index.ts:1672-1673` |
| It fills an empty gender only; a saved profile's gender wins, and the shopper can change the radio | widget `foundation/sizing.ts:1333-1339`; `tests/browserless/sizing-input-gender.test.ts` |

DeepL Write reviewed the French (2026-10-28): accepted one comma; refused a full stop in a table
cell, capitalising the code values `male`/`female` and lower-casing « Essayage ».

## Retailer Portal removed (2026-11-06)

Documentation updated: `start/prerequisites`, `maintenance/updates`, `testing/security`,
`testing/journey`, `testing/launch`, `reference/errors`, `troubleshooting/symptoms`,
`troubleshooting/support`, `integration/appearance` and `introduction`, English and `fr/`.
Headings changed: « Configure domains » became « Choose the domains » (fr « Configurer les
domaines » → « Choisir les domaines »), and « Adapt the portal snippet » became « Use the quickstart
tag » (fr « Adapter l’extrait du portail » → « Utiliser la balise du démarrage rapide »). No page,
b2b, widget or public-site origin linked to the old anchors.

Selected revisions: b2b `32a6ad68` (origin/main), public-site `4504dfa` (origin/main),
retailer-portal `b672371` (origin/main), widget-documentation `3371e49` (origin/main).

| Claim family | Owning source |
| --- | --- |
| No retailer screen; a change to a key, its domains or a Brand Kit goes through FittingMe | ADR-109, Consequences (founder decision of 2026-11-06) |
| FittingMe creates, rotates and revokes keys and changes their domains through b2b's internal routes | b2b `backend/src/routes/mod.rs:558`, `:563`, `:567`, `:571`; public-site `scripts/widget-key.mjs:1` creates one key and nothing else |
| The service shows a key only once | b2b `backend/src/routes/internal_portal.rs:940`, `:946` |
| The previous key stays valid until it is revoked; a second rotation needs that revocation first | b2b `internal_portal.rs:1116`, `:1145` (`rotation_in_progress`) |
| A key holds 1 to 20 domains (wording only) | b2b `backend/src/services/domain_rules.rs:62`, `:350` |
| Brand Kit « Kit de Marque » | `CONTEXT.md` at the workspace root, Brand Kit |

Not verified: a live call to b2b's internal routes as the kept account (ADR-109, « Not verified at
delivery »). FittingMe's channel to hand over a key is not defined, so the pages name none. Other
`drafts/` records keep their dated portal statements as history.

The French sentences began as DeepL drafts, then took the terms of this edition. DeepL has no
English-to-French dictionary in the account's glossary « FittingMe widget ».

## `data-api-key` alias of the retailer key (2026-11-25)

Change: `reference/configuration` (English and `fr/`) names `data-api-key` as an accepted alias of
`data-retailer-key` (developer ruling of 2026-11-25, protocol decision P39). The quickstarts keep
`data-retailer-key`, the recommended name. No other page names a retailer-key attribute.

Selected revision: widget#670 (commit `e40ba8b8`), on widget `main` through widget#673 (merge commit
`8da53b37`, 2026-11-26). Served in production on 2026-11-26: `/v4/` and `/v5/` loaders at
`widget.fittingme.ai`; on `https://fittingme.ai/demo/` a Try-On embed with `data-api-key` only booted
with outcome `eligible`, and two different values gave the one console error and no iframe. Published
on a developer's approval in chat (2026-11-26).

| Claim | Current owning source |
| --- | --- |
| `data-api-key` alone gives the retailer key, trimmed; the URL carries `retailer_key` only | widget `loader/fittingme-loader.js` (`readHostData`, `field.param === 'retailer_key'`); `loader/test/loader-api.test.js` (P39 tests, `/v4/` and `/v5/`) |
| Two different values: one console error naming both attributes, no value, no mount; equal values mount | widget `loader/fittingme-loader.js`; protocol § 2.2 amendment of 2026-11-25 and decision P39 |

The French sentences began as DeepL drafts (2026-11-25), then took the terms of this edition
(« loader », « intégration », « ne se monte pas »).

## Two refusal reasons (2026-12-18)

Production refuses a photo before Start only for explicit nudity or a reading blocked by the model. The
no-person and young-child refusals ended with b2b#1134 (`72613b2b9`), in production since b2b `main`
`1b60fd188` (« Release production » run: success, 2026-12-18T00:13:34Z).

| Claim | Current owning source (b2b `main` `1b60fd188`) |
| --- | --- |
| Refusal causes: explicit nudity, a blocked reading | `backend/src/platform/vton_photo_reading.rs:26` (`RefusalReason`: `blocked`, `explicit_nudity`) |
| A product photo starts a Try-On: the « Photo with no person » test row is removed | same source: no other refusal reason exists |
| FittingMe never offers Try-On for children's products (kept, `integration/products`) | Sentence not changed and not read again for this change: it is a product rule, not a photo refusal |

Pages changed, both locales: `troubleshooting/symptoms` (row « Refusal before Start ») and
`testing/journey` (row « Photo with no person » removed). No refusal was exercised for this change: the
claim rests on the source and the production run above. No preview: no `mint` binary is installed.

## Add-to-cart request (2026-12-23)

Change: the attribute `data-add-to-cart-event` and the sixth Page Event `add_to_cart_requested`
(ADR-116, protocol decision P40), with a code example and three rules. Pages, English and `fr/`:
`reference/events`, `reference/configuration`, `reference/delivered-events`, `integration/react`,
`integration/analytics`, `testing/journey`, `testing/launch`. No other page lists the events.

Selected revision: widget `2fe629e0` (`origin/dev`). **Not in production on 2026-12-23**: widget
`origin/main` does not hold it. An older loader refuses the attribute and Try-On disappears, so this
change is published only when that loader is in production and the founder has approved the text.

| Claim | Current owning source (widget `2fe629e0`) |
| --- | --- |
| Attribute, forwarded by the loader; only `true` turns it on; another value logs one error and the embed mounts | `loader/fittingme-loader.js:248`; `src/fetchers/embedBootstrapFetcher.ts:25`, `:38`; `tests/browser/add-to-cart-request.spec.ts:160`, `:173` |
| Fields `type`, `embed`, `product_color_id`; the Product Color is read at the tap | `loader/fittingme-loader.js:2440`; `src/pages/tryon/tryOnObserver.ts:62`; `tests/browser/add-to-cart-request.spec.ts:86` |
| After `closed`, and after `completed` when it is sent; one event per tap; never replayed; `/v4` and `/v5` only | `docs/contracts/loader-widget-protocol-v2.md` § P40 (line 3149) and § 9.2 |
| The close button, Escape and Back do not send it | `tests/browser/add-to-cart-request.spec.ts:184` |
| No subscriber: one console warning per tap. A subscriber that ignores the event: no warning | `loader/fittingme-loader.js:2440`; `tests/browser/add-to-cart-request.spec.ts:206`; § P40, Limit |
| A page that removes the embed or unsubscribes on `closed` can lose it | § P40; `loader/fittingme-loader.js:711` (delivery to the subscribers of the moment) |
| An older loader refuses the attribute, and the embed does not mount | § P40, Mixed versions; § 2.4 |
| `cart_intent_expressed` is one row per tap, with the attribute on or off | § P40, last sentence; `src/pages/tryon/tryOnObserver.ts:52` |

`scripts/check-loader-parity.mjs` loses its exemption `sizing`: the published loader has no such
method, and the check failed on `main` before this change.

The French sentences began as DeepL drafts (formal « vous »), then took the terms of this edition.
DeepL then translated them back to English, sentence by sentence, for a comparison of the meaning.

## Try-On limit for each browser (2026-12-26)

Change: two rows (`try_on_daily_limit_reached` and `try_on_monthly_limit_reached`) in the common
journey errors table and the new section « Try-On limit for each browser » (campaign
try-on-limits, ticket 19). Pages changed, English and `fr/`: `reference/errors.mdx` and
`fr/reference/errors.mdx`. No new page and no `docs.json` change.

Selected revisions: b2b `477b33d6b33c47b1b466cee8187bdb1bb76ac821` (`dev`) and widget
`5286e550d2de132cb50eba52513b30399f2101a6` (`dev`); the widget contract file
`docs/contracts/widget-api-v2.openapi.yaml` is unchanged since widget
`f9ff7db7d431341db09c5c88cca7074479637b05`.

On 2026-12-26 the limit was not active in production. Production refuses at the limit since
2026-12-28 10:33:55 UTC (b2b `97ec50d964b280d6378412187aee6769a2de611a`, `main`); the source files
of the two codes, the count and the label are unchanged between the selected b2b revision and that
one. The founder approved the text on 2026-12-26 and its publication on 2026-12-28.

| Claim | Owning source |
| --- | --- |
| `try_on_daily_limit_reached` / HTTP 429, no `Retry-After`, reopens at the next day, Paris time | b2b `backend/src/http/problem.rs:208-215`, `:448-451`; `backend/src/http/router.rs:1194`; widget `docs/contracts/widget-api-v2.openapi.yaml:112`, `:172-174`; tests: b2b `backend/tests/try_on_http/limit.rs:272`, `:1146`; widget `tests/browserless/tryon/limits-contract.test.ts:21` |
| `try_on_monthly_limit_reached` / HTTP 429, no `Retry-After`, reopens at the next month, Paris time | b2b `backend/src/http/problem.rs:216-223`, `:452-455`; `backend/src/http/router.rs:1194`; widget `docs/contracts/widget-api-v2.openapi.yaml:113`, `:172-174`; tests: b2b `backend/tests/try_on_http/limit.rs:272`, `:1240`; widget `tests/browserless/tryon/limits-contract.test.ts:21` |
| Daily and monthly per-browser Try-On launch limits on a storefront, applied when the limit is on | b2b `backend/src/config.rs:105-109`; `backend/src/try_on/service/limit.rs:107-124`, `:266-306`; tests: b2b `backend/tests/try_on_http/limit.rs:470`, `:1146`, `:1240`, `:1676` |
| Each Retailer can have its own daily and monthly limits; FittingMe sets and changes them | b2b `backend/src/try_on/service/limit.rs:14-26`, `:37-50`; `backend/src/try_on/routes.rs:259`; `backend/src/try_on/service/photo.rs:254`; ADR-109 (no retailer screen); tests: b2b `backend/src/try_on/service/limit.rs:381`; `backend/tests/try_on_http/limit.rs:746`, `:1560`; `backend/tests/try_on_http/limit_snapshot.rs:787` |
| Calendar day and calendar month in Paris time; count starts again at midnight and on the first day of the month, Paris time | b2b `backend/src/try_on/repo/launch_count.rs:56-65`, `:92-108`, `:149-175`; widget `docs/contracts/widget-api-v2.openapi.yaml:112-113`, `:2734-2757`; tests: b2b `backend/tests/try_on_http/limit.rs:522`, `:556` |
| What counts: first Try-On of a product, each other colour, the same product again, and a Try-On that fails after it started | b2b `backend/src/try_on/service/admission.rs:588-595`, `:817` (count commits at admission before dispatch); `backend/src/try_on/service/settlement.rs` and `backend/src/try_on/repo/launch_count.rs:70-87` (no decrement on failure); widget `docs/contracts/widget-api-v2.openapi.yaml:707-711`, `:749-750`; tests: b2b `backend/tests/try_on_http/limit.rs:384`, `:1095`, `:1146`, `:1821` |
| What does not count: a launch that the service refuses | b2b `backend/src/try_on/service/limit.rs:266-288` (returns error, rolling back the transaction); `backend/src/try_on/service/admission.rs:556-595`; tests: b2b `backend/tests/try_on_http/limit.rs:848`, `:1330`, `:1390` |
| A photo upload alone adds nothing to the count; the Try-On that it starts counts; a photo sent from the phone page only stores the photo | b2b `backend/src/try_on/service/photo.rs:214-261`, `:445-507` (drawer direct upload starts a Try-On through admission), `:300-318`, `:331-395` (phone upload stores the photo without counting a launch); tests: b2b `backend/tests/try_on_http/limit_upload.rs:502`; `backend/tests/try_on_http/limit.rs:1022` |
| Result label when 3 launches or fewer remain; day or month count (month wins ties); last-of-period message at 0 | b2b `backend/src/try_on/service/limit.rs:10`, `:85-103`, `:127-139`, `:204-239`; `backend/src/try_on/service/snapshot.rs:532-542`; widget `docs/contracts/widget-api-v2.openapi.yaml:2732-2757`; `src/pages/tryon/screens/renderScreen.ts:38-84`; `src/lib/tryon/locales/en.ts:201-206`; `src/lib/tryon/locales/fr.ts:269-274`; tests: b2b `backend/src/try_on/service/limit.rs:495`; `backend/tests/try_on_http/limit_snapshot.rs:336`, `:399`; widget `tests/browserless/tryon/tryon-limit-result.test.ts:301`; `tests/browser/tryon/tryon-limit.spec.ts:508` |
| At the limit, screen in place of the photo step: period used up, when Try-On comes back (tomorrow or next month), no number, no retry, back to product, earlier try-ons when the browser has saved ones | widget `src/pages/tryon/screens/limitRefusalScreen.ts:8-37`; `src/pages/tryon/states.ts:129-130`, `:185`, `:200`, `:535-541`; `src/pages/tryon/tryOnServices.ts:686-757`; `src/lib/tryon/tryOnLimit.ts:31-42`; `src/lib/tryon/locales/en.ts:186-188`; `src/lib/tryon/locales/fr.ts:257-259`; tests: widget `tests/browserless/tryon/tryon-limit.test.ts:389-477`, `:541`; `tests/browserless/tryon/tryon-limit-zero.test.ts:932`, `:1199`; `tests/browser/tryon/tryon-limit.spec.ts:256-384` |
| On a result at 0 remaining, untried colours are disabled and already made colours stay usable | widget `src/lib/tryon/colorVariations.ts:90-108`; `src/views/tryon/colorRowView.ts:63-89`; `src/styles.css:2129-2131`; tests: widget `tests/browserless/tryon/tryon-limit-result.test.ts:396`, `:455`; `tests/browser/tryon/tryon-limit.spec.ts:560` |
| On the phone page, one final message asking the shopper to go back to the computer, with no retry | b2b `backend/src/try_on/service/photo.rs:665-679`; widget `capture/lib/brand/refusal-messages.js:54-55`; `capture/lib/uploadErrors.js:64-65`; `capture/views/handoffView.js:97-102`; `capture/locales/en.json:48`; `capture/locales/fr.json:48`; tests: b2b `backend/tests/try_on_http/limit_upload.rs:361`; widget `tests/browser/capture-tryon-handoff.spec.ts:1505-1534` |
| Integrator handling: widget owns the message (final refusal, no retry) and the storefront stays usable | widget `src/pages/tryon/tryOnServices.ts:90-102`; `src/pages/tryon/screens/limitRefusalScreen.ts:20-36`; b2b `backend/src/http/problem.rs:208-223`, `:448-455`; tests: widget `tests/browserless/tryon/tryon-limit.test.ts:420`, `:583`; b2b `backend/tests/try_on_http/limit.rs:1215-1221`, `:1869` |
