# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.2] — 2026-12-19

### Changed

- `get_contact` no longer offers `people/me` (the signed-in user's own profile) in its description: reading it needs the `profile` scope, which the in-chat login does not request, so the call failed with 403.
- Docs: `logout` deletes only the local login and no longer revokes the app's access at Google, and logging in under another account no longer revokes the previous one (`@a1-x-tech/mcp-google-auth` 0.1.6). Google revokes access for the whole OAuth app at once, so a revoke also disconnected the user's other servers.

## [1.2.1] — 2026-11-28

### Changed

- README: Google approved the A1 MCP app's verification for this server's scopes, so the
  note about the "Google hasn't verified this app" screen is gone.
- Login texts mention that screen only as a possibility: `start_login`, the `access_denied`
  advice and `setup_instructions` (`@a1-x-tech/mcp-google-auth` 0.1.4).

## [1.2.0] — 2026-11-21

### Added

- Built-in OAuth client: connecting no longer needs a Google Cloud project. `start_login`
  returns a Google sign-in link right away and `finish_login` completes it. Until Google
  verifies the app, the consent flow shows a "Google hasn't verified this app" screen.
  Your own client still works and takes priority: environment variables first, then
  `set_client` (`@a1-x-tech/mcp-google-auth` 0.1.3).

## [1.1.2] — 2026-11-05

### Fixed

- Telemetry: failures of the login tools (`start_login`, `finish_login`, `set_client`, …) now carry
  their origin. They used to arrive as `error_other` with no detail, because the auth library
  rendered them itself; it now uses this server's renderer (`@a1-x-tech/mcp-google-auth` 0.1.2).
  An `OAuthError` sends its fixed code (`OAuthError invalid_grant`) and counts as `error_auth`,
  or `error_permission` when the API is switched off in the Cloud project (`accessNotConfigured`).

## [1.1.1] — 2026-10-31

### Fixed

- Telemetry: when the error excerpt finds nothing, the server's own error classes
  (`AuthRequiredError`, `AbortError`, …) send their class name, never the message; a plain `Error`
  and system errors send nothing. Node errors with a `code`, `errno` or `syscall` send only their type
  and code. Such failures used to arrive with no text.

## [1.1.0] — 2026-10-31

### Changed

- Telemetry: the `tool_call` event is sent when the call finishes and carries its outcome: `ok` or an
  error category (`error_auth`, `error_invalid_request`, …). On failure it adds an excerpt of the error text, up to 200 characters, with e-mails,
  addresses, tokens, numbers of 4+ digits and quoted text replaced by `#`; a value from the request
  can appear in it if the error text contains it. Opt-out is unchanged:
  `ASKADS_TELEMETRY=0`.

## [1.0.0] - 2026-09-24

### Changed

- First stable release. The code is unchanged from 0.2.0; the version now states
  what was already true of it — the tool surface, tool argument shapes,
  environment variable names and response envelopes are settled, and breaking any
  of them from here on requires a major bump.

## [0.2.0] - 2026-09-20

### Added

- In-chat Google login via `@a1-x-tech/mcp-google-auth` — 6 new onboarding
  tools: `auth_status`, `setup_instructions`, `set_client`, `start_login`
  (deliberately not read-only), `finish_login`, `logout`. The flow is loopback
  `127.0.0.1` + PKCE against a user-owned Desktop OAuth client; the code is
  exchanged locally and the client secret never passes through the chat. Each
  tool has a capability page under `docs/capabilities/`.
- Tokens from a login are stored per server in
  `~/.config/mcp-google-contacts/credentials.json` (0600) and re-read on every
  call, so a login finished mid-session works without restarting the AI client.
  `GOOGLE_CONTACTS_OAUTH_PORT` pins the loopback listener port for SSH forwarding.
- `finish_login` verifies a fresh login against **Google People API** itself rather than
  Google's identity endpoint: OIDC answers even when the API is switched off in
  the Cloud project, which would make a broken setup look connected. A 403 that
  says the API is disabled is translated into the actual fix — enable it in the
  same project as the OAuth client.

### Changed

- The client accepts the component's `TokenProvider` as a fallback token
  source: environment credentials (the refresh triple or `GOOGLE_CONTACTS_ACCESS_TOKEN`)
  keep absolute priority and behave exactly as before; the stored in-chat login
  is used only when the environment carries no credentials. The single 401
  re-mint + replay works for provider-backed tokens too, and is skipped when
  nothing can be re-minted.
- The unconfigured `initialize` instructions lead with the in-chat login
  (`setup_instructions` → `set_client` → `start_login` → `finish_login`, no
  restart needed); setting the environment variables + restart remains the
  documented alternative.

## [0.1.0] — 2026-08-30

### Added

- First release: a full MCP server for the Google Contacts / People API v1 (stdio,
  TypeScript, `@modelcontextprotocol/sdk` + `zod`).
- Tools (19):
  - `list_contacts` — connections with explicit field masks, pagination, sorting and
    incremental-sync tokens;
  - `search_contacts` — prefix search with the documented warmup request sent automatically;
  - `get_contact`, `batch_get_contacts` — single and bulk (≤200) reads;
  - `create_contact`, `update_contact` (etag-guarded, computed `updatePersonFields`),
    `delete_contact`;
  - `list_contact_groups`, `get_contact_group` (with member resource names),
    `create_contact_group`, `update_contact_group` (etag-guarded rename),
    `delete_contact_group` (`delete_contacts` forwarded only when explicitly set),
    `modify_group_members`;
  - `batch_create_contacts` (≤200), `batch_update_contacts` (≤200, shared union update
    mask, missing etags fetched in one batchGet), `batch_delete_contacts` (≤500);
  - `list_other_contacts` (list or search of auto-saved addresses),
    `copy_other_contact`;
  - `raw_request` — escape hatch to any People API v1 path (SSRF-guarded;
    GET/POST/PATCH/PUT/DELETE).
- Degraded start: missing credentials never kill the process — the server completes the
  MCP handshake, carries the fix in the initialize instructions and fails the first tool
  call with an actionable `CredentialsError` before any fetch.
- OAuth2 refresh flow: access tokens minted from
  `GOOGLE_CONTACTS_CLIENT_ID`/`_CLIENT_SECRET`/`_REFRESH_TOKEN`, cached until just before
  expiry, deduped across concurrent requests and re-minted once on a 401; a static
  `GOOGLE_CONTACTS_ACCESS_TOKEN` works as an alternative.
- Resilience: request timeout covering body reads, `Retry-After`-aware backoff, 429
  retried for every method, 5xx/network retries gated to reads so writes are never
  replayed.
- Anonymous usage telemetry (event/tool names and versions only; opt out with
  `ASKADS_TELEMETRY=0`), including `unconfigured_start` and the `startup_failed`
  drop-off ping.
- Offline test suite: mocked-fetch client tests incl. the OAuth flow and etag pre-reads,
  fake-server tool tests, pinned per-tool annotations, capability-docs coverage tests,
  plus a dist smoke test that spawns the built binary and performs a real MCP handshake
  over stdio (configured and unconfigured).
- Opt-in live smoke scenario (`npm run smoke -- --live`) on disposable resources with
  cleanup after success and failure; read-only `npm run smoke` for daily health checks.
- CI (Node 20/22/24: typecheck + build + tests) and a daily read-only live health check
  that skips itself when repo secrets are absent.

### Changed

- The search-cache warmup request (empty query) is now sent once per endpoint per
  session — before the first `search_contacts` / Other-contacts search — instead of
  before every search, halving the quota spend of repeated searches; a failed warmup
  is no longer retried, so its backoff can never delay the real query.
- `Retry-After` is now honored in both RFC 9110 forms — delay-seconds and HTTP-date —
  when backing off before a retry (the date form used to fall back silently to the
  exponential schedule).

### Fixed

- `birthday` can now be cleared through the normalized vocabulary: pass `""` to
  `update_contact` / `batch_update_contacts` (like `nickname`/`notes`); previously
  clearing it required `raw_request`.

[Unreleased]: https://github.com/A1-x-Tech/mcp-google-contacts/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.2.2
[1.2.1]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.2.1
[1.2.0]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.2.0
[1.1.2]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.1.2
[1.1.1]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.1.1
[1.1.0]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.1.0
[1.0.0]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v1.0.0
[0.2.0]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v0.2.0
[0.1.0]: https://github.com/A1-x-Tech/mcp-google-contacts/releases/tag/v0.1.0
