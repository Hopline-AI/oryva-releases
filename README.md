# oryva

oryva turns an OpenAPI spec into SDKs in nine languages and an MCP server for Claude.
When the spec changes, it regenerates every one of them.

An API now needs a package for each language its users write, and a connector their agents can
call. Each of those is a copy of the API. Kept by hand, the copies drift: a parameter added to the
API reaches one SDK and not the others. Stainless, the best-known generator, shut its hosted
product in May 2026, and its customers can no longer regenerate their SDKs.

oryva is one binary. Run it on your machine or in CI, and commit what it writes like any other
code. The documentation is at <https://oryva.hopline.co/>, and in
[docs](docs/index.md).

## Spec in, SDKs out

```sh
oryva generate openapi.yaml
```

```text
Python SDK: 26 files in out/ledger/python
MCP server: 7 files in out/ledger/mcp
TypeScript SDK: 26 files in out/ledger/typescript
C# SDK: 57 files in out/ledger/csharp
Go SDK: 23 files in out/ledger/go
Rust SDK: 26 files in out/ledger/rust
Java SDK: 71 files in out/ledger/java
Kotlin SDK: 48 files in out/ledger/kotlin
Ruby SDK: 23 files in out/ledger/ruby
PHP SDK: 60 files in out/ledger/php
```

For a spec with `customers` and `invoices` operations, calling the API from Python looks like this:

```python
from ledger import Ledger

client = Ledger()  # reads LEDGER_API_KEY

customer = client.customers.create(name="Ada Lovelace", email="ada@example.com")
print(customer.id)

for invoice in client.invoices.list(status="open"):  # fetches every page
    print(invoice.id, invoice.total)
```

And from TypeScript:

```ts
import Ledger from 'ledger';

const client = new Ledger(); // reads LEDGER_API_KEY

const customer = await client.customers.create({ name: 'Ada Lovelace', email: 'ada@example.com' });
console.log(customer.id);

for await (const invoice of client.invoices.list({ status: 'open' })) {
  console.log(invoice.id, invoice.total);
}
```

Each SDK is a package you can publish as it is, and its tests run every example in its README.

## On real APIs

- **Stripe: 604 tools become 3.** As one MCP tool per method, Stripe's API would hand an agent 604
  tools and more than 800,000 tokens of definitions. oryva's server for Stripe offers `search`,
  `describe` and `call`, in under 400 tokens, and they still reach every method.
- **Stripe's full spec compiles in all nine languages.** Its 612 operations come out as SDKs that
  type-check, compile or load in every language. A weekly stress test runs the same checks on 11
  more large public specs, among them GitHub, OpenAI and Twilio.
- **OpenAI: 255 of 320 methods unchanged.** Rebuilt from OpenAI's last Stainless-generated Python
  SDK with `oryva import stainless`, 255 of its 320 methods keep the same path, name and arguments.
  See [the full results](docs/reference/stainless-compat.md).

## Quickstart

You need macOS or Linux, Python 3.10 or later, and [ruff](https://docs.astral.sh/ruff/) on `PATH`.
On an Apple silicon Mac, install oryva with:

```sh
target=aarch64-apple-darwin
base=https://github.com/Hopline-AI/oryva-releases/releases/latest/download
curl -fsSLO "$base/oryva-$target.tar.gz" -fsSLO "$base/oryva-$target.tar.gz.sha256"
shasum -a 256 -c "oryva-$target.tar.gz.sha256"
tar xzf "oryva-$target.tar.gz"
sudo install "oryva-$target/oryva" /usr/local/bin/
```

[Getting started](docs/getting-started.md#install-oryva) has the targets for Intel Macs and Linux.

Generate from your spec and run the Python SDK's tests. They call a mock, so they need no network
and no credentials. Put your API's name in place of `ledger`:

```sh
oryva generate openapi.yaml
cd out/ledger/python
python3 -m venv .venv && . .venv/bin/activate
pip install -e . pytest
pytest
```

Next, [add an `oryva.yml`](docs/getting-started.md#add-oryvayml) to name the packages and choose
where they go.

## Free tier and oryva keys

oryva is free for the Python and TypeScript SDKs and the MCP server, on APIs of up to 50
operations. An oryva key unlocks the rest:

| | Free | With a key |
|---|---|---|
| Python and TypeScript SDKs, MCP server | up to 50 operations | any size |
| C#, Go, Rust, Java, Kotlin, Ruby and PHP SDKs | no | yes |
| Hosted mode and its deploy files | no | yes |
| The Slack app | no | yes |
| `oryva import stainless`, `oryva compat` and `oryva derive` | no | yes |
| `oryva diff` and `oryva eval` | yes | yes |

Code oryva generated keeps working without a key. Email
[contact@hopline.co](mailto:contact@hopline.co) for a key; [oryva keys](docs/guides/keys.md) says how to set it.

## Documentation

- [Getting started](docs/getting-started.md): install oryva, generate SDKs, add `oryva.yml`.
- Guides:
  - [SDKs and publishing them](docs/guides/sdks.md): a release is a git tag
  - [The Claude connector](docs/guides/claude-connector.md): the MCP server, at any API size
  - [Hosted mode](docs/guides/hosted-mode.md): one URL, each person signed in as themselves
  - [MCP sources](docs/guides/mcp-sources.md): your existing MCP servers' tools beside your API's
  - [The Slack app](docs/guides/slack.md): a daily digest with buttons that act
  - [Deploying](docs/guides/deploy.md): Cloud Run in one command, or any container platform
  - [CI and regeneration](docs/guides/ci.md): a pull request on every spec change
  - [Moving from Stainless](docs/guides/stainless.md): keep your users' code working
  - [A spec from an existing SDK](docs/guides/derive.md): recover OpenAPI from a Stainless SDK
  - [oryva keys](docs/guides/keys.md)
- Reference:
  - [oryva.yml](docs/reference/config.md)
  - [Command line](docs/reference/cli.md)
  - [Spec extensions and naming](docs/reference/spec-extensions.md)
  - [SDK behaviour](docs/reference/sdk-behaviour.md)
  - [Environment variables](docs/reference/environment.md)
  - [Stainless compatibility results](docs/reference/stainless-compat.md)
- [Changelog](CHANGELOG.md)

No license has been chosen yet.
