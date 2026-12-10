---
name: usero
description:
  Work with Usero, the user feedback tool, from inside the agent. Use whenever the user mentions Usero, asks what users are saying
  or complaining about, wants to see feedback, feedback clusters or form responses, wants to file feedback, wants a GitHub,
  Linear, Jira or GitLab issue, a Shortcut story or a Trello card created from a feedback item, wants to build or edit a survey or
  feedback form and get its public link, asks whether Intercom, Notion or app reviews are syncing, wants feedback imported from a
  Notion database, wants feedback marked resolved or reopened, wants Usero events sent to n8n, Make, Zapier, PostHog, Mixpanel,
  Amplitude or a webhook URL, or wants Usero to open or check an AI pull request for a feedback item (Usero writes the PR server-side), or wants to start
  or schedule an AI user test. Also for Shopify app developers: tracking Shopify App Store reviews (their own and competitors'),
  shareable review reports, uninstall reports and the merchants likely to leave, and setting up the app/uninstalled webhook line.
  The usero MCP server tools cover all of that, including GitHub issue import and form analytics.
---

# Usero

Usero is the direct line from user to engineer.

Everything goes through the `usero` MCP server's tools (`list_clients`, `search_feedback`, `get_feedback`, `create_issue`,
`intercom_status` and so on). They return structured JSON, are scoped to the user's projects, and need no shell. Forms take typed
fields through `create_form`, `get_form`, `update_form` and `delete_form` and return the public link, so never read Usero's source
to find a field shape; the tool schema is the documentation.

**Not connected yet?** Look at your tool list for `list_clients` or `search_feedback`. If they are missing, the server needs a
sign-in, which only the user can do in the browser. Do not run `claude mcp` commands to find out. Tell the user:

- Installed as the Claude Code plugin: open `/mcp`, pick `usero`, choose Authenticate and approve in the browser. A new email gets
  an account on the way.
- Plugin not installed: `/plugin marketplace add usero-feedback/claude-plugin`, then `/plugin install usero@usero`, restart, and
  sign in as above.

## Setup the user needs once

- Claude Code plugin: install it and sign in through `/mcp` (above).
- Other MCP clients: the setup guide at https://usero.io/docs/mcp.

## MCP tools

The server lists every tool with its schema, and each description names the next step. Always start with `list_clients` unless the
user has already given you a project id (ids start with `client_`).

Usero calls each product a project; the tools still say client (`list_clients`, `create_client`, `clientId`), so a project's id is
its `clientId`. Say "project" to the user.

The `environment` argument is the environment name sent from the widget. Omit it to search every environment. The literal `no-env`
means feedback sent without one.

Resources you can pin instead of calling a tool: `usero://clients/{clientId}/clusters` and `usero://feedback/{id}`.

Prompt templates the server provides (`clientId` optional; omitted means the key's only project, or pick one via `list_clients`):
`get_first_feedback`, `triage_inbox`, `fix_top_complaint`, `write_changelog_from_feedback`. A new account with no feedback yet:
`create_form` gives a public link to share, no code needed.

### Typical MCP flows

**"What are users complaining about?"** `list_clients` if needed, then `list_clusters`, then `get_cluster` on the top one or two.
Quote users verbatim, name the cluster size, and say what you would fix first and why.

**"Fix the top complaint."** `list_clusters`, `get_cluster`, then find the cause in the current repo and fix it yourself.
Reference the feedback ids and a quote in the commit or PR body. Only call `request_ai_pr` if the user asks Usero to open the PR
rather than you.

**"Open an issue for this."** `get_feedback` on the item (its `issues` list shows any tracker issue already linked), then
`create_issue` with the `feedbackId`. Omit `title` and `body` for the dashboard draft, or pass your own; `tracker` is `github`,
`linear`, `jira`, `gitlab`, `shortcut` or `trello` and defaults to the tracker selected in the project's settings. Reply with the
identifier (`#123`, `ENG-12`, `PROJ-123`, `group/project#12`, `sc-123` or a Trello shortLink like `AbCd1234`) and URL;
`alreadyLinked: true` means it already had one and nothing new was created. On Linear, `customerRequest` says whether the feedback
was also added to the issue as a Linear customer request (name and company, never the email). If the error says no tracker is
connected, point the user at the project's Integrations page rather than retrying. The drafted body carries a Demand section when
the feedback's board post has 2+ votes (full on Linear, Jira, Shortcut, private repos, private GitLab projects (internal too on
self-managed GitLab) and private Trello boards, counts only on a public repo, project or Trello board); `demand` in the result
says whether it went in. Pass `demandDetail: "counts"` or `"none"` if the user wants less; it can never add detail.

**"This is the same as issue #42" / "link it to ENG-12."** `link_issue` with `clientId`, `feedbackId` and `reference` (an issue
URL, `#42`, `ENG-12`, `PROJ-45`, a Shortcut `sc-123` or a Trello card link). Run it with `dryRun: true` first and tell the user
the title, state and how many other items already link to it. It syncs like a created issue. `addToIssue` (default true) puts the
feedback on the ticket once; pass `resolveFeedback: true` only if the user wants the item resolved because the issue is already
closed. A `warning` in the result means the link landed but the note on the ticket did not. It takes GitHub, Linear and Jira
issues, Shortcut stories and Trello cards on the connected board; a GitLab issue cannot be linked yet, so say so rather than
guessing a reference.

**"Mark these resolved" / "close the loop on this."** `resolve_feedback` with `id`, or `ids` for up to 50, and an optional
`message` for the person who sent it (500 characters max). It does what the dashboard's Resolve button does: linked GitHub, Linear
and Jira issues close, and when the project emails submitters on resolve and the item has an email, the sender gets one email
quoting the message, so write it to them in plain words. Report the per-id `status`: `already_resolved` was left as it was,
`not_found` is a wrong id or another project's item, `forbidden` is a view-only role, `error` failed alone and can be retried.
`reopen_feedback` with the same ids undoes it and clears the message. Only the first resolve ever emails the sender, so get the
message right the first time. User test findings and replay notes never email anyone. After fixing a complaint yourself, resolve
its items only once the fix has shipped or the user asks.

**"Did that PR land?"** `get_pr_status` with the feedback id. Terminal statuses are `created`, `failed`, `blocked`. Once the PR
merges, `merged` is true and Usero resolves the feedback itself (`resolvedByMerge: true`); there is nothing to resolve by hand. If
`merged` is true and `feedbackResolved` is false, the project turned off **Resolve feedback when its PR merges** (Settings, Pull
requests) and resolves by hand, for example after a deploy.

**"Create an NPS survey and give me the link."** `list_clients` if needed, then `create_form` with a `scale` field (min 0, max 10,
end labels) plus a `textarea` follow-up and `settings: { surveyMetric: "nps" }`. Reply with `publicUrl`. No shell, no scripts.

**"Run a paid user test round."** `list_clients` if needed, then `create_user_test` (name, target URL, task prompts, reward).
Before handing over the `shareUrl`, check that the target site's Usero widget registers `userTest()` from
`@usero/sdk/plugins/user-test` (React: `plugins={[sessionReplay(), userTest()]}`) and add it if missing: without it the tester
lands on the site, nothing records, and the session closes empty. Then hand the user the `shareUrl`. Without a screener the link
is open to anyone, no cap. Before paying anyone, offer `run_ai_preflight` on the test: an AI tester runs the tasks on the target
site and flags tasks or a screener that would waste paid sessions (one AI user test). It takes 5 to 15 minutes; poll
`get_user_test` and read `aiPreflight.review.flags` and `aiPreflight.findings`, then fix the wording with `update_user_test`
before sharing. To cap places ("only 10 testers"), pass `screenerFormId` (a published form with an email field, `create_form`
makes one), `screenerMode: "auto"` and `screenerSlots: 10`: the first 10 qualified screener responses get a 48-hour test link, the
rest are waitlisted. This works on `update_user_test` too, even after sessions exist; `get_user_test` shows `screener.slotsLeft`.
To fix copy or settings later, `update_user_test` (task wording can change between rounds; the number and order of tasks only
before the first session). When sessions land, `list_user_test_sessions` with `paymentStatus: "ready_to_pay"` to find payouts
waiting (a session under half the test's minimum length is held as `incomplete` with `short_recording` instead, still payable by
hand), `get_user_test_session` on each to review the transcript excerpt, findings and quality flag, then `release_payment` per
session, or `reject_session` for one that did not do the tasks (no charge), confirming with the user first each time (name the
tester and the reward). New tests ask an NPS question in the finish popup (`survey`: `ces` for ease, `csat`, or `none`); each
session's `survey` carries the score and reason, so review the lowest scores first, and `get_user_test` gives the round's score.
If a session's analysis failed or a transcription fix shipped, `rerun_user_test_session_analysis` re-runs it; poll
`get_user_test_session`. No shell, no scripts. Sessions start without a tester name; Usero fills it when the tester says it on the
recording (`testerNameSource: "recording"`). To set or fix one, `update_user_test_session` with `testerName` (`""` clears it); a
typed name is never overwritten.

**"Transcribe and analyse this interview / test video."** `start_research_upload` with the `clientId`, `fileName`, `mimeType` and
`fileSize` in bytes, then PUT the file to `upload.url` with `upload.headers`
(`curl -X PUT -H "Content-Type: video/mp4" --upload-file <path> "<url>"`; never pass the bytes through a tool call). After a 200,
`finalise_research_upload` with the `assetId` (add `durationSeconds` from ffprobe if you have it). Poll `get_research_asset` every
30 seconds until `status` is `completed` or `failed`, then quote the transcript and findings (the `insights` field) verbatim. Max
2 GB and 60 minutes. `list_research_assets` lists past uploads.

**"Let people refer testers."** `update_user_test` (or `create_user_test`) with `referralBonusDollars` (at most the reward) and
optionally `referralCapPerReferrer`, then `add_referrer` for each person who can send testers (a past tester or anyone who knows
the right people); Usero emails them their private referral page (`statusUrl`), or pass `sendInvite: false` and send `statusUrl`
yourself. `referralPayoutEvery` pays bonuses in chunks ("$5 per referral, paid every 4 referrals" is 4). `list_referrers` (each
with its `statusUrl` page link) and `set_referrer_disabled` manage the links. To pay bonuses, `list_referrals`: `review_referral`
approves or rejects a flagged one (fraud flags are listed in words), then `release_referral_bonus` with a `payoutId` from
`duePayouts` marks that whole payout paid, confirming with the user first (name the referrer, the people covered and the amount).

**"How is this form converting?"** `get_form_analytics` with the `clientId` and `formId`. Quote the completion rate and the
per-field completions.

**"What did the AI user tests find?"** `list_ai_user_test_runs` for the verdicts (`clean` is the only pass), then
`get_ai_user_test_run` on the interesting runs to read the findings.

**"Run an AI user test of signup."** `start_ai_user_test_run` with `name`, `targetUrl`, `taskPrompt` written as the outcome ("Sign
up and create your first project", not the clicks), optional `mode` (`explore` default or `script`) and `access`
(`{ "mode": "none" }`, `password` with a test account, `session` with a Playwright `storageState`, or `inbox` to let it sign
itself up). Then poll `get_ai_user_test_run` every 10 seconds or so until `verdict` is not `in-flight`. Each run counts against
the owner's monthly AI user tests; at the limit the error says when it resets, so pass that on.

**"Run a new visitor test on my site", "on a phone".** Pass `preset: "first-hour"` instead of `taskPrompt` (never both): a
stranger lands on `targetUrl`, works out the product, signs up if it needs to and tries to reach first value. It defaults to inbox
access and the name "A new visitor". Add `device: "phone"` for a 390 x 844 touch screen; phone runs flag layouts cut off or
covered on a phone. Both work on `create_ai_user_test_schedule` too.

**"Test checkout every night at 2am."** `create_ai_user_test_schedule` with the same fields plus `hourOfDay` and `timezone` (IANA,
ask the user's zone) and `accessMode` (`none`, `session` with `storageState`, or `inbox`; schedules never take a password). For
"every Monday at 9am" add `cadence: "weekly"` and `dayOfWeek: "monday"`; `dayOfWeek` is required for weekly and refused for daily,
the default. Up to 3 run at once per project. `list_ai_user_test_schedules` shows each one's next run and why it is paused;
`update_ai_user_test_schedule` changes only the fields you pass (a fresh `storageState` resumes one paused for an expired
session); `set_ai_user_test_schedule_paused` pauses or resumes; `delete_ai_user_test_schedule` removes one, confirming with the
user first.

**"Sync my App Store / Play / Shopify App Store reviews."** `connect_app_reviews` with the `clientId` plus `appleAppId` (numeric,
optional `appleCountry`, default us), `playPackageName` or `shopifyApp` (a Shopify app handle or its `apps.shopify.com` listing
link); at least one is required and the call replaces the saved Apple and Play ids, while `shopifyApp` adds an own Shopify app
without removing others. Then poll `app_reviews_status` until the phase is `done`. Shopify reviews keep the rating and the
developer's reply. Prod Apple syncs often report a 403 in `lastSyncError` (Apple RSS blocks Workers egress) while Play and Shopify
land first. Disconnect stays in the dashboard.

**"Track these Shopify apps" / "Watch my competitors' reviews."** `track_shopify_apps` with the `clientId` and `apps`, a list of
up to 100 `{ app, role, name? }` (`app` a handle or `apps.shopify.com` link, `role` `own` or `competitor`); for a long list send
batches of 100. Own apps' reviews go to the inbox and a new 1 to 3 star review emails the team at once on every plan (Free checks
daily); competitor reviews are stored only and need Pro or Team (`needs-plan` in the result otherwise). Shopify is read through
one pacer shared by all of Usero, about one page of 10 reviews per 50 seconds, so a big batch backfills over hours: tell the user
that and poll `list_shopify_apps` for each app's `state` rather than waiting in a loop. `list_shopify_app_reviews` reads one app's
reviews (`maxRating: 2` for the complaints, `since`, `limit`, `offset`); `untrack_shopify_apps` removes apps and their stored
reviews. Track the user's own app as `own` before setting up merchants: its reviews are what Usero matches to shops.

**"Make a review report for this Shopify app."** `create_review_report` with the `clientId` and `shopifyApp` (or a
`trackedAppId`); an untracked app is tracked as a competitor and imported first. It returns the public `url` at once, but the page
only fills in once `status` is `ready`: poll `list_review_reports` (or `get_review_report`) rather than looping, and read the
snapshot in `get_review_report` before the user sends the link (`coverage.fullYear` false means the import covers less than 12
months; `kind` `not-enough-reviews` means fewer than 5 reviews). `update_review_report` regenerates (weekly at most), takes the
link down (`disabled: true`) or rotates it. Views from the project's own members are not counted.

**"Tell me when a merchant uninstalls my Shopify app."** The project is the user's Shopify app. Four steps in their app's repo,
which is usually Shopify's React Router template (setup guide: https://usero.io/docs/integrations/shopify-app):

1. The widget in `app/routes/app.tsx` with the shop as the user: get `session.shop` from `authenticate.admin(request)` in the
   loader and pass `user={{ id: shop, traits: { shop } }}` (add `shopName`, `plan` and `mrr` traits if the app knows them) plus
   `plugins={[sessionReplay()]}`. Wrap any screen that lists orders or customers in `data-usero-mask`: replays record page text,
   and buyer names are Shopify protected customer data.
2. `get_shopify_setup` for the key state and the exact lines. No key yet: `rotate_shopify_key` (confirm first if a key exists, the
   old one stops at once) and have the user put it in the app server's env as `USERO_SERVER_KEY`. Never write it to the repo or
   send it to the browser.
3. In `app/routes/webhooks.app.uninstalled.tsx`, add `payload` to what `authenticate.webhook(request)` returns and
   `await shopifyUninstalled({ shop, payload, key: process.env.USERO_SERVER_KEY })` from `@usero/sdk/shopify`. It sends only the
   shop name, plan and country, resolves within 1.5 s and never throws, so leave the handler's `return new Response()` as it is.
4. For `shop/redact`, uncomment its subscription in `shopify.app.toml`, add `app/routes/webhooks.shop.redact.tsx` calling
   `await shopifyRedact({ shop, key: process.env.USERO_SERVER_KEY })`, and tell the user to run `shopify app deploy`.

Non-Node backends POST `{ type, shop, shopName?, shopifyPlan?, countryCode? }` to `/api/shopify/events` with
`Authorization: Bearer <key>`; `get_shopify_setup` returns the request. To check it, the user uninstalls the app from a dev store;
`get_shopify_setup` then shows `lastEventAt`, or `lastError` with the fix.

**"Which shops look likely to leave?" / "Why did this shop uninstall?"** `list_merchants` with `filter: "likely_to_leave"` (most
reasons first) or `"uninstalled"`; each shop carries its reasons in words with an evidence link. `get_merchant` by `merchantId` or
`shop` for its replays, feedback, people and review matches. Quote the reasons and the feedback verbatim and name the replay to
watch first. A review match marked `possible` is not confirmed: ask the user, then `update_merchant` with
`reviewMatch: { reviewId, decision }`. `update_merchant` with `hidden: true` drops a shop (an agency or test store) from counts
and emails. On Free, `list_merchants` returns only the locked counts; merchants, the uninstall email and likely to leave need Pro
or Team. `redact_merchant` deletes a shop's replays, feedback and people for good, so confirm with the user first.

**"Is Intercom syncing?" / "Pull my Intercom conversations now."** `intercom_status` with the `clientId` for what is connected and
when it last synced: `lastSyncedAt` is the run's wall clock, `lastPolledAt` is the newest item's `updated_at` (the cursor),
`diagnosis` says in plain words why nothing arrived (tag filter mismatch, expired token, nothing new), and `syncRuns` lists the
last 5 runs. `sync_intercom` queues a sync now and returns at once; poll `intercom_status` until a new run appears in `syncRuns`.
If it errors with "not connected", point the user at the project's Integrations page (OAuth connect stays in the dashboard).

**"Import our Notion feedback database" / "Is Notion syncing?"** `notion_status` with the `clientId` for the connection, push
target, import progress and the `databases` it can see. Not connected? Give the user `connectUrl` (Connect with Notion is a
browser click). Then `set_notion_import_database` with a `dataSourceId` or the exact `databaseName`; existing rows arrive in
batches of 25, so poll `notion_status` until `import.inProgress` is false and report `importedCount`. `sync_notion` pulls new rows
now. The import database cannot be the push target.

**"Mark these posts shipped" / "move everything about exports to Planned."** `search_board_posts` for the ids, then
`set_board_post_status` with the `clientId`, `postIds` (up to 100) and `status` by name. Voters are emailed by default; ask the
user before a large batch, pass `comment` for the reason (it goes in the email and stays on each moved post as a public team
comment), or `notifyVoters: false` to change quietly. Report `changed`, `unchanged` and `notFound`.

**"Set up a public board."** A new project has the board off. `set_public_board` with the `clientId` and `enabled: true` turns it
on and seeds the default statuses and categories; `boardSlug` (the part after `/b/`) and `boardName` set its URL and name. Quote
the returned `url`. The other board tools refuse until this has run.

**"Seed our board" / "Put SSO on the roadmap for January."** `search_board_posts` first so you do not duplicate a post, then
`create_board_post` with the `clientId`, `title`, optional `description`, `status` and `category` by name and `targetMonth`
(YYYY-MM). It posts as the team under the board name at 0 votes; `isPublic: false` keeps it off the public board.

**"Did shipping it solve their problem?"** Moving a post to a done status emails voters "Did this solve your problem?".
`list_post_voters` returns each voter's `outcome` (`solved`, `not_quite` or null), `outcomeNote` and `outcomeFeedbackId` (the
inbox item a "not quite" note became), plus `outcomes.summary` ("7 of 9 who answered say it solved their problem"). Read-only;
voters answer from the email.

**"What does the mockup on that post look like?"** `search_board_posts` returns each post's `images` (`url`, `alt`, first is the
roadmap cover). Open the URL to look at it. Images are added in the dashboard only; there is no upload tool.

**"Make our board match our brand."** `set_board_theme` with the `clientId`, `brandColor` (the brand's 6-digit hex, from their
site or logo), optionally `brandColorDark` and a `font` (`serif`, `rounded`, `humanist`, `geometric`, `system`, `mono`). Tell the
user what `brand.light` / `brand.dark` report: a `darkened` or `lightened` text or button colour means Usero adjusted it to stay
readable, and a `buttonOnPage` under 1.5 means the button blends into that theme, so suggest a `brandColorDark`.

**"Is single sign-on on?"** `get_board_sso_status` with the `clientId`: `enabled`, `loginUrlSet`, `lastSignInAt`, whether a
rotated secret still works and `access` (`anyone`, or `signed_in` for a private board). It never returns a secret; turning it on,
rotating and the secret stay in Public Board settings. To make the board private, `update_board_settings` with
`access: "signed_in"` (needs single sign-on on with a login URL).

**"How much of my plan have I used?"** `get_usage` with the `clientId` returns the owner's plan and this month's `meters` (session
replays, AI replay analysis, AI user tests, user tests with real people, issues, draft PRs), each with `used` and `limit`.
`limit: null` means no limit. Amounts are per account across all of the owner's projects. Feedback is always unlimited.

**"Who is on our board?" / "Send me everything we hold on this person."** `list_board_people` pages through everyone who posted,
voted or commented, with `canEmail` (false means they unsubscribed, true only means no opt-out is on record, it is not consent)
and a `summary` of what is left out. `get_board_person_activity` with an `email` answers a subject access request: posts, votes
and comments with their `state`, held and rejected included. Both need the owner or admin role; say so plainly if refused.

**"Note that moment in the recording."** `note_replay_moment` with the `clientId`, exactly one of `sessionReplayId` (from
`get_feedback`) or `userTestSessionId` (from `list_user_test_sessions`), the `replayAtMs`, a one-line `title`, and optionally
`description`, `severity`, `pageUrl` and the participant's verbatim `quote`. The item lands in the inbox with source `replay-note`
and its replay link opens at that second.

**"Set me up with Usero."** Once the user has signed in through `/mcp`, `create_client`, then `connect_github` and `check_github`.
End by telling the user which project was created and whether GitHub is connected.

**"Theme this form like a warm print newsletter" (any brief).** Four steps, no dashboard:

1. `get_form_theme_options` with the `formId`. Read the presets, textures, layouts, pairings and the three worked examples once.
2. Compose one appearance object. Start from the closest preset or example and change only what the brief calls for: a texture
   (`background: { kind: "texture", color, textureId, textureStrength }`), a layout (`hero` for a landing-page feel, `focused` for
   one question at a time, `card` otherwise), a pairing (`editorial` serif, `geist`, `grotesk`, `inter`, `system`, `mono`), accent
   and text colours as 6-digit hex. Keep `version: 1` and `typography.family`. For a cover photo above the title (a product shot,
   a venue, a concept render) set `headerImageUrl` to a public https PNG, JPG or WebP and describe it in `headerImageAlt`; images
   are linked, not uploaded.
3. `preview_form_theme` with that object. If `ok` is false, fix the blocking rows in `contrast.checks` (below 3:1 on body, input,
   error, button, or page text for hero/focused) by moving text toward black or white or changing the surface, then preview again.
   Give the user the `previewUrl` and say it lasts one hour, is not saved, and cannot be submitted.
4. On approval, `update_form` with `settings: { appearance: <the same object> }`. Mention that embeds (`?embed=1`) keep the card
   layout on a transparent page, so the texture and layout show on the hosted page only.

**Send Usero events to n8n, Make, Zapier or their own service:**

1. `create_webhook` with the receiver's https URL (events default to `["*"]`, every event including new ones). Give the user the
   `secret` straight away and say it is shown once; their receiver verifies the `webhook-signature` header with any Standard
   Webhooks library (`standardwebhooks`, Svix).
2. `send_test_webhook` (optionally `eventType: "feedback.created"` or another event for a realistic sample) and report the status
   code and response. A non-2xx answer is the receiver's problem to fix, not a Usero error.
3. `list_webhooks` shows paused webhooks and how many events they hold; `update_webhook` with `enabled: true` resumes one and
   sends the held events oldest first.

**Send Usero events to PostHog:** `set_posthog` with `action: "connect"`, the `phc_` project API key from PostHog Project settings
and `region` (`us`, `eu`, or `custom` with `host` for self-hosted PostHog or a reverse proxy), then `send_test_posthog_event` and
report the status (a 401 means the key is wrong). Events land on the person the app identifies, so tell the user to pass the same
user id to Usero `identify()` as to `posthog.identify()`; people without one are matched by email. `get_posthog` shows status and
recent deliveries.

**Send Usero events to Mixpanel or Amplitude:** `set_analytics_destination` with `destination` (`mixpanel` or `amplitude`),
`action: "connect"`, the key and `region`. Mixpanel wants the Project Token from Project Settings (not the API Secret) and `us`,
`eu` or `in`; Amplitude wants the project API key from Settings > Projects (not the secret key) and `us` or `eu`. Connect sends
nothing, so always follow with `send_test_analytics_event` and report its `error`: it names the wrong key or the wrong region.
Events go on the id the app passes to Usero `identify()`, so tell the user to pass the same id as to `mixpanel.identify()` or
`amplitude.setUserId()`. People who left only an email are skipped unless the user asks for `includeEmailOnlyPeople: true`; warn
that it creates a second person on the email, and on Amplitude a billed tracked user. `get_analytics_destination` shows status,
region and recent deliveries with the person each went to.

**"Tag this changelog entry with the release."** `list_changelog_entries` (its `pullRequests` show what shipped in each entry),
then `set_changelog_version` with the entry `id` and the version as the team writes it (`4.12.0`, `v4.12.0`); null clears it.
Neither tool publishes or emails anyone.

## Projects and PRs

**Creating a project with a repo fails unless the Usero GitHub App already has access to that repo**, which it never does for a
repo created moments ago:

```
"error": "GitHub App installation does not have access to owner/repo."
```

Leave out `repo` in `create_client` if the project only collects feedback. For PR generation, grant access at
https://github.com/settings/installations and run it again, or connect GitHub later from the project's Integrations page.

### PR status values

| Status       | Meaning                   | Terminal |
| ------------ | ------------------------- | -------- |
| `pending`    | Waiting to start          | no       |
| `queued`     | In the queue              | no       |
| `processing` | Claude Code is working    | no       |
| `created`    | PR opened                 | yes      |
| `failed`     | Error, see `errorMessage` | yes      |
| `blocked`    | Plan limit reached        | yes      |

Poll `get_pr_status` every 15 seconds until a terminal status.

## Adding the feedback widget to a project

Creating a project is half of it. The project is where feedback lands; the widget is what sends it. Docs:
https://usero.io/docs/widget

```bash
npm install @usero/sdk
```

```ts
import { initUseroFeedbackWidget } from '@usero/sdk'
import { sessionReplay } from '@usero/sdk/replay'

initUseroFeedbackWidget({ clientId: 'client_...', plugins: [sessionReplay()] })
```

`get_widget_snippet` returns the exact snippets for a project. Keep `plugins: [sessionReplay()]` in: it records the session replay
each feedback item links to, and the project's Recording setting decides whether anyone is recorded. There is also a CDN form
(`<script src="https://unpkg.com/@usero/sdk@^1.8.0">`, then
`Usero.initUseroFeedbackWidget({ clientId, plugins: [Usero.sessionReplay()] })`) for a plain HTML page with no build step. Prefer
the npm package for anything bundled, and for any app that runs locally or offline.

- It attaches its own shadow root to `document.body` and is not part of the React tree. Mount it once at the entry point, not
  inside a component that could remount.
- Wrap the call in `try/catch`. The widget failing to load must never take the host app down.
- It follows `prefers-color-scheme`; pass `theme` only to override.
- Omit the `environment` option for the default environment.

## Rules

- Sign-in happens only in the browser through `/mcp`, and Claude Code holds the session. Never ask the user to paste a secret.
- `request_ai_pr`, `create_issue`, `link_issue`, `resolve_feedback` (can email the sender and closes linked issues),
  `reopen_feedback`, `delete_form`, `delete_user_test`, `release_payment`, `reject_session`, `add_referrer` (emails the person
  unless `sendInvite: false`), `set_referrer_disabled`, `review_referral`, `release_referral_bonus`, `rotate_shopify_key` (the old
  key stops at once), `update_merchant` and `redact_merchant` (deletes a shop's data for good) change the user's repo, tracker or
  data. Say what you will do and confirm before running them, unless the user already asked for exactly that action.
- Quote users verbatim when summarising feedback. Paraphrase loses the signal the user came for.
