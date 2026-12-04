# TP IA — verification

The requests are in the **Bruno** collection of this repo (`bruno/`, one
folder per step, §2): the MCP server (MCP 2026-07-28, `POST /mcp`), the
tools, the ownership rules, and the Gemini call (bonus). This file keeps what
Bruno does not do: the restarts with and without the Gemini key, the client
transcript, the `git` checks.

> **Prerequisite:** TP1 is green and up on `http://localhost:8080`, with the
> **README §0** edits applied. The accounts `alice@test.org` (the seller) and
> `bob@test.org`, password `secret123`, and alice's SPORTS listing are
> created by the Bruno folder `Setup - accounts and listing`.

```bash
export TP1_DIR="/path/to/middleware-listings-tp" # the Spring Boot app repo
```

## 1) How Bruno speaks MCP

MCP 2026-07-28 is stateless: no `initialize`, no session id. Each request
of the collection is one JSON-RPC call on `POST /mcp` with:

| Part | Value |
|---|---|
| Basic auth | a TP1 account (alice by default) |
| `Accept` | `application/json, text/event-stream` |
| `Mcp-Protocol-Version` | `2026-07-28` (environment variable `protocolVersion`) |
| `Mcp-Method` | the JSON-RPC method: `server/discover`, `tools/list`, `tools/call` |
| `Mcp-Name` | the tool name, for `tools/call` only |
| body | `{"jsonrpc":"2.0","id":1,"method":…,"params":{…,"_meta":{…}}}` |

The server answers plain JSON or one SSE frame (`data:{…}`): the
post-response script keeps the JSON-RPC object in the runtime variable
`rpc`, and the tests read it.

## 2) Bruno: one folder per step

Open the collection `bruno/` of this repo, select the environment `local`,
run `Setup - accounts and listing` once per fresh database, then:

| Step | Folder | Before |
|---|---|---|
| 1 | `Step 1 - MCP server` | — |
| 2 | `Step 2 - Read tools` | — |
| 3 | — (the client transcript, §4) | — |
| 4 | `Step 4 - Write tool and ownership` | — |
| 5 (bonus) | `Step 5 - Gemini (bonus)`, then `Step 5 - No key (bonus)` | the restarts of §3 |
| 6 (bonus) | `Step 6 - Stored description (bonus)` | the key exported (§3) |

A test name is a rule of the step's *Expected behavior*. Every request
authenticates as **alice** unless it says otherwise (bob for the 403 cases).

## 3) Steps 5-6 (bonus) — with and without the Gemini key

With the key (folders `Step 5 - Gemini (bonus)` and
`Step 6 - Stored description (bonus)`):

```bash
export GEMINI_API_KEY="your-AI-Studio-key"
cd "$TP1_DIR" && docker compose up -d --build listings-api       # needs ${GEMINI_API_KEY:-} in the compose (README §0)
```

Without the key (folder `Step 5 - No key (bonus)`):

```bash
unset GEMINI_API_KEY && cd "$TP1_DIR" && docker compose up -d listings-api
docker compose ps                                                  # listings-api healthy, then run the folder
```

| Condition | Expected |
|---|---|
| `GEMINI_API_KEY` not set or blank | **503** + problem detail with `"code":"LLM_UNAVAILABLE"` |
| Model / network error, timeout | **503** + problem detail with `"code":"LLM_UNAVAILABLE"` |
| Non-owner | **403** (TP1 rule, unchanged) |
| Unknown listing id | **404** (TP1 rule, unchanged) |

The changeSet `v1.2-ai` is checked by the last request of the Step 6 folder
(`/actuator/liquibase`); the column `ai_description` can be read in Adminer
(<http://localhost:8082>, TP1 stack), table `listing`.

## 4) Step 3 — the AI client

No Bruno folder: the proof is the client transcript (it lists **your 3
tools** and answers from your tool results), next to the same listing read
in Bruno (`Step 2 - Read tools` / `REST - the listing`, or a `GET
/listings/{id}` of the TP1 collection). If the client shows no tools, run
`Step 1 - MCP server` with the **same** Basic credential as the client
config (edit the environment, or the request's *Auth* tab).

## 5) No secrets (cross-check)

```bash
cd "$TP1_DIR"
git grep -n "GEMINI_API_KEY"            # only the Java getenv read + ${GEMINI_API_KEY:-} in docker-compose.yml
git log -p | grep -c "AIza"             # 0: no Google API key ever committed
```

## 6) Stop

```bash
cd "$TP1_DIR" && docker compose down              # keep the DB
```

## 7) Common issues

| Symptom | Cause | Fix |
|---|---|---|
| Antigravity stays at `listings initializing...` | server on a session-based transport (`STREAMABLE`, Spring AI 2.0) | Spring AI 2.1 + `spring.ai.mcp.server.protocol: MODERN` (README §0) |
| a tool is named `listListings` | `@Tool` without `name` | `@Tool(name = "list_listings", …)` |
| `tools/list` is empty after Step 2 | no `ToolCallbackProvider` bean for `ListingTools` | Step 2, item 2; the startup log says `Registered modern tools: N` |
| `400 Missing required header: Mcp-Method` | a request without the 2026-07-28 headers (or a hand-written `initialize`) | the headers of §1 (`Mcp-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, `_meta`); the collection sends them |
| app does not start: `found duplicate key spring` | README §0 block pasted as a second top-level `spring:` | put `ai:` under the existing `spring:` (and `listings:`) keys |
| `503 … high demand` / timeouts on every Gemini call | `gemini-flash-latest` overloaded on the free tier | `LISTINGS_AI_MODEL=gemini-flash-lite-latest` (README §0) |
| `{"description": null}` in `get_listing` but not in `GET /listings/1` | Spring AI's own Jackson mapper ignores TP1's `non_null` setting | `@JsonInclude(NON_NULL)` on the returned DTO (Step 2) |
| 403 text missing, raw exception message instead | no `AiErrorMapper` | Step 4, item 2 |
| `503` even with the key exported | the compose does not forward it | `GEMINI_API_KEY: ${GEMINI_API_KEY:-}` in the base compose, then `up -d` again |
| `404 … model … not found` | retired fixed model version | `listings.ai.model: gemini-flash-latest` |
| Basic header rejected by the client | base64 of a value ending with a newline | encode with `printf '%s'`, not `echo` |
