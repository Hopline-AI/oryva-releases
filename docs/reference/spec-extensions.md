# Spec extensions and naming

Use this when the spec alone doesn't give oryva what you want, such as a package name, pagination
or agent hints, or when a generated name surprises you. Every extension is optional: a spec
without any of them still generates a complete SDK.

| Where | Extension | Meaning |
|---|---|---|
| `info` | `x-oryva-name` | Package stem, e.g. `ledger`. Default: snake_case of the title's first word, skipping "The", "A" or "An". |
| `info` | `x-oryva-idempotency-header` | Header for automatic idempotency keys, e.g. `Idempotency-Key`. |
| `info` | `x-oryva-webhook-signing: standard-webhooks` | Webhooks are signed per standardwebhooks.com. |
| `info` | `x-oryva-gateway` | Hosted mode for the MCP server: optionally `name` (what people call the service on the sign-in pages and in messages, default: the spec's title), `sign_in` (`scheme`, or a mapping of schemes sent together to their field labels, `label`, `help`, and optionally `connect`: `url` of your app's sign-in-and-approve page, `exchange` operationId that trades `{grant}` for the credential with no auth, `credential` dotted path into its response, and `current`, a `bind` parameter whose value the Slack app's Reconnect and Switch account links send the page as `current`; and, with `connect`, `revoke`: an operationId with no inputs that revokes the credential it is called with, called when the server forgets or replaces one), `identity` (`operation`, `display`), `bind` (parameter → dotted path into the identity response), `tools` (`tags`, and `allowed`, a dotted path to a list in the identity response of the tags and operationIds each person may use). Settings come from `ORYVA_GATEWAY_SECRET`, `ORYVA_GATEWAY_URL` and `ORYVA_GATEWAY_CONNECT_URL` (overrides `connect.url`); see [Hosted mode](../guides/hosted-mode.md). |
| `info` | `x-oryva-chat` | A Slack app for hosted mode; needs `x-oryva-gateway`. See [below](#x-oryva-chat). |
| server | `x-oryva-name` | Environment name. Default: first label of the host, then `environment_<n>` on collision. |
| security scheme | `x-oryva-env` | The environment variable an API key or token is read from; the client argument is its name without `<NAME>_`, in lower case. |
| operation | `x-oryva-resource`, `x-oryva-method` | Override the derived names. A dotted resource (`customers.notes`) is nested under its parent in Python, TypeScript, Go, Java, Kotlin and C#. |
| operation | `x-oryva-agent` | `read_only`, `destructive`, `idempotent`, `hint`, `examples`. |
| operation | `x-oryva-result: post` | With `x-oryva-chat.ask`: the Slack app posts the result of this read-only hosted tool to the person as it is (its `blocks`, else its `text`, else all of it, escaped), and Claude gets its `summary` instead. See [The Slack app](../guides/slack.md#what-people-see). |
| operation | `x-oryva-limit` | With `x-oryva-chat.ask`: `per_turn`, the most times Claude may call this hosted tool while answering one question. |
| operation | `x-oryva-pagination` | `style: cursor` (`param`, `next_cursor`, `items`), `style: offset` (`offset_param`, `limit_param`, `items`, and optionally `total`, the path to how many items there are in all) or `style: page` (`page_param`, `items`). Paths are lists of field names. |

## x-oryva-chat

A Slack app beside the hosted server. Each person connects their own account once; from then on
the app acts as them. It sends one message a day with the best few new items, each with a button
that deals with it in Slack, and Undo; urgent items go out at once. Its Home tab shows what is
waiting, progress and what they finished this week, unless `home.tab` turns it off. Claude answers
their DMs with the hosted tools.

```yaml
x-oryva-chat:
  name: Tickets
  feed:
    operation: tickets_list_open       # a hosted tool that needs only bound inputs
    items: data
    total: meta.total
    every: 15m
    priority: {field: severity, order: [p1, p2, p3], urgent: [p1]}
    digest:
      at: "09:00"
      days: weekdays
      limit: 3
      prefer: one_click
      group: queue.name
      header: "{count} tickets to close in {group}."
      finished: "All done. {left} more are waiting when you have time."
    card:
      id: id
      title: subject
      text: summary
      context: customer.name
      link: url
      preview: {before: suggestion.before, after: suggestion.after}
    apply:
      when: one_click
      label: suggestion.label
      choices: suggestion.choices
      operation: tickets_apply_suggestion
      args: {ticketId: "{id}"}
      done: "{result.label}"
      undo: {operation: tickets_revert_suggestion, args: {ticketId: "{id}"}, done: Reverted.}
    actions:
      - {label: Snooze a day, operation: tickets_snooze, args: {ticketId: "{id}", days: 1}, done: Snoozed until tomorrow.}
  home:
    stats:
      - operation: queues_health
        items: data
        title: name
        progress: {done: answered, of: total, label: "{answered} of {total} answered"}
        action:
          when: overdue
          label: "Escalate {overdue}"
          operation: queues_escalate
          args: {queueId: "{id}"}
          done: "Escalated {result.count} tickets."
  ask:
    instructions: You help support agents with their queue.
    prompts: [What is overdue?, Summarise today's p1s]
```

Paths are dotted field names from the root of an item (or a row, for `home.stats`). Text marked
"template" may hold `{path}`s into the item; `done` texts may also hold `{result.path}`s into what
the call returned. `{path|one|many}` is the word that fits the number there, as in
`{result.count} {result.count|ticket|tickets}`: the first for 1, the second for anything else.
Every key is checked against the spec, and an error names the key.

- `name`: the app's name, at most 35 characters.
- `feed`: a list operation's items, sent to each person.
    - `operation`, `items` (path to the list in the response), optionally `total` (path to the full
      count, when the list returns a first page), `empty` (path to text in the response saying why
      nothing may be listed yet, said in place of "Nothing is waiting" when nothing is), `every`
      (`30s`, `15m`, `1h`: how often the app looks for urgent items and for whose digest is due).
    - `priority`: `field` (path), `order` (values, first to last; others come after), and
      optionally `urgent` (values whose items go out at once, each on its own).
    - `digest`, every key optional: `at` (`HH:MM` in each person's Slack time zone, default
      `09:00`; people change theirs on the Home tab, or in the settings they ask for), `days`
      (`daily`, the default, `weekdays`, or a list such as `[mon, thu]`), `limit` (cards per message, 1 to 10, default 3), `prefer` (path
      to a flag: those items first), `group` (path: one digest holds items of one group, the group
      of the best item), `header` (template with `{count}` and `{group}`, default `{count} waiting
      for you.`), `finished` (replaces the header once every card is dealt with: `{count}`,
      `{group}`, `{left}`). A digest goes out once a day at `at`, and only when something is new.
      On connecting, the first digest is the welcome. With `opt_in` (`true` or `false`, the
      default), it goes only to people who turned it on, and the welcome says how many items wait
      instead of showing them. See [Quiet until asked](../guides/slack.md#quiet-until-asked).
    - `card`: paths to `id` and `title`, and optionally `text`, `context`, `link` (opened by Open)
      and `preview` (`before`, `after`, shown as `before → after`).
    - `apply`, optional, the card's main button: `operation`, `args` (a value of `"{path}"` comes
      from the item), `done` (template), and optionally `when` (path to a flag: other items get Open
      as their main button), `label` (path to the button's label; for items that can't be applied,
      to the Open button's), `choices` (path to `[{label, value}]`: one button each, which sends its
      value as the operation's `choice` input) and `undo` (`operation`, `args`, `done`, optionally
      `label` and `when`, a path to a flag in the item or, as `result.…`, in what `operation`
      returned, e.g. `result.undoable`). An applied card turns into its `done` text with Undo,
      where `when` holds. A 409 from the operation whose error code or message says `already` shows
      the card as done, with the item's title and the API's message, and Undo unless `when` reads
      the result; any other 409 shows the API's message on the card and keeps Open.
    - `actions`, optional, at most 5, under the card's More menu: `label` (template), `operation`,
      `args`, `done`, and optionally `when`.
- `notices`, optional, with `feed`: things that a list operation has for each person, each told once,
  at the time and on the days of the digest, whether or not they get it. See
  [Things to tell people once](../guides/slack.md#things-to-tell-people-once).
    - `operation`, a hosted, read-only tool that needs only bound inputs, `items` (path to the list in
      the response) and `id` (path in an item to what tells it apart).
    - `text`: the message (template).
    - `buttons`, 1 to 3: `label` (template), `operation`, `args`, and optionally `done` (template), as
      under `actions`. Without `done`, a button says what `ask.changes` has for its operation, else
      that it was done.
- `home.stats`, optional: rows on the Home tab, each from a list operation: `operation`, `items`,
  `title` (path), optionally `progress` (`done` and `of` paths, drawn as a bar, and a `label`
  template) and `action` (as under `actions`; its button shows where `when` holds). A finished
  digest offers the first stat action whose `when` holds.
- `home.tab`, optional: `true`, the default, or `false` for an app without a Home tab, which needs
  `ask` and takes no `home.stats`. People then ask for their settings.
  See [Only the chat](../guides/slack.md#only-the-chat).
- `ask`, optional: `instructions` for Claude, and `prompts`, questions offered as buttons the first
  time someone opens the app's messages, or in the welcome with `digest.opt_in` (at most 75
  characters each). Only read-only tools run
  when Claude calls them; a tool that changes something runs when the person clicks the Confirm
  button the app posts for it. With a [Managed Agents agent](../guides/slack.md#answers-from-a-managed-agents-agent),
  `files` posts the files it writes: `max_bytes`, the largest, and `types`, the name extensions
  that may be posted, such as `[pdf, xlsx, csv, png]`. The answer names any others. Without
  `ORYVA_CHAT_AGENT_ID` no file is posted. `service: true` hands each question to your own service
  at `ORYVA_CHAT_SERVICE_URL`, which calls the hosted tools on `/mcp` with a token for that
  question, in place of a model in the app; `files` then posts the files it sends, three at most.
  See [Answers from your own service](../guides/slack.md#answers-from-your-own-service).
  `files.hosts` lists the hosts, such as `files.example.com`, that the file of a change with `follow`
  may be fetched from. Each is the whole host, without a port. Without it, such a file is linked.
    - `choices`: `true` lets whoever answers offer a question's options as buttons or a menu, with
      the app's tool `slack_offer_choices`. Default `false`. See
      [Questions with choices](../guides/slack.md#questions-with-choices).
    - `uploads`: takes the files people send the app. See
      [Files people send](../guides/slack.md#files-people-send).
        - `operation`: the operationId of the one that gives a link to put a file at. It takes the
          sign-in's credential and isn't a hosted tool.
        - `arguments`: which of its arguments take the file's `name`, its `size` in bytes and,
          optional, its media `type`. Any other argument it requires must be bound to the sign-in.
        - `answer`: paths in what it returns: the `link`, optionally the `headers` to send there, a
          mapping, and the `reference` a tool takes for the file.
        - `takes`, optional: by operationId, the arguments of hosted tools that take a file. Each is
          text. A read-only tool can't take one: it runs without Confirm, and a file only moves on
          Confirm.
    - `welcome`: the line over `prompts`, default "Ask me anything, or start with one of these."
      Without `prompts` it is shown alone.
    - `audiences`: a welcome and prompts for some kinds of people. `field` is a path in what the
      gateway's `identity.operation` returns, such as `user.role`, to a text or a number, and
      `values` maps a value there to its `welcome`, `prompts` or both. What a value leaves out, and
      everyone whose value isn't listed, gets the general ones. The value is read when someone
      connects: until they connect again, people connected before get the general ones.
    - `changes`: by operationId, what the Confirm card of a tool that changes something says. Each
      key is optional:
        - `confirm`: a text, or a list of lines. A line is a text or `{when, text, else}`: `text`
          where the argument `when` is true, else `else`, if there is one. An argument that wasn't
          sent counts as not true, so `else` must say what your API then does.
        - `done`: the same, for the card once the change is made.
        - `hidden`: arguments the card never shows, such as a revision the model passes back.
        - `follow`: for a change that goes on after your API answered. The app says on the card how it
          is going, and posts its result. Paths are in the JSON of an answer, such as `job.id`. See
          [Changes that go on](../guides/slack.md#changes-that-go-on).
            - `operation`: the operationId of the hosted, read-only one that says how it is going.
            - `job`: the path of the work in what the change returned. Nothing there means that the
              change was made at once.
            - `arguments`: by argument of `operation`, the path of its value in what the change
              returned. Each argument it requires must be here, unless it is bound to the sign-in.
            - `status`: `field`, the path of the status in what `operation` returns, and the values
              that mean `running`, `done` and `failed`, a list each. When the field has an `enum`,
              the lists must name all of its values. True and false are `"true"` and `"false"`,
              in quotes.
            - `step`, optional: the path of a text that says what it is doing.
            - `result`, optional: the paths of what it made: `text`, `link` and `file`, which has
              `url`, `name` and, optional, `size` in bytes. Only what `files` allows is posted as a
              file; any other is linked.
            - `error`, optional: the path of the sentence that says why it failed.

        `{argument}` is what was sent, or for an id the name of what it stands for, as the card
        shows it without `changes`. `{argument.path}` is a field of that thing. In `done`,
        `{result.path}`, also as `when`, is a field of what the call returned. An argument that no
        line on the card names, and that isn't hidden, is added below as `name: value`, so a click
        never confirms something unseen. See
        [Your own words](../guides/slack.md#your-own-words).
- `slack_email`, optional, with `ask`: connects someone who DMs the app, or presses Connect in a
  message, by their Slack email, when your API agrees, for a sign-in with one credential.
  `operation`, which needs no credential;
  `argument`, its body field that takes the app's signed assertion of the person; `credential`,
  the path to the credential in its answer; `audience`, the assertion's `aud`; and optionally
  `exchange_argument`, the `connect` exchange's body field that also gets one.
  See [Connecting by Slack email](../guides/slack.md#connecting-by-slack-email).

`feed`, `ask` or both are required. Settings come from `SLACK_CLIENT_ID` and `SLACK_CLIENT_SECRET`
(people sign in with Slack before they connect, and any workspace adds the app at
`/slack/install`), `SLACK_BOT_TOKEN` (a workspace without `/slack/install`),
`SLACK_APP_TOKEN` or `SLACK_SIGNING_SECRET`, `SLACK_API_URL`, `ORYVA_CHAT_DB` (a SQLite file, or a
Postgres URL that several instances share), `ANTHROPIC_API_KEY` and `ORYVA_CHAT_MODEL`; see
[Environment variables](environment.md). The generated
`slack-manifest.json` asks for `chat:write` and `im:write`, `im:history` with `ask`,
`users:read` with `feed`, for each person's time zone, `files:write` with `ask.files`, `files:read`
with `ask.uploads`, `users:read` and `users:read.email` with `slack_email`, and for the user scope
`openid`, for Sign in with Slack.

## Naming

How oryva derives names from a spec. Every language applies its own casing to the same names.

- Resource: the operation's first tag in snake_case; with no tag, the first static path segment.
- Model: the `components.schemas` key in PascalCase. A key already in PascalCase keeps its
  spelling (`GrowthURLs`).
- Method: `operationId` in snake_case with a leading `<resource>_` stripped
  (`customers_list` under tag `customers` → `list`). With no `operationId`: GET on a path ending
  in a parameter → `get`, other GET → `list`, POST → `create`, PUT/PATCH → `update`, DELETE →
  `delete`. Two operations mapping to the same resource+method is a parse error naming both.
- `oryva.yml` can set the same names per operation, and rename models, without editing the spec;
  see [oryva.yml](config.md#operations).
- Path parameters: the path's last parameter is passed by position, the others by name: in Python
  `client.projects.keys.get("key_1", project_id="proj_1")`, in TypeScript
  `client.projects.keys.get('key_1', { project_id: 'proj_1' })`.
- Go names `create` and `retrieve` `New` and `Get` (`create_variation` → `NewVariation`), as
  Stainless's Go SDKs do. Params types take the resource in the singular: `CustomerNewParams` in
  Go, `CustomerCreateParams` in Java and Kotlin; Go adds a nested resource's parents
  (`ChatCompletionNewParams`), Java and Kotlin only when another resource has the same name.
- Hoisted inline objects: request bodies → `<Resource><Method>Request`, 2xx responses →
  `<Resource><Method>Response`, nested inline objects → `<Parent><Field>` (all PascalCase).
- Agent defaults: GET → `read_only` + `idempotent`; PUT → `idempotent`; DELETE → `destructive` +
  `idempotent`; POST/PATCH → none. `x-oryva-agent` keys override individually.
- Env vars, with `<NAME>` the upper snake API name: webhooks `<NAME>_WEBHOOK_SECRET`; base URL
  `<NAME>_BASE_URL`. Credentials, when the API has one auth scheme: API key and http token
  `<NAME>_API_KEY`; basic auth `<NAME>_USERNAME` / `<NAME>_PASSWORD`; OAuth2 `<NAME>_CLIENT_ID` /
  `<NAME>_CLIENT_SECRET` / `<NAME>_OAUTH_TOKEN_URL`. With several schemes, each gets its own,
  with `<IDENT>` the scheme's key in upper snake case: `<NAME>_<IDENT>`, `<NAME>_<IDENT>_USERNAME`,
  `<NAME>_<IDENT>_CLIENT_ID`, `<NAME>_<IDENT>_TOKEN_URL` and so on. Two schemes that would share a
  variable are a parse error.
- Credential arguments: the env var without `<NAME>_`, in the language's case (`service_key=`,
  `service_key:` in Ruby, `serviceKey`, with TypeScript's token URLs ending in `URL`); a single
  OAuth2 scheme's token URL is `token_url=` / `token_url:` / `tokenURL` / `tokenUrl` in PHP.
- Webhook ident: the event name in snake_case with dots as underscores (`invoice.paid` →
  `invoice_paid`).
- Client class: PascalCase API name in Python (`Ledger`, async `AsyncLedger`), TypeScript, Java and
  Kotlin; `LedgerClient` in C#, where a class can't share its namespace's name; `Client` in Go,
  Rust, Ruby and PHP, where the package, crate, module or namespace already names the API
  (`ledger.Client`, `Ledger::Client`, `Ledger\Client`). The Python and TypeScript targets'
  `client` option renames it. Resources are attributes (`client.customers.list(...)`), camelCase in
  TypeScript. Python keywords get a trailing underscore (`from_`); a Python parameter named like a
  request option gets `api_` in front (`api_timeout`).
- TypeScript models are exported from the package and also reachable on the client's namespace
  (`Ledger.Customer`).
- MCP tool names: `<resource>_<method>` (`customers_list`).
