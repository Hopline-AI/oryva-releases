# The Slack app

Once a day, each person who connects gets one Slack message with the few new items that need
them. Each item has a button that deals with it in Slack, and Undo. Claude answers their DMs, using your
API as them. The Slack app runs inside the [hosted MCP server](hosted-mode.md) and needs an oryva
key.

The examples continue the `notebook` API from [Hosted mode](hosted-mode.md).

## Configure it

Add `x-oryva-chat` to the spec's `info`, next to `x-oryva-gateway`:

```yaml
info:
  x-oryva-chat:
    name: Notebook                    # the app's name in Slack, at most 35 characters
    feed:                             # optional: items from a list, sent to each person
      operation: notes_list           # a hosted tool that needs no inputs beyond bound ones
      items: data                     # dotted path to the list in its response
      every: 15m                      # how often to look for urgent items and due digests
      priority: {field: priority, order: [urgent, high, normal], urgent: [urgent]}
      digest: {at: "08:30", days: weekdays, limit: 3, prefer: quick}
      card:                           # dotted paths into one item
        id: id                        # tells items apart
        title: title
        text: body                    # optional
        link: url                     # optional: an Open button
        preview: {before: fix.before, after: fix.after}  # optional: shown as before and after
      apply:                          # optional: the main button
        when: quick                   # only where this flag holds; others get Open
        label: fix.buttonLabel
        operation: notes_apply_fix    # a hosted tool, called as the person who clicks
        args: {noteId: "{id}"}        # "{path}" takes a value from the item; others are sent as is
        done: "{result.label}"        # replaces the card once it worked
        undo: {operation: notes_undo_fix, args: {noteId: "{id}"}, done: Put back.}
      actions:                        # optional: under the card's More menu
        - {label: Snooze a week, operation: notes_snooze, args: {noteId: "{id}", days: 7}, done: Snoozed for a week.}
    home:                             # optional: progress rows on the Home tab
      stats:
        - operation: folders_progress
          items: data
          title: name
          progress: {done: reviewed, of: total}
    ask:                              # optional: DMs answered by Claude with the hosted tools
      instructions: You help members with their workspace's notes. Answer briefly and link to notes.
      prompts: [Which notes need me?]
```

You need `feed`, `ask` or both. [Spec extensions](../reference/spec-extensions.md#x-oryva-chat)
describes every key, including digest grouping, button choices and actions on Home tab rows.

`oryva generate` checks every key against the spec and writes `slack-manifest.json` next to the
MCP server. When something is wrong, it stops and names the key. It checks that:

- `x-oryva-gateway` is there;
- every operation exists, is not deprecated, and is a hosted tool;
- the feed operation needs no input that isn't bound, and returns JSON;
- every path is in the response's schema, and `every` parses;
- an action's `args` name only known, unbound inputs, include every required one, and use each
  placeholder as a whole value.

## What people see

**The digest.** Once a day, the app sends each person one message with the best few new items,
ranked by `priority`. It goes out at `digest.at` in their Slack time zone, or at a time they pick
on the Home tab. Items that `prefer` flags come first; the others wait until none of those are new.
A digest goes out only when something is new. The first one, sent when they connect, doubles as
the welcome. Urgent items don't wait for the digest: each goes out at once, on its own. A digest
counts as sent once Slack takes it; until then, the app tries again on its next look. When Slack
can't find the person's DM (`channel_not_found`, `is_archived`, `not_in_channel`), the app notes it
and tries again a day later.

**Buttons.** `apply` is the card's main button. It calls the operation as the person who clicks,
and the card turns into the `done` text. The app first reads the feed again: when it lists the
item otherwise than the card shows it, as after part of a fix was made by hand, nothing is called
and the card shows the item as it is now, saying so. Undo puts the card back as the feed then
lists the item; an Undo the API refuses with a 409 says why in its place. Items where `when` doesn't hold get an Open button
instead, which opens `card.link`. `actions` go under the card's More menu. The digest's first line
counts the cards applied, "1 of 3 done"; a card put aside from More leaves the count instead, and
once every card is dealt with, `finished` takes its place (when none was applied, only how many
more wait, since `finished` may speak of what was and nothing was done).

**The Home tab** shows what is waiting, the `home.stats` progress rows, and what the person
finished this week. With nothing listed, the welcome, the Home tab and its digest button say the
text at `feed.empty` in the list's response, when there is one, in place of "Nothing is waiting":
your API's word for why, as for something it hasn't looked at yet. Where the API refuses a part of it for someone's account with a 403, as when
their plan lacks it, the Home tab says that part isn't turned on, and connecting works all the
same.

With `tools.allowed` in `x-oryva-gateway`, each person gets only what their tools allow: someone
not offered the feed's operation gets no digest, urgent items or word of them, and the Home tab
leaves out the feed and each stat whose operation they aren't offered.

**DMs.** With `ask`, Claude answers each person's DMs with the hosted tools, acting as them.
Read-only tools run at once. Their MCP annotations say which: GETs are read-only unless
`x-oryva-agent` says otherwise. A tool that changes something waits. Below the answer, the app
posts a Confirm button that names the change and each argument, and the change runs, as that
person, only when they click it within 15 minutes and are still connected as the same account.
Where a read-only `get` tool takes an argument's id alone, as `notes_get` takes `note_id`, the
card shows the name it finds in place of the id, as `note: Note 1`, and an argument named `id`
as the name alone. When several do, as `notes_get_history` does too, the
one named `<resource>_get` alone is used. An item the digest lists, passed to a tool its cards'
buttons call, is named by its card's title, from the latest card that showed it once it has left
the list. A change whose card Slack would cut is not held:
Claude is told to ask for a smaller one. Nor is a fix of an item the feed lists where `apply.when`
doesn't hold, which its card offers Open for: Claude is told it can't be applied from Slack, with
the item's `card.link`. Text in your API's data reaches Claude in tool results
and could ask it for a change, so nothing changes without the click.

Some operations return a finished answer, such as one with its sources, which Claude would only
rewrite. Mark one `x-oryva-result: post` and the app posts its result to the person as it is,
below Claude's answer: the result's `blocks` as Block Kit, else its `text`, else the whole result,
escaped as the app escapes all your API's text. Claude is told it was shown and not to repeat it,
and gets the result's `summary` field, if it has one, in its place. `x-oryva-limit: {per_turn: N}`
on an operation caps how often Claude may call it while answering one question; a call past the
cap doesn't run, and Claude is told to answer with what it has.

```yaml
paths:
  /workspaces/{workspaceId}/answer:
    get:
      operationId: notes_answer
      x-oryva-result: post            # a read-only hosted tool
      x-oryva-limit: {per_turn: 1}
``` The tools of
[MCP sources](mcp-sources.md) follow the same rules, by the annotations their sources give them.

## Answers from a Managed Agents agent

Set `ORYVA_CHAT_AGENT_ID` and `ORYVA_CHAT_ENVIRONMENT_ID`, and a [Managed
Agents](https://platform.claude.com/docs/en/managed-agents/overview) agent answers DMs instead
of the Messages API. The agent has a sandbox, so it can run code and write files over what your
API returned. Your tools still run in the server, as the person, under the rules above: nothing
calls back from Anthropic, the person's credential never leaves the server, and a change still
waits for Confirm.

```sh
export ORYVA_CHAT_AGENT_ID=agent_011...        # made once, in the Console or with `ant`
export ORYVA_CHAT_ENVIRONMENT_ID=env_011...
export ORYVA_CHAT_SESSION_BUDGET_CENTS=200     # the default: $2 a conversation
```

The server never creates the agent or the environment. Each conversation is a session of the agent
with its instructions and tools replaced: the `ask` instructions and who is asking, the sandbox's
tools without `web_search` and `web_fetch`, and the hosted tools the person may use. So a new spec
needs no change to the agent, and the agent's own model and settings answer. Give the environment
limited networking and no allowed hosts, so your API's data stays in the sandbox.

- Each Slack thread is one conversation per person, and the DM outside threads is another. The
  session keeps the history, so the app no longer reads it from Slack.
- A question sent while another is answered goes to its session at once, and is answered after,
  instead of being turned away.
- `ORYVA_CHAT_SESSION_BUDGET_CENTS` caps what one session spends, at list prices. When it runs
  out, or the session ends, the answer says so, and the next question starts a new one.
- When the stream of a session drops, the app reads what it missed. A session left waiting on a
  tool result, as when its instance stopped mid-answer, is left for a new one on the next question.
- When the app forgets someone, as on removing it from a workspace, it deletes their sessions too.
- `ORYVA_CHAT_MODEL` and `ORYVA_CHAT_TOOL_ROUNDS` don't apply; the budget bounds an answer instead.

To post the files the agent writes, such as a report it built from your API, say which in the
spec. The manifest then also asks for `files:write`:

```yaml
x-oryva-chat:
  ask:
    files: {max_bytes: 10485760, types: [pdf, xlsx, csv, png]}
```

After each answer the app looks for files new in the session, and posts those of these types and
up to this size in the conversation. The answer names the rest instead. A workspace that added the
app before `files:write` is told in the answer to reinstall it.

## Connecting an account

Each person clicks Connect once, in the app's Home tab or a DM, and signs in with Slack. The app
connects their account only if they are the Slack user the link was for. So a Connect link that
someone forwards connects no one, and each link works once, within 15 minutes. The Home tab's
buttons get a fresh link each time the tab is shown. A Connect, Reconnect or Sign in again button
in a message carries no link, since the message stays: pressing it shows a link made then, for
whoever pressed it and seen only by them, so an old button never opens an expired link. Once
that link is opened, its message says so in its place.

With `connect` in `x-oryva-gateway`, they then sign in on your app's own page, and the app takes
no pasted credential. Slack sign-ins come back to the same `/connect/return` as other clients,
with the client name `Slack`. An `error` with an `error_description` shows that reason; one without,
a Cancel on the page, says only that nothing was connected, or, for someone already connected,
that nothing changed and which account they are still connected as. That page connects whoever is signed
in to it, so the Home tab's Switch account button says to sign in there as the other account
first. With `connect.current`, Reconnect, Switch account and Sign in again send the page the
account they are connected with, so it can offer that one first.

When the API refuses someone's credential with a 401, the app forgets it and says they are no
longer connected, with a Reconnect button: they may have disconnected it themselves. A button they
click meanwhile does nothing and says so under its message. Once they connect again, the app's
earlier asks to connect say they are connected, in place of their buttons. A 403 refuses only what was asked: the app keeps the credential and says why, in the
API's words, where they clicked or below its answer. When the 403's error code is about the
sign-in itself, such as `session_expired` for a sign-in too old for that action, a Sign in again
button comes with it, and signing in again replaces the credential. The digest, urgent items and
the Home tab skip what a 403 refuses, post nothing for it, and try again on their next look.

When the app is removed from a workspace, or its tokens there are revoked, the app forgets that
workspace's token and everyone connected in it (for revoked user tokens, those people), with what
was posted to them, what they applied, their settings and question counts, and stops looking for
their items. With `sign_in.revoke`, your API is then asked to revoke each of their credentials,
as it is whenever the app forgets or replaces one; see
[Your connect page](hosted-mode.md#your-connect-page).

## Connecting by Slack email

Your API can let people in a workspace it trusts connect without signing in, by the email Slack
has for them. Name the operation that decides in the spec, and share a secret with the API:

```yaml
x-oryva-chat:
  slack_email:
    operation: connectSlackEmail      # takes `assertion`, needs no credential
    argument: assertion
    credential: key                   # where the credential is in its answer
    audience: notebook-connect-slack
    exchange_argument: slack          # optional: the connect exchange gets one too
```

```sh
export ORYVA_CHAT_SLACK_CONNECT_SECRET=...   # at least 32 characters, the same as the API's
```

When someone who isn't connected DMs the app, it reads their Slack profile and sends the operation
a JWT signed with the secret (HS256), which lasts a minute and has a `jti` to spend once:

| Claim | |
|---|---|
| `team` | The workspace the app is in. |
| `user_team` | The person's own workspace, another one for someone in a Slack Connect channel. |
| `user` | Their Slack user id. |
| `email` | Their email in Slack. |
| `email_confirmed` | Whether Slack confirmed it. |
| `guest` | Whether they are a guest. |

When the operation returns a credential, the app checks it with `identity.operation`, connects the
person as a sign-in would, and answers their question. A 403 with the code `sign_in_required` gets
the Connect button. Any other 403 gets the API's own message, such as an invite to accept first.

With `exchange_argument` and `connect`, someone who connects from Slack also sends the exchange an
assertion of themselves, so the API can learn which workspace their organization is in. The
manifest asks for `users:read` and `users:read.email` with `slack_email`.

## Set it up

On Cloud Run, `deploy/setup-gcp.sh` creates the Slack app from its manifest and stores its
credentials; see [Deploying](deploy.md). By hand:

1. Create an app from `slack-manifest.json` at <https://api.slack.com/apps>, with the server's URL
   in place of `https://<gateway>`, and install it to your workspace.
2. Install the server with the `slack` extra. Run it with the app's credentials and the
   hosted-mode settings.

```sh
pip install out/notebook/python 'out/notebook/mcp[slack]'
export SLACK_SIGNING_SECRET=...     # Basic Information: checks that requests come from Slack
export SLACK_CLIENT_ID=...          # Basic Information: for Sign in with Slack
export SLACK_CLIENT_SECRET=...
export SLACK_BOT_TOKEN=xoxb-...     # OAuth & Permissions
export ANTHROPIC_API_KEY=...        # for ask
notebook-mcp serve --host 0.0.0.0 --port 8000
```

Slack sends events to `/slack/events` on the server and clicks to `/slack/interactions`.

The manifest asks for these scopes:

- `chat:write` and `im:write`, always.
- `im:history`, with `ask`.
- `users:read`, with `feed`, to read each person's time zone.
- `files:write`, with `ask.files`, to post the files an agent writes.
- `users:read` and `users:read.email`, with `slack_email`, to read the email of someone not
  connected yet.
- The user scope `openid`, for Sign in with Slack.

To run the app on your own machine without a public URL, turn on Socket Mode in the app's
settings. Then set `SLACK_APP_TOKEN`, an app-level token with `connections:write`, instead of
`SLACK_SIGNING_SECRET`.

## Let any workspace add it

Under Manage Distribution in the Slack app's settings, activate public distribution. You can then
leave out `SLACK_BOT_TOKEN`. `/slack/install` on the server becomes the link behind an "Add to
Slack" button. The person approves on Slack's page and lands in the app's DM, with an invitation
to connect. The database keeps each workspace's bot token, sealed.

With `connect`, link to `/slack/install?grant=...` with a grant from your connect flow. The page
says whose account the grant connects. Whoever then adds the app from that browser arrives already
connected. A grant works once.

## The database

`ORYVA_CHAT_DB` records who connected, with their credentials sealed by the gateway secret, and
which items each person was sent.

- A SQLite file, `./oryva-chat.db` by default, serves one instance.
- A Postgres URL (`postgresql://...`) serves any number of instances. Install the `postgres` extra
  too: `'out/notebook/mcp[slack,postgres]'`.

Every instance runs the feed. The database makes sure each digest, urgent item, repeated Slack
event and click is handled once. The digests are sent from inside the server, so with a feed, keep
one instance running at all times.

`ORYVA_CHAT_MODEL` picks the Claude model for `ask`. The default is `claude-opus-5-5`.

Each question costs Claude tokens, so the app limits them. It answers one question at a time per
person and asks them to wait if they send another meanwhile.
`ORYVA_CHAT_DAILY_QUESTIONS` sets how many questions one person may ask a day, in UTC; the
default is 50. `ORYVA_CHAT_TOOL_ROUNDS` sets how many rounds of tool calls Claude may take for one
answer; the default is 10. A question that needs many reads, such as a report across a quarter's
items, may need more. Claude reads at most 20,000 characters of each tool result and of the conversation
before a question, and the instructions and tool definitions are cached between requests.
