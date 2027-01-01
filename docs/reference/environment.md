# Environment variables

Check here when you deploy a server or debug a run. It lists every variable that oryva, the
generated SDKs and the MCP server read. `<NAME>` is the API's name in upper snake case, such as
`LEDGER`.

| Variable | Read by | Meaning |
|---|---|---|
| `ORYVA_KEY` | `oryva` | The oryva key. Wins over `key_file` in `oryva.yml`. See [oryva keys](../guides/keys.md). |
| `GITHUB_ACTIONS`, `GITHUB_REPOSITORY_OWNER` | `oryva` | Set by GitHub Actions. When `GITHUB_ACTIONS` is `true`, a key issued for GitHub organizations works only if `GITHUB_REPOSITORY_OWNER` is one of them. See [oryva keys](../guides/keys.md#keys-for-a-github-organization). |
| `ANTHROPIC_API_KEY` | `oryva eval` | Runs the tasks. Lint only needs no key. |
| `ANTHROPIC_AUTH_TOKEN` | `oryva eval` | A bearer token, used when `ANTHROPIC_API_KEY` is not set. |
| `ANTHROPIC_BASE_URL` | `oryva eval` | The Anthropic API's URL. Default: `https://api.anthropic.com`. |
| `<NAME>_API_KEY`, and the other credential variables | SDKs, MCP server | The API's credentials, one variable per credential. [Naming](spec-extensions.md#naming) lists them; `x-oryva-env` and `credentials` in `oryva.yml` rename them. |
| `<NAME>_BASE_URL` | SDKs, MCP server | Call another host instead of the default environment's. |
| `<NAME>_LOG` | SDKs | `debug` logs every request, with credentials redacted. |
| `<NAME>_WEBHOOK_SECRET` | SDKs | The secret that `client.webhooks.unwrap` checks signatures with. |
| `<NAME>_MCP_OUTPUT_DIR` | MCP server | Where tools write binary responses. Default: a temporary directory. |
| `ORYVA_GATEWAY_SECRET` | hosted server | At least 32 random characters, the same on every instance. Seals registrations, codes and tokens; changing it signs everyone out. Secret. |
| `ORYVA_GATEWAY_URL` | hosted server | The public URL, without a path; `https` unless it is `localhost`. Clients connect to it with `/mcp` added. |
| `ORYVA_GATEWAY_REDIRECT_HOSTS` | hosted server | The hosts MCP clients may register redirect URIs on, comma-separated. Default: `claude.ai,claude.com,chatgpt.com,localhost,127.0.0.1,::1`. Only the loopback hosts may use `http`, every other host `https`; on Claude's and ChatGPT's hosts only their callbacks are taken. With `connect`, `*` takes any host and leaves the choice to the connect page. See [Sign-in and consent](../guides/hosted-mode.md#sign-in-and-consent). |
| `ORYVA_GATEWAY_CONNECT_URL` | hosted server | With `connect`: the connect page, when it is not `connect.url`. Empty: people paste their credential instead. |
| `ORYVA_GATEWAY_ACCEPT_API_KEYS` | hosted server | `1` to also take the API's own credential as the bearer token on `/mcp`, checked with `identity.operation`. Off by default. Only for an API with one credential. See [An agent with its own key](../guides/hosted-mode.md#an-agent-with-its-own-key). |
| `ORYVA_SOURCE_<NAME>_URL` | hosted server | A source's URL, when it is not the one in `oryva.yml`. `<NAME>` is the source's name in upper case. `https` unless it is on this computer. See [MCP sources](../guides/mcp-sources.md). |
| A source's `token` variable | hosted server, `setup-gcp.sh` | With `auth: bearer`: the token sent to the source. `setup-gcp.sh` stores it in Secret Manager, asking for it when it is not set. Secret. |
| `PORT` | hosted server | The port `serve` listens on when `--port` is not given. Default: 8000, and 8080 in the Docker image. |
| `SLACK_SIGNING_SECRET` | Slack app | Checks that requests come from Slack. Secret. |
| `SLACK_CLIENT_ID`, `SLACK_CLIENT_SECRET` | Slack app | The app's credentials, for Sign in with Slack and `/slack/install`. The secret is secret. |
| `SLACK_BOT_TOKEN` | Slack app | The bot token (`xoxb-...`) of a workspace the app runs in without `/slack/install`. Secret. |
| `SLACK_APP_TOKEN` | Slack app | An app-level token (`xapp-...`) with `connections:write`: Socket Mode, with no public URL, instead of `SLACK_SIGNING_SECRET`. Secret. |
| `SLACK_API_URL` | Slack app | The Slack Web API. Default: `https://slack.com/api/`. With `ask.uploads`, people's files come from `files.` in front of its host. |
| `ORYVA_CHAT_DB` | Slack app, hosted server, `setup-gcp.sh` | The app's database: a SQLite file (default `./oryva-chat.db`) or a Postgres URL that several instances share. The hosted server also keeps people's tokens for `oauth` sources there. For `setup-gcp.sh`, a Postgres URL used instead of a new Cloud SQL instance. |
| `ORYVA_CHAT_MODEL` | Slack app | The Claude model that answers DMs. Default: `claude-opus-5-5`. |
| `ORYVA_CHAT_DAILY_QUESTIONS` | Slack app | With `ask`: how many questions one person may ask a day, in UTC, and with `ask.choices`, how many they may answer with a click on top. Default: 50. |
| `ORYVA_CHAT_TOOL_ROUNDS` | Slack app | With `ask`: how many rounds of tool calls Claude may take for one answer, at least 1. Default: 10. |
| `ORYVA_CHAT_AGENT_ID` | Slack app | With `ask`: a Managed Agents agent that answers DMs instead of the Messages API, each Slack thread a session of it. Needs `ORYVA_CHAT_ENVIRONMENT_ID`. See [Answers from a Managed Agents agent](../guides/slack.md#answers-from-a-managed-agents-agent). |
| `ORYVA_CHAT_ENVIRONMENT_ID` | Slack app | With `ORYVA_CHAT_AGENT_ID`: the environment its sessions run in. |
| `ORYVA_CHAT_SESSION_BUDGET_CENTS` | Slack app | With `ORYVA_CHAT_AGENT_ID`: the most one session may spend, in US cents at list prices. Default: 200. |
| `ORYVA_CHAT_SERVICE_URL` | Slack app, `setup-gcp.sh` | With `ask.service`, required: your service that answers DMs, `https://` or `http://` on the same computer. The model settings above and `ORYVA_CHAT_AGENT_ID` are then not read; without `ask.service`, this and the next two are ignored. See [Answers from your own service](../guides/slack.md#answers-from-your-own-service). `setup-gcp.sh` asks for it when it is neither set nor stored. |
| `ORYVA_CHAT_SERVICE_TOKEN` | Slack app, `setup-gcp.sh` | With `ask.service`: sent to the service as a bearer token. Unset: no `Authorization` header. Secret. |
| `ORYVA_CHAT_SERVICE_TIMEOUT` | Slack app | With `ask.service`: seconds one answer may take, and the most a question's token lasts. Default: 300. |
| `ORYVA_CHAT_TOOL_CALLS` | Slack app | With `ask.service`: the most tool calls one answer may make, `search` and `describe` aside. Default: 50. |
| `ORYVA_CHAT_SLACK_CONNECT_SECRET` | Slack app | With `slack_email`: at least 32 characters, shared with your API, that sign what the app says of a Slack user. Unset: everyone connects by signing in. See [Connecting by Slack email](../guides/slack.md#connecting-by-slack-email). Secret. |
| `ANTHROPIC_API_KEY` | Slack app, `setup-gcp.sh` | With `ask`: for Claude. `setup-gcp.sh` asks for it when it is not set. Secret. |
| `ORYVA_MAX_INSTANCES` | `setup-gcp.sh` | The most instances Cloud Run starts under load. Default: 10. |
| `ANTHROPIC_API_KEY_SECRET` | `setup-gcp.sh` | With `ask`: the name of a Secret Manager secret that holds the Anthropic key. The server reads its latest version, instead of a copy of `ANTHROPIC_API_KEY`. |
| `SLACK_APP_NAME` | `setup-gcp.sh` | The Slack app's name, and its bot's, in the manifest the script creates or updates the app from. Default: the name in the spec. |
| `SLACK_CONFIG_TOKEN` | `setup-gcp.sh` | A Slack app configuration token. The script then creates or updates the Slack app from its manifest. |

In an `oryva eval` task file, `${VAR}` and `${VAR:-default}` in the `server` section read any
variable from your environment.
