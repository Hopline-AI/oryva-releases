# Deploying

One script takes an empty Google Cloud project to a running hosted MCP server, and can redeploy it
on every merge:

```sh
bash out/notebook/mcp/deploy/setup-gcp.sh PROJECT REGION --github OWNER/REPO
```

It prints the server's URL and the address to add in Claude. Every other container platform works
too; see [Other platforms](#other-platforms).

The deploy files come with [hosted mode](hosted-mode.md) and need an oryva key. A server that runs
over stdio, on each person's own machine, needs no deployment.

## Cloud Run in one command

`deploy/setup-gcp.sh` needs the `gcloud` CLI, signed in to an account that can create resources in
the project. The script:

- enables the APIs it needs and creates an Artifact Registry repository;
- creates two service accounts, one that runs the server and one that deploys it, and grants
  each role on the one resource it is for: the server's account reads only the server's own
  secrets and connects only to its own Cloud SQL instance; the deploy account pushes only to the
  server's repository, reads its source only from the bucket Cloud Build stages it in, and deploys
  only this service;
- creates every secret, generating the gateway secret itself;
- with a Slack app, creates the smallest Cloud SQL for Postgres instance, with a database and a
  user;
- builds and deploys the service with Cloud Build, and sets `ORYVA_GATEWAY_URL` to its URL,
  `https://SERVICE-PROJECT_NUMBER.REGION.run.app`, which is known before the first deploy;
- caps the service at 10 instances, or `ORYVA_MAX_INSTANCES`, so that with a Slack app their
  database connections fit in the smallest Cloud SQL's 25;
- prints that URL, the address to add in Claude, and what else to paste where.

You can run it again safely: it creates only what is missing, and takes back the project-wide
roles that versions before 0.2.2 granted. To see every command first, without
running any, pass `--dry-run`:

```sh
bash out/notebook/mcp/deploy/setup-gcp.sh my-project us-central1 --dry-run
```

`--github OWNER/REPO` also creates a Cloud Build trigger. It runs `deploy/cloudbuild.yaml` on every
merge to the default branch that changes the generated code. So when the [GitHub Action](ci.md)
regenerates the server from a new spec, merging its pull request redeploys it. Connect the
repository to Cloud Build first (Cloud Build, Repositories, 1st gen), and run the script from a
clone of it. With `--branch NAME`, the trigger follows the branch `NAME` instead, so a staging
deploy can follow one branch and production another.

With a Slack app, the script also reads these optional variables:

- `SLACK_CONFIG_TOKEN`: a Slack app configuration token, from "Your App Configuration Tokens" at
  <https://api.slack.com/apps>. With it, the script creates or updates the Slack app from
  `slack-manifest.json` and stores its credentials. Without it, the script says how to create the
  app and asks for them.
- `SLACK_APP_NAME`: the Slack app's name, and its bot's, instead of the one in the spec. Give each
  deploy its own, such as "Notebook (staging)", to tell their apps apart in one workspace.
- `ORYVA_CHAT_DB`: a Postgres URL of your own, used instead of a new Cloud SQL instance.
- `ANTHROPIC_API_KEY`: for `ask`. The script asks for it when it is not set.
- `ANTHROPIC_API_KEY_SECRET`: the name of a Secret Manager secret in the project that already holds
  the key, for `ask`. The server then reads that secret's latest version instead of a copy, so it
  keeps working when the key rotates.
- With `ask.service`, in place of those two: `ORYVA_CHAT_SERVICE_URL`, the service that answers
  DMs, which the script asks for when it is neither set nor stored, and `ORYVA_CHAT_SERVICE_TOKEN`,
  stored only when set.

## The image

The server's `Dockerfile` builds an image that runs `serve` on `$PORT`, as a user without root.
`$PORT` is 8080 unless the platform sets it. `GET /healthz` answers `ok` for health checks. On
SIGTERM, the server finishes the requests under way and stops. The image installs every package at
the version in `constraints.txt`, the one this oryva release was tested with, so a rebuild installs
the same ones.

The image installs the Python SDK from the directory oryva generated it in, so you never have to
publish a private API's SDK. The build context is the nearest directory that holds both the SDK and
the server. oryva works it out from the output paths and writes it into the server's README. With
the default paths it is `out/notebook`:

```sh
docker build -t notebook-mcp -f out/notebook/mcp/Dockerfile out/notebook
```

If the config generates the MCP server without a `python` target, the image installs the SDK from
PyPI instead.

## Other platforms

On any platform that runs containers:

- run the image with the variables below;
- point its health check at `/healthz`;
- give every instance the same `ORYVA_GATEWAY_SECRET` and, with a Slack app, the same
  `ORYVA_CHAT_DB`.

| Variable | Secret | |
|---|---|---|
| `ORYVA_GATEWAY_SECRET` | yes | At least 32 random characters, the same on every instance. |
| `ORYVA_GATEWAY_URL` | no | The public URL, without a path. |
| `NOTEBOOK_BASE_URL` | no | The API, when it is not at its default URL. |
| `ORYVA_GATEWAY_CONNECT_URL` | no | With `connect`: the connect page, when it is not `connect.url`. |
| `SLACK_SIGNING_SECRET` | yes | Slack app: checks that requests come from Slack. |
| `SLACK_CLIENT_ID` | no | Slack app, with `SLACK_CLIENT_SECRET`: Sign in with Slack, and `/slack/install`. |
| `SLACK_CLIENT_SECRET` | yes | |
| `SLACK_BOT_TOKEN` | yes | Slack app: for a workspace without `/slack/install`. |
| `ORYVA_CHAT_DB` | yes | Slack app: a Postgres URL, which holds its password. |
| `ANTHROPIC_API_KEY` | yes | Slack app with `ask`: for Claude. |
| `ORYVA_CHAT_MODEL` | no | Slack app with `ask`: the Claude model. |
| `ORYVA_CHAT_DAILY_QUESTIONS` | no | Slack app with `ask`: questions one person may ask a day (default 50). |
| `ORYVA_CHAT_TOOL_ROUNDS` | no | Slack app with `ask`: rounds of tool calls Claude may take for one answer (default 10). |
| `ORYVA_CHAT_SERVICE_URL` | no | Slack app with `ask.service`, in place of the three Claude settings above: the service that answers DMs. |
| `ORYVA_CHAT_SERVICE_TOKEN` | yes | Slack app with `ask.service`: sent to the service as a bearer token, when set. |
| `ORYVA_CHAT_SERVICE_TIMEOUT` | no | Slack app with `ask.service`: seconds one answer may take (default 300). |
| `ORYVA_CHAT_TOOL_CALLS` | no | Slack app with `ask.service`: tool calls for one answer (default 50). |

With a Slack feed or [changes that go on](slack.md#changes-that-go-on), keep one instance running at
all times, with CPU between requests. The digests are sent, and the changes followed, from inside
the server. On Cloud Run that means `--min-instances 1` and `--no-cpu-throttling`.

The server's own README has the same table for your API. It also has the `gcloud` commands to
deploy on Cloud Run by hand, with Artifact Registry, Secret Manager and Cloud SQL.
