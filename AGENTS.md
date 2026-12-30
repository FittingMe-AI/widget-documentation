# FittingMe Public Documentation (`widget-documentation`)

Retailer-facing Mintlify integration docs (virtual try-on only; Sizing is out of scope). MDX pages + `docs.json` navigation. Single branch: **`main`** (merge = publish; requires explicit developer approval).

## Boundary & invariants

1. **Public site safety:** Never commit secrets, live credentials, or production retailer keys. Use explicit placeholders (`YOUR_PUBLISHABLE_KEY`). Do not document internal admin, QA, or billing internals. No retailer UI exists (ADR-109): frame access, keys, and domain setup as FittingMe-assisted requests.
2. **Approved page list:** `docs.json` must match `drafts/documentation-design.md` (Navigation) in order and groups, mirrored by `fr/`. Adding/removing a page needs founder approval.
3. **English is canonical:** keep runnable code fences byte-identical across locales; validate route, link, anchor, and code-block parity.
4. **Verify against live source before claiming:**
   - Loader, attributes, direct protocol, public events: `widget` (`loader/fittingme-loader.js`, `loader/lib/embed-protocol.js`, `tests/contract/fixtures/protocole/`).
   - API, auth (`X-API-Key`), domains, errors: `b2b/backend` (`src/http/router.rs`, `src/error.rs`).
   - Delivered Events (`events_v1`): `b2b/infra/modules/delivered_events/` (`README.md`, `main.tf`).
   - Design tokens & SVG brand assets: `public-site/site/public/design-system/fm-tokens.css` (copy SVGs byte-identically, verify with `shasum -a 256`).
5. **Provenance:** cite supporting locations as `repo/file:line` in commit bodies and update `drafts/documentation-provenance.md` with source revisions. Merged source ≠ deployed availability.
6. **RFC 9457 Problem Documents:** `application/problem+json`, `type: https://fittingme.ai/problems/<slug>` (stable IDs, **never dereferenced** — decision D-F8), `code` derived from slug, query-free `instance`.
7. **Brand style:** palette `#ffffff`, `#eaeae4`, `#b4ad91`, `#000000`, Outfit font, square corners (no default Mintlify blue/yellow callouts).
8. **Vocabulary:** workspace root `CONTEXT.md` (find via `git worktree list`, never `../`).

## Workflow & validation

Open **draft PRs** (`gh pr create --draft`) only after developer confirmation; never push directly or auto-merge to `main`. Stage explicit paths only (no `git add -A`, no `git stash`, no `--no-verify`).

```bash
node scripts/validate-docs.mjs
node scripts/check-loader-parity.mjs   # local only, after widget loader changes
git diff --check
```

CI (`.github/workflows/validate.yml`) runs `validate-docs.mjs` and `git diff --check`.
