# Changelog

## 0.10.0

- `x-oryva-chat.notices` lets the Slack app tell each person things that an operation of your API
  lists for them, each once, in a message of its own with one to three buttons. It reads the list
  once a day, at the time and on the days of the digest, also for people who have the digest off. A
  button calls its operation as the person, and what it did takes the place of the buttons. What it
  starts is followed as after Confirm, with `follow`. Without the key, nothing changes.
- `x-oryva-chat.ask.uploads` lets the Slack app take the files people send it. Whoever answers is
  told each file's name, type and size, and gives a file to a tool whose argument takes one. On
  Confirm the app moves the file from Slack to a link that an operation of your API gives, and makes
  the change with your API's reference to it. The manifest then asks for `files:read`, so workspaces
  that have the app must reinstall it. Without the key, nothing changes.
- `x-oryva-chat.ask.changes.<operationId>.follow` lets the Slack app follow a change that goes on
  after your API answered. It names the operation that says how the work is going. The card then says
  what it is doing, and the result, a text, a link or a file, is posted in the same conversation,
  also after a restart. A file is fetched only from the hosts at `ask.files.hosts`, and is linked
  otherwise. The app then keeps one more table in its database. Without the keys, nothing changes.
- With `feed.digest.opt_in` or `home.tab: false`, a Disconnect button on settings from an earlier
  connection no longer ends the current one, also when both are for the same account. The app says
  that the button is out of date and shows the settings as they are now. A button posted before this
  version says so on its first click, and works on the second. Someone who disconnects while the app
  gets their welcome ready is no longer welcomed.

## 0.8.0

- `x-oryva-chat.feed.digest.opt_in: true` makes the Slack app quiet until asked. Connecting posts
  one message, with the suggested questions and how many items wait, and no cards. The digest, which
  the app then calls the daily summary, goes only to people who turned it on, which nobody connected
  before has. With `ask`, whoever answers DMs also gets two tools of the app's own:
  `slack_show_waiting` shows what waits as cards below the answer, and `slack_settings` shows the
  person's settings with buttons to change them. Without the key, the digest and the welcome are
  unchanged.
- `x-oryva-chat.home.tab: false` makes the Slack app its messages alone: the manifest turns the Home
  tab off and the app never publishes one. People reach their settings by asking, through
  `slack_settings`, so it needs `ask`, and `home.stats` can't be set with it. Someone who opens the
  app's messages before connecting gets the Connect button there. Without the key, the Home tab is
  unchanged.
- The settings that `slack_settings` shows also say who the person is connected as, with Switch
  account and Disconnect. Disconnect forgets them as removing the app does, and has the API revoke
  their credential with `sign_in.revoke`. They stay disconnected until they press Connect, also
  where the app connects people by their Slack email.
- With `x-oryva-chat.slack_email`, pressing Connect in one of the Slack app's messages connects the
  person by their Slack email when the API agrees, as writing to the app did already; they used to
  get a sign-in link. A refusal with a reason shows the reason. Reconnect, Switch account and Sign in
  again still ask for a new sign-in, and so does a Connect button posted before this version.
- The page someone ends on after connecting a Slack account, or cancelling, has an Open Slack link
  to their chat with the app.
- With a Managed Agents agent, a conversation gets a new session once the app's instructions or
  tools changed since its session was made; it used to keep the old ones. The replaced session is
  deleted. After updating to this version, every conversation starts a new session once.
- An agent session that is still running when the Slack app forgets its person, or replaces it, is
  interrupted and then deleted, and nothing of its answer is posted to someone forgotten. The API
  refuses to delete a running session, and on forgetting someone the app used to try only once.
- When the Slack app answers a click on one of its messages inside a thread, as with "This button is
  out of date.", the answer goes to that thread. It used to go under the message itself.
- In the Slack app, Confirm says "Already done" for a change the API refuses with a 409 only when
  the error's code says `already`, as before; its message's words no longer count. A 409 whose
  message alone says "already", of something else, shows the API's message, as other refusals do.
- Wherever the Slack app shows a refusal, an error that is only a code, as in
  `{"error": "stale", "message": "..."}`, shows the body's `message` in place of the code, else
  the text for its status, such as "<name> refused it (409)."
- A card's fix that the API refuses with a 409 shows the API's message on the card, in place of
  "The page changed since this was found". A 409 whose code or message says `already` still shows
  the card as done.
- A question asked in the thread of one of the Slack app's messages with cards goes to Claude, the
  agent or your service with the items on those cards, as the feed listed them, so the answer
  knows what the question is about. Only cards posted for the person's current connection go with
  it; someone connected before this version gets them once they connect again.
- `x-oryva-chat.ask.changes` puts the Slack app's Confirm cards in your own words, by operationId:
  `confirm`, `done` and `hidden`, with places for the arguments, for fields of what an id stands
  for, and in `done` for what the call returned. An argument no line names is still listed. A tool
  without an entry keeps its card.
- `x-oryva-chat.ask.welcome` is the line over the suggested questions, and `ask.audiences` has a
  welcome and prompts for some kinds of people, by a field of the identity response. People
  connected before get the general ones until they connect again.
- `{path|one|many}` in a text of `x-oryva-chat` that takes places is the word that fits the number
  there, as in `{result.sent|person|people}`.
- When the API refuses a click on one of the Slack app's cards, the card shows why and keeps its
  buttons. The reason used to go to the card's thread, where only a refusal about the sign-in, with
  its Sign in again button, and one for a card that is out of date still go.
- Whoever answers a person's DMs learns with their next question, in the DM or under the card, what
  they clicked on a Confirm card, and what the card then said. An agent is also told that the
  welcome said how many items wait. The text of a Confirm card's message, which notifications show,
  now names the change too.
- `x-oryva-chat.ask.choices: true` lets whoever answers a person's DMs offer a question's options
  below the answer, as buttons or a menu, with the app's own tool `slack_offer_choices`. A click goes
  back as the person's next message, with a value they don't see, such as an id. Clicks don't
  count as questions until there are as many in a day as `ORYVA_CHAT_DAILY_QUESTIONS`. Without the
  key, nothing changes.
- A question asked while an agent answers another waits for its turn when the agent's API can't take
  it at once, whatever the error. For any but a 400 or a 404 it used to be dropped without a word.
- A Confirm card asked for with a suggested question's button counts as part of the conversation.
- A confirmed change whose answer isn't what the spec says, such as one without a required field,
  says it is done. The card used to say "That did not work", though the API had made the change.
- An OAuth2 token endpoint that answers with something other than JSON raises the Python SDK's own
  error, which says that no access_token came back. It used to raise a `JSONDecodeError`.

## 0.7.0

- `x-oryva-chat.ask.service: true` hands each Slack question to your own service at
  `ORYVA_CHAT_SERVICE_URL`, on any model or agent framework, in place of a model in the app. The
  app sends one POST per question with the conversation, the `ask` instructions, who asks and
  where, and a token for that question alone, with which the service calls the hosted tools on
  `/mcp` as the person. Every tool call goes through the same rules as the built-in model's: reads
  run, a change waits for the person's Confirm, and `x-oryva-result`, `x-oryva-limit`, the cut at
  20,000 characters and the Sign in again button apply. The token stops working when the service
  answers, after `ORYVA_CHAT_SERVICE_TIMEOUT` (default 300 seconds), or when the person
  disconnects or switches accounts. `ORYVA_CHAT_SERVICE_TOKEN` is sent as a bearer token, and
  `ORYVA_CHAT_TOOL_CALLS` caps the calls of one answer (default 50). With `ask.files`, the service
  may send up to three files to post. Such an app has no model SDK and reads no model settings;
  without the key, the generated code is unchanged.
- With `ORYVA_GATEWAY_ACCEPT_API_KEYS=1`, the hosted server never sends one of its own tokens to
  the API as a key, whether an expired access token, a refresh token or a token sealed for another
  URL. A bearer token with a non-ASCII character gets a 401 in place of a 500. The server keeps at
  most 10,000 of the API's answers about keys, dropping the oldest.
- `ORYVA_CHAT_TOOL_ROUNDS` of 0 or less counts as 1, so Claude is still asked once. The Slack app
  used to answer every question with "I can't answer right now".
- With `x-oryva-chat.ask.files` and no `ORYVA_CHAT_AGENT_ID`, the Slack app warns at start that no
  file is posted: only a Managed Agents agent's files are. The docs say so too.
- Docs: the API decides who connects by Slack email (`sign_in_required` shows Connect), a grant on
  `/slack/install` carries no assertion, and a connect page may hand the person on to another of
  the API's pages.

## 0.6.0

- The Slack app can answer DMs with a Managed Agents agent: set `ORYVA_CHAT_AGENT_ID` and
  `ORYVA_CHAT_ENVIRONMENT_ID`. Each Slack thread is a session of the agent per person, made with
  the `ask` instructions and the hosted tools the person may use in place of the agent's own, and
  the sandbox's tools without the web. The tools still run in the server as the person, and a
  change still waits for Confirm. `ORYVA_CHAT_SESSION_BUDGET_CENTS` caps each session (default
  200, $2); when it runs out or the session ends, the answer says so and the next question starts
  a new one. A question sent during an answer goes to the session and is answered after it,
  instead of being turned away. Removing the app or revoking tokens deletes those people's
  sessions. Without `ORYVA_CHAT_AGENT_ID`, nothing changes. The `slack` extra now needs
  `anthropic>=2.14`.
- `x-oryva-chat.ask.files: {max_bytes, types}` posts the files a Managed Agents agent writes in
  the conversation, after its answer. Files too large or of other types are named in the answer
  instead. The manifest asks for `files:write` with it; a workspace that added the app before is
  told to reinstall it.
- `x-oryva-chat.slack_email` connects someone who DMs the Slack app by their Slack email, when the
  API agrees: the app sends the named operation a one-minute HS256 JWT, signed with
  `ORYVA_CHAT_SLACK_CONNECT_SECRET`, of their workspace, own workspace, user id, email, whether
  Slack confirmed it and whether they are a guest. A credential connects them as a sign-in would; a
  403 `sign_in_required` shows Connect; any other 403 shows the API's message. With
  `exchange_argument`, connecting from Slack also sends the grant exchange an assertion. The
  manifest asks for `users:read` and `users:read.email` with it.
- Hosted mode takes `ORYVA_GATEWAY_ACCEPT_API_KEYS=1`: `/mcp` then also accepts the API's own
  credential as the bearer token, for an agent that can't sign in. The server checks it with
  `identity.operation`, binds as at sign-in, and keeps the answer for a minute. Off by default, and
  only for an API with one credential.

## 0.5.0

- A change Claude asks for in Slack that applies a feed item whose `apply.when` doesn't hold, one
  its card offers Open for, gets no Confirm button, which would only be refused: Claude is told it
  can't be applied from Slack, with the item's link.
- The sign-in link a Connect, Reconnect or Sign in again button shows, seen only by whoever
  pressed it, says it was opened in place of the link once it is: the link works once, and
  pressed again later it only opened "This link has expired" while they were connected.
- An Undo the API refuses with a 409, as for a change edited since, says why on its card in place
  of the Undo button, which would only be refused again. Other failures still answer in the
  card's thread and keep Undo, for another try.
- A card the API says was applied already (a 409 that says `already`) names its item and gives
  the API's message, in place of a bare "Already done." that said neither what nor why.
- A feed takes `empty`, a path to text in the list's response saying why nothing may be listed
  yet. With nothing listed, the Slack app's welcome, Home tab and digest button say it in place
  of "Nothing is waiting", which read as if nothing needed the person where the API had not looked
  yet.
- A Python SDK error takes the API's own `hint`, when its error body gives one, in place of the
  SDK's hint for the status. A 403's "The credentials are valid but not allowed to do this" read
  as if only that call were refused, where the API said the whole connection was.
- A Confirm card shows an id whose name it finds as that name alone, `note: Note 1` for
  `note_id`, and only the name for an argument named `id`, in place of `note_id: "Note 1"
  ("note_1")`: the person knows it by its name, not by the argument or the id.
- A Connect, Reconnect or Sign in again button the Slack app posts in a message carries no link,
  which would expire while the message stays. Pressing it shows a sign-in link made then, for
  whoever pressed it and seen only by them, that works once within 15 minutes. The Home tab's
  buttons still carry a link, made fresh each time the tab is shown.
- A card's main button, when the feed now lists its item otherwise than the card shows it, as
  after part of a fix was made by hand, does nothing and puts the card as it is now in its place,
  saying so; a click on that applies it. Undo puts the card back as the feed lists the item then,
  not as it was first posted.
- `x-oryva-gateway.sign_in.connect.current` names a `bind` parameter. The Slack app's Reconnect,
  Switch account and Sign in again buttons send the connect page its value for the account the
  person is connected with, as `current`, so the page can offer that account first.
- A feed's `apply.undo` takes `when`, which may start with `result`: Undo shows only where what
  the fix returned holds that flag, and never on a card shown as already done.
- A card put aside from its More menu, such as a snooze, leaves the digest's count instead of
  counting as done, and `finished` shows only once a card was applied; otherwise the header says
  only how many more wait ("3 more are waiting when you have time."), never "All done".
- A Confirm card names an item of the digest by its card's title, where a tool its buttons call
  takes the item's id, also once the item has left the feed's list (from the latest card that
  showed it), and a failed Confirm reads "That did not work:" and the API's words. A Confirm
  the API refuses with a 409 that says the change was made already reads "Already done: <change>."
- Being disconnected reads as a fact ("You're no longer connected to <name> here."), and the
  Connect buttons the app posted before are replaced by "Connected to <name> as <account>." once
  the person connects.
- Cancel on the connect page shows a plain page that the service was not connected, not an error,
  or, for someone already connected (Switch account), that nothing changed and which account they
  are still connected as; a refusal with a reason still shows the reason. With a connect page, the Home tab says what
  Switch account connects.
- When the API refuses a hosted-mode user's credential, the tool error gives the API's own message
  and says to reconnect. It no longer carries the SDK's hint about passing a key in code, which
  sent the model after the wrong cause, and it says the service refused "this connection" rather
  than naming the sign-in label (such as "API key"), which someone who connected from a sign-in
  page never saw.
- The connect page's `error_description` reaches the client in its own words, so a refusal for a
  reason, such as an app the person's company doesn't allow, no longer reads like the person's own
  Cancel. Without one, the client still gets "Access to <name> was not allowed."
- `x-oryva-gateway.name` names the service on the sign-in pages and in the server's and the Slack
  app's messages, such as "Sign in to Notebook", in place of the API's title, which is often a
  developer's name for it ("Notebook Partner API"). Without it the title is used, as before, and
  the messages no longer put "the" before it.
- Hosted mode with `connect` takes `ORYVA_GATEWAY_REDIRECT_HOSTS=*`: an MCP client may register
  a redirect URI on any host, such as an AI agent a company runs itself, and the connect page
  decides by `redirect_host` which clients may connect. Scheme rules still hold (https, http only
  on this computer), Claude's and ChatGPT's hosts still take only their callbacks, and hosts under
  theirs stay refused. Without `connect`, or with `ORYVA_GATEWAY_CONNECT_URL` empty, the server
  refuses to start with `*`. The default list is unchanged.
- The grant exchange is also sent `redirect_host`, in its body, so the API can check it against
  the one its connect page saw: the browser carries the connect page's copy and can drop it. The
  Slack app's exchanges have none. A 403 from the exchange with a message in words reaches the
  person as that message, in place of "This sign-in expired or was already used."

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
