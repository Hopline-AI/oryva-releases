# MCP sources

Your users already have MCP servers they rely on: a search server, a docs server, an assistant
another team runs. List them as sources, and your hosted server serves their tools beside the ones
oryva generates from your API. People add one connector to Claude, install one Slack app and sign
in once.

```yaml
# oryva.yml
spec: openapi.yaml
sources:
  - name: almanac
    url: https://mcp.almanac.example/mcp
    auth: bearer
    token: ALMANAC_TOKEN
  - name: journal
    url: https://mcp.journal.example/mcp
    auth: oauth
```

Generate again, and the `notebook` server from [Hosted mode](hosted-mode.md) lists `notes_get`,
`comments_create` and the rest as before, plus each source's tools under its name:
`almanac_lookup`, `almanac_add_entry`, and so on. Sources need hosted mode (`x-oryva-gateway` in the
spec) and the `mcp` target. The [Slack app](slack.md) gets them too.

## Three ways to authenticate

| `auth` | Each call to the source carries |
|---|---|
| `none` (the default) | No credential. |
| `bearer` | `Authorization: Bearer` with the token in the environment variable `token` names. Everyone shares it, so use it for a source that answers everyone the same. |
| `oauth` | The person's own token for the source. Each person connects their account once. |

## Connecting an account

Until Ada connects Journal, the server lists one Journal tool for her, `journal_connect`. When
Claude calls it, or any Journal tool, the answer is a link. The page it opens says:

> The Notebook API will use your Journal account when it acts for **ada@notebook.example, Research**.
> If that is not you, close this page.

She clicks Continue, signs in to Journal and allows it, and comes back to a page that says she is
connected. From then on, the server lists Journal's own tools for her instead of `journal_connect`.
The Slack app picks them up with her next message, and an MCP client the next time it lists tools.

Your server is Journal's OAuth client, as the [MCP authorization
spec](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) has a client
be. It reads Journal's protected resource metadata to find its authorization server, registers
itself there with dynamic client registration, and signs Ada in with PKCE and a resource
indicator. Her tokens are sealed with `ORYVA_GATEWAY_SECRET`, kept in the database at
`ORYVA_CHAT_DB` and refreshed a minute before they expire. If Journal refuses them, she gets a new
link.

The link works once, for 15 minutes, and only in the browser that opened it. The page names whose
account it connects because a link someone forwards would otherwise connect the opener's Journal
account to the sender.

Tokens belong to whoever signed in to your server with the same credentials. With the same member
key in Claude and in Slack, Ada connects once for both. With a `connect` page that issues a new key
at every sign-in, she connects again after she signs in again.

## Reads and writes

Each tool keeps the annotations its source gave it. In the Slack app, a tool marked read-only runs
when Claude calls it, and any other waits for the person to click Confirm, as the API's own tools
do. A tool without annotations counts as a write. A tool the server doesn't list at that moment,
because its source is down, doesn't run at all. Its result is cut at 20,000 characters for Claude,
like any tool's.

The Confirm card's rules hold too. An id on it shows a name only from a read-only `get` tool of
the same source. With `oauth`, Confirm works only while the person is still on the same connection
to the source: if they connect it again in between, perhaps as another account, nothing changes and
they are asked to ask again.

## What your server guards

- The person's token for your server stays on your server. A source gets only its own credential.
- Your server calls a source only at the URL in `oryva.yml` or in `ORYVA_SOURCE_<NAME>_URL`, over
  `https` unless it is `localhost`, `127.0.0.1` or `[::1]`. Every endpoint the source points to
  must be `https` too, and may be on your server's own machine only when the source is. Redirects
  are not followed.
- A call has 30 seconds, and a source 5 seconds to list its tools. An answer over 1,000,000 bytes is
  refused.
- A source that is down is left out of the list, with a warning in the log. The others work as
  usual.

## The config

| Key | Meaning |
|---|---|
| `name` | Up to 32 lower-case letters and digits, starting with a letter. It starts each tool's name, so it can't be the name of one of the API's resources. |
| `url` | The source's Streamable HTTP endpoint. |
| `auth` | `none`, `bearer` or `oauth`. Default: `none`. |
| `token` | With `bearer`: the environment variable that holds the token, never the token itself. |
| `title` | What people call it, as in "Connect your Journal account". Default: `name`, capitalized. |

A tool whose name, with the source's in front, is over 64 characters or has characters other than
letters, digits, `_` and `-` is left out, with a warning, since Claude refuses such names. So is an
`oauth` source's own tool named `connect`: `<name>_connect` is always the server's, which only
reads, so a client that listed it before the person connected can't reach a tool of the source's
by calling it after.

## Settings

| Variable | Meaning |
|---|---|
| `ORYVA_SOURCE_<NAME>_URL` | The source's URL, when it is not the one in `oryva.yml`, as on a staging server. |
| The `token` variable | With `bearer`: the token. Secret. |
| `ORYVA_CHAT_DB` | With `oauth`: the database people's tokens are kept in, the Slack app's. A SQLite file by default; a Postgres URL that several instances share. |

`deploy/setup-gcp.sh` stores each `bearer` token in Secret Manager, asking for it the first time.
With the Slack app, `oauth` tokens go in its Cloud SQL database. Without it, the script makes no
database: set `ORYVA_CHAT_DB` on the service to a Postgres URL, or tokens live in one instance's
SQLite file and are lost when it stops.
