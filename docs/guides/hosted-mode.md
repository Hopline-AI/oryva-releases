# Hosted mode

Hosted mode puts your MCP server at a URL. Anyone can add that URL to Claude, ChatGPT or another
MCP client that supports OAuth, sign in with their own account, and use your API from there. Every
tool call runs with that person's credential. Hosted mode needs an oryva key. Other clients need
their redirect host allowed; see [Sign-in and consent](#sign-in-and-consent).

The examples here use a notes API named `notebook`, where each member has their own member key.

## Turn it on

Add `x-oryva-gateway` to the spec's `info`:

```yaml
info:
  x-oryva-gateway:
    name: Notebook                      # optional: what people call it on the sign-in pages
                                        # and in messages; default: the spec's title
    sign_in:
      scheme: memberKey                 # a securitySchemes entry: an API key or token
      label: Notebook member key        # the sign-in field's label
      help: Create one under Settings, then Member keys.   # optional
      connect:                          # optional: sign in on your own page instead
        url: https://app.notebook.example/connect
        exchange: exchangeConnectGrant  # operationId: takes {grant}, returns the credential
        credential: key                 # dotted path to it in the exchange response
      revoke: revokeKey                 # optional, with connect: operationId that revokes
                                        # the credential it is called with
    identity:
      operation: getMe                  # operationId, called with the credential to check it
      display: "{member.email}, {workspace.name}"   # optional: logged at sign-in
    bind:                               # optional: filled on every call, left out of tool inputs
      workspaceId: workspace.id         # parameter -> dotted path into getMe's response
    tools:
      tags: [notes, comments, folders]  # optional: only these operations become hosted tools
      allowed: member.tools             # optional: dotted path to the tags and operationIds
                                        # each person may use, in getMe's response
```

Then generate, install and start the server:

```sh
oryva generate openapi.yaml
pip install out/notebook/python out/notebook/mcp
export ORYVA_GATEWAY_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
export ORYVA_GATEWAY_URL=https://mcp.notebook.example   # the public URL, without a path
notebook-mcp serve --host 0.0.0.0 --port 8000
```

People add `https://mcp.notebook.example/mcp` in Claude under Settings, then Connectors, then Add
custom connector. In Claude Code:

```sh
claude mcp add --transport http notebook https://mcp.notebook.example/mcp
```

The client registers itself with the server and sends the person to the server's sign-in page.
After they sign in, Claude has the notes tools, and each call carries their member key. To run the
server in production, see [Deploying](deploy.md).

## The gateway config

`sign_in.scheme` names the credential people sign in with. When the API needs several credentials
sent together, map each scheme to its field's label and let `label` name them as a set:
`scheme: {clientId: Client ID, clientSecret: Client secret}` with
`label: Example client ID and secret`. Every call then sends both.

`identity.operation` checks the credential at sign-in. `bind` fills parameters from that response,
such as the workspace id here, so no tool asks for them.

`tools.tags` limits which operations become hosted tools. Operations that upload files or return
binary data never become hosted tools.

`tools.allowed` offers each person only the tools they may use. It is a dotted path to a list in
the identity response, such as `["notes", "comments_create"]`, that names tags and operationIds: a
tool is offered when the list holds its operationId or one of its tags. The server reads the list
again at most every 5 minutes. A tool someone isn't offered is missing from their tool list, from
`search`, `describe` and `call`, and from the [Slack app](slack.md), and a call to it is refused
before it reaches your API. A response without a list there offers every tool. The list covers your
API's operations, not the tools of [MCP sources](mcp-sources.md). Your API still checks every call
itself.

`oryva generate` checks the config against the spec and stops, saying why, when:

- a scheme or operation doesn't exist;
- a bound name is not a parameter of any hosted tool;
- a tag is unused;
- `tools.allowed` is not a list in the identity response;
- a hosted operation can't be called with the sign-in schemes alone.

With `connect`, it also stops when `connect` names several schemes, or `connect.credential` is not
a dotted path. It stops too when the `exchange` operation is unknown, needs a credential, has no
`grant` body field, or needs other inputs. `revoke` needs `connect`, and stops it when its
operation is unknown, needs any input, or can't be called with the sign-in schemes alone.

## Server settings

The same package still speaks stdio. `serve` switches it to hosted mode and reads:

- `ORYVA_GATEWAY_SECRET`: at least 32 random characters, the same on every instance. Changing it
  signs everyone out.
- `ORYVA_GATEWAY_URL`: the public URL. It must be `https` unless it is `localhost`.
- `NOTEBOOK_BASE_URL`, the SDK's base URL variable, when the API is not at its default URL.
- `ORYVA_GATEWAY_CONNECT_URL`, with `connect`, when your connect page is not at `connect.url`, as
  on a staging server. Set it empty to have people paste their key instead.

The [Slack app](slack.md) has settings of its own, such as `ORYVA_CHAT_AGENT_ID` for answers from
a Managed Agents agent.

`GET /healthz` answers `ok`.

## Sign-in and consent

The server is its own OAuth 2.1 authorization server, with metadata, dynamic client registration,
PKCE and refresh tokens.

Because clients register themselves, they pick their own names, so the server limits where they
can send people back. A client can register redirect URIs only on these hosts, on any port:

- `claude.ai` and `claude.com`, for Claude on the web, desktop and mobile;
- `chatgpt.com`, for ChatGPT;
- `localhost`, `127.0.0.1` and `::1`, for apps on the person's own computer, such as Claude Code.

Every other host must use `https`; only the last three may use `http`, and no other scheme, such
as `intent:` or `javascript:`, is taken. On Claude's and ChatGPT's hosts a client may register only
their callbacks: `/api/mcp/auth_callback` on `claude.ai` and `claude.com`, and
`/connector_platform_oauth_redirect` or `/connector/oauth/ID` on `chatgpt.com`.
`ORYVA_GATEWAY_REDIRECT_HOSTS`, a comma-separated list, replaces these hosts; add one to let
another client in, on any path. A client registered with a host that has since left the list
stops working.

With `connect`, `ORYVA_GATEWAY_REDIRECT_HOSTS=*` lets a client register on any host, such as an AI
agent a company runs itself. The scheme rules still hold, Claude's and ChatGPT's hosts still take
only their callbacks, and hosts under theirs stay refused. Your connect page then decides which
clients may connect, by the `redirect_host` it and the grant exchange are sent. Without `connect`,
or with `ORYVA_GATEWAY_CONNECT_URL` empty, nothing would decide, so the server refuses to start
with `*`.

Before anyone signs in, the server's page shows the client's name, says the client will act as the
person, and shows the scheme and host the browser returns to on a line of its own. Someone who
doesn't recognise the client or the host can stop there.

Without `connect`, that page asks for the credential, using `label` as the field's name and `help`
below it. The server checks the credential with `identity.operation` and sends the person back to
the client.

With `connect`, the page shows a Continue button instead, which takes the browser to your connect
page.

## An agent with its own key

A script or a scheduled job has no browser to sign in with. Set
`ORYVA_GATEWAY_ACCEPT_API_KEYS=1` and `/mcp` also takes the API's own credential as the bearer
token:

```sh
claude mcp add --transport http notebook https://mcp.notebook.example/mcp \
  --header "Authorization: Bearer $NOTEBOOK_API_KEY"
```

The server checks the key with `identity.operation`, as at sign-in, and binds the same
parameters, so the agent gets the tools its owner would. It keeps what the API said for a minute,
a refusal too, so a key revoked in your API stops working within a minute. The server's own
tokens, expired ones or those of another kind or URL too, are never sent to your API as keys.

It is off by default. A token lasts an hour, but a key lasts until someone revokes it, and so does
a copy of it that leaks. It needs an API with one credential: with more, the server won't start.

## Your connect page

With `connect`, people sign in on your app's own page instead of pasting a key. The server sends
the browser to `connect.url` with these query parameters:

- `client_name`: the name the MCP client registered.
- `redirect_host`: the host the MCP client sends people back to, such as `claude.ai`. The client
  picked its own name, so it proves nothing; this host passed `ORYVA_GATEWAY_REDIRECT_HOSTS`, so
  your page can decide by it, for example to let each account choose which clients may connect
  to it. Connects from the [Slack app](slack.md) have none, and `client_name` is then
  `Slack`. The browser can drop it, so the grant exchange gets it too.
- `return_to`: `<ORYVA_GATEWAY_URL>/connect/return`.
- `state`: an opaque value to send back unchanged.
- `current`: with `connect.current`, only from the Slack app's Reconnect, Switch account and Sign
  in again buttons: the value of that `bind` parameter for the account the person is connected
  with, such as their workspace id, so your page can offer that account first. Anyone can edit the
  URL, so use it to preselect and nothing else.

Your page signs the person in and asks them to allow the client, or refuses with its own message. Then it sends the browser to
`return_to?grant=...&state=...`, or to `return_to?error=access_denied&state=...` if they cancel.
When your page refused for a reason, add `error_description` with it: the client gets your words
in place of "Access to <name> was not allowed.", which it gets after a Cancel.

The server calls the `exchange` operation with `{grant, redirect_host}` and no credential, and
reads the credential at `connect.credential` in the response. `redirect_host` is the same host the
connect page was sent, from the client's registration, which the browser can't change; the Slack
app's exchanges have none. The operation's spec needs only `grant`. Check that the host matches the
one your page approved, and refuse when it doesn't. The server checks the credential with
`identity.operation` and sends the person back to the client. A refused or expired grant returns
to the client as an OAuth error. A 403 whose body has a message in words, such as
`{"errors": [{"type": "client_not_allowed", "message": "This client isn't allowed to connect to this account."}]}`,
reaches the client as that message, in `error_description`. Only the browser that started the sign-in can come back with its
`state`. When another browser comes back, the `state` is not valid, or an error comes back with a
grant, the server still trades the grant and drops the credential, so a grant that reached a log or
a forwarded link works for no one.

With `sign_in.revoke`, the server calls that operation with a credential from your connect page
whenever it forgets or replaces one: when the [Slack app](slack.md) is removed from a workspace or
its tokens are revoked, when your API refuses someone's credential with a 401, when someone signs
in again with a new credential, and when it trades a grant it then refuses. The call carries the
credential and nothing else, so your API revokes exactly the key it was made with. A 5xx, a 429 or
a lost connection is tried again after 1, 4 and 16 seconds; nothing waits for it. A credential
inside an MCP client's token can't be revoked this way, since the server keeps no copy of it: it
lasts until your API expires it. With `ORYVA_GATEWAY_CONNECT_URL` empty, people paste their own
credential, which they may use elsewhere, so nothing is revoked.

The grant is the only secret in that exchange. Make it random, short-lived and single-use, and send
it only to a `return_to` you trust. Your page must accept `<ORYVA_GATEWAY_URL>/connect/return` as a
place to send people back.

Your page may hand the person on to another page of yours, for people who sign in elsewhere,
passing the query on unchanged. The server doesn't look at which page sends the browser back, so
whichever page finishes sends it to `return_to`. All of this holds for that page too: it checks
`return_to` before using it, and the exchange matches `redirect_host` to the one it approved. Both
pages together have 15 minutes from the start of the sign-in, after which the `state` is no longer
valid.

## MCP sources

The server can also serve the tools of MCP servers you already run, behind the same sign-in. See
[MCP sources](mcp-sources.md).

## Tokens and sessions

The server stores nothing. It seals client registrations, codes and tokens with
`ORYVA_GATEWAY_SECRET`, so any number of instances can run behind one URL.

- Access tokens last an hour and refresh tokens 30 days. A sign-in lasts 90 days, however often
  it is refreshed.
- A token can't be revoked before it expires. Changing the secret signs everyone out.
- OAuth 2.1 asks that a code and a refresh token each work once. Without a database, each works
  until it expires: 5 minutes for a code. With the [Slack app](slack.md)'s database, each works
  once.
- The MCP client's token never reaches your API. When the API refuses someone's credential, with a
  401 or a 403 whose error code is about the credential, their tool calls tell them to reconnect.
  Any other 403 passes on the API's own message.
- With an `oauth` [source](mcp-sources.md), the server keeps each person's tokens for it, sealed,
  in the database at `ORYVA_CHAT_DB`.
