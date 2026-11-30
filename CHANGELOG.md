# Changelog

## 0.2.1

- `deploy/setup-gcp.sh` gives the server the URL `https://SERVICE-PROJECT_NUMBER.REGION.run.app`,
  as its dry run already printed, instead of the older `https://SERVICE-HASH-uc.a.run.app`. Cloud
  Run serves every service at both, but this one is known before the first deploy, so you can
  configure it elsewhere ahead of time. Running the script again moves an existing service to it:
  add the Claude connector again, and without `SLACK_CONFIG_TOKEN`, change the Slack app's URLs.
- `deploy/setup-gcp.sh --branch NAME` makes the Cloud Build trigger redeploy on merges to `NAME`
  instead of the default branch.
- The server's service account can read only its own secrets. `deploy/setup-gcp.sh` used to grant
  it Secret Accessor on the whole project, so it could read every secret there; running the script
  again replaces that grant with one on each of the server's secrets.
- `deploy/setup-gcp.sh` caps the service at 10 instances; `ORYVA_MAX_INSTANCES` changes the cap.
  Cloud Run's default of 100 could open more database connections than the smallest Cloud SQL
  takes.
- `ANTHROPIC_API_KEY_SECRET=NAME` makes `deploy/setup-gcp.sh` give the Slack app the Anthropic key
  from an existing Secret Manager secret, instead of copying the key into one of its own. A copy
  went stale when the key rotated.
- The hosted server's Docker image installs every Python package at the version in a new
  `constraints.txt`, the one this oryva release is tested with. Before, each redeploy could pull
  new releases. `pip install` from the generated directory works as before, without pins.
- `SLACK_APP_NAME` names the Slack app and its bot when `deploy/setup-gcp.sh` creates or updates
  it, so the staging and production apps in one workspace can be told apart.
- The Slack app no longer logs Bolt's notice about file-based stores at startup. Bolt read
  `SLACK_CLIENT_ID` and `SLACK_CLIENT_SECRET` and set up an OAuth flow of its own, which the app
  never used.
- `oryva version`, `oryva --version` and `oryva -V` print oryva's version. They printed the usage
  before.

## 0.2.0

- `oryva derive` writes an OpenAPI 3.1 spec from an SDK that Stainless generated, in Python or
  TypeScript, for when the spec it came from is lost or out of date. With `--check` it generates an
  SDK from the new spec and compares it with the original, so you see every method that would
  change before you switch. On the public SDKs of Browserbase, Cerebras and OpenAI it recovers
  every operation the SDK calls at the right method and path, and invents none; Browserbase's
  Python SDK comes back with no breaking changes. It needs an oryva key.
- `deploy/setup-gcp.sh` passes `<NAME>_BASE_URL` and `ORYVA_GATEWAY_CONNECT_URL` to the service when
  they are set, so a deploy can call a staging API or send people to a sign-in page other than the
  spec's default. Its closing notes name the sign-in page the service really uses.

## 0.1.2

- The Action's description says what oryva does in one line, for its GitHub Marketplace listing.

## 0.1.1

- The GitHub Action is named "oryva SDK generator", so it can be listed in GitHub Marketplace.
  Workflows keep using `Hopline-AI/oryva-releases@v0`.

## 0.1.0

The first release.

- `oryva generate` reads an OpenAPI 3.0 or 3.1 spec into one model of the API and writes SDKs in
  Python, TypeScript, C#, Go, Rust, Java, Kotlin, Ruby and PHP, plus an MCP server, from it.
- Every SDK follows one behaviour contract: auth picked per operation and combined where the spec
  requires it (API key, HTTP token, basic, OAuth2 client credentials), named environments, retries
  that honour `Retry-After`, idempotency keys, auto-paging, server-sent event streams, file uploads
  and downloads, raw responses, webhook verification and redacted debug logging.
- Every SDK ships ready to publish: a README with an example for every method, tests that run
  those examples against a mock, package metadata, an `llms.txt` for agents, and a release
  workflow for its registry. `license`, `repository` and `authors` in `oryva.yml` set the
  metadata of every package; oryva never makes them up.
- The MCP server marks each tool read-only, destructive or idempotent. When the tool list would
  pass a token budget, it serves `search`, `describe` and `call` tools instead.
- Hosted mode runs the MCP server over Streamable HTTP for many people at once, each signed in
  with their own credential. It ships with a Dockerfile and a script that deploys it to Cloud Run in
  one command, with a Cloud Build trigger that redeploys on every merge, and can run a Slack app
  that sends each person a daily digest.
- `oryva.yml` picks the targets and output paths and renames resources, methods and models
  without editing the spec. Regeneration deletes stale files, refuses to overwrite hand edits,
  bumps the version from what changed and writes `CHANGELOG.md`.
- `oryva diff` reports the breaking, minor and patch changes between two specs and suggests the
  next version.
- `oryva import stainless` turns a Stainless config into an `oryva.yml`, and `oryva compat` checks
  that the generated SDK keeps an existing SDK's public API in Python, TypeScript, Go, Java, Kotlin
  and C#.
- `oryva eval` lints any MCP server for problems agents run into, and runs tasks with Claude to
  measure pass rate, tokens and errors.
- A GitHub Action regenerates the SDKs when the spec changes and opens a pull request with the
  change report.
- Release archives for macOS (Apple silicon and Intel) and Linux (x86_64 and arm64).
- Oryva keys, checked offline. Without one, oryva generates the Python and TypeScript SDKs and
  the MCP server for APIs of up to 50 operations; a key unlocks every target, any size, hosted
  mode, the Slack app, `oryva import stainless` and `oryva compat`. `oryva key` shows the key.
