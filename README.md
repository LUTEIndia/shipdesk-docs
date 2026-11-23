# Shipdesk public docs

Source of **https://docs.apps.lute.co.in**: the public Shipdesk API, authentication, webhooks and integration guides. Built and hosted by [Mintlify](https://mintlify.com), deployed on every push to `main`.

This site is public. It must only describe what an integrator sees: Shipdesk's own request and response formats. Never document, quote or paste courier responses, internal field names, database columns or internal endpoints (those belong in the private wiki, `shipdesk-wiki`).

## Edit

```bash
npm i -g mint        # once
mint dev             # preview at http://localhost:3000
mint validate        # content, OpenAPI and a strict build; CI runs this on every pull request
mint broken-links
```

| Path | What it is |
|---|---|
| `docs.json` | Navigation, branding, domain settings |
| `*.mdx`, `guides/`, `reference/` | Pages |
| `openapi.yaml` | The API reference (generated pages under *API reference*). Keep it in step with `apps/api/src/routes/publicApi.ts` and `publicApiOps.ts` in the Shipdesk repo. Check with `python3 scripts/check-docs-contract.py <path to this openapi.yaml>` from the app repo |

## Rules of thumb
- Change the API in the app repo and this repo in the same release; the reference is a contract.
- Every example response uses the standard envelope (`success`, `data`, `error`, `meta`).
- Use obviously fake data (`ORD-1042`, `Asha`, `9876543210`).

## Look and feel
Black and white only, Inter, the app's favicon and logo. Colour only on badges and code. Use blockquotes (`> **Note.** ...`), not the coloured `Note`/`Warning` components.
