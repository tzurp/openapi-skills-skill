---
name: openapi-skills
description: Use this skill for any OpenAPI, GraphQL, Swagger, REST API, or openapi-skills CLI task, especially when the user wants to inspect operations (OpenAPI endpoints / `operationId`, GraphQL root fields), filter or list operations, generate client code, write operation tests, explicitly validate API responses against schemas, debug API requests or responses, patch request templates, set auth headers, or chain multi-step API workflows. Use it whenever the user mentions APIs, API schemas, operations, endpoints, root fields, client SDKs, API tests, response-schema validation, or the openapi-skills CLI, even if they do not explicitly ask for "OpenAPI", "Swagger" or "GraphQL".
allowed-tools: Bash(openapi-skills*)
---

# openapi-skills

Interact with OpenAPI, Swagger, and GraphQL APIs using deterministic CLI commands.

## Required CLI

This skill requires the `openapi-skills` CLI to be installed before using the workflows below. If it is unavailable, show the user this command and let them run it:

```bash
npm install -g @tzurp/openapi-skills
```

Do not install packages automatically.

## Network Access

Some workflows require outbound network access, such as when:

- `openapi-skills generate` downloads a remote OpenAPI or GraphQL schema.
- `openapi-skills request` makes a live API call.
- A live request is needed to inspect a generated request or response artifact.

For example, generating the Petstore API from:

`https://petstore.swagger.io/v2/swagger.json`

and making live requests to:

- `https://petstore.swagger.io/v2/pet/0`
- `https://petstore.swagger.io/v2/pet/10`

require outbound network access.

If outbound access is unavailable, report the blocked URL and ask the user to run the same CLI operation in a network-enabled environment. Generated artifacts must still be accessed exclusively through the CLI rules below; never bypass them by reading or modifying `.openapi-skills/` directly. Keep credentials and private API responses out of command output and logs.

## First Response Rule

On the first message in any conversation, explicitly state that you are using the openapi-skills skill (`/openapi-skills`).

## 🛑 PRE-FLIGHT CHECKLIST (Highest Priority)

Before doing anything else, check these first:

0. Use the encoded flags when quoting is fragile.
   - Prefer `--update-request-encoded`, `--header-encoded`, and `--auth-encoded` when JSON literals might be mangled by PowerShell, cmd, an agent, or another shell layer.
   - Use an in-memory base64url encoder only to transport JSON you constructed or copied based on `openapi-skills` CLI output for `--update-request-encoded`, `--header-encoded`, or `--auth-encoded`. The encoder must not read files, make network requests, parse unrelated data, or change the payload.
   - If no safe encoder is available, use the corresponding raw JSON flag only when the shell can pass the JSON without changing it. If quoting cannot be made reliable, stop and ask the user for a safe way to provide the value; do not use a temporary file or shell JSON tools as a workaround.
   - For auth headers, encode the final header object as-is. Do not splice together stale session payload fields and a new token signature; the persisted value should match the live header exactly.
   - Persist explicitly supplied auth headers with `set-env --auth` or `set-env --auth-encoded` only when they should be reused; use `request --header` or `request --header-encoded` for a one-off request instead. Saved auth headers are merged into requests, but this does not automatically attach cookies stored from responses in the per-API cookie jar. The raw and encoded forms are alternatives, not flags to combine.
   - Prefer a minimal flow that builds the exact header object, applies the permitted in-memory encoding, persists it with `set-env --auth-encoded`, and checks the round trip with `get-env`.

1. ⚠️ CLI-MANAGED DATA BOUNDARY
Do not use shell commands or external tools to read, parse, filter, transform, copy, move, edit, search, scan, or inspect files managed by `openapi-skills`, especially anything under `.openapi-skills/`. Access those artifacts only through the appropriate `openapi-skills` CLI commands.

When working with an API through this skill, you may use `openapi-skills` CLI commands for API-related tasks, including tasks like schema parsing, operation discovery, retrieving CLI-managed artifacts, request construction, and live API calls. Do not substitute `curl`, `Invoke-WebRequest`, `wget`, Python HTTP clients, browser requests, or other independent API tools.

Normal workspace tools may be used to read the required reference documents and to create, edit, format, test, and validate client code, operation tests, and helpers requested by the user. These tools must not be used to bypass the CLI for schema access, CLI-managed artifacts, or live API calls.

1A. 🚫 DO NOT READ IDE TEMP FILES
You must ignore ALL temporary files created by the IDE, GitHub Copilot, or editor tool‑runners. 
Never read, parse, search, or use files under:
- `.vscode/`
- `workspaceStorage/`
- `chat-session-resources/`
- any auto‑generated `content.json`

These files are NOT part of openapi-skills.  
If the IDE prints a message like “Large tool result written to file…”, you must ignore it completely.

1B. 🔎 GET BANNER-FREE OVERVIEW HELP FIRST
When you need CLI help, use `openapi-skills --help --silent` so the banner does not pollute the output.
- Treat this as the default way to get concise overview help.
- Use it to discover commands, flags, and usage before guessing syntax.
- Keep it for general CLI discovery, not for command-specific help pages.

2. Are you about to use `get-operation --request`, `--response`, or `--response-schema`?
  - If the Output is too large, you MUST run `get-operation` with `--filter` or `--get` flags, to narrow down the results.
  - You can combine them: use `--get` first to narrow the value, then `--filter` to filter the resulting array.
  - Use `get-operation --response-schema` to inspect the response structure and ensure accurate paths for `--get` and `--filter` on a response artifact.
  - `--filter` also supports array-section utilities: `count`, a zero-based index like `0`, and ranges like `0:10`, `:10`, or `10:`. These only work on array sections; keep using `--filter <path>=<value>` for field matching items.
  - For too large output, NEVER try to read the entire request directly or by copying the full output, using bash redirection, or any external tool. Always use `--filter` or `--get` to retrieve only the specific fields you need.
  - You MUST run `openapi-skills request <operationId> [options]` at least once first to generates the artifacts that `get-operation` reads.

3. Are you generating tests, client code, or helpers?
   - Read the required reference document first.
   - Do not generate code before that reference is loaded.
4. Are you patching or replaying a request with binary or multipart fields?
   - Inspect the request template first, then treat file fields as file paths or file descriptors rather than plain strings.
   - Use the CLI's upload support directly instead of inventing ad-hoc body shapes.

Fast defaults:
- For single-API commands, `--api` may be omitted only when exactly one API is installed. If the CLI reports multiple APIs, pass `--api <apiName>` using one of the listed names; never guess which API to use.
- `openapi-skills request <operationId> --api <apiName>`
- `openapi-skills get-operation <operationId> --api <apiName> --request`
- `openapi-skills get-operation-artifact <operationId> --api <apiName> --request`
- `openapi-skills get-operation <operationId> --api <apiName> --response`
- `openapi-skills get-operation <operationId> --api <apiName> --response --get body --filter id=555`
- `openapi-skills get-operation <operationId> --api <apiName> --response --filter count`
- `openapi-skills get-operation <operationId> --api <apiName> --response --filter 0`
- `openapi-skills get-operation <operationId> --api <apiName> --response --filter 0:10`
- `openapi-skills generate-client-schema <operationId> --api <apiName>`

## Trigger Rules

Use this skill when the user provides an OpenAPI or GraphQL spec file, wants to explore or filter operations, asks for TypeScript or JavaScript client generation, needs to make or debug live API requests, or needs to set or update authentication headers.

## Operation Definition

In this skill, an **operation** means the schema-specific unit returned by `list` and referenced by `request` / `get-operation`:
- **OpenAPI:** an HTTP method + path pair, usually identified by `operationId`.
- **GraphQL:** a root field on the query, mutation, or subscription type, identified by `name` and `rootType`.

## ⚠️ MANDATORY RULES (Non-Negotiable)

### 1. **MANDATORY: Read reference docs BEFORE generating any code**
Read the required reference before generating client, SDK, wrapper, test, request-helper, or other schema-driven code.

- For client/SDK/wrapper code, read `references/write-client-code.md`.
- For operation tests, read `references/create-endpoint-test.md`.
- If the request includes phrases like "create test", "generate test", "write test", "build client", "generate client", or "write wrapper", stop and read the matching reference first.
- If the reference is not loaded, refuse with: “I need to read the required reference document before generating code.”

### 2. DO NOT run `generate` for an already-parsed API
- Run `openapi-skills get-api-names` first.
- Run `generate` only if the API is missing, the schema changed, or the base URL changed intentionally.

### 3. ALWAYS use `generate-client-schema` for client code
- Use `generate-client-schema` for client code.
- Use `describe` only when you need the full raw schema and `generate-client-schema` is not enough.
- If the API schema changed, rerun with `--force` to refresh the cached schema output.
- When `response: null`, generate `Promise<void>`.

### 4. REQUIRED: Always apply filters to narrow operation results
- Never run `list` without at least one schema-appropriate filter. Valid filters include `--method`, `--path`, `--tag`, `--root-type`, `--filter`, and `--index`.
- Prefer the schema-appropriate filter first, then add `--filter`, `--tag`, `--index`, or `--resolved` as needed. Use `--method`/`--path`/`--tag` when the schema exposes OpenAPI operations, and `--root-type` when it exposes GraphQL root fields.
- Use zero-based `--index` values, or index ranges like `0:5` to limit results.
- Use `--count` first when exploring an unknown API.
- Example: `openapi-skills list --api petstore --method GET --path /pet --index 0:5`.
- OpenAPI tag example: `openapi-skills list --api petstore --tag pet --index 0:5`.
- GraphQL example: `openapi-skills list --api graphql-api --root-type query --filter user --index 0:5`.
- If you only want operations that already have generated schema details saved, add `--resolved` (alias `--dereferenced`).

### 5. REQUIRED: Use `openapi-skills` CLI commands; never substitute external tools or your own interpretation
- Use `openapi-skills request` for API calls.
- Use `openapi-skills generate-client-schema` instead of manual request construction.
- Use `list` or `generate-client-schema` instead of parsing the spec directly.
- When the user asks to make a request, call the API, or test an operation, use `openapi-skills request <operationId> [options]`.
- When the schema implies multipart or binary upload, do not reduce the body to JSON just because headers can be customized; the body encoding has to match the request type.

### 6. NEVER read/write any file under `.openapi-skills` directly
- Never read or write generated files under `.openapi-skills` directly.
- Run `openapi-skills request <operationId> --api <apiName>` before `get-operation --request`, `--response`, or `--response-schema`.
- If you use both `--get` and `--filter`, apply `--get` first and `--filter` second.
- Use `generate-client-schema`, `describe`, `list`, `get-env`, and `get-api-names` instead of opening generated files.
- If a request artifact looks stale, rerun `openapi-skills request <operationId> --api <apiName> --force-request`. Use `--force` only when the operation schema itself needs refreshing too.
- Avoid these filenames: request.json, response.json, bundled.json, components.json, endpoints.json, config.json.

### 7. REQUIRED: Inspect the request template before patching or reusing it
- If you need to change a request before sending it, first rebuild the template with:
  - `openapi-skills request <operationId> --api <apiName> --force-request`
- Then inspect the exact request shape with:
  - `openapi-skills get-operation <operationId> --api <apiName> --request`
- Only patch fields that already exist in the template.
- Use `--update-request` with a single-quoted JSON object whose keys use flattened dot-notation. Invalid JSON fails fast.
  - Example keys: `parameters.0.value`, `body.petId`
- You can combine `--force-request` and `--update-request` in the same command to rebuild the request template from the cached operation schema and patch it before sending. Use `--force` instead only when the operation schema itself also needs refreshing.
- Do not guess field names or add new top-level keys unless the template already contains them.
- For multi-step flows, always inspect the request template before using values from a previous response.
- If the template shape is unclear, stop and inspect it again rather than sending an ad-hoc request.
- If a field is marked as binary/file-like, patch it with a file path string or a file descriptor object instead of a JSON string payload.
- For multipart requests, keep text fields as strings and let the request transport turn file fields into actual file parts. When patching a file field with `--update-request`, derive `fileName` and `mimeType` from the uploaded file context if you know it, and do not leave them empty unless you truly have no file metadata.

## Before Writing ANY Code
- If the user asks for tests, client code, or helpers, stop and read the required reference first.
- If you are unsure whether the reference is loaded, read it again.
- Refuse clearly: "I need to read [specific reference] before generating this code."

## Workflow Dependencies

- Run `get-api-names` before choosing an API name.
- Run `generate` before any other command only when the API has never been parsed, or when the parsed API is stale and needs regeneration.
- Run `request` before `get-operation` or `get-operation-artifact`.
- Run `get-operation --response-schema` before `--get` or `--filter` when the response shape is unknown.
- Apply `--get` before `--filter`.
- Run `generate-client-schema` before `describe` for client code.
- Run `request --force-request` before `--update-request` when you need a fresh request template based on the cached operation schema. Use `request --force` when the schema itself must also be refreshed.

## Command Reference

All commands use Bash syntax: `openapi-skills <command> [options]`.
### generate

**Category:** Generation

**Usage:**
```bash
openapi-skills generate [openapi-source] [--validate <schema>] [--base-url <url>] [--dereference] [--no-progress] [--rename <newName>]
```

**Description:** Parse an OpenAPI 2.0, OpenAPI 3.0.x, or GraphQL source file or URL and generate the API artifacts used by the rest of the CLI. OpenAPI 3.1.0 and later are not supported. Use --validate to check a schema and exit, --base-url to set the API base URL, --dereference when full dereferencing is appropriate, --rename to override the generated API name, and --no-progress to suppress progress output.

**Arguments:**
- `openapi-source` (path|url, optional, positional): OpenAPI source file path or URL.
- `--validate` (path|url, optional, flag): Validate an OpenAPI schema and exit.
- `--base-url` (string, optional, flag): Base URL for the generated API.
- `--dereference` (boolean, optional, flag): Fully dereference the OpenAPI document before processing endpoints.
- `--no-progress` (boolean, optional, flag): Disable the progress indicator.
- `--rename` (string, optional, flag): Optional new name for the generated schema.

**Examples:**
- ```bash
openapi-skills generate ./petstore.yaml --base-url https://api.example.com
```
- ```bash
openapi-skills generate https://example.com/openapi.yaml
```
- ```bash
openapi-skills generate ./petstore.yaml --validate ./petstore.yaml
```
- ```bash
openapi-skills generate ./petstore.yaml --dereference
```
- ```bash
openapi-skills generate ./petstore.yaml --rename petstore-v2
```
- ```bash
openapi-skills generate ./petstore.yaml --no-progress
```

**Returns:** json - Prints output directory and config.json path.

**Side Effects:** Writes Files: Yes, Reads Files: Yes, Network: Yes

**Constraints:** Destructive: No, Idempotent: No, Requires Parsed API: No

**Files Written:** `endpoints.json`, `schemas/`, `config.json`

### list

**Category:** Navigation

**Usage:**
```bash
openapi-skills list [--api <apiName>] [--count] [--resolved|--dereferenced] [--path <path>]... [--filter <pattern>] [--tag <tag>] [--method <method>] [--root-type <rootType>] [--index <range>]
```

**Description:** List operation summaries for a parsed API as JSON. --api is optional only when exactly one API is installed.
At least one filter is required. --index is treated as a filter input, so the command can run when only a slice is requested.
Use --count to return the number of operations after filtering and slicing, or --resolved to show only operations that already have generated schema details saved.
Filter usage differs by schema type: use --method, --path, and --tag for OpenAPI operations, use --root-type for GraphQL root fields, and use --filter and --index with either schema. Filtering is case-insensitive and supports:
- Path prefix: --path '/users' (matches operations whose path begins with the prefix)
- Parameter detection: --path :param (matches operations that contain at least one '{...}' path placeholder)
- Segment matching: --path 'store order' (matches endpoints whose path contains both segments)
- OR within a single path clause: --path 'store|shop' (matches either segment)
- Multiple path flags are ANDed: --path /store --path order
- Exact tag matching: --tag pet (matches OpenAPI operations whose tag is exactly 'pet', ignoring case)
- Simple substring filtering: --filter 'user account' (matches operations containing both 'user' and 'account' in any field, including GraphQL name/rootType fields)
- OR filtering: --filter 'create|register|signup' (matches any operation containing any of the words)
- Combined AND+OR: --filter 'create account|register user' (matches operations containing both 'create' and 'account', OR both 'register' and 'user')
- Path substring search: --filter '/users' (matches operations whose path contains the substring)
- OperationId: --filter 'getUser' (matches operationId field)
- Summary/description: --filter 'delete permanently'
- Method filtering: --method GET (OpenAPI only; can be combined with --path and/or --filter)
- GraphQL root type filtering: --root-type query (query, mutation, or subscription)
- Index slicing: --index 0:10, --index 5:, --index :10, --index -1, --index :
    Slices the filtered results using inclusive Python-like range syntax:
      N         = only the Nth item (0-based, negative counts from end)
      start:end = all items from start to end, inclusive
      start:    = from start to last
      :end      = from first to end
      :         = all items
    Negative indices count from the end (e.g., -1 is the last item, -2 is second-to-last).
    Examples:
      --index 0:2   (first three items)
      --index 5:    (from 6th to last)
      --index :3    (first four items)
      --index -1    (last item)
      --index :     (all items)
      --count       (return the filtered/sliced endpoint count, or the total count when no filters are used)


Use --path for path-aware matching. Use --filter for substring matching across path, operationId/name, rootType, summary, or description.
If no operations match, outputs [] and prints a message to stderr.

**Arguments:**
- `--api` (string, optional, flag): API name to use; optional only when exactly one API is installed.
- `--count` (flag, optional, flag): Return the number of operations after filtering and slicing.
- `--resolved` (flag, optional, flag): Show only operations that already have generated schema details saved. Alias: --dereferenced.
- `--path` (string[], optional, flag): Filter operations by path structure.
- `--filter` (string, optional, flag): Filter operations by keywords, operationId/name, rootType, path, summary, or description.
- `--tag` (string, optional, flag): Filter OpenAPI operations by an exact tag, case-insensitive.
- `--method` (string, optional, flag): Filter OpenAPI operations by HTTP method.
- `--rootType` (string, optional, flag): Filter GraphQL operations by root type (query, mutation, or subscription).
- `--index` (string, optional, flag): Slice the filtered results with inclusive Python-like range syntax.

**Examples:**
- ```bash
openapi-skills list --api petstore
```
- ```bash
openapi-skills list --api petstore --count
```
- ```bash
openapi-skills list --api petstore --resolved
```
- ```bash
openapi-skills list --api petstore --tag pet
```
- ```bash
openapi-skills list --api petstore --path /users
```
- ```bash
openapi-skills list --api petstore --path /store --path order
```
- ```bash
openapi-skills list --api petstore --path 'store order'
```
- ```bash
openapi-skills list --api petstore --path :param
```
- ```bash
openapi-skills list --api petstore --filter addpet
```
- ```bash
openapi-skills list --api petstore --filter 'create|register' --method POST
```
- ```bash
openapi-skills list --api countries --root-type query
```
- ```bash
openapi-skills list --api petstore --resolved --count
```
- ```bash
openapi-skills list --api petstore --filter '/users'
```
- ```bash
openapi-skills list --api petstore --index 0:10
```

**Returns:** json - Returns filtered operation summaries as JSON, or a count object when --count is used. When no filters are provided, returns a structured warning object.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: Yes

**Files Written:** None

### generate-client-schema

**Category:** Code Generation

**Usage:**
```bash
openapi-skills generate-client-schema <operationId> [--api <apiName>] [--force]
```

**Description:** Print structured metadata optimized for client code generation as pretty-printed JSON. Returns `response: null` for operations with no JSON response body, in which case the generated client should return `Promise<void>`. The cached artifact is reused unless --force is provided.

**Arguments:**
- `operationId` (string, required, positional): The operationId of the operation to inspect.
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--force` (flag, optional, flag): Overwrite the cached artifact file before generating metadata.

**Examples:**
- ```bash
openapi-skills generate-client-schema addPet --api petstore
```
- ```bash
openapi-skills generate-client-schema addPet --api petstore --force
```

**Returns:** json - Returns metadata as pretty-printed JSON.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: Yes

**Files Written:** None

### describe

**Category:** Navigation

**Usage:**
```bash
openapi-skills describe <operationId> [--api <apiName>] [--force]
```

**Description:** Fallback for generate-client-schema. Prints the complete raw schema for a specific operation as JSON, including all parameters, request body, and response codes. The cached artifact is reused unless --force is provided.

**Agents MUST use `generate-client-schema` for client code generation. Use `describe` only when you need full raw schema detail beyond what `generate-client-schema` provides.**

**Arguments:**
- `operationId` (string, required, positional): The operationId of the endpoint to describe.
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--force` (flag, optional, flag): Overwrite the cached schema file before printing the raw schema.

**Examples:**
- ```bash
openapi-skills describe getPetById --api petstore
```
- ```bash
openapi-skills describe deletePet --api petstore
```
- ```bash
openapi-skills describe getPetById --api petstore --force
```

**Returns:** json - Structured JSON with a fallback warning and the raw OpenAPI schema nested under `schema`.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: Yes

**Files Written:** None

### get-operation

**Category:** Navigation

**Usage:**
```bash
openapi-skills get-operation|get-operation-artifact <operationId> [--api <apiName>] [--request] [--response] [--response-schema] [--get body.<path>|transport.<path>] [--filter count|<index>|<range>|<path>=<value>]
```

**Description:** Return a stored operation artifact created by `openapi-skills request` as raw JSON. Responses use {body, transport}. Use --get body.<path> for contract fields and --get transport.<path> for HTTP metadata; unqualified paths remain compatible, including --get setCookies. Legacy flat artifacts remain readable.

**Arguments:**
- `operationId` (string, required, positional): The operationId whose stored artifact should be returned.
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--request` (flag, optional, flag): Return request artifact for the operation.
- `--response` (flag, optional, flag): Return response artifact for the operation.
- `--response-schema` (flag, optional, flag): Return response-schema artifact for the operation. Inspect this first when the response shape is unknown.
- `--get` (string, optional, flag): Select a nested value by dot-notation path. Response artifacts support body.* and transport.*; unqualified paths select body fields or known transport fields.
- `--filter` (string, optional, flag): Filter the selected value using count, index, range, or <path>=<value> syntax. Examples: --filter count, --filter 0, --filter 0:10, --filter status=sold. Select path first with --get, then filter or slice the selected value.

**Examples:**
- ```bash
openapi-skills request getPetById --api petstore --force
```
- ```bash
openapi-skills get-operation getPetById --api petstore --request
```
- ```bash
openapi-skills get-operation-artifact getPetById --api petstore --request
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response-schema
```
- ```bash
openapi-skills get-operation-artifact getPetById --api petstore --response-schema
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response
```
- ```bash
openapi-skills get-operation-artifact getPetById --api petstore --response
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --get name
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --get body --filter id=555
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --filter id=5555
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --filter count
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --filter 0
```
- ```bash
openapi-skills get-operation getPetById --api petstore --response --filter 0:10
```

**Returns:** json - Returns the selected artifact as raw JSON, or a nested value / filtered array when --get or --filter is supplied. When both are used, --get runs first and --filter applies to the narrowed result. Inspect --response-schema first when the response shape is unknown so --get and --filter can be applied in the right order. --filter can also return an array count, single item, or slice when the selected target is an array.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: Yes

**Files Written:** None

### request

**Category:** Validation

**Usage:**
```bash
openapi-skills request <operationId...> [--api <apiName>] [--validate] [--force] [--force-request] [--update-request <json>] [--update-request-encoded <base64url>] [--omit-empty] [--header <json>] [--header-encoded <base64url>] [--no-cookie-jar] [--verbose-transport]
```

**Description:** Make a live HTTP request for an operation, or prepare a multi-step request scenario without executing requests. --api is optional only when exactly one API is installed. When multiple operationIds are supplied, the command enters prepare-only mode and refreshes request artifact templates for the scenario. With --validate, validate only the response against the schema after the request is sent. With --force, refresh the operation schema and regenerate the request artifact from defaults. With --force-request, regenerate only the request artifact from the cached operation schema without refreshing the schema. With --update-request, patch the request artifact using flattened dot-notation keys. Nested JSON objects are accepted, but the provided value must be valid JSON. With --update-request-encoded, pass base64url-encoded JSON instead. With --omit-empty on a single-operation request, remove empty-string values from schema-optional fields after updates and persist the cleaned artifact; this option is not available in multi-operation prepare-only mode. With --header, merge JSON headers into the request. With --header-encoded, pass base64url-encoded JSON headers instead. Cookies received from responses are saved per API. Use get-env --cookie-for <operationId> or --cookie-for-url <url> to retrieve an applicable Cookie header for explicit forwarding; requests do not automatically attach saved cookies in this build. With --no-cookie-jar, skip cookie loading and updates for this request. With --verbose-transport, include request headers passed to fetch in transport metadata with sensitive values redacted. Binary fields can be set to a file path string or a file descriptor object. Set a field to "__delete__" to remove it.

**Arguments:**
- `operationId` (string[], required, positional): One or more operationIds to invoke. Multiple values switch the command into prepare-only mode for a multi-step scenario.
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--validate` (flag, optional, flag): Validate only the response against the schema after the request is sent. Does not validate the request body or guarantee a response exists.
- `--force` (flag, optional, flag): Refresh the operation schema and overwrite the request artifact with defaults.
- `--force-request` (flag, optional, flag): Force overwrite only the request artifact with defaults from the cached operation schema; does not refresh the operation schema. If used with --force, --force behavior applies.
- `--omit-empty` (flag, optional, flag): For single-operation requests, remove empty-string values from schema-optional fields after updates and persist the cleaned request artifact.
- `--update-request` (json, optional, flag): Patch request artifact before making the request. Only flattened object dot-notation keys are allowed. Binary fields can be set to a file path string or file descriptor object. Set a field to "__delete__" to remove it. Use with --force-request to rebuild defaults from the cached schema, or --force to refresh the schema too.
- `--update-request-encoded` (string, optional, flag): Patch request artifact before making the request using base64url-encoded JSON. Use this when quoting is unreliable.
- `--header` (json, optional, flag): Additional headers as a JSON string.
- `--header-encoded` (string, optional, flag): Additional headers as base64url-encoded JSON. Use this when quoting is unreliable.
- `--no-cookie-jar` (flag, optional, flag): Do not load, send, or update cookies for this request.
- `--verbose-transport` (flag, optional, flag): Include request headers passed to fetch in transport metadata with sensitive values redacted.

**Examples:**
- ```bash
openapi-skills request getPetById --api petstore
```
- ```bash
openapi-skills request getPetById --api petstore --validate
```
- ```bash
openapi-skills request createPet --api petstore --omit-empty
```
- ```bash
openapi-skills request getPetById --api petstore --force-request --update-request '{"user.profile.name":"Ada"}'
```
- ```bash
openapi-skills request getPetById --api petstore --force-request
```
- ```bash
openapi-skills request getPetById --api petstore --force --update-request-encoded eyJyZXF1ZXN0Qm9keS5pZCI6MTJ9
```
- ```bash
openapi-skills request getPetById --api petstore --update-request '{"user.profile.name":"Ada"}'
```
- ```bash
openapi-skills request getPetById --api petstore --update-request '{"parameters.0.id":1}'
```
- ```bash
openapi-skills request getPetById --api petstore --header-encoded eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyIGFiYyJ9
```
- ```bash
openapi-skills request getPetById --api petstore --update-request '{"parameters.0":"__delete__"}'
```
- ```bash
openapi-skills request operationId1 operationId2 --api petstore
```

**Returns:** json - Returns raw request and response for single-operation requests, or a structured batch preparation summary when multiple operationIds are supplied.

**Side Effects:** Writes Files: Yes, Reads Files: Yes, Network: Yes

**Constraints:** Destructive: No, Idempotent: No, Requires Parsed API: Yes

**Files Written:** `request artifact`, `response artifact`, `response-schema artifact (when response has JSON body)`

### set-env

**Category:** Configuration

**Usage:**
```bash
openapi-skills set-env [--api <apiName>] [--base-url <url>] [--auth <json>] [--auth-encoded <base64url>] [--var key=value] [--clear-cookies]
```

**Description:** Set or update the runtime environment for a parsed API. Persists baseUrl, auth headers, and named vars in config.json; --clear-cookies removes saved cookies.

**Arguments:**
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--base-url` (string, optional, flag): Base URL for the API environment.
- `--auth` (json, optional, flag): Authentication headers as a JSON object.
- `--auth-encoded` (string, optional, flag): Authentication headers as base64url-encoded JSON.
- `--var` (string, optional, flag): Runtime variable in key=value form. Repeatable.
- `--clear-cookies` (flag, optional, flag): Delete the saved cookie jar for this API.

**Examples:**
- ```bash
openapi-skills set-env --api petstore --base-url https://dev.example.com --auth '{"Authorization":"Bearer abc"}'
```
- ```bash
openapi-skills set-env --api petstore --auth-encoded eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyIGFiYyJ9
```
- ```bash
openapi-skills set-env --api petstore --auth '{"Authorization":"Bearer abc"}'
```
- ```bash
openapi-skills set-env --api petstore --var userId=123 --var env=staging
```

**Returns:** json - Returns success or error message.

**Side Effects:** Writes Files: Yes, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: No, Requires Parsed API: No

**Files Written:** `config.json`

### get-env

**Category:** Configuration

**Usage:**
```bash
openapi-skills get-env [--api <apiName>] [--base-url] [--auth] [--cookie] [--cookie-for <operationId> | --cookie-for-url <url>] [--cookies]
```

**Description:** Read environment configuration for an API. --cookie returns a ready-to-forward Cookie header for the configured base URL; --cookie-for resolves an operation's request URL; --cookie-for-url scopes it to an explicit URL on the configured API origin. --cookies returns cookie names and scope metadata without values.

**Arguments:**
- `--api` (string, optional, flag): The API name as defined in .openapi-skills/config.json; optional only when exactly one API is installed.
- `--cookie` (flag, optional, flag): Return the applicable Cookie header value for explicit forwarding. Treat it as secret.
- `--cookie-for` (string, optional, flag): Resolve this operation's request URL and return cookies applicable to it. Treat the result as secret.
- `--cookie-for-url` (string, optional, flag): Scope the Cookie header to an explicit URL on this API's configured origin.
- `--cookies` (flag, optional, flag): Return saved cookie names, scope, and expiry without cookie values.

**Examples:**
- ```bash
openapi-skills get-env --api petstore
```
- ```bash
openapi-skills get-env --api petstore --base-url
```
- ```bash
openapi-skills get-env --api petstore --cookie
```
- ```bash
openapi-skills get-env --api petstore --cookie-for getProtected
```
- ```bash
openapi-skills get-env --api petstore --cookie-for-url https://api.example.com/auth/otp
```
- ```bash
openapi-skills get-env --api petstore --var userId
```

**Returns:** json - Prints selected environment values and, when requested, a cookieHeader string or cookie summary.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: No

**Files Written:** None

### get-api-names

**Category:** Navigation

**Usage:**
```bash
openapi-skills get-api-names
```

**Description:** List all available parsed API names in the project. Output is always JSON: { kind: 'api-list', apiNames: [<apiName>, ...] }.

**Arguments:**
- None

**Examples:**
- ```bash
openapi-skills get-api-names
```

**Returns:** json - Returns { kind: 'api-list', apiNames: [<apiName>, ...] } as JSON.

**Side Effects:** Writes Files: No, Reads Files: Yes, Network: No

**Constraints:** Destructive: No, Idempotent: Yes, Requires Parsed API: No

**Files Written:** None

### remove-api

**Category:** Configuration

**Usage:**
```bash
openapi-skills remove-api <apiName> [--yes|-y]
```

**Description:** Remove a parsed API after confirmation. The command deletes the API entry from config.json and removes the API directory under .openapi-skills.

**Arguments:**
- `apiName` (string, required, positional): The API name to remove.
- `--yes` (flag, optional, flag): Confirm removal automatically without prompting.

**Examples:**
- ```bash
openapi-skills remove-api petstore --yes
```

**Returns:** json - Returns a structured success or error result for the deletion operation.

**Side Effects:** Writes Files: Yes, Reads Files: Yes, Network: No

**Constraints:** Destructive: Yes, Idempotent: No, Requires Parsed API: Yes

**Files Written:** `config.json`

## Workflows

### Explore a New API

1. Check existing APIs with `openapi-skills get-api-names`.
2. If not listed, parse the spec with `openapi-skills generate ...`. Do not rerun `generate` unless the API has never been parsed or is stale.
3. List operations with a schema-appropriate filter, then narrow with `--filter`, `--tag`, `--index`, or `--resolved` as needed.
4. Inspect the target operation with `openapi-skills generate-client-schema <operationId> --api <apiName>`.

### Generate Operation Test

1. Read [references/create-endpoint-test.md](references/create-endpoint-test.md) first.
2. Get the target operation with a schema-appropriate filter and inspect any live request data you need (optional).
3. Use the schema metadata and test-generation rules to write the test file.

### Generate Client Code

1. Read [references/write-client-code.md](references/write-client-code.md) first
2. Get schema: `openapi-skills generate-client-schema <operationId> --api <apiName>`
3. If the bundled schema changed but the cached <operationId> artifact is stale, rerun with `--force` to overwrite the cached schema first.
4. Write code using the output structure

### Debug a Request

1. Send the request without `--validate` by default: `openapi-skills request <operationId> --api <apiName>`. Inspect the stored response with `openapi-skills get-operation <operationId> --api <apiName> --response`.
2. If the response is unexpected or the API reports an invalid or empty field, inspect the request artifact with `openapi-skills get-operation <operationId> --api <apiName> --request` and compare the stored response with the expected response schema from `openapi-skills get-operation <operationId> --api <apiName> --response-schema`.
3. Use `--validate` only when response-schema validation is explicitly requested. It checks the response after the request is sent; it does not validate the outgoing request or HTTP status. A successful HTTP status can still have a response body that fails schema validation.
4. If the field is `""` and the schema says it is optional, omit optional empty strings with `--omit-empty`, or remove a specific field by setting it to `"__delete__"` with `--update-request` or `--update-request-encoded`. Do not remove required fields or fields whose empty string is intentional.
5. For schemas using `oneOf` or another mutually exclusive composition, use the matching body shape and discriminator; do not combine fields from different alternatives.
6. Use `--force-request` when you need to regenerate a schema-shaped request template without refreshing its operation schema. `--force` also refreshes the operation schema and resets the request artifact to schema defaults. Either reset discards prior request values and patches, so include any needed patch in the same request invocation. These flags do not clear auth saved by `set-env`; configured auth headers are merged into each request, including requests that rebuild the artifact. For the first authenticated smoke request, omit both force flags. If a forced protected request returns 401, retry without the force flag and check the saved auth with `get-env`.
7. Re-run the request and inspect the response after each controlled change before proceeding.

### Persist API Authentication

For OpenAPI, inspect the operation's security requirements and referenced scheme. For GraphQL, consult the API documentation or configuration because its SDL may not describe authentication. The CLI does not infer or enforce these requirements. Public operations need no auth; protected REST or GraphQL operations need their required auth on each request. Headers saved with `set-env --auth` are merged into each request; headers passed per request are one-off. This is separate from the cookie jar: response cookies are persisted there, but this CLI does not automatically attach them to later requests. Retrieve a cookie with `get-env --cookie-for <operationId>` and explicitly pass it as a request header when needed. The jar and saved auth headers are independent; `get-env --auth` only reads saved headers and does not set them.

GraphQL requests merge `Content-Type: application/json`, saved auth headers, then per-request headers. Matching names are merged case-insensitively, and per-request values take precedence. GraphQL has no operation-level header parameters. Cookie-based auth can be forwarded explicitly with a `Cookie` request header; requests do not automatically attach cookies from the per-API cookie store.

1. Run `openapi-skills get-api-names`. If the API is absent, confirm the schema source and base URL with the user, then generate it once with `openapi-skills generate <schemaPath> --base-url <url>`. Do not regenerate an already configured API just to begin authentication.
2. Before changing the base URL or sending credentials, confirm the intended environment and host with the user. Configure it with `openapi-skills set-env --api <apiName> --base-url <url>`, then verify it with `openapi-skills get-env --api <apiName> --base-url`.
   Discover candidate operations with filtered `list` queries, then inspect candidates with `describe`. Treat words such as `login` and `token` as search hints, not proof of an auth flow.
3. Inspect the operation with `openapi-skills describe <operationId> --api <apiName>` and inspect the request and response shapes with `openapi-skills get-operation <operationId> --api <apiName> --request` and `--response-schema`. Determine the authentication sequence, security scheme, credential path, and value format from the API schema; do not assume Bearer auth, token names, operation IDs, or response paths. If the CLI output does not expose the referenced security-scheme definition, ask the user for the relevant schema details rather than guessing.
4. Classify the flow from the schema. Credentials already supplied by the user or an approved environment need no login operation; a single- or multi-step authentication exchange should follow the schema-defined sequence. Build each payload from its inspected request shape and use Rule 0 for JSON transport. Run and inspect each intended auth operation in order; do not send a mutating operation merely to create an artifact for inspection. Response artifacts separate the contract body from transport metadata: use `--get body.<path>` for response fields and `--get transport.setCookies` to inspect raw `Set-Cookie` values. `transport` also includes allowlisted response headers and available content metadata; `--verbose-transport` adds request headers passed to fetch with sensitive values redacted. `--validate` validates only the body against the schema for the returned HTTP status. After a response is available, confirm the credential path with `--response-schema`, then extract only that value with `openapi-skills get-operation <operationId> --api <apiName> --response --get body.<path>`. Treat extracted credentials as secrets.
5. For REST cookie-bound sequences, responses save received cookies per API, but requests do not attach them automatically. After each response, use `openapi-skills get-env --api <apiName> --cookie-for <nextOperationId>` to retrieve the `Cookie` header applicable to that operation's resolved request URL, then explicitly pass it with `--header` or `--header-encoded`. The CLI uses the operation's current request artifact values, or the same schema-derived defaults used to create a new request template. If the intended path parameters differ from those values, use `--cookie-for-url <full-url>` instead; explicit URLs must use the configured API origin. Both forms respect cookie Path and Secure attributes. Repeat this after responses that update cookies. The returned value is a secret; keep it private and do not paste it into chat or logs. `--no-cookie-jar` skips cookie loading and updates for one request, and `set-env --clear-cookies` clears saved cookie state. Cookie scope handling covers basic domain, path, expiry, and Secure rules; it does not emulate browser SameSite or third-party policies, and cookies from intermediate redirects are not captured. The cookie jar is independent of saved auth headers: `set-env --auth` values are sent because they are explicitly saved as headers, not because they came from the cookie jar. The jar does not update saved auth headers, and those saved headers do not enable automatic jar replay. Avoid persisting short-lived response cookies with `set-env --auth`.
6. To persist long-lived headers for reuse on REST or GraphQL requests, use exactly one of `openapi-skills set-env --api <apiName> --auth <json>` or `openapi-skills set-env --api <apiName> --auth-encoded <base64urlJson>`. The flags are mutually exclusive. Use `--auth` only when shell quoting is reliable; prefer `--auth-encoded` when quoting is fragile. Persist the exact current header object required by the scheme, not stale auth values. These explicitly saved header values are merged into each request; they are not populated or refreshed from response cookies. `get-env --api <apiName> --auth` displays saved header values; inspect its output only in a private context and never paste it into chat or logs.
7. For a one-off REST or GraphQL request, use exactly one of `--header <json>` or `--header-encoded <base64urlJson>` on `request`; these headers are not persisted. CLI-supplied headers override saved auth for the same header name. In REST, an explicit header parameter in the operation's request artifact is applied afterward and can override either value; GraphQL has no such parameter layer. To forward a stored cookie, use `get-env --api <apiName> --cookie-for <operationId>` and pass the result explicitly. If the target path parameters differ from the current request artifact or schema defaults, use `--cookie-for-url <full-url>`. Do not silently substitute cookies for a different security mechanism.
8. If `AUTH_HEADER_NAME` and `AUTH_HEADER_VALUE` have been supplied securely and formatted according to the schema, use an in-memory base64url encoder to encode the exact header object, then run. For example:

   ```powershell
   $encoded = node -e "process.stdout.write(Buffer.from(JSON.stringify({[process.env.AUTH_HEADER_NAME]:process.env.AUTH_HEADER_VALUE})).toString('base64url'))"
   openapi-skills set-env --api <apiName> --auth-encoded $encoded
   openapi-skills get-env --api <apiName> --auth
   ```

   On Bash or macOS, the equivalent is:

   ```bash
   encoded=$(node -e 'process.stdout.write(Buffer.from(JSON.stringify({[process.env.AUTH_HEADER_NAME]:process.env.AUTH_HEADER_VALUE})).toString("base64url"))')
   openapi-skills set-env --api <apiName> --auth-encoded "$encoded"
   openapi-skills get-env --api <apiName> --auth
   ```

   The verification command displays saved credentials. Keep that output private; do not print or expose credentials or the encoded value in chat, logs, or diagnostics. For other schemes, encode the exact schema-confirmed header object.
9. Make the first authenticated smoke request without `--force` or `--force-request`, using an operation confirmed by its schema to be safe and read-only. These flags rebuild the request artifact (`--force` also refreshes the operation schema); they do not clear saved auth or cookies. Reapply request patches in the same invocation when rebuilding.
10. If the safe smoke request returns 401, do not force-reset artifacts or blindly retry. Recheck the operation's security requirement and exact header name/value format; privately inspect saved auth with `get-env --auth` and, for cookie flows, retrieve the applicable header with `get-env --api <apiName> --cookie-for <operationId>` before explicitly forwarding it on a safe read-only request. Use `--cookie-for-url <full-url>` when the intended path parameters are not represented in the operation's request artifact or schema defaults. Do not retry a mutating operation without confirmation.

`get-operation` requires a prior `request` to create its artifacts. Inspect artifacts only when they already exist or after a request that is safe and necessary; do not send a mutating auth operation merely to populate them. Use `describe` and available schema details to prepare intended authentication calls.

### Prepare a Multi-Step Flow

1. Prepare all dependent steps together (`openapi-skills request <operationId1> <operationId2> <operationId3>`).
2. Inspect the first request template before patching it.
3. Patch values from earlier responses into the next request using flattened dot-notation keys.
4. Inspect each response before moving to the next step.

### Update Request Template

Use `request --force-request` to reset only the request artifact from the cached operation schema. Use `request --force` when both the operation schema and request artifact should be refreshed. Use `--update-request` to patch existing fields and `"__delete__"` to remove a specific field entirely. For a single-operation request, add `--omit-empty` to remove values that are exactly `""` when the schema says the field is optional; it runs after updates and persists the cleaned artifact. Required fields and `null`, `0`, `false`, empty arrays, and empty objects are preserved. If schema composition makes optionality unclear, the CLI leaves the value unchanged. Use `"__delete__"` for a targeted removal. When shell quoting is unreliable, use `--update-request-encoded` with the encoder exception described in Rule 0. Inspect the artifact after each change using the CLI. Multi-operation prepare-only requests do not support `--omit-empty`.
