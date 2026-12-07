# Changelog

All notable changes to `katto-mcp` are documented here. This project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.6.4] - 2026-12-07
### Security
- `katto_get_webhook_secret` no longer returns the webhook signing secret. A
  credential has no place in an AI conversation, where it ends up in the chat
  history. The tool now returns the signature headers, the HMAC scheme and where
  the account owner finds the secret: Dashboard > API on katto.tech, or
  `GET /api/v1/webhook` with the API key, called from their own server. It makes
  no API call any more. Same name and annotations family, so no client breaks.
- `webhook_url` (on `katto_create_clip_job`) now says the same.
- Hosted server: the ChatGPT (`/chatgpt`) and Claude directory (`/directory`)
  endpoints do not expose `katto_get_webhook_secret` at all.
### Changed
- `katto_get_job`: the description now tells the agent to read the new
  `agent_hint` field (plain-language state, measured typical duration of the
  step, "keep polling, do not cancel or resubmit") and that a job can stay
  several minutes on the same step or percentage while it is still advancing
  (clips render in parallel). `progress` also carries `stage`, `clips_done` /
  `clips_total` while rendering and `updated_at`.
- `katto_cancel_job`: only when the user asks; call it once per job.
- Server instructions: same guidance. Same 29 tools, no input schema changes.

## [0.6.2] - 2026-11-05
### Changed
- README: ChatGPT setup now follows OpenAI's current flow (chatgpt.com/plugins,
  + > Add custom MCP server, then `@Katto` in a new chat).
- README: listed on mcpservers.org.
- `katto_dub_clip`: descriptions now state the 105 dubbing languages
  (86 in beta) instead of the old list of 19.
- `katto_retitle_clip` is annotated `destructiveHint: true` (it overwrites the
  clip's title), matching the hosted server.
- Requests carry `X-Katto-Client: mcp` so jobs created from the MCP server are
  attributed to it. Same 29 tools, no input schema changes.

## [0.6.1] - 2026-10-19
### Changed
- Releases are now published from GitHub Actions with npm provenance
  (sigstore build attestation linking each tarball to its source commit and
  workflow run). Verify with `npm audit signatures`.
- The public repository now carries the exact source published to npm
  (it had fallen behind at 0.5.9 / 16 tools while npm shipped 0.6.0).

## [0.5.2 – 0.6.0] - 2026-10-13
### Added
- Grew from 15 to 29 tools (clip pool, subtitle translation, retitling,
  publishing and scheduled posts, connected accounts, clip adjustments).
  The README lists every tool; `katto_*` names are stable.

## [0.5.1] - 2026-08-21
### Added
- 15 tools covering the full clipping workflow: create/list/get jobs, get clips,
  transcript, usage, account, cancel, list sources, list clip lengths, rerender,
  dub, get rerender, brand kit, webhook secret.
- Hosted connector documented: `https://mcp.katto.tech/mcp` (Streamable HTTP,
  OAuth 2.1 + Dynamic Client Registration) alongside the local `npx` transport.

### Changed
- Enriched README with per-tool descriptions and client setup (Claude, Cursor,
  ChatGPT and any MCP-compatible client).

## [0.3.1] - 2026-08-21
### Added
- Expanded from 6 to 8 tools (cancel job, get clips, account introspection).

## [0.2.1] - 2026-08-20
### Added
- Initial public release: create clip jobs and poll results from any MCP client.
- Published to npm and the official MCP Registry.
