# Changelog

## 0.68.0 (unreleased)

### Features

* **senders:** `emailForwardTo` on `Sender` and `SenderUpdateRequest`. Every
  email the sender receives is also sent to that address, from the sender's
  own `emailAddress`, with the original sender as Reply-To. `null` turns it
  off. Requires `emailReceivingEnabled`; an address whose mail is received by
  Zavu is refused with `400`.
* **senders:** `emailForwardStatus` on `Sender`: `pending_confirmation` until
  the owner of the forward address confirms from the email Zavu sends them,
  then `active`. Nothing is forwarded before that.

## 0.67.0

### Features

* **webhooks:** `WebhookMessageData` (v1 and `client.v2`) declares the fields
  `message.inbound` already carried: `content`, `profileName`, and on Telegram
  `telegramChatId` (the chat ID to reply to, with `channel: "telegram"`, without
  the `telegram:` prefix that `from` has) and `isCallbackQuery`, on Instagram `instagramSenderId`, on
  Messenger `messengerSenderId`, on both `isPostback`, and on email `subject`
  and `htmlBody`. The v2 type gains `heldAt`, which v1 already had.

### Breaking changes

* **webhooks:** `WebhookMessageData.status` is optional. It was typed as always
  present, but `message.inbound` does not carry it; the status events
  (`message.queued`, `sent`, `delivered`, `read`, `failed`) do. Code that
  assigns it to a non-optional `MessageStatus` must handle `undefined`.
* **webhooks:** `WebhookMessageData.messageId` and `to` are `string | null`. A
  WhatsApp reaction `message.inbound` sends `messageId: null` when Zavu does
  not hold the message reacted to, and `to: null` when it has no destination.

### Documentation

* **webhooks:** `to` and `from` describe what they hold on every channel,
  including the `telegram:`, `instagram:` and `messenger:` prefixes on `from`.
  A Telegram message ends at `sent`: no `message.delivered` or `message.read`
  is sent for it.

## 0.66.1 (unreleased)

### Documentation

* **10dlc:** `SOLE_PROPRIETOR` is documented as US and Canada only, with a US
  or Canadian mobile, and `failed` as covering a brand the carrier refused
  outright, not only one that never reached it. Types are unchanged.

## 0.66.0 (unreleased)

### Features

* **invitations:** the project webhook (`client.invitations.webhook`) has a
  signature scheme. `signatureVersion` is returned by `retrieve`, `configure` and
  `update`, and accepted by `configure` and `update`. A new project webhook is
  signed with `v2` (`HMAC_SHA256(secret, "{t}.{body}")`); one configured
  before reads `v1` and keeps it until you move it through `v1+v2`. A move
  straight between `v1` and `v2`, in either direction, is refused with `400`.

### Behavior changes

* **senders:** `update` refuses a `webhookSignatureVersion` move from `v2`
  straight to `v1` with `400`, as it already refused `v1` straight to `v2`. A
  receiver that verifies only `v2` would reject every delivery. Roll back
  through `v1+v2`. A sender getting its first webhook may still pick any
  scheme.

## 0.65.1 (unreleased)

### Documentation

* **package:** published `homepage` is [zavu.dev](https://www.zavu.dev), so npm
  and other package indexes link to the site instead of the GitHub readme.
  The description and keywords describe Zavu as communication infrastructure
  for AI agents (WhatsApp, SMS, email, Telegram, voice). `repository` still
  points at GitHub. The README links to the site and to
  [the docs](https://www.zavu.dev/docs).

## 0.65.0 (unreleased)

### Features

* **sandboxes:** the project webhook (`client.invitations.webhook`) takes the
  compute sandbox events: `sandbox.running`, `sandbox.stopped`,
  `sandbox.failed`, `sandbox_snapshot.ready` and `sandbox_snapshot.failed`.
  Each carries the sandbox or snapshot as `retrieve` returns it.
* **sandboxes:** `Sandbox.stopReason` says why the last run ended:
  `requested`, `timeout`, `insufficient_balance`, `spend_cap_reached`, `plan`
  or `provider`. Null while it runs.

## 0.64.0 (unreleased)

### Features

* **sandboxes:** `client.sandboxes` creates, lists, retrieves, stops, resumes
  and deletes isolated Linux machines (`/v1/sandboxes`), with
  `client.sandboxes.commands` (run a command, synchronously or in the
  background, and read a background one), `client.sandboxes.files` (read,
  write, list and delete) and `client.sandboxes.ports` (expose a port on an
  HTTPS URL, and list them). Paid plans only; billed per second from the
  balance.
* **sandboxes:** everything the dashboard does: `client.sandboxes.fork()`,
  `client.sandboxes.ssh.authorize()`, `client.sandboxes.desktop.open()`,
  `client.sandboxes.snapshots` (save, list, retrieve, delete, `share` with a
  `zsh_` code and `revokeShare`) and `client.sandboxes.environments` (named,
  encrypted variable sets). `create` takes `timeoutSeconds: null` (no
  auto-stop), `ephemeral`, `environment`, `from` (a snapshot id or share code),
  `name` and `setupScript`.

## 0.63.0 (unreleased)

### Features

* **functions:** `client.functions.secrets.list()` types each secret's
  `synced`: whether its current value is in the deployed function, `false`
  after a set or an unset until the next deploy. It replaces `syncedToAws`,
  which the API still returns for existing clients but no longer documents.

### Documentation

* **functions:** secret and delete descriptions no longer name the
  infrastructure behind a function, and `secrets.set` lists the exact reserved
  key prefixes and the 64-character limit.
* Links in doc comments point to the docs at `https://www.zavu.dev/docs`,
  which replaced `docs.zavu.dev`.

## 0.62.0 (unreleased)

### Features

* **messages:** `content.templateHeaderMediaUrl` and
  `content.templateHeaderFilename` send a different header file with one
  WhatsApp template message: the HTTPS URL replaces the template's stored
  image, video or document for that send, and the file name is shown for a
  document header. A template whose header does not match answers
  `400 invalid_request` with `details.field`. On `client.messages` (v1) and
  `client.v2.messages`.

## 0.61.0 (unreleased)

### Documentation

* **10dlc:** `ein` on brands says it is checked against `country`: the 9-digit
  EIN for a US brand, the tax id from the country's business register for a
  brand outside the US.
* **messages:** the Free plan's monthly allowance on WhatsApp, Telegram,
  Instagram and Messenger no longer stops a team that has added funds: past it,
  each block of 1,000 messages is prepaid from the balance at $4, and
  `a2p_limit_exceeded` means the balance cannot cover the next block. Free's
  monthly email cap lifts the same way.
* **messages, calls:** `402 spend_cap_reached` documents the team's monthly
  spend cap, set in the dashboard: reached, sends and calls that cost money are
  refused until the 1st or until the cap is raised. Renewals are not counted.
  A Free team that has added funds has no conversational daily ceiling.
* **messages:** at the allowance, incoming WhatsApp, Telegram, Instagram and
  Messenger messages are held instead of refused, and delivered (with their
  original `providerTimestamp`) once the team adds funds or moves to a paid
  plan. Up to 1,000 per team, 30 days each.
* **messages:** on pay as you go, app messages stopped by the spend cap answer
  `429 a2p_limit_exceeded` with `details.payAsYouGo.reason`
  (`insufficient_balance` or `spend_cap_reached`); `402 spend_cap_reached` is
  for SMS, voice, email and AI replies.
* **phone numbers:** `releaseAt` and the guide describe what happens when a
  paid plan ends: the team keeps one number, billed from the balance, and the
  others are released after 7 days. `isFreeEligible` depends on the account.

### Features

* **balance:** `GET /v1/balance` returns the team's `appMessages` (`used`,
  `included`, `paused`), `heldInbound`, `payAsYouGo`, `spendCap` and
  `spentThisMonth`, so an integration that only replies to webhooks can learn
  that sending is paused and customers are waiting without sending anything.
* **messages:** sending on a channel the sender has not connected answers
  `409 channel_not_connected` with `details.channel` (was `400
  invalid_request`), the same code channel activation uses. `409` on
  `POST /v1/messages` is now either that error or an idempotent replay.
* **messages:** `a2p_limit_exceeded` carries `details.heldInbound` (`count`,
  `max`, `nextExpiresAt`) while incoming messages are on hold.
* **webhooks:** `message.inbound` carries `data.heldAt` on a message that was
  held and delivered later.
* **phone numbers:** `releaseAt` on a number scheduled to go back to the
  carrier.

## 0.60.2 (unreleased)

### Documentation

* **phone-numbers:** `PhoneNumbersSearchAvailableParams.contains` says letters
  are accepted for vanity numbers and that spaces, dashes, dots and parentheses
  are ignored (`1-800` searches `1800`).

## 0.60.1 (unreleased)

### Documentation

* **calls:** `VoiceCall.cost` and the `call.completed` / `call.failed` webhook
  descriptions say the cost can grow after the call ends: a premium model's
  tokens are charged between 30 minutes and 24 hours later.

## 0.60.0 (unreleased)

### Features

* **v2/contacts:** `Contact.whatsapp` (`ContactWhatsapp`: `bsuid`, `username`),
  regenerated from the spec, which already returned it.

### Documentation

* **10dlc:** `TenDlcBrandCreateRequest.ein` is required to submit every entity
  type except `SOLE_PROPRIETOR`, and a sole proprietor's `phone` must be a
  mobile number. The `submit` `400` names the missing EIN.
* **webhooks:** `message.inbound` and `contact.identity_linked` descriptions
  regenerated from the spec (BSUID, `contactId`, `conversationId`).

## 0.59.1 (unreleased)

### Documentation

* **messages:** `MessageContent.replyToMessageId` documents quoting when
  sending: on WhatsApp and Telegram, a send quotes an earlier message of the
  same conversation and sender, and is refused with `400` when it cannot. The
  other `replyTo*` fields are read-only. Same text in `@zavudev/sdk/v2`.

## 0.59.0 (unreleased)

### Features

* **v2:** `client.v2` calls API v2 (`apps/docs/api-reference/v2/openapi.json`):
  `messages`, `conversations`, `contacts`, `channels`, `templates`,
  `campaigns` (with `recipients`), `webhook`, `agents` (with `channels`),
  `numbers`, `emailDomains` and `functions`, 53 methods. Every path id is a
  positional argument, in path order
  (`client.v2.channels.activate(address, type)`). Its types are exported from
  `@zavudev/sdk/v2`; the root keeps exporting v1's.

### Chores

* **internal:** `src/types.ts`, the internal types module, names the error
  body `ErrorBody` instead of `Error`, which shadowed the global. It is not a
  documented entry point; the public names in `resources/` are unchanged.

## 0.58.1 (2026-10-21)

### Documentation

* **messages:** `content.templateVariables` and `content.templateHeaderVariables`
  state WhatsApp's rule: no line breaks, tabs or more than 4 consecutive
  spaces in a value, or the send is rejected with `400 invalid_request`.

## 0.58.0 (2026-10-21)

The first release generated by Zavu's own SDK generator instead of Stainless.
Every method, argument and type name of 0.57.0 is kept, on the same runtime.

### Features

* **memory:** `client.memory` (facts, semantic search, usage) and
  `client.memory.collections` with `items` (JSON documents by key, queries,
  batches, `If-Match` revisions).
* **senders:** `client.senders.channels.activate()` and `.deactivate()`.
* **invitations:** `client.invitations.webhook` (`retrieve`, `configure`,
  `update`, `delete`) for the project webhook.
* **10dlc:** `client.number10dlc.campaigns.phoneNumbers.list()` takes
  `limit` and `cursor` and returns a page you can iterate.

### Bug Fixes

* **client:** array query parameters are sent as a repeated key
  (`?tag=vip&tag=chile`). They were sent as `tag=vip,chile`, which the API
  read as one tag, so `contacts.list({ tag: [...] })` with more than one tag
  failed.

### Types

These follow what the API returns and accepts. Only types change: what the SDK
sends and receives is the same.

* `PhoneNumberStatus` adds `releasing` and `released`; `BroadcastStatus` adds
  `pending_admin_review`; `BroadcastContactStatus` adds `sent`;
  `TenDlcBrand` statuses add `failed` and `unverified`, campaign statuses
  `failed` and `expired`; `SubAccountStatus` adds `pending_deletion`; email
  domain DNS records add `purpose: 'ownership'`.
* `Sender.phoneNumber` and `Agent.senderId` are optional: an email-only sender
  has no number, and an agent created with `client.agents.create()` has no
  primary sender.
* `addresses.create()` requires `firstName` and `lastName`, which the API
  already refused requests without.
* The conversation types no longer have `group`: group threads come only from
  a channel that is not part of the public API.

## 0.57.0 (2026-09-08)

Full Changelog: [v0.56.0...v0.57.0](https://github.com/zavudev/sdk-typescript/compare/v0.56.0...v0.57.0)

### Features

* **api:** api update ([6ec36d7](https://github.com/zavudev/sdk-typescript/commit/6ec36d71c1fbeeb8011534619ae35a85d49f3dbd))
* **api:** api update ([db68298](https://github.com/zavudev/sdk-typescript/commit/db68298602d42d2803b289046c3963dc5739f02a))
* **api:** api update ([56e2a5e](https://github.com/zavudev/sdk-typescript/commit/56e2a5e9e932cd6054752d2f832d8064a531aa32))
* **api:** api update ([4893d2f](https://github.com/zavudev/sdk-typescript/commit/4893d2ff679e148ee3d24b382dd9f00523e2054a))
* **api:** api update ([75d5bff](https://github.com/zavudev/sdk-typescript/commit/75d5bff775b1a8d4b7d6442fd06d29db388def7d))
* **api:** api update ([1b6174b](https://github.com/zavudev/sdk-typescript/commit/1b6174b4de78479eb683031a4d5409db9af2511a))


### Documentation

* **mcp:** document code execution modes and the local code runner ([9bfd1da](https://github.com/zavudev/sdk-typescript/commit/9bfd1daff31848c67b0b1621887321c468f4e2d8))

## 0.56.0 (2026-08-19)

Full Changelog: [v0.55.0...v0.56.0](https://github.com/zavudev/sdk-typescript/compare/v0.55.0...v0.56.0)

### Features

* **api:** manual updates ([d653435](https://github.com/zavudev/sdk-typescript/commit/d6534352f52de569bf28d4507446b5f16e41c542))

## 0.55.0 (2026-08-17)

Full Changelog: [v0.54.0...v0.55.0](https://github.com/zavudev/sdk-typescript/compare/v0.54.0...v0.55.0)

### Features

* **api:** api update ([243ae2c](https://github.com/zavudev/sdk-typescript/commit/243ae2c8761d687210422fc1c043d4c89f0ee4cb))
* **api:** api update ([a304a38](https://github.com/zavudev/sdk-typescript/commit/a304a38cd3276508e5fbba24a1fa06e6cac3933a))


### Chores

* **internal:** codegen related update ([1b5d158](https://github.com/zavudev/sdk-typescript/commit/1b5d158dcea7f321df2de839bbd50a47e8a973a8))

## 0.54.0 (2026-08-11)

Full Changelog: [v0.53.0...v0.54.0](https://github.com/zavudev/sdk-typescript/compare/v0.53.0...v0.54.0)

### Features

* **api:** api update ([da325cb](https://github.com/zavudev/sdk-typescript/commit/da325cb99941063779de8dfbd7630a69f15b8883))
* **api:** api update ([489b7ec](https://github.com/zavudev/sdk-typescript/commit/489b7ec565b4494a54b743a4fd6525f8a5a572da))
* **api:** api update ([bc9e6d3](https://github.com/zavudev/sdk-typescript/commit/bc9e6d3e28243b706142bdf2f1c04a0cf9343f30))
* **api:** api update ([c44cfdb](https://github.com/zavudev/sdk-typescript/commit/c44cfdb9e342447368671dfee79d67427303ad7b))
* **api:** api update ([d7b375b](https://github.com/zavudev/sdk-typescript/commit/d7b375b0dcf6906a2eebc07ffadf242e883b768d))


### Chores

* configure new SDK language ([748e57e](https://github.com/zavudev/sdk-typescript/commit/748e57e6bd61b3a21966309941b6b4d50611fee8))
* configure new SDK language ([6f0ee80](https://github.com/zavudev/sdk-typescript/commit/6f0ee804d4b0be6538bd9d0cead1653ce19589af))
* configure new SDK language ([ff02bd7](https://github.com/zavudev/sdk-typescript/commit/ff02bd74db2a2e32b88eb7d1d3f64f461aef8a5c))
* update SDK settings ([f0e947d](https://github.com/zavudev/sdk-typescript/commit/f0e947dffe2dcfb859fa6fc33940bb5464e450f5))
* update SDK settings ([3793e5d](https://github.com/zavudev/sdk-typescript/commit/3793e5d0f86577b9d82c6769849fe5aa64dc2f50))
* update SDK settings ([741b363](https://github.com/zavudev/sdk-typescript/commit/741b363cb692d4546aa7e789e8b24d133be7c0ec))

## 0.53.0 (2026-08-05)

Full Changelog: [v0.52.0...v0.53.0](https://github.com/zavudev/sdk-typescript/compare/v0.52.0...v0.53.0)

### Features

* **api:** api update ([8bc1246](https://github.com/zavudev/sdk-typescript/commit/8bc124660ca79890e86a3842327b40a5f2826f67))
* **api:** api update ([6205927](https://github.com/zavudev/sdk-typescript/commit/620592713815b53ff85b1b2b38ff8678621d7a4c))
* **api:** api update ([6358a5c](https://github.com/zavudev/sdk-typescript/commit/6358a5c574502177e231b082751a3b12ad6d0f33))

## 0.52.0 (2026-08-02)

Full Changelog: [v0.51.0...v0.52.0](https://github.com/zavudev/sdk-typescript/compare/v0.51.0...v0.52.0)

### Features

* **api:** api update ([1382ef1](https://github.com/zavudev/sdk-typescript/commit/1382ef1d8a7eaf9f4a2854152da7e6b35836ff37))
* **api:** api update ([aa6a299](https://github.com/zavudev/sdk-typescript/commit/aa6a299beb081fffb5f4abed3c9da953fffb013f))
* **api:** api update ([7edc5b6](https://github.com/zavudev/sdk-typescript/commit/7edc5b62da711521007ad1b05ea0bb3944176f67))
* **api:** api update ([1429c6d](https://github.com/zavudev/sdk-typescript/commit/1429c6dfbf313a0bbf2dbe40a2eee168f388a14d))
* **api:** api update ([204d9e3](https://github.com/zavudev/sdk-typescript/commit/204d9e3a741648c57d9146d6c88d56e78d7f09bc))
* **api:** api update ([5e66fe7](https://github.com/zavudev/sdk-typescript/commit/5e66fe7640c97dbba2d71907e6d814dd79b6e594))
* **api:** api update ([1eddb33](https://github.com/zavudev/sdk-typescript/commit/1eddb337a640e21bbe0c371c9d8ae2037bf0b90d))
* **api:** api update ([ef61f1f](https://github.com/zavudev/sdk-typescript/commit/ef61f1f9d7add1f9bc245fe514e3e7e7d6a19b88))
* **api:** api update ([1ad9660](https://github.com/zavudev/sdk-typescript/commit/1ad9660551b3cd1f82b6423f99f66b82e5327e0a))
* **api:** api update ([b302a2b](https://github.com/zavudev/sdk-typescript/commit/b302a2be267c6d553c4e876d8e9ab346eed9f000))
* **api:** api update ([bd00075](https://github.com/zavudev/sdk-typescript/commit/bd00075b324720cb4a9e9c24fd5166d035edb289))
* **api:** api update ([358090f](https://github.com/zavudev/sdk-typescript/commit/358090fa85b2d7d4d12e57d83d1bac342289adc2))

## 0.51.0 (2026-07-23)

Full Changelog: [v0.50.0...v0.51.0](https://github.com/zavudev/sdk-typescript/compare/v0.50.0...v0.51.0)

### Features

* **api:** api update ([643cc50](https://github.com/zavudev/sdk-typescript/commit/643cc50a23796b78729897d97fd99d5ca15d388c))
* **api:** api update ([edd6df0](https://github.com/zavudev/sdk-typescript/commit/edd6df0d6fa5be0276e58e3476f68f7f4124b5d7))
* **api:** api update ([39f15e2](https://github.com/zavudev/sdk-typescript/commit/39f15e2e427fa35f2559a07f093e20ca9238b3c2))
* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([d7ad0df](https://github.com/zavudev/sdk-typescript/commit/d7ad0dfcd2e3b242716a049ac0709f9cc6c5f762))

## 0.50.0 (2026-07-15)

Full Changelog: [v0.49.0...v0.50.0](https://github.com/zavudev/sdk-typescript/compare/v0.49.0...v0.50.0)

### Features

* **api:** api update ([b6925f9](https://github.com/zavudev/sdk-typescript/commit/b6925f987ff3198852aa600b4aa040b1ce718cec))
* **api:** api update ([96d2326](https://github.com/zavudev/sdk-typescript/commit/96d232647e80307d1f19c1b5c72b4bbb1040c22b))

## 0.49.0 (2026-07-12)

Full Changelog: [v0.48.0...v0.49.0](https://github.com/zavudev/sdk-typescript/compare/v0.48.0...v0.49.0)

### Features

* **api:** api update ([8b67a28](https://github.com/zavudev/sdk-typescript/commit/8b67a28778fbc087478fb0808f6bbba09fcfb864))
* **api:** api update ([ca86caa](https://github.com/zavudev/sdk-typescript/commit/ca86caa2e68a4aedd73fc430c08e2ca23b78a7fa))
* **api:** manual updates ([3052601](https://github.com/zavudev/sdk-typescript/commit/3052601289744aae9a30673da846eef5f7dec534))


### Bug Fixes

* **ci:** bump @arethetypeswrong/cli to ^0.18.0 and run CI workflows on Node 24 ([9123060](https://github.com/zavudev/sdk-typescript/commit/9123060c3df7843de98fb15fe6ad2ad37bef4c5e))

## 0.48.0 (2026-07-07)

Full Changelog: [v0.47.0...v0.48.0](https://github.com/zavudev/sdk-typescript/compare/v0.47.0...v0.48.0)

### Features

* **api:** api update ([17b8d04](https://github.com/zavudev/sdk-typescript/commit/17b8d04e196a8438bf1c8a56cc62621a2163cf34))
* **api:** api update ([072d9e9](https://github.com/zavudev/sdk-typescript/commit/072d9e9d311b80a4b9ac8e80e9b19e512dfd5d78))

## 0.47.0 (2026-07-05)

Full Changelog: [v0.46.0...v0.47.0](https://github.com/zavudev/sdk-typescript/compare/v0.46.0...v0.47.0)

### Features

* **api:** api update ([cda3785](https://github.com/zavudev/sdk-typescript/commit/cda37853fdf3c5cb3a0bb4958f00b5155125bbde))
* **api:** api update ([399d286](https://github.com/zavudev/sdk-typescript/commit/399d286e59acaf661c3b351569104c564e2a9786))

## 0.46.0 (2026-06-24)

Full Changelog: [v0.45.0...v0.46.0](https://github.com/zavudev/sdk-typescript/compare/v0.45.0...v0.46.0)

### Features

* **api:** api update ([fc5ebbf](https://github.com/zavudev/sdk-typescript/commit/fc5ebbfee00afc1c74b1671ea583a2b0a1d7e07a))
* **api:** api update ([7150743](https://github.com/zavudev/sdk-typescript/commit/7150743e5da629c1db18667745541350e6071d54))


### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([1c31fd0](https://github.com/zavudev/sdk-typescript/commit/1c31fd0d467ee24f90866834a08f7a94681bba9e))

## 0.45.0 (2026-06-07)

Full Changelog: [v0.44.0...v0.45.0](https://github.com/zavudev/sdk-typescript/compare/v0.44.0...v0.45.0)

### Features

* **api:** api update ([974c28e](https://github.com/zavudev/sdk-typescript/commit/974c28e678d2ddb485f4e65333b4070b2ec34252))

## 0.44.0 (2026-05-28)

Full Changelog: [v0.43.0...v0.44.0](https://github.com/zavudev/sdk-typescript/compare/v0.43.0...v0.44.0)

### Features

* **api:** api update ([c6c5486](https://github.com/zavudev/sdk-typescript/commit/c6c5486849aa2050af3507fd2725fa3c13a842eb))
* **api:** api update ([eaca72a](https://github.com/zavudev/sdk-typescript/commit/eaca72a22a8eb8afc5947d9f4c2c6fcf8219e88e))

## 0.43.0 (2026-05-25)

Full Changelog: [v0.42.0...v0.43.0](https://github.com/zavudev/sdk-typescript/compare/v0.42.0...v0.43.0)

### Features

* **api:** manual updates ([2e2923d](https://github.com/zavudev/sdk-typescript/commit/2e2923d51b4144255ba5d30175448e8c47031c35))

## 0.42.0 (2026-05-25)

Full Changelog: [v0.41.1...v0.42.0](https://github.com/zavudev/sdk-typescript/compare/v0.41.1...v0.42.0)

### Features

* **api:** api update ([3eef044](https://github.com/zavudev/sdk-typescript/commit/3eef04407482bbb916a0b1c12d651f7ae138350a))


### Bug Fixes

* **typescript:** upgrade tsc-multi so that it works with Node 26 ([b1379ba](https://github.com/zavudev/sdk-typescript/commit/b1379ba4694649439afe9cedf7d29e98724bd82f))


### Chores

* **tests:** remove redundant File import ([951f157](https://github.com/zavudev/sdk-typescript/commit/951f157dfada34226381d96c71cce7c5d955453e))

## 0.41.1 (2026-05-13)

Full Changelog: [v0.41.0...v0.41.1](https://github.com/zavudev/sdk-typescript/compare/v0.41.0...v0.41.1)

### Chores

* redact api-key headers in debug logs ([d495441](https://github.com/zavudev/sdk-typescript/commit/d495441400205ceaa8050caf56472497ea54b736))

## 0.41.0 (2026-05-07)

Full Changelog: [v0.40.0...v0.41.0](https://github.com/zavudev/sdk-typescript/compare/v0.40.0...v0.41.0)

### Features

* **api:** api update ([26d9533](https://github.com/zavudev/sdk-typescript/commit/26d953324351bfaf5f7a7171855d737fd5661477))
* support setting headers via env ([c127fe3](https://github.com/zavudev/sdk-typescript/commit/c127fe37e9d69ca8a5b6eebbcd6d7ce9d159ddb5))


### Chores

* avoid formatting file that gets changed during releases ([71c65bc](https://github.com/zavudev/sdk-typescript/commit/71c65bcf57c06e2b7cc2aa45a33bfe4a8abcd4cd))
* **format:** run eslint and prettier separately ([78a8698](https://github.com/zavudev/sdk-typescript/commit/78a86984e5429a25f02ddfb462eb1cafe28a68a3))
* **internal:** codegen related update ([c174327](https://github.com/zavudev/sdk-typescript/commit/c174327d19cf9bb7db89d6d3167b13bf614b2124))
* restructure docs search code ([2830d5e](https://github.com/zavudev/sdk-typescript/commit/2830d5e7977d8e0acb3e9cfcf185091946cea088))


### Documentation

* update http mcp docs ([122d217](https://github.com/zavudev/sdk-typescript/commit/122d21799d97534e975a536d4a5d22bd7e5195bd))

## 0.40.0 (2026-04-27)

Full Changelog: [v0.39.0...v0.40.0](https://github.com/zavudev/sdk-typescript/compare/v0.39.0...v0.40.0)

### Features

* **api:** api update ([841e3dc](https://github.com/zavudev/sdk-typescript/commit/841e3dce9c7241410614d0ca50b9e04574b8ecf7))
* **api:** api update ([ba1635b](https://github.com/zavudev/sdk-typescript/commit/ba1635b74c70973f43441b6abeb0f90692dc7021))
* **api:** api update ([008cda4](https://github.com/zavudev/sdk-typescript/commit/008cda45cde605745097c370e73ff27938847cde))


### Chores

* **internal:** more robust bootstrap script ([280c948](https://github.com/zavudev/sdk-typescript/commit/280c9483f57e7eec1a557c0a97c59fcac1a4f2ea))
* **internal:** update docs ordering ([bad9322](https://github.com/zavudev/sdk-typescript/commit/bad932220d7fc16fb88c325c252422f39ab54b7b))

## 0.39.0 (2026-04-16)

Full Changelog: [v0.38.0...v0.39.0](https://github.com/zavudev/sdk-typescript/compare/v0.38.0...v0.39.0)

### Features

* **api:** api update ([d9bd521](https://github.com/zavudev/sdk-typescript/commit/d9bd521f79ae87e78a7a51d0a15dcbf52db75c37))
* **api:** api update ([be58950](https://github.com/zavudev/sdk-typescript/commit/be589505b85ac5342b6de0948bfa5190ace6f8a9))

## 0.38.0 (2026-04-14)

Full Changelog: [v0.37.0...v0.38.0](https://github.com/zavudev/sdk-typescript/compare/v0.37.0...v0.38.0)

### Features

* **api:** manual updates ([53c3fa6](https://github.com/zavudev/sdk-typescript/commit/53c3fa6cd60ad30bfe9880876c3fd0885d38ce37))

## 0.37.0 (2026-04-14)

Full Changelog: [v0.36.0...v0.37.0](https://github.com/zavudev/sdk-typescript/compare/v0.36.0...v0.37.0)

### Features

* **api:** api update ([4856c2f](https://github.com/zavudev/sdk-typescript/commit/4856c2fab1ece7852f8d778cea8a0d9a481fb398))
* **api:** cli tap build ([5a31a35](https://github.com/zavudev/sdk-typescript/commit/5a31a3581c8e7db53996ff94070ee75cf07b6884))
* **api:** manual updates ([372a4bb](https://github.com/zavudev/sdk-typescript/commit/372a4bbd754b2ebb13d7a5ff38f39c935fc23db7))


### Chores

* update CLI documentation ([6edb74c](https://github.com/zavudev/sdk-typescript/commit/6edb74ca0cb166ba7effe1bb3c8118655384f863))

## 0.36.0 (2026-04-12)

Full Changelog: [v0.35.0...v0.36.0](https://github.com/zavudev/sdk-typescript/compare/v0.35.0...v0.36.0)

### Features

* **api:** api update ([95ddb6d](https://github.com/zavudev/sdk-typescript/commit/95ddb6d8b4d23ae721180d1b6ef0b08a4fef8c25))


### Chores

* **internal:** codegen related update ([c4fd992](https://github.com/zavudev/sdk-typescript/commit/c4fd9923a83b35f3702c92bb61f44cfb8784306e))
* **internal:** fix MCP server import ordering ([b77cdf0](https://github.com/zavudev/sdk-typescript/commit/b77cdf051f43041edb6c08f9e88488541d5939a3))
* **internal:** show error causes in MCP servers when running in local mode ([c4488db](https://github.com/zavudev/sdk-typescript/commit/c4488db8a97750fd84f8c51d5cf5d61b12e0f7ae))
* **mcp-server:** increase local docs search result count from 5 to 10 ([bc280bb](https://github.com/zavudev/sdk-typescript/commit/bc280bb3a82e89edece15a842e4a57f76a770947))

## 0.35.0 (2026-04-03)

Full Changelog: [v0.34.1...v0.35.0](https://github.com/zavudev/sdk-typescript/compare/v0.34.1...v0.35.0)

### Features

* **api:** api update ([39c5576](https://github.com/zavudev/sdk-typescript/commit/39c557677815f67e6549f678455029b8656036f1))
* **api:** api update ([63d3865](https://github.com/zavudev/sdk-typescript/commit/63d3865174a89687d593c4ab462f24e739f8beb6))


### Chores

* **mcp-server:** log client info ([149b0ac](https://github.com/zavudev/sdk-typescript/commit/149b0ac7aa787dac38f088a6696a10afac3fc112))

## 0.34.1 (2026-04-02)

Full Changelog: [v0.34.0...v0.34.1](https://github.com/zavudev/sdk-typescript/compare/v0.34.0...v0.34.1)

### Chores

* **ci:** escape input path in publish-npm workflow ([3ade2ca](https://github.com/zavudev/sdk-typescript/commit/3ade2ca91f88b246305f3b8caec2ee3a345f95d6))
* **internal:** codegen related update ([8550866](https://github.com/zavudev/sdk-typescript/commit/8550866ba88c1ab68d1f0a6decc74b614d2244ea))
* **internal:** improve local docs search for MCP servers ([71a0a69](https://github.com/zavudev/sdk-typescript/commit/71a0a69b7fbf018d646154fa2c1b26ad54921ba3))
* **internal:** improve local docs search for MCP servers ([4af830c](https://github.com/zavudev/sdk-typescript/commit/4af830ce69193e956bdd1aa471551ee8cda0dd38))
* **internal:** support custom-instructions-path flag in MCP servers ([4a4c5e5](https://github.com/zavudev/sdk-typescript/commit/4a4c5e51653f409c83b101f38352006bb4ebd9f4))
* **internal:** support local docs search in MCP servers ([c7d664b](https://github.com/zavudev/sdk-typescript/commit/c7d664b34f3459609611cf327d7fe82e2c266fe6))
* **internal:** support type annotations when running MCP in local execution mode ([10fabd9](https://github.com/zavudev/sdk-typescript/commit/10fabd9664e0e496d3f2a4ca80a98604328b959a))
* **mcp-server:** add support for session id, forward client info ([7e58f65](https://github.com/zavudev/sdk-typescript/commit/7e58f65161a6b3cb1ecae11f8aa4f8313ccce4b7))

## 0.34.0 (2026-03-26)

Full Changelog: [v0.33.0...v0.34.0](https://github.com/zavudev/sdk-typescript/compare/v0.33.0...v0.34.0)

### Features

* **api:** api update ([e0fa323](https://github.com/zavudev/sdk-typescript/commit/e0fa323b174532806f9b81bc09b0ccb27e5eb2de))


### Chores

* **ci:** skip lint on metadata-only changes ([c61cd91](https://github.com/zavudev/sdk-typescript/commit/c61cd912b2aebab118863f5a203235796c4c4009))
* **internal:** fix MCP server TS errors that occur with required client options ([7695cb0](https://github.com/zavudev/sdk-typescript/commit/7695cb09b56982f59a840ac1f8ba589a40b4a3d7))
* **internal:** update gitignore ([65ee927](https://github.com/zavudev/sdk-typescript/commit/65ee92761760d2d8d5f306af142f2fd6ce8d12a6))

## 0.33.0 (2026-03-21)

Full Changelog: [v0.32.1...v0.33.0](https://github.com/zavudev/sdk-typescript/compare/v0.32.1...v0.33.0)

### Features

* **api:** api update ([d5b2d1b](https://github.com/zavudev/sdk-typescript/commit/d5b2d1b8a7725aa5e4dac3a538e2cab36c93377d))

## 0.32.1 (2026-03-17)

Full Changelog: [v0.32.0...v0.32.1](https://github.com/zavudev/sdk-typescript/compare/v0.32.0...v0.32.1)

### Chores

* **internal:** support x-stainless-mcp-client-permissions headers in MCP servers ([7dab287](https://github.com/zavudev/sdk-typescript/commit/7dab2878c9032031e4a273f7949ec74caecebd95))
* **internal:** tweak CI branches ([5a2ba6e](https://github.com/zavudev/sdk-typescript/commit/5a2ba6e653e020ad20eeb37270ba424d3a23df82))

## 0.32.0 (2026-03-17)

Full Changelog: [v0.31.0...v0.32.0](https://github.com/zavudev/sdk-typescript/compare/v0.31.0...v0.32.0)

### Features

* **api:** api update ([b722ccb](https://github.com/zavudev/sdk-typescript/commit/b722ccb2f8e782c00293108ba61d361167ab5e5a))


### Chores

* **internal:** make generated MCP servers compatible with Cloudflare worker environments ([d27aba3](https://github.com/zavudev/sdk-typescript/commit/d27aba3330f03b7d7489da79a25112b0ddc7358a))
* **internal:** support x-stainless-mcp-client-envs header in MCP servers ([ae67337](https://github.com/zavudev/sdk-typescript/commit/ae67337a8ce3c4b83223deaf5c362a232d2ff6c8))
* **internal:** update lock file ([511ee36](https://github.com/zavudev/sdk-typescript/commit/511ee367a73a1f59f82831b3215b80aff59f756d))
* **internal:** update lockfile ([0c36b87](https://github.com/zavudev/sdk-typescript/commit/0c36b87f79142404bdf0c0579eff62ffbd7e5bdf))

## 0.31.0 (2026-03-12)

Full Changelog: [v0.30.0...v0.31.0](https://github.com/zavudev/sdk-typescript/compare/v0.30.0...v0.31.0)

### Features

* **api:** api update ([ea89fa7](https://github.com/zavudev/sdk-typescript/commit/ea89fa7ff8d55e3bebfb246690ec03f33e39fd9f))

## 0.30.0 (2026-03-12)

Full Changelog: [v0.29.0...v0.30.0](https://github.com/zavudev/sdk-typescript/compare/v0.29.0...v0.30.0)

### Features

* **api:** api update ([2dde874](https://github.com/zavudev/sdk-typescript/commit/2dde874efb0774e1944cd1a30c8f6851172ff3f8))
* **api:** api update ([5fa418a](https://github.com/zavudev/sdk-typescript/commit/5fa418a94ee7afda0af3e7de30075e49013c5b99))
* **api:** api update ([7fafaa9](https://github.com/zavudev/sdk-typescript/commit/7fafaa9f2f884045d58cc0917156ce93abeb9edf))

## 0.29.0 (2026-03-11)

Full Changelog: [v0.28.0...v0.29.0](https://github.com/zavudev/sdk-typescript/compare/v0.28.0...v0.29.0)

### Features

* **api:** api update ([d8c1fae](https://github.com/zavudev/sdk-typescript/commit/d8c1fae5771215c07e17800fb06e9e2b59c21060))
* **api:** api update ([b20d511](https://github.com/zavudev/sdk-typescript/commit/b20d5112174d2aa9a335ef0c3db4786e9851dc50))
* **api:** api update ([ebfca90](https://github.com/zavudev/sdk-typescript/commit/ebfca904272902cffa5be5eb3fbed428de0109e8))
* **api:** api update ([0cc6fcf](https://github.com/zavudev/sdk-typescript/commit/0cc6fcf3063a006094fdc9502d6bd58a9ec7220f))
* **api:** api update ([e20ee83](https://github.com/zavudev/sdk-typescript/commit/e20ee831bc1086e7d3b76a1c11d51f1a2be2d6a2))


### Chores

* **internal:** codegen related update ([08024f2](https://github.com/zavudev/sdk-typescript/commit/08024f2babdebbe509b36369128311f7ef0a5e96))
* **internal:** codegen related update ([0ca9682](https://github.com/zavudev/sdk-typescript/commit/0ca9682232e6e225ce7f60aa8a9fc32256d61f3d))
* **internal:** codegen related update ([4b3e287](https://github.com/zavudev/sdk-typescript/commit/4b3e2879e85d6d7ffd71da4190a72cd695c752b3))
* **internal:** codegen related update ([fa95076](https://github.com/zavudev/sdk-typescript/commit/fa95076ccf3d285f1cdfe16c152a163f166bd6e3))
* **internal:** codegen related update ([febb461](https://github.com/zavudev/sdk-typescript/commit/febb4612e728d4a38f92e4c148dd67b404570581))
* **internal:** codegen related update ([023e67e](https://github.com/zavudev/sdk-typescript/commit/023e67e19eb82b77599e36ea730f9f1588dba26c))
* **internal:** codegen related update ([efa6643](https://github.com/zavudev/sdk-typescript/commit/efa664321a0fad5eef0e5fb85597dae4e05e9338))
* **internal:** codegen related update ([a29697d](https://github.com/zavudev/sdk-typescript/commit/a29697d3accbe7f5f73b25adedfa6ed293fe9b66))
* **internal:** codegen related update ([07819d7](https://github.com/zavudev/sdk-typescript/commit/07819d7d51551255ca2d46c71a1b312506950f65))
* **internal:** codegen related update ([4ac9cbb](https://github.com/zavudev/sdk-typescript/commit/4ac9cbbfa7755e4b57565141b4a7e5ecf7a502ef))
* **internal:** codegen related update ([4d0b931](https://github.com/zavudev/sdk-typescript/commit/4d0b931f6a491a5b645798828564b878824c306c))
* **internal:** update dependencies to address dependabot vulnerabilities ([e9998cf](https://github.com/zavudev/sdk-typescript/commit/e9998cfe88df76ca2501615288ac24dc013a42c8))


### Refactors

* update sdk ([ce58a0b](https://github.com/zavudev/sdk-typescript/commit/ce58a0b85c12b78e9d1ce38cf933b3ffcb24114d))

## 0.28.0 (2026-03-08)

Full Changelog: [v0.27.0...v0.28.0](https://github.com/zavudev/sdk-typescript/compare/v0.27.0...v0.28.0)

### Features

* **api:** api update ([4b54f51](https://github.com/zavudev/sdk-typescript/commit/4b54f51fdf99624de67e12ecd0727d507e98874e))


### Bug Fixes

* **client:** preserve URL params already embedded in path ([e9d100c](https://github.com/zavudev/sdk-typescript/commit/e9d100c076bd0162c5d4a145f7a229abe5c75fd2))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([72d6adf](https://github.com/zavudev/sdk-typescript/commit/72d6adf8636b43a66fb590a4367dd3ab8fb90840))
* **internal:** codegen related update ([29a7dbb](https://github.com/zavudev/sdk-typescript/commit/29a7dbba38949a9cef7357de810747a7ab56582c))
* **internal:** codegen related update ([2635bff](https://github.com/zavudev/sdk-typescript/commit/2635bffe994691d654001e602bd2484afb7f5ca5))
* **internal:** use x-stainless-mcp-client-envs header for MCP remote code tool calls ([2346887](https://github.com/zavudev/sdk-typescript/commit/2346887f07640a65769530771c3d0a797ff58cb8))
* **mcp-server:** improve instructions ([f5b9882](https://github.com/zavudev/sdk-typescript/commit/f5b98825fc095fa82b01fc89978510d5d4a124cc))
* **mcp-server:** return access instructions for 404 without API key ([fb66d27](https://github.com/zavudev/sdk-typescript/commit/fb66d2704f1eb1bb4ab1b13096e9414eab7c6ae8))

## 0.27.0 (2026-03-01)

Full Changelog: [v0.26.1...v0.27.0](https://github.com/zavudev/sdk-typescript/compare/v0.26.1...v0.27.0)

### Features

* **api:** api update ([e6c20f9](https://github.com/zavudev/sdk-typescript/commit/e6c20f972e090e0c7cc1f22e942e777462f681ad))
* **mcp:** add an option to disable code tool ([991d55c](https://github.com/zavudev/sdk-typescript/commit/991d55cd16541bdfcfacd5eee76f10f12666ff47))


### Bug Fixes

* **mcp:** update prompt ([4c4d09b](https://github.com/zavudev/sdk-typescript/commit/4c4d09bd6fee0d42d4ab8f1ad12478df01044759))


### Chores

* **internal:** codegen related update ([b4ffdca](https://github.com/zavudev/sdk-typescript/commit/b4ffdca5ae98bdb1e374e8466537a00930b3cd56))
* **internal:** codegen related update ([5d6b2a7](https://github.com/zavudev/sdk-typescript/commit/5d6b2a756e0909228949bc976782f9d9ae117774))
* **internal:** fix MCP Dockerfiles so they can be built without buildkit ([1ff2dde](https://github.com/zavudev/sdk-typescript/commit/1ff2ddea064d2081bd2d77c1dc3925264abb676e))
* **internal:** fix MCP Dockerfiles so they can be built without buildkit ([3822643](https://github.com/zavudev/sdk-typescript/commit/382264390a5fb72d41549a7d83e16028afe76ac0))
* **internal:** move stringifyQuery implementation to internal function ([9d719e9](https://github.com/zavudev/sdk-typescript/commit/9d719e9cc948e886155300aef78426e0f7a751df))

## 0.26.1 (2026-02-25)

Full Changelog: [v0.26.0...v0.26.1](https://github.com/zavudev/sdk-typescript/compare/v0.26.0...v0.26.1)

### Bug Fixes

* **docs/contributing:** correct pnpm link command ([4534196](https://github.com/zavudev/sdk-typescript/commit/4534196bd6fe350fa3268ddcc528ef30f62e10c3))
* **mcp:** initialize SDK lazily to avoid failing the connection on init errors ([6c5970f](https://github.com/zavudev/sdk-typescript/commit/6c5970ffedd7bc6c9bf6fc125712c36decd4512f))


### Chores

* **internal/client:** fix form-urlencoded requests ([318e318](https://github.com/zavudev/sdk-typescript/commit/318e3186a1cd3a1414fb459f59e6c307a74bcfb3))
* **internal:** allow setting x-stainless-api-key header on mcp server requests ([f705818](https://github.com/zavudev/sdk-typescript/commit/f705818e1dd3fceac0e21505f5f314edb4ccb60e))
* **internal:** cache fetch instruction calls in MCP server ([771a481](https://github.com/zavudev/sdk-typescript/commit/771a4814e42c90d267abb61b3977704e59af2978))
* **internal:** make MCP code execution location configurable via a flag ([c08ad80](https://github.com/zavudev/sdk-typescript/commit/c08ad801c9fc43a45c41dcc686fafa830c851a38))
* **internal:** remove mock server code ([7858dae](https://github.com/zavudev/sdk-typescript/commit/7858dae0dadea2ada9a6ecc2ec048d640746e61c))
* **internal:** upgrade @modelcontextprotocol/sdk and hono ([823a1c7](https://github.com/zavudev/sdk-typescript/commit/823a1c70a0ce11e269f11b6c66e3068af3a57630))
* **internal:** upgrade pnpm version ([65809e4](https://github.com/zavudev/sdk-typescript/commit/65809e4de02bad31ad3cb92aff28129965b4b3a8))
* **mcp:** correctly update version in sync with sdk ([299fa19](https://github.com/zavudev/sdk-typescript/commit/299fa19d5926298751e9e1ba434babf3a83d2cae))
* update mock server docs ([b708ea2](https://github.com/zavudev/sdk-typescript/commit/b708ea2750d236122d59276013fac1a3237e800f))

## 0.26.0 (2026-02-16)

Full Changelog: [v0.25.0...v0.26.0](https://github.com/zavudev/sdk-typescript/compare/v0.25.0...v0.26.0)

### Features

* **api:** api update ([de13f06](https://github.com/zavudev/sdk-typescript/commit/de13f0628c0da131c73424746684965ed707b2a1))


### Chores

* **internal:** avoid type checking errors with ts-reset ([8cb1f61](https://github.com/zavudev/sdk-typescript/commit/8cb1f6161d7d8cff50bcabfe2182135b193ed48a))
* **internal:** improve layout of generated MCP server files ([98c958e](https://github.com/zavudev/sdk-typescript/commit/98c958eddd58b0459e6bbe110774b91092ea51c9))
* **internal:** improve reliability of MCP servers when using local code mode execution ([1b56f69](https://github.com/zavudev/sdk-typescript/commit/1b56f69dbf2db4aa1595ff2b07bc1da40c24d68f))
* **mcp:** forward STAINLESS_API_KEY to docs search endpoint ([824d986](https://github.com/zavudev/sdk-typescript/commit/824d986dff19a0bff2894b0fd8f88774da1cbc7f))

## 0.25.0 (2026-02-10)

Full Changelog: [v0.24.0...v0.25.0](https://github.com/zavudev/sdk-typescript/compare/v0.24.0...v0.25.0)

### Features

* **mcp:** add initial server instructions ([5018598](https://github.com/zavudev/sdk-typescript/commit/501859814b065d583f107dac3f31afce3fe085c2))


### Bug Fixes

* **client:** avoid removing abort listener too early ([dd4ee95](https://github.com/zavudev/sdk-typescript/commit/dd4ee9536c567cd02a504e511e20fd18a2b5267f))


### Chores

* **client:** restructure abort controller binding ([09455bc](https://github.com/zavudev/sdk-typescript/commit/09455bccc408f84ca22f1c0d85eff3a0ff7c5ec2))
* **internal:** add health check to MCP server when running in HTTP mode ([793f768](https://github.com/zavudev/sdk-typescript/commit/793f7687d459ce183a9b24d6bd135a8e2bc27054))
* **internal:** allow basic filtering of methods allowed for MCP code mode ([cac7fa3](https://github.com/zavudev/sdk-typescript/commit/cac7fa3265a691f1bcc700192dbbddae1dd334e7))
* **internal:** always generate MCP server dockerfiles and upgrade associated dependencies ([6fa977e](https://github.com/zavudev/sdk-typescript/commit/6fa977e344cac2b943d3b691101b4119feaf8d00))
* **internal:** fix pagination internals not accepting option promises ([66d7756](https://github.com/zavudev/sdk-typescript/commit/66d7756dede366ae2acc4ecfcbcf2a10f192edf0))
* **internal:** refactor flag parsing for MCP servers and add debug flag ([e704028](https://github.com/zavudev/sdk-typescript/commit/e704028ee8d8cfcc3cdb78e30a7d20d26555b127))
* **internal:** upgrade pnpm ([839c079](https://github.com/zavudev/sdk-typescript/commit/839c07987747c8c839be4f0b2eb3c8a6a266fee8))

## 0.24.0 (2026-02-04)

Full Changelog: [v0.23.0...v0.24.0](https://github.com/zavudev/sdk-typescript/compare/v0.23.0...v0.24.0)

### Features

* **api:** api update ([fbadff7](https://github.com/zavudev/sdk-typescript/commit/fbadff70ff321a78e095b93f7dcd48b4726e8eba))
* **api:** api update ([dc5ba67](https://github.com/zavudev/sdk-typescript/commit/dc5ba676658b08c3b3b8830b2752d583c6b61353))
* **api:** api update ([477adf0](https://github.com/zavudev/sdk-typescript/commit/477adf0473ca0095b5d5911e7e4b87083c1c5602))


### Bug Fixes

* **client:** avoid memory leak with abort signals ([5735c02](https://github.com/zavudev/sdk-typescript/commit/5735c02f063116e52db30b0d7242756b38fb9aae))
* **docs:** fix mcp installation instructions for remote servers ([894623c](https://github.com/zavudev/sdk-typescript/commit/894623ca341ae2964f20f8703d8061ee6b5b798f))
* **mcp:** allow falling back for required env variables ([6a7a2c4](https://github.com/zavudev/sdk-typescript/commit/6a7a2c4422b996f1951a917842e197cf55a74f3a))


### Chores

* **ci:** upgrade `actions/github-script` ([ed24164](https://github.com/zavudev/sdk-typescript/commit/ed241647245ffd2914f0680961237705abd71b3c))
* **client:** do not parse responses with empty content-length ([dbf5b3e](https://github.com/zavudev/sdk-typescript/commit/dbf5b3ea13581d22cbf5d077ff3215a72ac0b2e0))
* **internal:** codegen related update ([ea82acd](https://github.com/zavudev/sdk-typescript/commit/ea82acd40d044cbac90157f7919ad201e936e63a))
* **internal:** support oauth authorization code flow for MCP servers ([2997378](https://github.com/zavudev/sdk-typescript/commit/29973783540cf9beb5a87350ab1585ac04e0a848))
* **mcp:** up tsconfig lib version to es2022 ([0c0b186](https://github.com/zavudev/sdk-typescript/commit/0c0b1869b4604fcf8829c1471db786268add9edb))

## 0.23.0 (2026-01-21)

Full Changelog: [v0.22.0...v0.23.0](https://github.com/zavudev/sdk-typescript/compare/v0.22.0...v0.23.0)

### Features

* **api:** api update ([ba0d465](https://github.com/zavudev/sdk-typescript/commit/ba0d46537614eacc625b55f7d6436c5f3a7ef3ee))

## 0.22.0 (2026-01-17)

Full Changelog: [v0.21.0...v0.22.0](https://github.com/zavudev/sdk-typescript/compare/v0.21.0...v0.22.0)

### Features

* **api:** api update ([ec22306](https://github.com/zavudev/sdk-typescript/commit/ec2230616341b95434418a5038fc3ca509c090e3))


### Bug Fixes

* flag defaults ([80f91af](https://github.com/zavudev/sdk-typescript/commit/80f91afef3f4910409724b0620ff70dad789ddc2))


### Chores

* fix typo in descriptions ([c64ad8b](https://github.com/zavudev/sdk-typescript/commit/c64ad8b2bbbadfdb26b29432f22d077a153a5d1f))
* **internal:** codegen related update ([028bc2e](https://github.com/zavudev/sdk-typescript/commit/028bc2ea1525973c34a925843622a3fc72672a4c))
* **internal:** codegen related update ([cc94bab](https://github.com/zavudev/sdk-typescript/commit/cc94babbee657fe5841940b7c0296b74590760a4))
* **internal:** codegen related update ([ce51f3d](https://github.com/zavudev/sdk-typescript/commit/ce51f3dc02b1c0ada4af74882250a3787113153e))
* **internal:** update `actions/checkout` version ([c0470b0](https://github.com/zavudev/sdk-typescript/commit/c0470b089ed5c722d96c8413397a1e537e168504))
* **internal:** update lock file ([4c0a397](https://github.com/zavudev/sdk-typescript/commit/4c0a397726f962877644776478ab998d3f828fae))
* **internal:** upgrade babel, qs, js-yaml ([7025d85](https://github.com/zavudev/sdk-typescript/commit/7025d85191f481040de053832f44dba0c3c4b18b))
* **internal:** upgrade brace-expansion and @babel/helpers ([58ff4d1](https://github.com/zavudev/sdk-typescript/commit/58ff4d1ee184ff9b0bc9bb47a8226c8f12c2a217))
* **mcp:** add intent param to execute tool ([5f197f5](https://github.com/zavudev/sdk-typescript/commit/5f197f5d127818c28a1afe3cd2f703a73e7edee4))
* **mcp:** pass intent param to execute handler ([6c441e2](https://github.com/zavudev/sdk-typescript/commit/6c441e23a32f7c1e43c14f8af8809777fff46559))
* **mcp:** upgrade dependencies ([25b78ac](https://github.com/zavudev/sdk-typescript/commit/25b78ac6b55a14b067c3e1d42f6967e89fe9dff0))

## 0.21.0 (2026-01-13)

Full Changelog: [v0.20.0...v0.21.0](https://github.com/zavudev/sdk-typescript/compare/v0.20.0...v0.21.0)

### Features

* **api:** api update ([19fc098](https://github.com/zavudev/sdk-typescript/commit/19fc09872f452ebdf8b9ea49227c4f4b9914328d))
* **api:** api update ([5b42b7c](https://github.com/zavudev/sdk-typescript/commit/5b42b7c9f03767f1a8bb657c3f2c291c76abaf75))


### Chores

* **internal:** codegen related update ([24cf55e](https://github.com/zavudev/sdk-typescript/commit/24cf55e53c1e2d689aebf59f5182ff2355b69edd))
* **internal:** codegen related update ([e0ed170](https://github.com/zavudev/sdk-typescript/commit/e0ed170bd80403db215ce8adf3dff04c53e9a219))
* **internal:** codegen related update ([ec60130](https://github.com/zavudev/sdk-typescript/commit/ec601303611ca403935bcbc4130bc4da0a85b7d8))
* **internal:** codegen related update ([0928c76](https://github.com/zavudev/sdk-typescript/commit/0928c76ee86224157f9e55aad54b979d09559e44))

## 0.20.0 (2026-01-11)

Full Changelog: [v0.19.1...v0.20.0](https://github.com/zavudev/sdk-typescript/compare/v0.19.1...v0.20.0)

### Features

* **api:** api update ([e5c3b4d](https://github.com/zavudev/sdk-typescript/commit/e5c3b4d34c23e1252d67f64de605ba7280db9ea3))
* **api:** api update ([fb1693a](https://github.com/zavudev/sdk-typescript/commit/fb1693a109927bde36b0db5c4e4bd44ff9e885de))


### Bug Fixes

* **mcp:** update code tool prompt ([c3f0620](https://github.com/zavudev/sdk-typescript/commit/c3f0620c778358811906336ca9365750ba03638e))

## 0.19.1 (2026-01-08)

Full Changelog: [v0.19.0...v0.19.1](https://github.com/zavudev/sdk-typescript/compare/v0.19.0...v0.19.1)

### Bug Fixes

* **mcp:** correct code tool api output types ([b6b9d65](https://github.com/zavudev/sdk-typescript/commit/b6b9d654eb4c2f67a1664a5d628bead608308054))
* **mcp:** fix env parsing ([2d48dae](https://github.com/zavudev/sdk-typescript/commit/2d48dae22cc865ff835c7731284bdb6e033a4940))
* **mcp:** fix options parsing ([d3b9157](https://github.com/zavudev/sdk-typescript/commit/d3b91572a8ca1ff516a814aa5508e9b2f72bdfcf))


### Chores

* break long lines in snippets into multiline ([14d1c4d](https://github.com/zavudev/sdk-typescript/commit/14d1c4dd29717421f1199c1eaf5a476b3a7d66a9))
* **internal:** fix dockerfile ([35820d8](https://github.com/zavudev/sdk-typescript/commit/35820d8c6c0b9404e62974ca5a97fb8d46b0a7a0))


### Documentation

* prominently feature MCP server setup in root SDK readmes ([5d439e4](https://github.com/zavudev/sdk-typescript/commit/5d439e499c6aa2e169537dd50116fbd79ec72862))

## 0.19.0 (2026-01-01)

Full Changelog: [v0.18.0...v0.19.0](https://github.com/zavudev/sdk-typescript/compare/v0.18.0...v0.19.0)

### Features

* **api:** api update ([6d57fff](https://github.com/zavudev/sdk-typescript/commit/6d57fffac9d4c7fcab138fba8a73a383c43531b6))


### Chores

* configure new SDK language ([c82f8fd](https://github.com/zavudev/sdk-typescript/commit/c82f8fd9a3a787c2db972c18e21adac8ecb462fb))

## 0.18.0 (2025-12-28)

Full Changelog: [v0.17.0...v0.18.0](https://github.com/zavudev/sdk-typescript/compare/v0.17.0...v0.18.0)

### Features

* **api:** manual updates ([9cebff1](https://github.com/zavudev/sdk-typescript/commit/9cebff105b8972df22eb36990fda602fb80791c2))

## 0.17.0 (2025-12-25)

Full Changelog: [v0.16.0...v0.17.0](https://github.com/zavudev/sdk-typescript/compare/v0.16.0...v0.17.0)

### Features

* **api:** api update ([9203e11](https://github.com/zavudev/sdk-typescript/commit/9203e11ab3153581f89eb87c05e3199dfbb72dbc))

## 0.16.0 (2025-12-21)

Full Changelog: [v0.15.1...v0.16.0](https://github.com/zavudev/sdk-typescript/compare/v0.15.1...v0.16.0)

### ⚠ BREAKING CHANGES

* **mcp:** remove deprecated tool schemes
* **mcp:** **Migration:** To migrate, simply modify the command used to invoke the MCP server. Currently, the only supported tool scheme is code mode. Now, starting the server with just `node /path/to/mcp/server` or `npx package-name` will invoke code tools: changing your command to one of these is likely all you will need to do.

### Features

* **api:** api update ([8698960](https://github.com/zavudev/sdk-typescript/commit/86989608ac8890f7b8d948d4dd93c92a41b855b5))


### Chores

* **mcp:** remove deprecated tool schemes ([afc243c](https://github.com/zavudev/sdk-typescript/commit/afc243c8b7c7820bc86d417b5112a42420212603))

## 0.15.1 (2025-12-18)

Full Changelog: [v0.15.0...v0.15.1](https://github.com/zavudev/sdk-typescript/compare/v0.15.0...v0.15.1)

### Bug Fixes

* **mcp:** pass base url to code tool ([e49787d](https://github.com/zavudev/sdk-typescript/commit/e49787d3208eb9ee6bdb803457ef45a5d3b40a69))

## 0.15.0 (2025-12-17)

Full Changelog: [v0.14.0...v0.15.0](https://github.com/zavudev/sdk-typescript/compare/v0.14.0...v0.15.0)

### Features

* **api:** api update ([3723e12](https://github.com/zavudev/sdk-typescript/commit/3723e12157665af2495fd4218a160a8222786955))
* **api:** whatsapp profile ([86dd444](https://github.com/zavudev/sdk-typescript/commit/86dd4440417427868e999348aa6a14a83fb1396f))

## 0.14.0 (2025-12-16)

Full Changelog: [v0.13.0...v0.14.0](https://github.com/zavudev/sdk-typescript/compare/v0.13.0...v0.14.0)

### Features

* **api:** add submit template ([898c01f](https://github.com/zavudev/sdk-typescript/commit/898c01fa04bfd8d51a1439d4e521b02f90dd40f8))
* **api:** api update ([57d8669](https://github.com/zavudev/sdk-typescript/commit/57d86695a95475e658c4368a37efeadf4d66d6c7))
* **api:** api update ([429f973](https://github.com/zavudev/sdk-typescript/commit/429f973230d75b9dc9509a7cef172cae0b9e7c44))

## 0.13.0 (2025-12-16)

Full Changelog: [v0.12.0...v0.13.0](https://github.com/zavudev/sdk-typescript/compare/v0.12.0...v0.13.0)

### Features

* **api:** api update ([3bf685a](https://github.com/zavudev/sdk-typescript/commit/3bf685a9b7d55c346ae6a2857bcf1ae62efabf50))
* **api:** api update ([41c88d5](https://github.com/zavudev/sdk-typescript/commit/41c88d584c7ec7cdac7b97d76bff182336330e75))
* **api:** api update ([9c11162](https://github.com/zavudev/sdk-typescript/commit/9c11162c6906beabfb43e28c946f04e8a7eb6c95))


### Bug Fixes

* **mcp:** add client instantiation options to code tool ([702068f](https://github.com/zavudev/sdk-typescript/commit/702068fe41a88d458baffb9f06dbc1dfc5bc535a))

## 0.12.0 (2025-12-10)

Full Changelog: [v0.11.2...v0.12.0](https://github.com/zavudev/sdk-typescript/compare/v0.11.2...v0.12.0)

### Features

* **api:** api update ([23ac0cd](https://github.com/zavudev/sdk-typescript/commit/23ac0cd1e0d6c13372d6d01b1ebc772c000e386f))
* **api:** manual updates ([798747b](https://github.com/zavudev/sdk-typescript/commit/798747b207400b4e9ecc95ca7dbdcb4500e2f31f))

## 0.11.2 (2025-12-09)

Full Changelog: [v0.11.1...v0.11.2](https://github.com/zavudev/sdk-typescript/compare/v0.11.1...v0.11.2)

### Chores

* **internal:** configure MCP Server hosting ([dd376af](https://github.com/zavudev/sdk-typescript/commit/dd376af9117fa01c2302ab8f2e994a03d56faa56))
* **internal:** unconfigure MCP Server hosting ([bacab00](https://github.com/zavudev/sdk-typescript/commit/bacab002ae940526ac7382c8d05676940e8634e8))

## 0.11.1 (2025-12-09)

Full Changelog: [v0.11.0...v0.11.1](https://github.com/zavudev/sdk-typescript/compare/v0.11.0...v0.11.1)

### Chores

* **internal:** escape package name in pnpm workspace file ([253f8d7](https://github.com/zavudev/sdk-typescript/commit/253f8d76669e1def0970d4ae2326808d9b3dbacd))

## 0.11.0 (2025-12-08)

Full Changelog: [v0.10.0...v0.11.0](https://github.com/zavudev/sdk-typescript/compare/v0.10.0...v0.11.0)

### Features

* **api:** phone numbers api ([87b85f0](https://github.com/zavudev/sdk-typescript/commit/87b85f07abff0354364c9b896b92c75a7141b3aa))

## 0.10.0 (2025-12-05)

Full Changelog: [v0.9.0...v0.10.0](https://github.com/zavudev/sdk-typescript/compare/v0.9.0...v0.10.0)

### Features

* **mcp:** add typescript check to code execution tool ([96a7f31](https://github.com/zavudev/sdk-typescript/commit/96a7f31ffb3ccf64bdc23e7cccfca6d253e7ddad))


### Chores

* use latest @modelcontextprotocol/sdk ([8bc5bc1](https://github.com/zavudev/sdk-typescript/commit/8bc5bc1fd79385e8e3d7cd8526c2ac7d612ffc1e))

## 0.9.0 (2025-12-05)

Full Changelog: [v0.8.0...v0.9.0](https://github.com/zavudev/sdk-typescript/compare/v0.8.0...v0.9.0)

### Features

* **api:** fix other issues ([5752dcc](https://github.com/zavudev/sdk-typescript/commit/5752dcc208dd17fa8fd6fe6b21b0b88e666be052))

## 0.8.0 (2025-12-05)

Full Changelog: [v0.7.0...v0.8.0](https://github.com/zavudev/sdk-typescript/compare/v0.7.0...v0.8.0)

### Features

* **api:** manual updates ([e024219](https://github.com/zavudev/sdk-typescript/commit/e024219469be4a16fd2dbeee2a9ecfbe3e7490ff))

## 0.7.0 (2025-12-05)

Full Changelog: [v0.6.0...v0.7.0](https://github.com/zavudev/sdk-typescript/compare/v0.6.0...v0.7.0)

### Features

* **api:** fix pagination ([fa34b2f](https://github.com/zavudev/sdk-typescript/commit/fa34b2f9c4f8ca148a630b0bb42ea57c73df587b))


### Chores

* configure new SDK language ([9f97f81](https://github.com/zavudev/sdk-typescript/commit/9f97f81d838e9360912f5a62008e476c3ff7f1e6))
* **internal:** configure MCP Server hosting ([ec1a962](https://github.com/zavudev/sdk-typescript/commit/ec1a9620360218539933a3651df5c3af86759668))

## 0.6.0 (2025-12-04)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/zavudev/sdk-typescript/compare/v0.5.0...v0.6.0)

### Features

* **api:** api update ([4e8450e](https://github.com/zavudev/sdk-typescript/commit/4e8450ed370b37b477f8e691b1e3a15babf5df9e))

## 0.5.0 (2025-12-04)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/zavudev/sdk-typescript/compare/v0.4.0...v0.5.0)

### Features

* **api:** update api docs ([870a1b2](https://github.com/zavudev/sdk-typescript/commit/870a1b2931be36ea517a8925702f786d9ca7e05e))

## 0.4.0 (2025-12-04)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/zavudev/sdk-typescript/compare/v0.3.0...v0.4.0)

### Features

* **api:** api update ([041f967](https://github.com/zavudev/sdk-typescript/commit/041f9678c27400019f67590bc9b3f3a17a9e5b1d))

## 0.3.0 (2025-12-04)

Full Changelog: [v0.2.0...v0.3.0](https://github.com/zavudev/sdk-typescript/compare/v0.2.0...v0.3.0)

### Features

* **api:** manual updates ([a9591a3](https://github.com/zavudev/sdk-typescript/commit/a9591a3b6d8d284fe59762a194c4b2f934307e96))

## 0.2.0 (2025-12-04)

Full Changelog: [v0.1.0...v0.2.0](https://github.com/zavudev/sdk-typescript/compare/v0.1.0...v0.2.0)

### Features

* **api:** manual updates ([c6cf7f4](https://github.com/zavudev/sdk-typescript/commit/c6cf7f4e07d6af90f555334297f2ce4fe0d8ee6f))

## 0.1.0 (2025-12-04)

Full Changelog: [v0.0.1...v0.1.0](https://github.com/zavudev/sdk-typescript/compare/v0.0.1...v0.1.0)

### Features

* **api:** manual updates ([3475ec1](https://github.com/zavudev/sdk-typescript/commit/3475ec15d5ee7d30076322791c4a8c331c697ba4))
* fixes ([b89ce42](https://github.com/zavudev/sdk-typescript/commit/b89ce42cc31eda8493b8ac760abd23a9741dabe4))


### Chores

* sync repo ([38e00cb](https://github.com/zavudev/sdk-typescript/commit/38e00cbf7e60cbfd97a310f05503df9cdbe44ff2))
* update SDK settings ([4694bbd](https://github.com/zavudev/sdk-typescript/commit/4694bbde31526ff2cd46211c4ca0823b598ddb5d))
