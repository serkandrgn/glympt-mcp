# MCP distribution

The current npm release is `@glympt/mcp@0.3.0`. The `glympt-mcp` executable requires Node.js 22 or newer.
Registry identity: `io.github.serkandrgn/glympt`.

## Publication status

| Destination           | Status                                  | Evidence / next step                                                                                                                                                                                                                                                                                                                     |
| --------------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| npm                   | Live: 0.3.0                             | [Public package](https://www.npmjs.com/package/@glympt/mcp). Verified the latest tag, tarball integrity and clean installation with 17 tools.                                                                                                                                                                                            |
| Official MCP Registry | Live: 0.1.0                             | [Public record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.serkandrgn%2Fglympt/versions/0.1.0). Active entry contains the npm stdio adapter and hosted OAuth remote; fetched metadata matches `server.json`.                                                                                                        |
| Glama                 | Live; directory connection test pending | [Glympt connector](https://glama.ai/mcp/connectors/com.glympt.mcp/glympt). Public description, endpoint and ownership verified. Glama reports “Not tested.”                                                                                                                                                                              |
| MCP.Directory         | Submitted; review pending               | [Submission form](https://mcp.directory/submit) confirmed “Server Submitted!” after receiving the public repository, npm package and paid-access description. No live entry verified.                                                                                                                                                    |
| Smithery              | Ready for re-scan after CIMD fix        | [Release status](https://smithery.ai/servers/durgun-serkan/glympt/releases). Backend CIMD now allows subdomain-hosted metadata documents (`connect.smithery.ai` declaring `client_uri: smithery.ai`) while keeping `post_logout_redirect_uris`, `redirect_uris`, and PKCE S256 strictly validated. Re-trigger scan after backend deploy. |
| PulseMCP              | Not submitted; directory paused         | New submissions and listing changes are currently paused.                                                                                                                                                                                                                                                                                |
| MCP.so                | Not submitted; paid submission          | Current submission form requires a $39 payment. No purchase authorized or made.                                                                                                                                                                                                                                                          |

An accepted submission is not a live listing. Confirm each public entry before changing its status.

## Listing copy

**Name:** Glympt

**Short description:** Website technology enrichment and prospecting with bulk workflows, saved lists and CSV exports.

**Description:** Glympt connects MCP clients to a technographic data platform for developers, agencies and small sales teams. Detect technologies on domains, enrich domain arrays, follow batch progress, and search currently indexed websites by included/excluded technologies, confidence, scan freshness and estimated country. Build workspace prospect lists, export CSV snapshots, retrieve authenticated export chunks, and check usage and query credits.

Connect directly to `https://mcp.glympt.com/mcp` through hosted OAuth (available on Free workspaces using 25 monthly trial credits at 15 req/min, as well as Pro, Business, and custom plans), or run the npm stdio adapter with your own scoped `GLYMPT_API_KEY` (requires an API-enabled paid plan). Hosted authorization belongs to each user and selected workspace. No shared customer credential is used.

Enrichment spends one query credit per unique normalized domain, including API cache hits. Reads, saved-list actions and exports do not spend enrichment credits; all product requests count toward workspace rate limits. Mutations require stable idempotency keys. The Glympt API owns entitlements, scopes, ownership, credits and refunds.

Geography is estimated from website signals. Results include confidence and scan dates. Glympt does not provide contact enrichment or firmographic filters, and does not claim internet-wide real-time coverage or competitor-scale historical data.

**Verification:** Hosted OAuth connection and read-only usage have passed in ChatGPT web, Claude web, Codex and Cursor desktop (Agent mode). Broader 14-tool enrichment/list/export workflows were tested separately using the SDK. Claude Code CLI remains unverified. Local package tests use a mock API and cover modern and legacy stdio protocol discovery.

**Website:** https://glympt.com/mcp

**Documentation:** https://glympt.com/docs/mcp

**Source:** https://github.com/serkandrgn/glympt-mcp

**Hosted transport:** Streamable HTTP, OAuth. No static bearer header or dashboard API key.

**Local transport:** stdio, `npx --yes @glympt/mcp@0.3.0`, secret `GLYMPT_API_KEY`, optional `GLYMPT_API_BASE_URL` (default `https://api.glympt.com`).

## Target selection and requirements

- [Glama](https://glama.ai/mcp/faq): indexes public GitHub source with license/security checks; also supports remote OAuth connector listings. The hosted endpoint was submitted and is now publicly listed; its own connection test is pending. No customer credential was supplied.
- [Smithery](https://smithery.ai/docs/build/publish): accepts an existing HTTPS Streamable HTTP endpoint and supports CIMD OAuth. Its URL publication uses the Smithery Gateway to proxy the upstream service. Keep the direct Glympt endpoint prominent; do not weaken workspace authorization or provide a shared API key. If scanning requires paid authorization, complete that explicitly with a controlled workspace or leave the scan pending.
- [MCP.Directory](https://mcp.directory/submit): free public repository submission with npm metadata and README import; submitted for review.
- [PulseMCP](https://www.pulsemcp.com/submit): useful directory, but the current public site announces that new submissions are paused. Recheck before attempting a submission.

Claude's directory is curated and requires a separate submission/review process. An existing custom connection is not a directory approval. This first release targets public distribution directories; no client marketplace approval is claimed.

## Release verification

Run `pnpm check`, `pnpm lint`, `pnpm test`, `pnpm build`, `pnpm format:check`, and `pnpm test:package`. Inspect the actual `npm pack` tarball, then publish that exact reviewed artifact with public access. The tarball allowlist excludes hosted runners, deployment configuration, tests, environment files and operational audits.

After publication run `node scripts/verify-package.mjs @glympt/mcp@0.3.0` to install from npm into a fresh directory/cache and repeat executable, configuration, stdio discovery and mock usage checks. Verify npm's `mcpName`, bin, version, integrity and public metadata. Publish `server.json` with the official `mcp-publisher`, fetch its public entry and compare every transport and environment setting. Update the public frontend docs only after the npm release is verified.

## Verified npm release 0.3.0

On December 28, 2026, the public `latest` tag resolved to [@glympt/mcp@0.3.0](https://www.npmjs.com/package/@glympt/mcp/v/0.3.0). The published archive matched the reviewed build. It contains nine files (19,220 packed bytes, 68,560 unpacked). Its npm integrity is `sha512-i3+D5rySy05XXOcPgk889+XZAXOurrYKDpnEL4G9NWLQi1KOnYu3YDVwWPzGvAriRQpbH0R94/OOssMgxt92Yw==`.

A clean production install discovered 17 tools and called `get_usage` against a mock API using modern and legacy SDK protocols and the documented `npx` command.

## Initial published artifact

`@glympt/mcp@0.1.0` contains nine files, 15,321 packed bytes (51,374 unpacked). Its SHA-1 is `08a2d15830a4731cb01ee5798f9b586d3954e086`; npm integrity is `sha512-nP2cVuCr4l+dsCaN3P+I6wmsmlLCkG3/d6VRzQM4OEPWx5nNdVWmpmQYo6FgtxnfY2Q4ppEJfW96N5JSkJEMsQ==`.

Fresh public npm installation passes all 14-tool discovery and mock usage checks under modern and legacy SDK protocols, including the documented npx command. No development dependencies are needed, invalid/missing configuration exits safely, and stdout remains protocol-only. These package checks do not grant marketplace approval or replace production application acceptance.
