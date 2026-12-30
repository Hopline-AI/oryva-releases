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
    home:                             # optional: progress rows on the Home tab, or `tab: false` for none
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
on the Home tab or in [their settings](#only-the-chat). Items that `prefer` flags come first; the
others wait until none of those are new.
A digest goes out only when something is new. The first one, sent when they connect, doubles as
the welcome. Urgent items don't wait for the digest: each goes out at once, on its own. A digest
counts as sent once Slack takes it; until then, the app tries again on its next look. When Slack
can't find the person's DM (`channel_not_found`, `is_archived`, `not_in_channel`), the app notes it
and tries again a day later. For an app that sends no digest unless asked, see
[Quiet until asked](#quiet-until-asked).

**Buttons.** `apply` is the card's main button. It calls the operation as the person who clicks,
and the card turns into the `done` text. The app first reads the feed again: when it lists the
item otherwise than the card shows it, as after part of a fix was made by hand, nothing is called
and the card shows the item as it is now, saying so. Undo puts the card back as the feed then
lists the item; an Undo the API refuses with a 409 says why in its place. Any other click
that the API refuses shows why on the card too, and its buttons stay. Items where `when` doesn't hold get an Open button
instead, which opens `card.link`. `actions` go under the card's More menu. The digest's first line
counts the cards applied, "1 of 3 done"; a card put aside from More leaves the count instead, and
once every card is dealt with, `finished` takes its place (when none was applied, only how many
more wait, since `finished` may speak of what was and nothing was done).

**The Home tab** shows what is waiting, the `home.stats` progress rows, and what the person
finished this week. With nothing listed, the welcome, the Home tab and its digest button say the
text at `feed.empty` in the list's response, when there is one, in place of "Nothing is waiting":
your API's word for why, as for something it hasn't looked at yet. Where the API refuses a part of it for someone's account with a 403, as when
their plan lacks it, the Home tab says that part isn't turned on, and connecting works all the
same. An app can also go [without the tab](#only-the-chat).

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
the item's `card.link`. A question asked in the thread of one of the app's messages with cards
goes with the items on those cards, as the feed listed them, when they were posted for the
person's current connection. Text in your API's data reaches Claude in tool results and in the items
sent with a thread's question, and could ask it for a change, so nothing changes without the click.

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

What the person does with a Confirm card reaches Claude with their next question in that
conversation, or in the thread under the card: which button they pressed, under which change, and
what the card then said. It starts no answer of its own. Clicks on the digest's cards are not
passed on.

## Questions with choices

With `ask.choices: true`, whoever answers DMs, be it Claude, an agent or your service, can offer
the person answers to click when it needs them to choose, such as which of several notes they mean.
It calls `slack_offer_choices`, a tool the app answers itself, with a `question` and 2 to 100
`options`, each a `label` and, if needed, a `value`:

```yaml
x-oryva-chat:
  ask:
    choices: true
```

- The question comes below the answer. Up to five options of at most 30 characters are buttons, and
  others are a menu.
- A click goes to whoever answers as the person's next message, in the DM or thread the question was
  asked in, with the question, the label and the `value`, such as an id. The person never sees the
  `value`. They can write an answer instead.
- One question is open per person. A click, their next question, or a later question with choices
  closes it, and a click on an older one says it was already answered.
- A click changes nothing by itself: a change it leads to waits for Confirm, as any other.
- The first `ORYVA_CHAT_DAILY_QUESTIONS` clicks of a day don't count as questions. Later ones do.
- When a question isn't right, such as one with two equal labels, it isn't shown, and whoever answers
  is told why. An answer has one question with choices: a second isn't shown either.

A hosted tool can't be named `slack_offer_choices`, nor can a source be named `slack`, and other MCP
clients of the server don't get the tool.

## Your own words

Without more in the spec, a Confirm card names the operation and lists the arguments, which suits
developers. `ask.changes` puts it in your words, by operationId:

```yaml
x-oryva-chat:
  ask:
    changes:
      comments_create:
        confirm:
          - "Comment on {noteId}, by {noteId.author.name}: {text}"
          - {when: pin, text: It is pinned to the top., else: It goes below the others.}
        done: "Your comment is on {noteId}."
        hidden: [ref]
      folders_remind:
        done: "Reminder sent to {result.sent} {result.sent|person|people}."
```

- `{noteId}` shows the note's name, as the card does without `changes`, and `{noteId.author.name}`
  a field of the note. `{text}` shows what was sent, in quotes.
- `{when, text, else}` picks a line by an argument that is true or false. One that wasn't sent
  counts as not true, so write `else` for what your API does by default.
- A line that names an argument that wasn't sent is left out. An argument that no line on the
  card names, and that isn't `hidden`, is added below as `name: value`. When a place can't be
  filled, such as the name of a note that can't be read, the card lists the arguments as it does
  without `changes`. Either way the person sees everything they confirm, but for what is `hidden`:
  hide only what means nothing to them.
- `{result.sent|person|people}` is the word that fits the number. It works in every text of
  `x-oryva-chat` that takes places.
- `done` is what the card says once the change is made. Without it, or when what came back can't
  fill it, the card says "Done." and its first line, so write that as a statement, not a question.
  Each value there is one line: at most 300 characters of a field of `result`, so a sentence of
  your API's fits, and 100 of anything else. A web address stays whole.

`ask.welcome` is the line over the suggested questions, and `ask.audiences` has one, and questions,
for some kinds of people, by a field of what the `identity` operation returns:

```yaml
x-oryva-chat:
  ask:
    welcome: Ask me anything about your notes.
    prompts: [Which notes need me?]
    audiences:
      field: member.role
      values:
        editor:
          welcome: Ask me about the notes you look after.
          prompts: [Which notes need a review?, What changed this week?]
```

The app reads the field when someone connects and keeps it with who they are. Someone with a value
that isn't listed, or who connected before the spec had `audiences`, gets `welcome` and `prompts`.

## Quiet until asked

With `opt_in`, the digest goes only to people who turned it on. In the app it is called the daily
summary, and it is off until they do:

```yaml
x-oryva-chat:
  feed:
    digest: {at: "08:30", opt_in: true}
```

- Connecting posts one message without cards: who they are connected as, the `ask.prompts`, how
  many items wait, with a Show me button, and a button that turns the daily summary on. When
  nothing waits, it has the text at `feed.empty`, if there is one. Someone who can't have the feed
  gets no word of it.
- Show me posts the first few items as cards, those not shown yet first, of any priority and
  whether or not `prefer` flags them.
- With `ask`, whoever answers DMs, be it Claude, an agent or your service, is also given two tools
  that the app answers itself: `slack_show_waiting` shows what waits, and `slack_settings` shows the
  person's settings, with the buttons that turn the daily summary on or off, pick its time, switch
  account and [disconnect](#connecting-an-account). What they show comes below the answer, in the
  thread the question was asked in. Neither changes anything, each runs once for a question, and other MCP clients of the server don't get them. A
  hosted tool can't have either name, nor can a source be named `slack`.
- The daily summary first comes the next day when its time had passed as they turned it on.
- Urgent items still go out at once, to everyone. For an app that posts nothing unasked, leave
  `priority.urgent` out. On its own, it then asks your API about someone's items only when their
  daily summary is due.

Everyone connected before `opt_in` was set has the daily summary off as well.

## Only the chat

With `home.tab: false`, the app is its messages alone: the manifest turns the Home tab off, and
the app never publishes one. It needs `ask`, since people then reach their settings by asking, and
leaves no place for `home.stats`:

```yaml
x-oryva-chat:
  home: {tab: false}
  ask:
    instructions: You help members with their workspace's notes. Answer briefly and link to notes.
```

- Asked for their settings, or to switch account or disconnect, whoever answers DMs shows them with
  `slack_settings`, as with `opt_in` above: when the digest comes, with a menu to change it, and the
  account they are connected as, with Switch account and Disconnect.
- Someone who opens the app's messages before connecting gets the Connect button there, once while
  it waits. A connected person's time zone is read again each time they open them.

An app that is in workspaces already keeps its Home tab, as it last was, until its settings in
Slack turn it off: update the app from the new `slack-manifest.json`, or turn off Home Tab under
App Home.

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
- A session keeps the instructions and tools it was made with. When a new version of the app has
  others, the next question in a conversation starts a new session, without the earlier messages.
  A session that a new one replaces is deleted.
- A session sees only what it is sent. So a click on a Confirm card, and the welcome's line on how
  many items wait, go in front of the person's next question in that conversation, once, marked as
  a record of the app's and not the person's words. A reply under a Confirm card in the DM starts a
  conversation of its own, which is told of the click on that card too. `ORYVA_CHAT_DB` keeps them
  sealed until then, for 30 days at most.
- When the app forgets someone, as on removing it from a workspace, it deletes their sessions too.
- A session that is running can't be deleted, so the app interrupts it and tries again, for up to
  five minutes. The log names each session it couldn't delete. One that was still running when the
  server stopped isn't tried again: delete it yourself, by its id in the log.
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

Files are posted only when `ORYVA_CHAT_AGENT_ID` is set. Without it, Claude answers through the
Messages API and posts no file, though the manifest still asks for `files:write`, and the app says
so in its log when it starts. With [`ask.service`](#answers-from-your-own-service), the files are
the ones your service sends.

## Answers from your own service

To answer DMs with an agent you run yourself, on any model or framework, set `service` in the
spec. The app then hands each question to your service instead of answering it, and the service
calls the hosted tools on `/mcp` as the person who asked, under the rules above: reads run, and a
change still waits for their click on Confirm.

```yaml
x-oryva-chat:
  ask:
    instructions: You help members with their workspace's notes.
    service: true
```

```sh
export ORYVA_CHAT_SERVICE_URL=https://answers.example.com/slack   # required
export ORYVA_CHAT_SERVICE_TOKEN=...      # optional: sent as a bearer token
export ORYVA_CHAT_SERVICE_TIMEOUT=300    # the default: seconds one answer may take
export ORYVA_CHAT_TOOL_CALLS=50          # the default: tool calls one answer may make
```

The address must be `https://`, or `http://` on the same computer (`localhost`, `127.0.0.1` or
`::1`); otherwise the server doesn't start. The log names neither the address nor a token: such an
app leaves out the line its HTTP client would write for each request, those to your API too.

An app generated with `service` has no model of its own: it reads neither the model's key,
`ORYVA_CHAT_MODEL` and `ORYVA_CHAT_TOOL_ROUNDS`, nor `ORYVA_CHAT_AGENT_ID` and the other settings
of the section above, and its dependencies leave out the model's SDK. An app generated without it
ignores the `ORYVA_CHAT_SERVICE_*` settings.

For each question the app sends one POST, and follows no redirect:

```json
{
  "messages": [{"role": "user", "content": "Which note is new?"},
               {"role": "assistant", "content": "Note 6 is the newest."},
               {"role": "user", "content": "What does note 1 say?"}],
  "instructions": "You help members with their workspace's notes. ...",
  "asker": {"id": "U0123", "display": "ada@notebook.example, Research"},
  "conversation": {"platform": "slack", "workspace": "T0123", "channel": "D0123", "thread": null},
  "files": {"max": 3, "max_bytes": 10485760, "types": ["pdf", "xlsx", "csv", "png"]},
  "mcp": {"url": "https://notebook-mcp.example.com/mcp", "token": "...", "expires_in": 300}
}
```

- `messages` is the conversation so far, as the app reads it from Slack, and `instructions` the
  `ask` instructions with the rules the app gives for its tools.
- `mcp.token` is for this question alone. With it as the bearer token, any MCP client lists the
  tools the person may use on `mcp.url` and calls them as that person. It carries no credential:
  the server looks the person up on each call. It stops working when the service answers, when
  `ORYVA_CHAT_SERVICE_TIMEOUT` passes, and when the person disconnects or connects another account
  meanwhile. Another server, or one without the Slack app, refuses it.
- `files` is null without `ask.files`.

The service answers 200 with `{"text": "..."}`, and with `ask.files` may add
`"files": [{"filename": "report.pdf", "data": "<base64>"}]`. The app posts the text in place of
"Looking into it...", then a Confirm button for each change the service called for, the results
marked `x-oryva-result: post`, and the first three files of the types and up to the size that
`ask.files` allows. The answer names the other files. Any other answer, one that is not JSON, has
no text or is larger than the files and 64 KB of text, or no answer within
`ORYVA_CHAT_SERVICE_TIMEOUT`, gets "I can't answer right now. Try again in a few minutes." with no
Confirm buttons.

Each tool call the service makes is treated as one of the built-in model's: a change is not done
and waits for Confirm, the same change asked for twice gets one button, a result marked to post is
shown to the person and the service gets its `summary`, `x-oryva-limit` caps calls per question,
and a result is cut at 20,000 characters. `ORYVA_CHAT_TOOL_CALLS` caps the calls of one answer,
not counting `search` and `describe`. The person asks one question at a time, and
`ORYVA_CHAT_DAILY_QUESTIONS` a day.

Not covered:

- Reads can't be policed: while it answers, the service can read anything the person may read,
  and it holds a token for each question under way. Run it where you would run the server.
- A source the person hasn't connected answers with its connect link, which then reaches the
  service, as it would reach the built-in model.
- Listing tools isn't counted against `ORYVA_CHAT_TOOL_CALLS`.

## Connecting an account

Each person clicks Connect once, in the app's Home tab or a DM, and signs in with Slack. The app
connects their account only if they are the Slack user the link was for. So a Connect link that
someone forwards connects no one, and each link works once, within 15 minutes. The Home tab's
buttons get a fresh link each time the tab is shown. A Connect, Reconnect or Sign in again button
in a message carries no link, since the message stays: pressing it shows a link made then, for
whoever pressed it and seen only by them, so an old button never opens an expired link. Once
that link is opened, its message says so in its place. The page they end on, connected or not,
links back to their chat with the app.

With `connect` in `x-oryva-gateway`, they then sign in on your app's own page, and the app takes
no pasted credential. Slack sign-ins come back to the same `/connect/return` as other clients,
with the client name `Slack`. An `error` with an `error_description` shows that reason; one without,
a Cancel on the page, says only that nothing was connected, or, for someone already connected,
that nothing changed and which account they are still connected as. That page connects whoever is signed
in to it, so the Switch account button says to sign in there as the other account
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

Disconnect, in the settings that `slack_settings` shows, asks nothing further: the app forgets that
person, as below, and the message says they are disconnected, with a Connect button. An answer still
being written for them is not posted. They stay disconnected until they press Connect.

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

When someone who isn't connected DMs the app, or presses Connect in a message, it reads their Slack
profile and sends the operation a JWT signed with the secret (HS256), which lasts a minute and has a
`jti` to spend once:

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
the Connect button, or, when they pressed it, their sign-in link. Any other 403 gets the API's own
message, such as an invite to accept first. Reconnect, Switch account and Sign in again always ask
for a new sign-in.

Someone who pressed Disconnect is not connected by their next DM: it gets the Connect button, which
then connects them by their email again.

Your API decides who may connect this way. Answer `sign_in_required` for anyone who must choose or
prove an account, such as someone with two kinds of account under one email. Someone connected by
email can change account with Switch account, on the Home tab or in their settings.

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
- `files:write`, with `ask.files`, to post the files a Managed Agents agent writes (only with
  `ORYVA_CHAT_AGENT_ID`) or, with `ask.service`, the ones your service sends.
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

The grant is traded before Slack says which workspace the app was added to, so that exchange
carries no assertion. When your API needs the one `slack_email.exchange_argument` sends, link to
`/slack/install` without a grant. The person who adds the app then connects from Slack, and that
exchange carries it.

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
default is 50. With [`ask.choices`](#questions-with-choices), they can answer as many with a click
on top. `ORYVA_CHAT_TOOL_ROUNDS` sets how many rounds of tool calls Claude may take for one
answer; the default is 10. A question that needs many reads, such as a report across a quarter's
items, may need more. Claude reads at most 20,000 characters of each tool result and of the conversation
before a question, and the instructions and tool definitions are cached between requests.
