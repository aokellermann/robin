# Deploying and the origin

Nothing about the site is hardcoded: the Worker derives its origin (OAuth issuer, resource
metadata, consent-page text) from each request's URL, building one `OAuthProvider` per origin
seen. `wrangler.jsonc` is the generic template (KV id placeholder, workers.dev route). The
author's config, including `account_id` (so non-interactive deploys from Claude Code's Bash
tool work without `CLOUDFLARE_ACCOUNT_ID`) and the KV namespace, is in `wrangler.prod.jsonc`,
gitignored via `wrangler.*.jsonc`; the deployed URL is deliberately not written down in the
repo (ask the user or read the deploy output). Since 2026-10-09 it is on the workers.dev
subdomain with no custom domain. Note that `wrangler dev` with a custom-domain route rewrites
request hosts to that route, so plain http dev then fails the OAuth library's loopback check;
use `--local-protocol https` in that case.

Wrangler never detaches a custom domain: dropping `routes` leaves it serving the Worker. Use
the API (`DELETE /accounts/{id}/workers/domains/{domainId}`, listed via `GET .../workers/domains`,
bearer = `oauth_token` in `~/.config/.wrangler/config/default.toml`). To take the site offline
temporarily, deploy a one-file stub Worker with the same `name` (no assets or KV) that
returns 503 from a scratch directory; a normal deploy restores everything (KV and OAuth
grants are untouched by the stub).
