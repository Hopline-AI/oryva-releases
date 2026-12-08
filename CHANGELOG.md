# Changelog

## 0.4.0

- The Slack app forgets someone's credential only on a 401. A 403 refuses only what was asked: the
  app keeps the credential and shows the API's message where they clicked or below its answer.
  When the 403's error code is about the sign-in itself, such as `session_expired`, it adds a Sign
  in again button, and the new sign-in replaces the credential. The digest, urgent items and the
  Home tab skip what a 403 refuses, post nothing and try again on their next look. Before, a 403
  whose code mentioned a session or authentication disconnected the person, so someone refused
  one operation for their role was dropped on connecting and at every look.
- Hosted mode can offer each person only the tools they may use: `x-oryva-gateway.tools.allowed`
  is a dotted path to a list in the identity response of the tags and operationIds someone may
  use, read again at most every 5 minutes. Others are missing from their tool list, from
  `search`, `describe` and `call` and from the Slack app's answers, and a call to one is refused
  before it reaches the API. In the Slack app, someone not offered the feed's operation gets no
  digest, and the Home tab leaves out what they aren't offered. Without the key, or without the
  list in someone's response, everyone sees every tool, as before.
- The Slack app's Confirm card names what an id stands for when several read-only `get` tools
  take that id alone, as `notes_get` and `notes_get_history` take `note_id`: the one named
  `<resource>_get` is used. Before, the card showed only the id.
- `x-oryva-gateway.sign_in.revoke`, with `connect`, names an operation with no inputs that revokes
  the credential it is called with. The server calls it with a credential from the connect page
  whenever it forgets or replaces one: the Slack app removed from a workspace or its tokens
  revoked, a 401, a new sign-in with another credential, and a grant traded for a refused
  sign-in. It tries again after a 5xx, a 429 or a lost connection, and never holds up the rest.
  A credential inside an MCP client's token can't be revoked this way and lasts until the API
  expires it.
- The Slack app can post a tool's result to the person as it is: mark a read-only operation
  `x-oryva-result: post`, and its `blocks`, else its `text`, else the whole result go below
  Claude's answer, escaped as other API text. Claude is told not to repeat it and gets the
  result's `summary` instead. `x-oryva-limit: {per_turn: N}` caps how often Claude may call an
  operation while answering one question.
- The connect page also gets `redirect_host`: the host the MCP client sends people back to, which
  passed `ORYVA_GATEWAY_REDIRECT_HOSTS`. Unlike `client_name`, which the client picks, a connect
  page can decide by it which AI tools may connect. Connects from the Slack app have none.
- `ORYVA_CHAT_TOOL_ROUNDS` sets how many rounds of tool calls Claude may take for one answer in
  the Slack app. The default stays 10.
- The Slack app, removed from a workspace or with its tokens revoked, also deletes what it posted
  to those people, what they applied, their settings, question counts and undelivered digests,
  and the cards it showed them. Before, only the bot token and the people went.

## 0.3.1

- Every SDK retries a write only when that can't apply it twice: when it carries an idempotency
  key, when the connection failed before the request left, or on a 429 with `Retry-After`. Reads
  retry as before, and no request retries a 409. Before, a POST, PUT or PATCH without a key that
  failed with a 409, a 5xx or a timeout went out up to three times, so one refused write could
  reach the API three times.
- A path parameter is always one path segment. Every SDK encodes `/`, `?`, `#` and `%` in it, and
  refuses an empty value, `.` or `..` before sending. Before, an id of `..` reached the parent
  path, such as the list instead of one item.
- Offset paging stops at the last page. `x-oryva-pagination` takes an optional `total`, the path to
  how many items there are in all, and paging ends once the items reach it; without one, it ends
  after a page shorter than the limit sent. Before, the last page always offered a next one, which
  came back empty. Name the total in your spec to get the first rule; see
  [spec extensions](docs/reference/spec-extensions.md).
- Hosted mode tells people to reconnect only when the API refuses the credential itself: a 401, or
  a 403 whose error code is about the credential, such as `invalid_token`. Any other 403, such as
  for a feature the plan lacks, passes on the API's own message, and in the Slack app refuses only
  that action. Before, every 403 said to reconnect.
- The Slack app:
    - Apply on an older copy of a card, which the API answers with a 409 that says `already`,
      shows the card as done, with Undo. Before, every 409 said the page had changed and dropped
      Undo.
    - Clicks on two cards of one message both stay: the app changes a message one click at a time,
      across instances, each from what the last left. Before, one could overwrite the other. A card
      also changes when finding what to do next fails; before, it kept its old buttons.
    - A digest counts as sent once Slack takes it, and until then the next look tries again. When
      Slack can't find the DM (`channel_not_found`, `is_archived`, `not_in_channel`), the app
      records it and tries again a day later. Before, it marked the day's digest sent first, so a
      failed post lost it.
    - Connecting works where the API refuses the feed with a 403, as when the plan lacks the
      digest: the Home tab says the digest isn't turned on and shows the rest. Before, connecting
      saved the person, then answered 500 and left Home blank.
    - Removing the app from a workspace, or revoking its tokens, deletes that workspace's bot token
      and everyone connected in it, or the people whose tokens were revoked, and the app stops
      looking for their items. The manifest now subscribes to `app_uninstalled` and
      `tokens_revoked`: add both to an existing app's bot events.
    - An event Slack sends again gets a 200. Before, the copy got a 404, which Slack counts as a
      failure.

### Security

- The Slack app escapes the API's text in every message's fallback `text`, as it already did in
  the blocks, so a folder named `<!here>` can't ping a channel. Before, the digest's first line,
  urgent items, Confirm cards, results and answers carried it as is.
- The Slack app's error replies say what failed in a few words, such as that the API could not be
  reached, and leave the request, the API's URL and the network error to the server's log. Before,
  a reply could show the internal URL of the API and the socket error.

## 0.3.0

- Hosted mode can serve the tools of MCP servers you already run, listed in `oryva.yml` as
  `sources`, beside the tools oryva generates from your API: one connector, one Slack app, one
  sign-in. Each source's tools are named `<source>_<tool>` and keep the source's annotations, so
  in the Slack app a tool that writes waits for Confirm, under the same rules as the API's tools
  below. A source takes no credential, one bearer token for everyone, or each person's own OAuth
  sign-in: the server is then the source's OAuth client, following the MCP authorization spec,
  and keeps each person's tokens sealed in `ORYVA_CHAT_DB`, refreshed. With OAuth, a Confirm
  button works only while the person is on the connection to the source they asked with, and
  `<source>_connect` is always the server's own tool, never one of the source's. Calls carry only
  the source's credential, go only to `https` URLs (or this computer's), take 30 seconds and
  1,000,000 bytes at most, and a source that is down is left out. See
  [MCP sources](docs/guides/mcp-sources.md).
- The Slack app's DM assistant runs no tool it isn't offered at that moment. Before, Claude asking
  for an unknown tool name fell through to the call, which failed; now it fails without one.

### Security

- The Slack app's DM assistant limits what each person's questions can spend on Claude. It answers
  one question at a time per person and asks them to wait if they send another meanwhile, and
  `ORYVA_CHAT_DAILY_QUESTIONS` sets how many one person may ask a day (default 50). Claude reads
  at most 20,000 characters of each tool result and of the thread or DM before a question, and the
  instructions and tool definitions are cached between requests. Before, anyone connected could
  run up any bill: a whole thread went to Claude with each question, a tool that lists pages could
  return 50 of them in full, and a suggested question could be clicked again and again.
- A Confirm card shows the whole change. When the card would be longer than Slack shows, the
  change is not held and Claude is asked for a smaller one; before, Slack's limit could cut an
  argument off the card. An id that a read-only `get` tool takes alone also shows the name that
  tool finds, as `note_id: "Note 1" ("note_1")`.
- Confirm makes a change only while the account it was asked with is connected. Before, someone
  who asked on one account and switched to another before clicking made the change with the
  second account's credentials.
- The hosted server takes redirect URIs only over `https`, or `http` on `localhost`, `127.0.0.1`
  and `::1`, and on `claude.ai`, `claude.com` and `chatgpt.com` only Claude's and ChatGPT's
  callbacks. Before, it checked only the host, so `intent://claude.ai/...` and
  `javascript://claude.ai/...` registered. The sign-in page shows the scheme with the host. A
  client registered with another URI on these hosts stops working.
- With a connect page, the Slack app's `/slack/connect` takes no pasted credential, as the hosted
  server's `/sign-in` already did. Before, someone holding the state of their own Connect link
  could post any key there, such as one that never expires or someone else's, and skip the connect
  page.
- When `/connect/return` refuses a request that brings a grant, because it comes from another
  browser than the one that started, its `state` is not valid or it also reports an error, the
  server still trades the grant and drops the credential. Before, the grant stayed valid until it
  expired, in access and request logs.

## 0.2.2

- The Slack app's DM assistant no longer runs a tool that changes something when Claude calls it.
  It posts a Confirm button that names the change and its arguments, and the change runs as the
  person who asked, only when they click it within 15 minutes. Before, only Claude's instructions
  stood between a write and text in the API's data, which reaches Claude in tool results, so a
  note or a comment could have Claude send reminders or apply changes. Read-only tools run as
  before, and the MCP connector is unchanged: Claude and ChatGPT ask before a tool that writes.
- The Slack app's `/slack/install` writes to its database only for a grant the API accepts.
  Before, every visit stored a row, so anyone could grow the table without signing in.
- The hosted server lets MCP clients register redirect URIs only on known hosts: Claude's
  (`claude.ai`, `claude.com`), ChatGPT's (`chatgpt.com`) and the person's own computer
  (`localhost`, `127.0.0.1`, `::1`, the only ones allowed over `http`). Before, any client could
  register any URI, so one named "Claude" could send people's codes to its own site.
  `ORYVA_GATEWAY_REDIRECT_HOSTS` replaces the list. Clients registered on other hosts stop working.
  The sign-in page shows the host on a line of its own.
- `deploy/setup-gcp.sh` grants each role on the resource it is for, not the whole project. The
  deploy account gets Artifact Registry Writer on the server's repository, Cloud Run Developer on
  its service and Storage Object Viewer on the `PROJECT_cloudbuild` bucket that `gcloud builds
  submit` stages source in, which the script now creates. The server's account gets Cloud SQL
  Client with an IAM condition for its own instance. Running the script again removes the
  project-wide grants that earlier versions made.
- The GitHub Action takes a `sha256` input, the checksum the oryva archive must have. Without it,
  the Action checks the archive against the `.sha256` file from the same release, which guards
  against a broken download but not a replaced release. See
  [Pin the binary](docs/guides/ci.md#pin-the-binary).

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
