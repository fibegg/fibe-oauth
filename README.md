# Fibe OAuth Service

Open-source provider sign-in service for [Fibe](https://fibe.gg) — a strictly self-hosted platform for Docker Compose Playgrounds and 24/7 Cloud Agents on your own hardware.

`fibe-oauth` lets your self-hosted Fibe Agents connect to Gemini, Antigravity, and OpenAI Codex using the AI subscriptions you already pay for, without copying raw API keys. It runs as a small Node.js HTTP service that owns OAuth browser/device flows requiring runtime CLIs; when unavailable, OAuth setup for those providers is unavailable.

**Links:** [What's Fibe](https://fibe.gg) · [Ecosystem](https://fibe.gg/ecosystem/) · [24/7 Cloud Agents](https://fibe.gg/cloud-agents/) · [Early Access](https://fibe.gg/early-access/)

Current providers:

- `gemini`: runs `gemini --list-sessions` in an isolated temporary home and returns
  `.gemini/oauth_creds.json`.
- `antigravity`: runs `agy --prompt=... --print-timeout 5m` in an isolated
  temporary home and returns generated `.gemini` credential files.
- `openai-codex`: runs `codex login --device-auth` in an isolated temporary home
  and returns `auth.json`.

Useful local commands:

```sh
npm test
npm start
docker build -t fibe-oauth .
```

Protected endpoints require `Authorization: Bearer $AUTH_SERVICE_TOKEN`
when the token is set. `GET /up` is intentionally unauthenticated for container
health checks.

Set `AUTH_SERVICE_TOKEN` in the service/container environment (for example,
`docker run --env-file .env ...`). The legacy `FIBE_AUTH_SERVICE_TOKEN` name from
older examples remains an alias. A nonempty canonical value takes precedence
only when the alias is absent, empty or identical; different nonempty values
reject startup without printing either token. Explicit `createServer({ token })`
configuration takes precedence over environment lookup for embedded callers.

When both variables are empty or absent, protected-route authentication remains
disabled for compatibility with trusted local development. Do not expose that
mode to untrusted networks. Following `.env.example` requires filling in a
nonempty token to enable service authentication. No token is baked into the image.

Example:

```sh
curl -X POST http://localhost:8080/v1/auth/sessions \
  -H "Authorization: Bearer $AUTH_SERVICE_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"provider":"gemini"}'

curl -H "Authorization: Bearer $AUTH_SERVICE_TOKEN" \
  'http://localhost:8080/v1/auth/sessions/<session_id>?cursor=0'
```

HTTP contract:

- `POST /v1/auth/sessions` with `{ "provider": "gemini" | "antigravity" | "openai-codex" }`
  starts a session, waits briefly for the first prompt, and returns the current
  JSON state.
- `GET /v1/auth/sessions/:id?cursor=n` returns the current JSON state and any
  events after `n`.
- `POST /v1/auth/sessions/:id/code` submits a `gemini` or `antigravity` OAuth
  code and returns HTTP `202` with the current JSON state.
- `DELETE /v1/auth/sessions/:id` cancels an active auth session.

Session state shape:

```json
{
  "session_id": "...",
  "status": "pending | awaiting_user | authenticated | unauthenticated | error | cancelled",
  "cursor": 1,
  "events": [{ "type": "auth_url_generated", "url": "https://..." }],
  "auth_url": "https://...",
  "device_code": "ABCD-EFGH"
}
```
