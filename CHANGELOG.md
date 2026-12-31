# Changelog: Vectros API & SDKs

The Vectros API and its official SDKs, **TypeScript** (`@vectros-ai/sdk`),
**Python** (`vectros`), and **Java** (`ai.vectros:vectros-sdk`), share one version
line and this changelog. The SDKs are generated from the OpenAPI surface, so a
release moves the API and all three SDKs together. This file is the canonical
source (maintained alongside `sdk-version.txt`); the publish pipeline copies it
into each SDK package + mirror **and the `vectros-api-spec` repo**.

This project adheres to [Semantic Versioning](https://semver.org).

## 1.1.0 — 2026-12-30

### Added

- **Documents: text from scans and images (`ocr`).** A scanned PDF, or a JPEG, PNG or TIFF image, that you upload to a new
  searchable document is now read with OCR, and its text becomes searchable. A document that is only stored (`indexMode` `NONE`)
  is read only when you set `ocr` to `on`; you can then get its text, but not search it. In a PDF that has text on some pages,
  only the scanned pages are read; pages with their own text are extracted as before, without an OCR charge. Each page read is
  charged 0.5 credits, blank pages included; a page that could not be read is not charged. Set `ocr` to `on` or `off` on
  `POST /v1/documents/upload`, or as the default of a document type. With `storeText: false`, and for public media, files are
  not read with OCR. Documents created before 1.1.0 stay `off`, also when you upload to them again; to have such a file read,
  upload it as a new document. The data model reference lists the limits. OCR reads printed text in almost 40 languages, and
  handwriting in English only. Pages that are read are charged even when the language is not supported, so set `ocr` to `off`
  for such files. Documents report `ocr`, `textSource`, `ocrConfidence` and `ocrLowConfidenceWordRatio`. On documents whose
  `ocr` is `on`, the `filters` of `POST /v1/search` can use `textSource` and `ocrConfidence`, for example
  `{"ocrConfidence": {"$lt": 0.8}}`. The results that `POST /v1/rag` reports, and the `document_context` event of
  `POST /v1/documents/{id}/ask`, carry `textSource` and `ocrConfidence`. `extraction.outcome` has three new values:
  `NO_TEXT_AFTER_OCR`, `OCR_FAILED` and `OCR_NOT_FUNDED`.
- **`indexCoverage` shows when search covers only part of a file's text.** Search results, RAG `search_results` entries and
  document reads carry `FULL` or `PARTIAL`; a `PARTIAL` document usually has `indexCoverageReason` saying why. Scanned pages
  that were not read do not make a document `PARTIAL`: see `ocr` and `extraction.outcome`. Values may be added; treat a value
  you do not know as `PARTIAL`.
- **Conditional set: `POST /v1/records/{id}/set-if` (`setRecordIf`), and `vectros.records.setIf` in scripts.** Sets fields of a
  record only if every condition in `where` holds at that moment, for example to claim a job so that only one worker gets it. It
  needs the scopes to update and to read the record. A searchable or filterable field can be set only on a record that is not in
  the search index (`indexMode` `NONE`). Charged as a record update. If the
  outcome cannot be confirmed, the answer is `500` `SET_IF_OUTCOME_UNKNOWN`: read the record before you try again with a new
  `Idempotency-Key`. Agents get it as the `vectros_records_set_if` tool.
- **Conditional delete: `POST /v1/records/{id}/delete-if` (`deleteRecordIf`), and `vectros.records.deleteIf` in scripts.**
  Deletes a record only if every condition in `where` holds at that moment, for example to discard a draft only while it is
  still a draft. It needs the scopes to delete and to read the record. Charged as a record delete. If the outcome
  cannot be confirmed, the answer is `500` `DELETE_IF_OUTCOME_UNKNOWN`: read the record before you try again with a new
  `Idempotency-Key`. Agents get it as the `vectros_records_delete_if` tool.
- **`vectros.records.check` in scripts.** Saves the script's writes only if a record it does not write still meets the conditions in
  `where`, for example that a parent has not moved since the script read it. Each check costs 0.01 credit, plus 0.0005 credit for each started KB
  of the stored record above 4 KB (rounded down to a whole milli-credit), and does not use the read allowance; it is in `credits.breakdown.records`. A run whose condition does not
  hold fails with the new category `CHECK_CONDITION_NOT_MET`.
- **`retryable: true` on `vectros.records.setIf` and `vectros.records.check`.** A condition that does not hold then fails the run with
  `CONCURRENT_MODIFICATION`, which a trigger rule runs again. The default stays final.
- **Errors of `vectros.http.request` have `status`, `errorCode` and `retryable`**, so a script can decide what to do without
  reading the message.
- Script destinations can sign in with a signed JWT (`oauth2_private_key_jwt`), using a private key stored as a `signing_key`
  secret. Both OAuth 2.0 kinds can send an `audience` in the token request (`tokenAudience`).
- A script destination can name the Vectros API (`api.vectros.ai`), so a script in one app context can call another app context
  with a key of that context.
- **`cause` in `GET /v1/trigger-failures`, the `trigger.failed` webhook and the `409` of `POST /v1/scripts/execute`.** It tells
  a write conflict from the script's own `vectros.retry`. In the failure list and the webhook it also names why an outbound
  call was refused.
- **Start a failed trigger run again.** `POST /v1/trigger-failures/{id}/rerun` runs a failed `CREATE` rule again on the record as
  it is now, once its cause is fixed. It needs `triggers:u` and permissions that cover the rule's
  own. A start is tried once and costs 0.06 credits, plus the run.
- **Trigger rules can run on a schedule.** `POST /v1/triggers` accepts `schedule` (`cron` and `timezone`) instead of
  `firingSource`: send exactly one of the two. Such a rule also needs `principalId` and an empty `fields` list, and its runs
  must be at least 5 minutes apart. The script receives `input.event` (`"SCHEDULE"`), `input.scheduledTime` and
  `input.timezone`. `paused` stops such a rule without deleting it, and responses show `nextRunAt` while it is not paused. An app
  context can have 50 such rules, and each environment (live or test) 200; paused rules count. After an outage a rule runs once, for the latest time missed in the last 24 hours. The platform pauses a scheduled rule after 100
  runs in a row are refused because its script, service user or permissions can no longer be used; `pausedReason` says why. In
  `GET /v1/trigger-failures`, a failed run of such a rule has `scheduledTime`, the time it was for, and no `schemaId`, `event`
  or `recordId`.
- **Migrations: run one of your scripts over the records a type already has.** `POST /v1/migrations` starts one: the platform
  walks the schema's records in the background and hands them to the script in batches of 1 to 25 as `input.records`. Everything
  a batch writes is saved together or not at all, and a change is never saved or charged twice by a retry or a resume. A dry run
  saves nothing, but running the script is charged. It runs over 100 records unless you set `dryRunRecords`.
  One migration can run per type in an app context, and two at a time in each environment.
  `POST /v1/migrations/{id}/stop` and `/resume` stop one and go on from the same place; `GET /v1/migrations/{id}` has the status
  and counts, and `/failures` lists the records the script could not finish with. An `Idempotency-Key` on the start makes a
  retry safe. New scopes: `migrations:c`, `migrations:r` and `migrations:u`. In the SDKs: `client.migrations`. A script version
  cannot be deleted while a migration runs it (`409`).
- **`actingVia.kind` can be `migration-run`** in the version history, for a change a migration made.
- **A `writePolicy` entry can admit a script version on the `migration` path**, for any migration that runs that version.
- **Agents can run Python in a code sandbox.** An agent that lists the new tools `vectros_code_run`, `vectros_code_task`,
  `vectros_code_stage` and `vectros_code_read` can run code in the run's own sandbox, which has no network access, over data copied
  from the tools the agent reads with. It costs 1 credit per 100 seconds that the sandbox exists, for at most 10 minutes a run.
- **Agents: `providerAlias` runs an agent on your own model provider.** Set it on `POST /v1/agents` or `PUT /v1/agents/{id}`, with `model` as the provider's own model id. Every model call of a run then goes to that provider with your key, carrying the run's conversation so far, tool results included. An owner must first sign version 3 or later of the provider waiver and, for an account that holds a Business Associate Agreement with Vectros, attest on the provider configuration. Such an agent cannot have a `budget` or use `rag_ask`.
- **Version 3 of the bring-your-own model provider waiver is published.** It also covers agent runs, which need it. Earlier versions stay in force for chat, RAG and document-ask calls for tenants that signed them.
- **New model: Claude Sonnet 5.6** (`claude-sonnet-5-6`), on Starter and up, at the same rates as Claude Sonnet 5.5. It ignores
  `temperature`, refuses a conversation that ends with an `assistant` message (`400`), and can also run agents.
- **Hosted MCP connectors: recent sign-in outcomes.** `GET /v1/connectors/{connectorId}/sign-ins` returns when a sign-in through a connector was last sent to the identity provider, came back and completed, and when each kind of problem last happened, over the past 30 days. It takes a root API key or the provisioning capability, and names no member.
- **Browser keys that require a signed token: `tokenMode`.** Issue a browser key with `tokenMode: "required"` on
  `POST /v1/admin/public-keys` and it returns a `tokenSecret`. Your server signs a short-lived JWT for each visitor, and every
  request with that key must carry it in the `X-Vectros-Public-Token` header. This applies to that key alone: any other active
  key of the app context that does not require tokens still reads the public views without one, so revoke those. A token can
  narrow what a visitor reads, by record type and field value, and it sets the identifier used for the per-visitor rate limit.
  Answers to these keys are never cached. Keys now return `tokenMode`, `off` or `required`. New error codes:
  `PUBLIC_TOKEN_REQUIRED`, `PUBLIC_TOKEN_INVALID`, `PUBLIC_TOKEN_EXPIRED` and `PUBLIC_TOKEN_TYPE_NOT_ALLOWED` (`403`), and
  `PUBLIC_TOKEN_FILTER_INVALID` (`400`).
- Issuer registrations accept `authorizedParties`, the client ids allowed to request tokens. Self-signup with Google needs
  `restrictedToDomain` or `authorizedParties`. With personal Microsoft accounts it needs `authorizedParties`. GitHub Actions and
  gitlab.com cannot have self-signup.
- **Erasure requests: `retainedRows`.** Choose before you erase: after the subject's identity is deleted, you can no longer send
  a request to clear these items. `POST /v1/erasure-requests` takes `retainedRows`, for the items an erasure keeps because
  another owner also owns them. `keep` (the default) leaves them unchanged. `clearAttribution` removes the subject as an owner;
  the content and version history are kept. A cleared item has no owner in that dimension, so a credential whose `dataScope`
  allows such items can then read it and, if its scope allows, change it. Clearing is an update, so it can run your update
  triggers. It is charged at the usual write fee for an update, and a searchable record or document is also indexed again at the
  usual indexing fee. An item whose only other owner is erased or being erased too is left unchanged. The result summary and the
  deletion certificate report the counts. For accounts your users delete themselves, the account owner makes the same choice in
  the developer portal.
- **Erasure requests accept an `Idempotency-Key`: `POST /v1/erasure-requests` (`createErasureRequest`).** A request sent again
  with the same key within 24 hours gets the first answer, with the same `requestId`, and starts no second erasure. The same key
  with a different body is refused with `422` (`errorCode` `IDEMPOTENCY_KEY_REUSED`). A repeat sent while the first request is
  still being processed is refused with `409` (`IDEMPOTENCY_IN_PROGRESS`).
- Lists, counts of records, the batch read of records and searches have a new optional field `incompleteReasons`. Lists,
  counts, the batch read and the `search_results` event of `/v1/rag` also have `incompleteResults`, which search already had.
  `incompleteReasons` is `memberships_limited` when a person has more memberships than one request reads; a `403` or `404` for that
  person carries it too. With `requireComplete: true`, a search or RAG call for that person is a `400` `MEMBERSHIPS_LIMITED`. On
  search and RAG, `incompleteResults` can also have another cause: see *Changed*.
- **`POST /v1/records/batch` has a new item code, `namespace_registration_unreadable`** (status `conflict`). Retrying does not help;
  the data model reference says what to do.
- **Usage report: new lines.** `GET /v1/usage` has a new `ocr` section (`pages`, `credits`, `creditsMilli`), and
  `credits.breakdown` adds these lines, each also as an exact `Milli` value: `ocr`; `agentRuns` and `codeSandbox`;
  `inferenceFees` (the platform fee of chat, RAG and document-ask calls); `principalBurst` and `principalUsage` (the opt-in
  per-principal burst limit and usage tracking). The charges for agent runs, inference fees and the per-principal options were
  already in `credits.used`; their prices do not change. For inference fees and the per-principal options, charges from before this
  release are in `credits.used` only.

### Changed

- **Public views: `publishWhen` on a `number` field now takes effect.** Until now, records whose number was listed stayed
  private. With `mode: record` they become public with this release, with `mode: projection` when they are next saved. That
  field can no longer be changed with an increment, also on a record of a variant.
- **Erasing a person now charges for what it deletes.** Each record or document the erasure deletes, and the person's own user or
  entity, is charged like any other delete. The same applies when an app user deletes their own account. Closing a whole account stays
  free.
- **When users delete their own account (`POST /v1/me/erasure`), their identity record is now deleted too**, unless they still
  have access or data in another app context or are an owner of the account. Before users
  delete their accounts, choose in the developer portal what happens to shared data and version history. Once the record is
  deleted, no erasure request can change it.
- **You can request an erasure when your account is over its monthly credit limit.** Before, `POST /v1/erasure-requests` was refused
  with `402`.
- **An erasure request also deletes the script errors about the records it deletes.** `POST /v1/erasure-requests` now removes
  their entries on `GET /v1/trigger-failures` and `GET /v1/migrations/{id}/failures`, and the stored copies of their
  `trigger.failed` webhook deliveries; one still waiting to be sent is not sent. Script errors from before this release are not
  found by the request; they expire within 30 days. If a `DELETE` trigger fired by the erasure fails, its entry and its
  `trigger.failed` event leave out the record and the error text.
- **An erasure no longer withdraws exports of the whole account or of an app context.** They finish and stay available for their
  normal 7 days, whatever is erased while they run. The same applies when you delete an app context. Such an export can still
  hold the erased data, so delete your own copies when you no longer need them. An erasure still withdraws the erased person's
  own exports.
- **A backfill and its dry run are charged for the records they check:** 4 credits per 10,000 records, plus 1 for each range
  lookup or lookup past the first 7 (see the pricing page for large records). This is on top of the charge for each record a
  backfill changes. A dry run stops at your monthly credit limit too, and its `credits` include the check of the backfill it
  prices.
- **A backfill now starts about 90 seconds after the request.** Allow for this in a script that waits for one. The wait makes
  sure that records saved in the meantime are covered too. A dry run still
  starts at once.
- **A backfill can be run again.** Name the work in `kinds` and every record is checked again, even when the schema owes
  nothing.
- **Search and RAG: a range filter with a text bound works in keyword search only.** A `SEMANTIC` search with one is refused with a
  `400`. A `HYBRID` search answers from its keyword part, with `degraded: true`, at the price of a text search, or with a `400` if
  you send `requireComplete: true`. A bound on a `date` or `instant` field is not a text bound when you send `typeName`. There, a
  year, a month, an hour or a minute means its start in UTC: `{"$lte": "2024-01"}` ends at the start of January.
- **Search and RAG: results are checked against the stored records and documents.** A result now shows the title and fields that the
  record or document has at that moment. One that was just deleted, or changed so that it no longer matches your filters, is left out. If
  its text has changed since it was indexed, the result can come without a passage until the new text is indexed. `incompleteResults: true`
  can now appear on any search with filters, and on `POST /v1/rag`: some possible results could not be checked against the filters.
  With `requireComplete: true`, such an answer is a `503`. If the stored records and documents cannot be read, the call is a `503`
  too, with `Retry-After`. The search is not charged in either case.
- **Public search: checked against the stored records.** A public search now checks each result against the record as it is
  stored at that moment. A record that was just unpublished or deleted is left out, and it no longer takes up a place in the
  page. If the stored records cannot be read, the search answers `503` and is not charged.
  `incompleteResults: true` can now appear on any public search, including one in order of relevance: some matches may be
  missing from the page. A flagged page with no results is not billed.
- **Search: a new way to get the next page.** On `POST /v1/search` and `GET /v1/public/search`, get the next page by adding the
  number of results you received, not `limit`, to `offset` (at most 200). Stop when `hasMore` is `false` or a page has no
  results.
- **Searches over large inline payloads can use reads.** A search now reads the inline payloads of its possible results. The
  first 1 MB is included (2 MB for a public search). Each further started 1 MB counts as two reads and, for direct and public
  searches, as one request in the per-minute limit. The text of documents never counts. A search that `requireComplete`
  refuses still counts these requests in the per-minute limit, but uses no reads. If a search engine was down, it counts neither.
- **Public search limits now depend on your plan.** Each tenant can run up to this many public searches at the same time: Free 5,
  Starter 10, Pro 20, Scale 30, Enterprise 40. Until now it was 20 for every tenant.
- **A run that goes over its limits for outbound calls ends as `RESOURCE_LIMIT_EXCEEDED`**, when the script does not catch the
  error. A trigger no longer runs it again, and it is charged like other runs. `POST /v1/scripts/execute` answers `400`; it was
  `429`.
- **An `http` call to a host name that cannot be found now fails with `502` instead of `400`.** Every failed connection now
  answers the same way.
- **A refusal by a destination's token endpoint ends the run as `SCRIPT_ERROR` with the reason**, when the script does not catch
  the error. It was `INTERNAL_ERROR`. It is charged like other runs, and a trigger no longer runs it again by itself, also when
  the token endpoint is down for a short time: call `vectros.retry` for that. `POST /v1/scripts/execute` answers `400`; it was
  `500`.
- **A script whose `requireComplete` search is refused now says why.** If the search matched too much or could not check every
  item, the run ends as `SCRIPT_ERROR` with the search's message. If a limit cut the search short, it ends as `RATE_LIMITED`,
  and a trigger tries it again. Before, both ended as `INTERNAL_ERROR`. If the cause is on our side, it still ends as
  `INTERNAL_ERROR`.
- **Records: an increment is charged on the record's size after the change.** It was charged on the size before it, so an
  increment that moved a record across the size surcharge could be charged slightly too little or too much.
- **A script that deletes an item something else deletes at the same moment is now refused.** The run ends with `409`
  `CONCURRENT_MODIFICATION` and saves nothing; a trigger runs again.
- **The arrival of an uploaded file now raises the document's version**, so an update with an `expectedVersion` read before it
  gets a `409` `VERSION_CONFLICT`. Read the document again and retry with its current version.
- **A document's `lastModified` now also moves** when its image is attached, detached, held or shown, and when its file arrives.
- **A deleted document now always leaves a deletion marker.** This includes a document without a type, or of a type without
  history. The marker holds ids, owners and the time, never content, and follows your retention setting. In a script, deleting
  such a document now counts as at least 2 toward the script's limit of 100, so one script can delete about 48 of them
  instead of about 97. Deleting a whole app context or account leaves none.
- **Documents: search filters on `textSource`, `ocrConfidence` and `ocrLowConfidenceWordRatio` no longer match your own payload
  values.** If a document's payload has an undeclared key with one of these names, its value is still stored, but search no longer
  indexes it as a filter. To filter on it, rename the key.
- **Documents: when new text cannot be stored, the update now fails with a `503`, nothing changes, and you can send it again.** Until
  now it could answer `200` without storing the text. In a script or a trigger, the whole run fails and writes nothing;
  `POST /v1/scripts/execute` answers `500` `INTERNAL_ERROR`, and you can send it again.
- **With `storeText: false`, a file's extracted text is now also deleted when it is too long to be indexed, or when the document is archived before it was indexed.** `getDocumentText` then answers `404`. The original file stays, and restoring an archived document reads its text again.
- **Token exchange: an invitation is accepted only where the person has an access profile.** An exchange with an `invite_token`,
  through a registration of an app context in which the invited person has no access profile, is refused with `403` and the
  invitation stays open. Before, that exchange was refused too, but it accepted the invitation. To migrate: create the access profile before the person's first sign-in, or send the exchange through a
  registration of the invitation's own app context. If you create the profile after a refused sign-in, send the `invite_token`
  again.
- **Token exchange: when a live and a test registration of your account both match a token, the live one is used.** A sign-in
  through a hosted MCP connector uses the registration of the connector's own environment. A user who exists only in your test
  environment is a first-time user in live: the answer is `403`, unless an invitation or a self-signup policy of the live
  registration applies. To keep the environments apart, use a distinct `audience` for each. While the live registration is
  suspended, a test registration that matches the same token is not used in its place: the exchange answers **403**. A sign-in
  through a hosted MCP connector of the test environment is not affected.
- A person can have at most 1,000 membership records in one namespace, and at most 20 for the same value, such as `team:eng`.
  A record past a limit is refused with a `409` `MEMBERSHIP_LIMIT_REACHED`. Records that are already there stay.
- Lookups by the field that names a membership's person: a membership that is given another person or another namespace value
  now stands at the time of that change, not at its creation time, in the default order. `createdAt` does not change.
  Memberships changed before this release keep their place.
- **Access profiles: `roleId` and `roleIds` can be sent together when both name the same one role**, so a profile you read can be
  sent back as it is.
- **A role that exceeds your own scope is now always refused with `403`** (before, it could be a `400`). This applies to trigger rules, access profiles,
  invitations and scoped API keys that use such a role. The answer does not show what the role contains.
- **A delete checks your permission again if the resource changes while it runs.** This applies to `DELETE` on records,
  documents, entities, folders, schemas, scripts and trigger rules. If you may no longer delete it, nothing is deleted: the
  answer is `404` if you can no longer reach it, or `403` if a write policy or another rule refuses the delete. A resource that
  keeps changing always answers `409`: nothing was deleted, so retry the request.
- **Version history: keep paging until `nextCursor` is null.** With a credential that is not shown every entry, a page can now hold
  fewer entries than usual, or none, while `nextCursor` is set.
- **`GET /v1/users` and `POST /v1/users/lookup` by a schema field: keep paging until `nextCursor` is null.** With a credential confined to one app context, a
  page can now hold fewer users than `limit`, or none, while `nextCursor` is set.
- **A republish of public copies can also write a published record itself, once and free of charge.** Lists and lookups then
  return the view's `fields` for a record whose payload is in secondary storage (`payloadExternalized` is true). The write
  raises `version` by one. A `PUT` that omits a field added this way needs `allowClear: true`.
- **A published record is not public while its public fields are too large** for its public copy (at most 256 KB) or for the
  record's primary storage. A republish counts it in `oversize`. A record that is not published can be saved with such
  fields; the save that publishes it is refused.
- **A republish also starts when a variant (`basedOn`) gains or loses one of the public view's `fields`.** Each copy it
  changes is billed as a record write, as before.
- **Public media accepts larger images:** up to 65 megapixels (was 40) and 25 MiB (was 10 MiB). The new file size limit also
  applies to a type that sets no `maxBytes`; to keep the old one, set `maxBytes` to 10485760. The price per MB is unchanged.
  A JPEG with more than 30 progressive scans is refused as `UNDECODABLE`.
- **`GET /v1/admin/export/{id}` answers only for exports started with `POST /v1/admin/export`.** For a person's own export it
  answers `404`, and a `409 EXPORT_ALREADY_RUNNING` caused by one has no `exportJobId`.
- **An export whose only gap is a file that was never uploaded, or an image that was rejected, is now `complete: true`.** The
  file is still listed in the manifest.
- **In agent runs, `list_schemas` returns a short index of your types;** with `params.recordType` it returns the full definition of one
  type. Before, the answer could be refused with a `413` in an app context with many types.
- **Agent runs: a tool call in progress may now finish, for up to about 45 seconds, also when the run reaches its time limit or its
  client disconnects.** The call and that time are billed. Allow for it in a client that waits for a run.
- **Agent runs: more runs whose prompt is too long for the model now end with `CONTEXT_WINDOW_EXCEEDED`.** They ended with
  `MODEL_ERROR` before.
- **An agent run that a fault on our side ends before it did any work is not charged.**
- **A model your plan does not include** is still refused with `402`, and the message now names the plans that have it.
- Where read-access logging is on, an update of a record, document, user or entity is now recorded as a `read` when its answer
  shows a sensitive value unmasked. This includes `?upsert=true` calls that change the resource, and updates made by
  scripts, triggers and migrations. Each entry costs the same as any logged read: 4 credits per 1,000. An update made with a
  credential that can't read sensitive fields gets a masked answer and adds no entry.
- `revealedSensitive` in the read-access log now states what the answer showed for users, entities and version history too. The
  history of a deleted user always says `false`.
- **Read-access log: `destinationAlias` and `destinationHost` are also set for agent runs.** A read made by a tool of a run on your own model provider names that provider's alias and host.
- **`document.indexed` is not sent for a title edit when the file's text cannot be read again;** the document keeps its place in
  search.
- **A `403` or `413` that the edge firewall answers with JSON now has `errorCode`** (`FORBIDDEN`, `PAYLOAD_TOO_LARGE`). The value was
  sent only in the field `code`, which stays.
- **A request body over its size limit is now refused with `errorCode` `PAYLOAD_TOO_LARGE` on every route except the token exchange**,
  which keeps its OAuth error. Some of these `413` answers had only a message.
- **JavaScript in a browser can now read the `Idempotent-Replayed` response header.**
- Corrected: an `all_or_nothing` batch holds up to 48 records that each carry an `externalId`. The documentation said 49; the
  limit itself has not changed.

### Fixed

- **A backfill of a schema based on another one no longer fails when many records of the base schema come first.** It ended
  `FAILED` before it reached the schema's own records.
- The documentation now gives the right number for deletes in a script: at least 3 for a record or document (2 without
  history), 6 for a folder. The limit has not changed.
- **Folders: when two requests delete the same folder at once, both now answer `204`.** The later one answered `404`, unlike for
  every other resource.
- **Records: an increment whose outcome is unknown now always says so.** Some of these errors were a plain `500`. They
  now carry the `errorCode` `INCREMENT_OUTCOME_UNKNOWN`: read the record before you increment it again. Repeating the request with the same
  `Idempotency-Key` returns this same answer for 24 hours, so use a new key to add again.
- **Trigger failures: `durationMs` is absent when the script never started.**
- **Search: `hasMore`.** In a search ordered by relevance, `hasMore` no longer stays true on empty pages. False means that
  paging returns nothing more, not that nothing else matches: to find more, narrow the search with `filters`.
- **Search and RAG: semantic matches.** `SEMANTIC` and `HYBRID` searches now read past the first 100 semantic matches.
- **Search and RAG: date windows.** In `SEMANTIC` and `HYBRID` mode, `createdAfter` and `createdBefore` now apply before the
  closest matches are chosen, so matches inside the window are no longer crowded out by closer ones outside it. Most existing
  content is updated by a re-index on our side; you do not need to do anything. Content that the re-index skips, such as
  documents whose text is no longer stored, works as before.
- **Filters now also find records and documents with large content** when the field was made filterable after they were saved.
  This takes effect once an item is indexed again.
- **Version history no longer ends early when its entries are large.** The list could stop with `nextCursor: null` before the last
  entry.
- **Public media: CMYK JPEG images without a color profile are no longer published too pale.** Upload an affected image again to
  correct it.

## 1.0.0 — 2026-12-24

**1.0.0 is the first stable release of the Vectros API and SDKs.** This release has breaking changes: they come
first, grouped by area, each with what to do. Start with compliance retention, which deletes data, and the new prices under *Changed*.

### Breaking changes

- **Compliance retention: version history and read-access records are deleted at the end of the retention period by
  default.** The period is about 7 years unless you set one. To keep them, choose Keep everything in the Developer Portal's
  compliance-retention settings; kept records continue to be charged.
- **Requests: send exactly one `Authorization` header.** A request that carries more than one is refused with `403`. To
  migrate: remove the extra header.
- **Batch requests: `items` and `ids` are required.** `POST /v1/records/batch` without `items`, and
  `POST /v1/records/batch-get` without `ids`, answer `400`. An empty list still answers `200`. To migrate: always send the
  list.
- **Batch write: new item status `not_attempted`.** When a `best_effort` batch runs out of time, `POST /v1/records/batch`
  now answers `200` and reports each item it did not start as `not_attempted` (error code `batch_time_limit`). Before, the
  request could end in a `504` without results. Nothing is written or charged for such an item. `failed` counts it. To
  migrate: send these items again.
- **Unknown fields are refused on requests that start an action.** These requests answer `400` and do nothing when the body has
  a field the API does not know; the message names the field. Before, the field was ignored. To migrate: correct the field's
  name, or remove it. Of the create and update requests of resources, only those of schemas are strict too (next entry).
  - `POST /v1/erasure-requests`.
  - `POST /v1/admin/export`.
  - `POST /v1/records/batch`, for the fields beside `items`. A field inside an item is treated as in a single create.
  - `POST /v1/auth/token`, also inside `scope`. An `expiresInSeconds` below 1 is refused too; before, it meant 3600.
  - `POST /v1/runs`, also inside `input` and `budget`.
- **Schemas: unknown fields and capabilities are refused.** `POST /v1/schemas` and `PUT /v1/schemas/{id}` answer `400` and
  write nothing when the body has a field the API does not know, or a `capabilities` key other than `auditHistory`,
  `readAccessLog`, `strict`, `triggersEnabled`, `ttlEligible` and `validateReferences`; the message names it. Before, a misspelt
  `writePolicy` was ignored, so the protection was not set. To migrate: correct the name, or remove it. You can
  still send back a schema you read, and a capability key that a schema already stores stays accepted for that schema.
- **Schemas: size limits.** A schema has at most 500 top-level fields and 1,000 enum values per field, and each description, display
  name, enum label, render hint text and validation `pattern` has at most 4,000 characters. A write above a limit answers `400`. A stored
  schema above a limit can still be read, and an update that does not make that part larger is accepted.
- **Token exchange: three misspelt fields are refused.** `POST /v1/auth/token/exchange` answers `400` to a body with
  `contextId`, `inviteToken` or `signupType`. Before, they were ignored. To migrate: send `context_id`,
  `invite_token` or `signup_type`. Other unknown parameters are still ignored, as OAuth requires.
- **`Vectros-Version` applies to more routes.** `POST /v1/scripts/execute` and the public record and search routes answer
  `400` (`UNSUPPORTED_WIRE_VERSION`) to an unsupported value. To migrate: send a supported value, or no header.
- **Trigger rules: separate create and update bodies.** `POST /v1/triggers` takes `TriggerRuleCreateRequest`, which needs
  `name`, `scriptRef`, `fields` and `firingSource`, also with `?upsert=true`. `PUT /v1/triggers/{id}` takes
  `TriggerRuleUpdateRequest`, in which every field is optional. An upsert that omits `manifest` for a rule that has one is
  refused. To migrate: use the new type names and send the full rule to `POST`; send `manifest: []` to choose the default
  operations; in the TypeScript and Java SDKs, pass the fields directly in the request instead of under `body`.
  - In the TypeScript and Java SDKs, `firingSource.event` takes only `CREATE`, `UPDATE` or `DELETE`; it was any string. To
    migrate: in Java, pass for example `FiringSourceRequestEvent.CREATE`; in TypeScript, a literal still works, and a `string`
    variable needs a check or a cast. The API accepts the same values as before.
- **`data_scope` is always a list in responses, and SDK types changed.** A value sent as a single value is returned as a
  list. To migrate: read a list, and update TypeScript code that casts to the old types and Java code that uses them.
  - In the SDKs, a scope's `data_scope` (`dataScope` on a token request) is a map of lists whose entries can be null.
  - The `fields` of a public record and of a public copy, and a history entry's `sourceVal` and `targetVal`, can hold any
    JSON value.
  - An unrecognized `${{ }}` placeholder sent as a single value is refused (`400`), as in a list. A stored one is refused
    when you send it back: correct it first.
- **SDK types: some response fields are plain strings, and three parameters are required.** Nothing changes in what the API
  sends or accepts.
  - These response fields no longer have a fixed list of values, so a new value does not need a new SDK. Each field's
    description names the values of today.
    - Users and keys: `UserResponse.status`, `UserResponse.type`, `UserExistsResponse.status`, `ScopedKeyResponse.keyType`,
      `ScopedKeyResponse.status`, `ScopedKeyResponse.userType`, `PingResponse.environment`, `PingResponse.principalType`.
    - Records, documents and search: `RecordResponse.status`, `RecordResponse.indexMode`, `RecordResponse.indexStatus`,
      `DocumentResponse.status`, `DocumentResponse.indexMode`, `DocumentResponse.indexStatus`, `DocumentExtraction.outcome`,
      `IndexFailure.code`, `GeocodeStatusView.status`, `BatchWriteResult.status`, `BatchLookupResult.status`,
      `SearchResult.sourceType`, `TruncationWarningEvent.reason`, `ModelDataVersionResponse.changeType`,
      `TriggerFailureResponse.event`.
    - Schemas and app contexts: `SchemaResponse.allowedSurfaces`, `SchemaResponse.fileProfile`, `SchemaResponse.indexMode`,
      `SchemaResponse.stemming`, `SchemaResponse.storageProfile`, `PublicViewWindowStateDef.status`, `AppContextResponse.status`.
    - Erasure, export, logs and usage: `ErasureRequestResponse.failureCode`, `ErasureRequestResponse.status`,
      `SelfErasureResponse.status`, `ExportRequestResponse.scope`, `ExportRequestResponse.status`, `ExportManifest.format`,
      `DeletionCertificate.kind`, `DeletionCertificateInitiator.type`, `DeletionCertificatePending.store`,
      `DeletionCertificateResidual.store`, `ErasureCertificate.auditDisposition`, `ReadAccessLogResponse.action`, `LimitInForce.source`.
  - A RAG result's `createdAt` is a string in every SDK. It was a date type in Python and Java.
  - `email` and `contextId` of `userExistsByEmail`, and `confirm` of `deleteAppContext`, are required.
  - To migrate: compare these response fields with the string instead of the constant. In TypeScript,
    `Vectros.UserResponse.Status.Active` becomes `'ACTIVE'`; in Java, `UserResponseStatus.ACTIVE` becomes `"ACTIVE"`, and the
    generated class of each field, with its `Visitor`, is gone. Handle a value you do not know. TypeScript code that copies such a value into a
    request needs a check or a cast to the request's type, for example `Vectros.SchemaRequest.StorageProfile`. Parse
    `createdAt` yourself, and always pass the three parameters.
- **SDK types: on/off parameters, whole numbers and the idempotency key.** Nothing changes in what the API accepts.
  - `includePayload` and `recent` of `listRecords`, and `includePayload` of `lookupRecords`, are booleans. They were strings.
  - In Java, every `limit` of a list or lookup is an `Integer`; most were `Long`. So are the `version` of `getAgent` and
    `deleteAgent` and the `near.radius` of `searchPublicRecords`, which were `Long`.
  - In TypeScript, an operation that takes an `Idempotency-Key` has it as `idempotencyKey`. It was `"Idempotency-Key"`. In plain
    JavaScript, the old name is no longer sent as the key: `restoreRecordVersion` and `restoreDocumentVersion` then run without a
    key and give no error, the other operations answer `400`. Python and Java keep their names.
  - To migrate: pass a boolean instead of `"true"`, in Java `100` instead of `100L`, and in TypeScript `idempotencyKey`
    instead of `"Idempotency-Key"`.
- **`auditDisposition` is removed from read-access log entries.** `retainUntil` is unchanged. To migrate: stop reading the
  field; your compliance-retention setting decides when an entry is deleted.
- **Usage report: `credits.breakdown.publicAccess` excludes public searches.** They are on the new
  `credits.breakdown.publicSearch` line; `credits.used` is unchanged. To migrate: if you read `publicAccess` as your public
  spend, add `publicSearch` to it.
- **Lists and aggregates: a blank filter is refused.** These filters answer `400` when they are sent empty or with only
  spaces: `folderId` on the record and document lists, `type` on the record list, `parentFolderId` on the folder list,
  `contextId`, `userId`, `agentId` and `status` on the run list, `owner.userId` and `owner.scope` on
  `POST /v1/records/aggregate`, and a `filter.<field>` value of only spaces on public search. Before, the filter was ignored
  and the answer was wider than the one asked for. The same holds for these lists in a script. The `recent=true` record feed
  still ignores every filter. To migrate: leave the filter out when you have no value for it.
- **Schemas: `erasedWith` replaces `publicView.ownedBy`.** This schema field lists the subjects (`userId`,
  `scope:<namespace>`) a record or typed document is erased with. It is required on a public type (`400`,
  `ERASED_WITH_INVALID`). A request that sends `publicView.ownedBy` is refused (`400`, `PUBLIC_VIEW_OWNED_BY_INVALID`) unless
  it is the stored value unchanged. `PUBLIC_VIEW_OWNED_BY_CHANGE_REFUSED` is removed. To migrate: send the same
  list as `erasedWith`; a type stored with `publicView.ownedBy` keeps working until you do.
- **Reserved names.** A write that adds one of these names is refused (`400`). To migrate: rename the field, key or tool.
  - Any name that starts with `vectros`, in any letter case: a schema's fields, nested fields and lookup fields, and the
    payload keys of a record, document, user or identity entity. Names already declared and keys already stored keep working,
    also on a version restore.
  - `textSource`, `ocrConfidence` and `ocrLowConfidenceWordRatio`, as filterable fields of a schema bound to documents.
  - `userId`, `scopes`, `externalId` and `partnerUserId`, as payload keys of a record or document whose payload is stored
    outside the row (a large payload, or a type with `storageProfile: LARGE_PAYLOAD`). A key already stored keeps working.
  - An agent's script tool names that start with `vectros_`, in any letter case. An agent already stored with one keeps
    running, but its next update or restore must rename the tool.
- **Access profile update: send `scopes` or `roleIds`, not both.** An update or upsert with both answers `400`; it used to
  keep the `scopes` and ignore the roles. To migrate: send only the one the profile should have.
- **Schemas: two writes need more permission** (`403` otherwise).
  - Writing an entity-surfaced schema from the `default` app context is for the account owner only. To migrate: use a root
    API key, the account owner's sign-in, or a credential confined to another app context.
  - Creating a `basedOn` variant that applies to a scope needs `schemas:u` as well as `schemas:c`. Existing variants are
    unchanged. To migrate: add `schemas:u` to the credential.
- **Handing out an `assumable` grant needs a credential that covers it** (`403` otherwise). This applies to assigning a role
  that carries one, creating a scoped key for a profile that has one, changing the clauses of a role or profile that keeps
  one, and adding an `identityOverrides` value to a profile that keeps one. To migrate: use the root API key, the account
  owner's sign-in, or a user's credential whose own role has the same grant.
- **Making a suspended profile or user active again needs a credential that covers what comes back** (`403` otherwise): the
  clauses, `assumable` grants and `identityOverrides` values of the profile, or of every active profile the user has. A
  credential bound to one app context cannot do it for a user who also has an active profile in another. To migrate: use the
  root API key, the account owner's sign-in, or a user's credential that has the same permissions and values.
- **Scoped API keys: a new key does not act as the account owner.** Every scoped key you create now carries a delegation
  record, except a replacement that a key without one creates for itself. A key bound to the owner's user that carries
  one cannot change the owner's user or access profile, and cannot revoke the owner's scoped keys (`403`). This was
  already so for keys created with a root API key, in the Developer Portal, with the CLI or with `delegate-mint`. It now
  also applies to a key created with a scoped token that names the owner's user, and to every key that a key with a
  delegation record creates for itself. A key that acts as the owner today keeps doing so, and so does a replacement it
  creates for itself. To migrate: make those changes with the root API key or in the owner's Developer Portal session.
- **Schemas: a reference must name a lookup field of an entity type whose schema is in an app context.** A `reference` field
  now finds that schema, and a schema write whose `targetField` is not a lookup field of the target's base schema answers
  `400`. To migrate: name a lookup field, or add the lookup.
- **Schemas: a field's numeric validation rules are whole numbers.** A schema write answers `400` when `min`, `max`,
  `minLength`, `maxLength`, `step`, `multipleOf`, `minItems` or `maxItems` has a fraction or is an empty string. Before, the
  fraction was cut off: `min: 0.5` was stored as 0, and `multipleOf: 0.01` as 0, which checks nothing. To migrate: send whole
  numbers, and check the stored rules of any schema you wrote with a fraction.
- **Schemas: a field id that has been sensitive stays sensitive.** After a sensitive field is removed from a schema, its stored
  values stay masked with the same reveal permission, later history redacts them, and documents written afterwards keep them
  out of search. These answer `400`: adding the field id again without `sensitive`, a new lookup on a removed one, and an update
  that would leave more than 200 removed sensitive field ids. A field removed before this release is covered only if it was a
  single-field lookup. To migrate: declare a field with a new id, and copy the values with a credential that may reveal them.
- **Records: a `schemaId` must be the schema that applies to the record's owner.** When a scoped credential creates a record
  with a `schemaId` that names another one, the answer is `400`. A root API key can still name any schema of the type. To
  migrate: send `typeName` alone; the right schema is then used.
- **File upload: `scopes` and `userId` must match the stored document.** `POST /v1/documents/upload` with an `externalId`
  that names an existing document answers `400`, and stores nothing, when either differs from the document's. With a scoped
  credential and no `userId`, `scopes: []` matches only a document without scopes that belongs to the credential's user. To
  migrate: omit both fields if everyone who can read the document may read the new file; otherwise change the document's
  ownership first, with a document update by a credential that may do so.
- **Erasure: a request that would erase the account's only owner is refused.** `POST /v1/erasure-requests` answers `409` and
  erases nothing. A request already accepted ends `failed` or `cancelled` with that reason. To migrate: transfer ownership
  first.
- **Documents, users and entities: a `schemaId` change must keep the sensitive fields.** Changing the `schemaId` of a document,
  user or entity is refused with a `400` when the new schema does not mark as sensitive every field the current one does, or
  when the current schema no longer exists. To migrate: use a schema that marks the same fields sensitive.
- **Erasure: an empty or null `contextScope` is refused.** `POST /v1/erasure-requests` with `contextScope: []` or
  `contextScope: null` answers `400` and erases nothing. Before, both meant every context. To migrate: leave
  `contextScope` out to erase in every context.
- **Search: a keyword query holds at most 64 different words.** Above that, a `TEXT` search, and a `HYBRID` search that sets
  `textMode` to `AND`, `PHRASE` or `COMPLEX`, answers `400` (`SEARCH_TOO_MANY_WORDS`). A `HYBRID` search in `OR`, or with no
  `textMode`, is still answered: the keyword part uses the beginning of the query, and the semantic part uses all of it. A
  RAG question is never refused for its words. To migrate: shorten the query, or search with mode `HYBRID` and `textMode`
  `OR`.
- **Search: `COMPLEX` queries have stricter syntax.** These answer `400`: parentheses nested more than 10 levels deep; `NOT`
  directly before another `NOT`; a `/` outside quotes, except inside a word such as `and/or`; a single quote, except an
  apostrophe inside a word or a pair around a phrase without parentheses or double quotes; and a query that cannot be read,
  such as one that ends in `AND`. To migrate: put such text in double quotes, and correct the operators.
- **Search filters: a text range bound accepts fewer characters.** A text bound of `$gt`, `$gte`, `$lt` or `$lte` can only
  contain letters, digits and `_ . : + - / @ , # & % =`; a bound such as `O'Brien` answers `400`. Exact values are not
  affected. To migrate: use a bound without other characters.
- **Search and RAG: a filter that is blank or of the wrong type is refused.** A blank `userId`, `scope`, `folderId`,
  `rootFolderId`, `typeName`, `createdAfter` or `createdBefore`, and any filter of the wrong type, used to be ignored in some
  cases, so the search ran without it and returned more than was asked for. It now answers `400` and names the filter. So does a
  `limit`, `offset`, `minSimilarity`, `minTextRelevance` or `requireComplete` of the wrong type, and a filter sent beside
  `search` on `POST /v1/rag`. A blank value inside `filters` still narrows nothing. To migrate: leave out a filter you have no
  value for, and on `POST /v1/rag` put every filter inside `search`.
- **Search and RAG: an unknown field is refused.** `POST /v1/search` and `POST /v1/rag` answer `400` for a field they do not
  know, such as `type` or `user_id`, and name it; it used to be ignored. To migrate: correct the name, or leave the field out.
- **Search and RAG: a search option that cannot be read is refused.** A `mode`, `textMode`, `slop` or `uniqueDocuments` of the
  wrong type, a RAG `search.mode` that is not `TEXT`, `SEMANTIC` or `HYBRID`, a negative `slop`, and a `slop`, `limit` or
  `offset` that is not a whole number answer `400`. The search used to run with the default or a rounded-down value. To migrate:
  correct the value, or leave the option out.
- **Search and RAG: a filter sent twice with different values is refused.** A named filter and the same key in `filters`, such as
  `folderId` and `filters.folderId`, answer `400` unless both hold the identical value; only the named one was
  applied. A `contentTypes` that names one type twice now narrows to it; it used to search both. To migrate: send each filter once.
- **Search and RAG: a filter on `context_id` or `tenant_id` is refused.** It answers `400`; it used to be ignored, so a key that reads
  every app context searched all of them. To migrate: leave it out, and use a key or token of one app context to search only that one.
- **Chat, RAG and document ask: `maxTokens` must be a whole number of 1 or more.** Anything else answers `400`. A value above the
  maximum is still lowered to it. To migrate: leave `maxTokens` out to get the default.
- **Chat: an unknown role is refused.** A message whose role is not `system`, `user` or `assistant` used to be sent as an
  assistant message; it now answers `400`. To migrate: use one of the three roles.
- **Chat, RAG and document ask: `temperature` must be a number from 0.0 to 1.0, and so must `topP` on chat.** Anything else
  answers `400`. To migrate: send a value in that range, or leave it out to get the default.
- **Scripts: a name belongs to whoever pushed it.** Pushing a version onto a name, or deleting one of its versions, answers
  `403` for any caller other than the key or user that pushed it, or your account's root key. A name with a `provisionedBy`
  marker is exempt. To migrate: use the key that pushed the name, or your account's root key.
- **Scripts: `GET /v1/scripts` returns a page only.** Its response type was a page or a single script version. The SDK list
  method no longer has the `latest` parameter. To migrate: call `GET /v1/scripts/latest?name=<name>`, SDK
  `scripts.getLatestScript(...)`, to get the newest version of a name. A direct HTTP request with `latest=true` still works.
- **Data exports: the error codes of `POST /v1/admin/export` are now upper case**, like every other error code, and a refused
  export now shows its code in the activity log (`GET /v1/admin/logs`). To migrate: compare `errorCode` with the new value.
  - `audit_history_not_supported` is now `AUDIT_HISTORY_NOT_SUPPORTED`.
  - `export_already_running` is now `EXPORT_ALREADY_RUNNING`.
  - `export_daily_limit` is now `EXPORT_DAILY_LIMIT`.
  - `export_concurrency_limit` is now `EXPORT_CONCURRENCY_LIMIT`.
  - `export_unavailable` is now `EXPORT_UNAVAILABLE`.
- **On/off query parameters accept only `true` or `false`.** The values are read in any letter case; anything else, such as
  `?upsert=1` or an empty value, answers `400` naming the parameter. It used to count as `false` without a word. This applies to
  `upsert`, `allowClear`, `confirmUntyped`, `restore`, `purge`, `includeContent`, `includeRetired`, `includeSource`, `latest`,
  `errorsOnly`, `recent` and `includePayload`, also when a script passes them and on a request that does not use the parameter.
  To migrate: send `true` or `false`, or leave the parameter out.
- **Token exchange: an invited person must complete the invitation.** A first sign-in whose verified email has a pending
  invitation into the app context, even an expired one, answers `403 invalid_grant` instead of signing the person up. An
  `invite_token` is accepted only from the person it invites. To migrate: send the `invite_token` with that sign-in, resend
  the invitation, or delete the pending user.
- **Token exchange: an email your identity provider marks unverified does not match an invitation.** By default, a first
  sign-in marked `email_verified: false` does not bind to the pending invitation for that address, and a self-signup does not
  store that email. To migrate: to keep matching it, set the new `emailVerifiedCheck` to `off` on the issuer. It also takes
  `refuse_explicit_false` (the default) and `require_true`.

- **Handing out rights is checked more strictly.** When a scoped credential grants scopes, through a role, access profile,
  invite, scoped key or trigger rule, two kinds of grant that passed before are now refused (`403`):
  - Your own clause names a dimension, such as `scope:org`, and the granted clause has it only through a `"*"` default. This
    does not apply where your own clause allows both `${{ any }}` and `null` for that dimension. To migrate: name the
    dimension in the granted clause, with values your own clause allows.
  - Your own action has the type or name `*`, such as `records:r:*`, and the granted action has another type or none. `*` is
    not a wildcard there. To migrate: let someone who holds the action without a type (`records:r`) grant it.

  Root API keys are not affected. Grants already stored keep working. They are checked again when their scopes are next
  written, when they are given to someone (a profile, an invite sent again or a new scoped key), and at every save of a
  trigger rule.

### Added

- **Hosted MCP connectors: `/v1/connectors`.** Create and manage an app context's hosted MCP connector, through which an MCP
  client such as Claude reaches that context. Pro plan and above; a create, a change or a delete costs 40 milli-credits.
  - **Access.** A member needs `mcp-connect` in a scope clause's `granted_capabilities` to sign in. `posture: full`, or a
    tool that writes data, requires a root API key. A connector session cannot create a credential or a member invite, create
    or change a trigger, or create, change or delete a script (`403`).
  - **Identity provider.** Register the connector's `idpCallbackUrl` as the redirect URI on its OAuth client. `idp.audience`
    is required unless the registered issuer's audience is the connector's `idp.oauthClientId` (`400`).
  - **Client secret.** `PUT` and `DELETE /v1/connectors/{connectorId}/idp-client-secret` set and remove the secret of a
    `confidential` client. It is never returned, and it is removed with the connector. Both need a root API key or, on a
    connector with no tool that writes data, the provisioning capability.
  - **Oversight.** List or end members' sessions, and see what was done through a connector in `actingVia` in your version
    history and read-access log. `GET /v1/admin/access-log` can be filtered by `actingViaKind`.
- **Count and aggregate records: `POST /v1/records/aggregate`.** Counts the records of a type, with `sum`, `min`, `max`,
  `avg` and a count per value. The result is exact, or a stated lower bound with a `nextCursor`. It is billed as reads. SDK:
  `records.aggregateRecords(...)`.
- **Restore a record or document from its version history.** `POST /v1/records/{id}/restore` and
  `POST /v1/documents/{id}/restore` bring back the state of a stored version; a deleted item comes back as a new item.
  `GET /v1/documents/{id}/stored-copies` lists the replaced copies of a document's text or file that can still be restored.
- **Backfill a schema's existing records: `POST /v1/schemas/{id}/backfill`.** Applies a schema's lookups and search settings
  to records that already exist, in the background, charged per record changed. A schema save can start one with
  `startBackfill`. SDK: `backfill`, `getBackfill` and `stopBackfill`.
- **Schemas: typed objects and array shorthands.** An `object` field, or an `array` of `object`, can declare the `fields`
  inside it, and `string[]` and the other array forms are accepted as a `fieldType`.
- **`erasedWith` on any record or document type.** When any one of the listed subjects is erased, every record and typed
  document of the type that carries it is deleted, even if it also carries another owner. A new record must carry a value for
  each listed dimension (`400`, `ERASED_WITH_VALUE_MISSING`).
- **Data exports for end users: `/v1/me/export`.** End users can export their own data once every 24 hours. It is off until
  you set `allowSelfExport` on the app context.
- **Data exports: choose what they hold.** `includeTypes` limits an export to the record types you name.
  `excludeFromPersonExport` (schema) and `excludeUntypedFromPersonExport` (app context) leave data out of a person's export.
- **Public search: `highlight` and `stemming`.** Both are `true` or `false` on `GET /v1/public/search`, need `q`, and are
  refused in a `semantic` search. The search's charge is unchanged.
  - `highlight=true` adds `highlights` to each result: the matched words in its searchable public text fields, as
    `[start, end]` offsets in UTF-16 code units, at most 50 per field. The larger response counts toward data transfer. SDK:
    `PublicRecordResponse.highlights`.
  - `stemming=true` also matches other forms of the words of `q` (`dog` finds `dogs`); `false` matches them as written. Left
    out, a `text` search stems and a `hybrid` one does not, as before.
- **Amazon Ergo (`amazon-ergo-1`) on paid plans.** Chat, RAG, document ask and agent runs can name it, and
  `GET /v1/models` lists its rates. It ignores `temperature` and caches prompts automatically. It can reason before
  it answers; that reasoning counts against `maxTokens` and is billed as output.
- **Scripts: `wireVersion`.** Each script version records the API version it was pushed against, and every run of it receives
  `vectros.*` responses in that version's shapes.
- **`GET /v1/admin/access-log`: `coverage`.** For one app context, the first page says when read-access logging was off, for
  its default and for each type with its own setting, as far as its retained history shows.
- **`GET /v1/usage`: new lines.**
  - `search.publicQueries` counts the searches made with a public app key, by mode, each with its count and credits, for the
    account and for each app context. A public search answered from the cache is a public cache hit, on `publicAccess`.
  - `credits.breakdown` adds `publicSearch`, `schemaBackfill` and `recoveryCopies`.
  - `limits.geocodeLookupsPerDay` is the daily address-lookup limit in force for each environment and where it comes from.
    `geocoding.lookupsTodayLive` and `geocoding.lookupsTodayTest` are the lookups made so far today (UTC).

### Changed

- **Longer model calls and agent runs cost more.** The platform fee of a chat, RAG or document-ask call is now 0.2
  credits up to 30 seconds, then 2 credits per 5 minutes of the call's duration (it was 0.2 credits up to 60 seconds,
  then 1 credit per 5 minutes). Agent run time is now 2 credits per 5 minutes (it was 1).
- **Agent runs: model calls are charged the token counts the model provider reports.** Some calls, mostly in runs without tools,
  were charged from a higher estimate. An estimate now stands in only for a count the provider did not report.
- **Chat, RAG and document-ask: when text was delivered but the model provider sent no token count, the call is charged an
  estimate** from the text sent and the text delivered. For a stream that was cut off, that is less than before on
  `claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5` and `claude-opus-5-5`. For a call that ended normally, missing output used
  to be charged as zero. A count the provider reports is charged as reported.
- **Keeping replaced and deleted copies for recovery is charged once, when the copy is made.** The price is 1 credit per 100
  MB for the default window of 35 days, 2.5 credits for 90 days, 5 for 180 and 10 for 365. It is on
  `credits.breakdown.recoveryCopies`. With a window of `0`, a copy
  is not charged and is removed, usually within a day or two.
- **Storage charges.** Deleting a record, document, user or entity ends the storage charge for it, and so does the automatic
  removal of a document whose upload never arrived or of an unattached public image. An increment that makes a record larger
  is charged for the growth. Large version-history entries are stored compressed, so new ones cost less to store.
- **Read-access logging of search and RAG results.** Search and RAG results now follow a type's own `readAccessLog` setting,
  for records and documents, as other reads do. Before, only the app context's default applied. If a type sets it to true, each
  of its results is now logged and charged as a logged read; if it sets it to false, none is.
- **Chat, RAG and document ask: a limit on requests in progress**, set by plan (Free 5, Starter 15, Pro 30, Scale and
  Enterprise 50). One more to `/v1/chat`, `/v1/rag` or `/v1/documents/{id}/ask` is refused with `429` (`RATE_LIMITED`,
  `limitType` `concurrency`). Retry after `Retry-After`.
- **Address geocoding: the daily limit is set by plan** (1,000 a day on Starter and Pro, 2,500 on Scale, 5,000 on Enterprise)
  and can be raised on request. The Developer Portal shows the limit and today's lookups.
- **Emails Vectros sends for you: a daily limit on Free, Starter and Pro**, per environment and UTC day (50, 200 and 500).
  Scale and Enterprise have no daily limit. Past it, `createInvite` and `resendInvite` with `sendEmail` true answer `429`
  (`INVITE_EMAIL_DAILY_LIMIT`) and change nothing. Emails about a user's own account deletion or data export are counted
  separately, with the same numbers: past them the deletion or export goes on without the email. On every plan, one user gets
  at most three emails a day that say their account deletion is scheduled.
- **Public reads: the edge limit is 9,000 requests per 5 minutes from one network address** (was 3,000). For public media it
  is 15,000.
- **`POST /v1/scripts/execute`: a script has up to 25 seconds** (was 15). One that runs out of time answers `504` with
  `errorCode: "TIMEOUT"` and commits nothing. A `504` without that `errorCode` has an unknown outcome: check what the script
  would have written before you retry.
- **Keyword search ranks by how rare your search words are across all of the content being searched**, so the order of
  results can change. Hybrid search also keeps fewer weak keyword matches at its default relevance floor.
- **A record's search mode follows its type's `indexMode`**, unless the record was created with its own. When the type's
  changes, each record that follows it moves to the new mode the next time it is written, or with a backfill of the type.
- **An `Idempotency-Key` is scoped to the app context as well as the credential.** A retry of a request first sent before the
  upgrade runs again instead of replaying.
- **An erasure keeps a record schema that remaining rows still use**, and counts it in `perContext[].schemasKeptInUse`. It still
  carries the erased subject's id until you delete it. In a type with more than 10,000 records the check cannot finish, and the
  schema counts as in use.
- **`DELETE /v1/schemas/{id}` succeeds for a variant (`basedOn`) that no record, document, user or entity uses.**
- **Exports and erasure.** When an erasure or an app-context deletion completes, an export made before it that the
  deletion covers stops returning download URLs (`failureReason: "revoked_after_erasure"`); a URL already issued expires within 15
  minutes. Start a new export to get the data as it is now.
- **Deleting a user can also delete that person's Developer Portal sign-in.** When `DELETE /v1/users/{id}`, or an erasure of
  a user, removes someone's last account membership, their portal sign-in and profile are deleted, usually within minutes. A
  sign-in that another account uses, or that has been disabled, is kept. The deletion waits while the account, its tenant or
  the person is suspended. To return, the person signs up again; a pending invitation still works.
- **An upsert that sends a sensitive field you cannot read is always an ordinary update.** With `?upsert=true`, unchanged
  content is not written and not charged. When the credential has no reveal scope (`records:s`, `entities:s` or `users:s`) and
  sends a value for a sensitive field, the item is now written also when nothing changed: it is charged, its version goes up,
  triggers run, and a stale `expectedVersion` gives a `409`. To avoid that, send the field back as `[redacted]`, which keeps
  the stored value, or change single fields with `PATCH`.
- **Version history without the reveal scope.** A credential that may update an item and has no reveal scope is no longer shown
  version-history entries that changed only sensitive values. A credential that can only read, or that has the reveal scope,
  sees every entry, so audit with one of those. The stored history does not change.
- **`/v1/records/lookup` returns no public copies.** Read them through the public read routes.
- **The CLI bootstrap credential may append membership levels to a namespace**, except one a root API key removed (`403`,
  `MEMBERSHIP_LEVEL_REMOVED`). An existing namespace first needs one update of its `membershipLevels` with a root API key
  (`403`, `MEMBERSHIP_LEVEL_HISTORY_UNKNOWN`).
- **Maintenance pauses.** While only writes are paused, reads are served and not counted toward your usage. A read that must
  write, such as an access-logged one, answers `503` (`WRITE_FROZEN`). Inference and public reads are refused.
- **Temporary failures.** A temporary failure to validate an API key answers `500` instead of `403`.
  `POST /v1/auth/token/assume` and `POST /v1/runs` answer `503` when token verification is briefly unavailable; retry the
  same request.
- **Undocumented request fields may be refused later.** Some requests ignore a field or query parameter that is not
  documented for them. From this release on, a route may start to refuse one with `400`, and this is not treated as a breaking
  change. Send only documented fields. A field you read from a resource and send back in its `PUT` is not affected. One
  exception: an access profile with a single role is returned with `roleIds` and the deprecated `roleId`; send back `roleIds`
  alone.
- **Issuer approval: an issuer that many organizations share is not approved.** This applies to Google's, for example, when
  you ask for approval of a registration (`requestIssuerApproval`). Register it with `restrictedToDomain`, or register an
  identity provider of your own.
- **Descriptions corrected: an invalid, revoked or expired credential answers `403` with `errorCode` `INVALID_KEY`.** `401`
  with `UNAUTHORIZED` means that the `Authorization` header is missing. The behavior is unchanged.
- **Description corrected: `POST /v1/auth/token/exchange` is modelled on RFC 8693.** It takes a JSON body only, so an OAuth
  library that sends a form body does not work with it. The behavior is unchanged.
- **`errorCode` is an open set.** New values may be added in any release. Handle a code you do not know as you handle its HTTP
  status.
- **SDKs: 15 operations are no longer repeated automatically.** After a `429`, wait the seconds in `Retry-After`, if it is sent,
  and send the request again. After a `408`, a `5xx` or no answer, the request may have worked.
  - These take an `Idempotency-Key`, and sending the request again with the same key is safe: increment a record, restore a
    version of a record, restore a version of a document, run a script (a run that failed is run again), create a publishable
    key, start an agent run (if the first request started a run, the repeat is answered `409` with that run's id).
  - These do not, so check before you send the request again: write a batch of records, create a scoped key, store a new version
    of a script or of an agent, create or resend an invitation, and a person's request to erase or export their own data.
  - `POST /v1/erasure-requests` does not either. You cannot look up a request whose answer you lost: send it again.
- **TypeScript SDK: a request that times out now throws `VectrosTimeoutError`.** It threw a plain `VectrosError`. The new error
  still passes `instanceof VectrosError`. Check for it before `VectrosError`. If your code checks the message for `timeout`,
  check for `VectrosTimeoutError` instead.
- **TypeScript SDK: broken JSON in an answer is now a clear error.** This is about an answer sent as `application/json` whose
  text is not valid JSON. With a `200`, the call returned an object with `ok: false`; it now throws a `VectrosError` with the
  text in `body`. With an error status, the error had no status; it now has the status, the text in `body` and its usual class,
  for example `BadRequestError` for a `400`. A `200` with another content type still returns the object with `ok: false`.
- **TypeScript and Java SDKs: the ids `.` and `..` are refused** before the request is sent: in TypeScript with a `VectrosError`,
  in Java with an `IllegalArgumentException`.
- **Java SDK: `_getUnknown()` returns the content of a stream event that the SDK does not know.** It threw a
  `NullPointerException`.
- **Java SDK: a stream now throws a `VectrosApiException` when the connection is lost before the end.** The loop ended as if the
  answer were complete. Catch it around your loop and treat the answer as incomplete. Code that catches only
  `VectrosApiApiException` does not catch it. Keep checking that the last event arrived too, for example `done`: a stream can
  also end without it and without an exception.
- **An agent's `records_query` tool lists `recent` and `includePayload` as booleans.** The text `true` or `false` still works.

### Fixed

- **Masked sensitive values sent back on an update.** An update that sent a sensitive field back as `[redacted]` stored that
  text in place of the real value. The stored value is now kept. `[redacted]` is no longer accepted as a new value for a
  sensitive field (`400`). A value that was already replaced is not restored: write it again.
- **Search: missing results in `HYBRID` mode.** A hybrid search made with a scoped or public key returns every keyword match
  that belongs in the answer; some could be left out.
- **Search: queries that failed.** These failed a `TEXT` search and lost the keyword part of a `HYBRID` one, and now work:
  - in `OR`, `AND` and `PHRASE`: the words `AND`, `OR`, `NOT` or `IN` in capitals, punctuation alone, a backtick, and a word
    that starts with `<` or `>` (the two characters are ignored);
  - in `OR`, `AND` and `COMPLEX`: words separated by a no-break space or another special space;
  - in `COMPLEX`: a word with an apostrophe, such as `don't`.
- **Search: long text.** Semantic search covers the full text of content written without spaces, such as Chinese, Japanese
  and Thai; long passages could be cut off. The wider passage returned with a result, which also grounds AI answers, comes
  from the right part of a long document or record. Existing content gains both the next time it is re-indexed.
- **Search: recent changes are found.** A record saved or edited while it is being indexed appears with its latest content. A
  change to a document's owner, scope, folder or text during indexing reaches search. A later change to a file uploaded with
  `storeText: false` keeps its text in search.
- **Public search: copies of a `projection` type use that type's `stemming`** (a variant's copies use the variant's), not the
  account's default. An existing copy changes when it is next written or republished. A later change to the type's `stemming`
  re-indexes its public copies in the background, and each copy rewritten is billed as a record write.
- **Unfiltered lists.** A credential whose read clause allows `${{ any }}` (or the `null` sentinel) on every dimension it
  names can list records, documents, folders and entities, and aggregate records, without a filter.
- **`scopes` can be sent back as you read them.** A trigger rule's `scopes`, in responses and data exports, use the public
  names `userId` and `null`, so a `PUT` accepts them. A `PUT` that sends a role's `scopes` back unchanged is not charged as a
  setup operation.
- **`POST /v1/scripts/execute`: a fault during the commit no longer frees the `Idempotency-Key`.** A retry with the key could run
  the script a second time. The key now keeps the first answer: the script's `200` if its writes were committed, or
  `500 EXECUTION_OUTCOME_UNKNOWN` if that is not known.
- **`GET /v1/admin/logs` accepts `method=PATCH`.**
- **Indexing is no longer charged again after a failed attempt.** When the platform re-indexed an item whose text had not
  changed and the first attempt failed, the retry was charged. It no longer is.
- **Scripts: a script that times out is charged for at most its limit when a trigger runs it (30 seconds) or an agent calls it
  as a tool (10 seconds)**, as with `POST /v1/scripts/execute`. Time spent waiting for the script to stop could be added. A
  trigger's span still includes the work around the script.
- **Image colors.** JPEG photos with an embedded color profile, such as iPhone photos, were published with colors that were
  too strong. Upload an affected photo again to correct it.
- **Data exports include the text of documents created from text.** Every export left it out and still said `complete: true`.
  It is now under `text/` in the archive (`kind` `text` in the manifest). Each text counts as at least 8,000 bytes toward the
  export's charge and your plan's export size limit. If you exported text documents before, export them again.

### Security

- **A suspended user's scoped tokens stop working** within minutes, on every route that reads or writes your data, inference
  included (`403`); a run started with one stops at its next step. Setting the user back to `ACTIVE` makes them work again.
- **The account owner's scoped API keys can be deleted only by the owner.** `DELETE /v1/admin/keys/scoped/{keyId}` answers
  `403` to any credential except the root API key, a scoped API key bound to the owner, or the owner's Developer Portal
  sign-in. That sign-in also counts as the owner's own credential on the routes only the owner may use for their own user and
  access profiles.
- `POST /v1/documents/{id}/ask`: a credential bound to one app context gets `404` for a document outside it. A root API key can
  still ask about a document in any context.
- **An identity provider registration refuses an issuer that belongs to Vectros** (a Vectros sign-in pool or a Vectros token
  issuer), with `400`.

## 0.53.0 — 2026-12-11

### Breaking changes

- **`GET /v1/usage`: version history has its own section, and `records.auditStorageBytes` is removed.** The new `history`
  section (also on each environment and context) reports the history kept for everything you create or change on two
  lines: `history.primaryStorageBytes` (the history entries, at the database storage rate) and
  `history.secondaryStorageBytes` (the content of larger entries, stored in S3, at the S3 storage rate). Read history storage
  from `history` instead of `records.auditStorageBytes`.

### Added

- **New charges, each on its own usage report line:** a setup operation (a call that creates or changes a folder, schema,
  role, scoped or publishable key, sign-in issuer, app context, access profile, trigger rule, agent, script or namespace, or
  deletes a folder, schema, role, script or namespace) is 40 milli-credits; a scoped-token mint 12 milli-credits; a webhook delivery attempt that sent a request
  25 milli-credits. A repeated call that changes nothing is not charged, except a new script version or a new agent version,
  which is charged each time. An attempt made once your account has reached its limit for the month, and cannot spend more,
  is counted but not charged.
- `GET /v1/usage`: `credits.breakdown` adds `readAccessLog`, `setupOperations`, `tokenMints` and `webhookAttempts` (each with
  its `…Milli` exact value); the `execution` section adds `chargedExecutions`, `feeCredits` and `feeCreditsMilli`.
  `readAccess.rowCredits` now reports the recorded charge.
- **A schema's `publicView` states its publish-time window: `windowState`** (read-only, while the view offers `search`). `status` is
  `ready`, `preparing` or `unavailable` (not being prepared now: save the schema to prepare it again), and `stoppedAtLimit: true` says the preparation
  stopped at the account's monthly credit limit and continues when the next billing period starts. Ignored on requests.
- `GET /v1/usage`: `credits.breakdown` adds `publicSearchReindex` (with its exact `publicSearchReindexMilli`): the credits charged
  for re-indexing existing records when a type starts offering public search.
- **Exclusion filters on public search: `filter.<field>.ne` and `filter.<field>.nin`.** `GET /v1/public/search` leaves out the records
  whose value is the one sent (`filter.city.ne=Leeds`) or any of the values sent (`filter.city.nin=Leeds,York`); a record with no value
  for the field is kept.
- **A public search near a place can also keep the records with no location: `unlocated=include`.** With `near.*` and a `q`,
  `GET /v1/public/search` returns the records within the radius and the records with no location, in the usual order; a record with
  no location carries no `distanceMeters`.
- **Exclusive range bounds and string ranges on public search.** `GET /v1/public/search` takes `filter.<field>.gt` and
  `filter.<field>.lt`, which leave the bound's own value out (`filter.price.gt=10&filter.price.lt=20`), and a range on a filterable
  `string` or `enum` field in `text` search, compared by Unicode code point (`filter.postcode.from=LS1&filter.postcode.lt=LS3`); a
  string range in `semantic` or `hybrid` search is a `400`. A string-range bound may contain letters and digits of any alphabet, `_`,
  `.` and `-` (not first); a value with spaces or other characters can't be used as a bound, and nor can one that reads as a number (`10000`, a zero-padded code such as `02134`, `1e5`, `inf`, `infinity` or `nan` in any case), a date (`YYYY-MM-DD`), an IPv4
  address (`10.0.0.1`) or `true`/`false`; bounds are compared in their composed Unicode form (NFC). A field can take a range and `filter.<field>.ne` together
  (`filter.price.from=10&filter.price.to=20&filter.price.ne=15`).
- **Higher public search limits.** `GET /v1/public/search` takes up to 25 values in `filter.<field>.in` and `filter.<field>.nin` (was 10),
  a range, set or exclusion on up to five fields (was three), and a `q` of up to 512 characters (was 256) and 32 words (a word is a run of letters and digits). A search sends at
  most 100 filter values in all, counting each exact filter, range bound and `.ne` as one and each value of a set as one; more is a
  `400` before any rate-limit token is used.
- **A script destination can authenticate with OAuth2 client credentials: `authentication.kind` `oauth2_client_credentials`.** The
  destination names a `tokenUrl`, a `clientId`, the secret holding the client secret (`clientSecret`) and an optional `scope`; Vectros
  obtains and reuses the access token and sends it as `Authorization: Bearer <token>`. The token request body is form-encoded (`bodyFormat` `form`, the
  default) or JSON (`bodyFormat` `json`), chosen per destination. Vectros never gives a script the client secret or the
  token.
- **The erasure result summary counts the folders an erasure kept: `perContext[].foldersKeptNotEmpty`.** An erasure keeps a folder
  the subject solely owns while that folder still holds something the erasure does not delete (another owner's document, record or
  sub-folder, or a record kept because it is co-owned). A kept folder is counted here, not in `foldersDeleted` or
  `sharedRowsSkipped`; it keeps its name and still names the subject as its owner. Once those items are moved or deleted, delete
  the folder with `DELETE /v1/folders/{id}`. A later erasure of the same subject also deletes it, but only when the first erasure
  kept the subject's identity (it did not cover every context); after one that deleted the identity, a new request for that
  subject is refused with `400`.
- **A write that would leave data owned only by a subject whose erasure is in progress is refused with `409` `SUBJECT_ERASURE_IN_PROGRESS`** while the erasure request runs. So is a write of a co-owned record whose schema lists that subject's dimension in `publicView.ownedBy`. In `POST /v1/records/batch` the item fails with that code, or with `erasure_status_unavailable` (retry the item) when the erasure status cannot be read.
- **A scoped key or token whose user is deleted or being erased is refused with `403`** within three minutes, on every route except `GET /v1/models` (the model catalog) and `GET /v1/auth/jwks` (the platform's public signing key), neither of which holds any of your data, and in agent runs; a trigger whose service principal is being erased stops executing.
- **Deletion certificates.** A completed deletion now has a certificate: identifiers, times and counts only, never the deleted
  content, with a `fingerprint` (lower-case hexadecimal SHA-256 of the certificate's canonical JSON without its `fingerprint`
  member, RFC 8785) you can recompute to check that your copy is unchanged.
  - `GET /v1/erasure-requests/{requestId}` carries `deletionCertificate` once the request has completed (absent before, and on a
    request completed before this release). The SDK type is `DeletionCertificate`.
  - `GET /v1/app-contexts/{contextId}/deletion-certificate` (new, root key only) returns the certificate of the context's most
    recent completed deletion, or `404` while none has completed.
  - After a context delete or an end-subject erasure, `residuals` also lists `exports` (a data export taken before the deletion: kept for 7 days after it completes, and each of its files is deleted at most 10 days after it was written); a tenant teardown and an account deletion do not list it.
  - The certificate of a context delete or an end-subject erasure is issued only once every audit-history erase that deletion started is confirmed. Its `pending` member lists the stores where a copy may remain because its removal was started and not yet confirmed when the certificate was issued (`searchIndex` and `vectorIndex`; a store is listed whether or not it held a copy), each with `days` and `latestSurvivalDate`. A tenant teardown and an account deletion have no `pending` member.
- **`scopeSize` on every role and access profile read: how close the compiled permissions are to the scope-size limit.** It reports
  `compressedBytes` against `limitBytes` (5,632), `clauses` against `clauseLimit` (300), and `overLimit`, the sign-in's own verdict
  over all three limits (the third, 262,144 uncompressed bytes, is not reported as a number), measured exactly as a sign-in measures
  them; for a profile that composes roles through `roleIds`, on the composed total. Track it in CI to see a breach coming.
- **Person-level data export** (`POST /v1/admin/export` with `scope: "subject"`; root API key). Names the person with `subjectType`
  (`user`, or an entity-backed namespace) and `subjectId` or your `externalId`; an unknown subject is refused with 400. The export holds
  every record, document and folder whose `userId` or `scopes` name the person, including rows they share with others, in every context
  or the ones in `contextScope`, plus their identity row, a user's access profiles, and the ids of the rows that reference them
  (`references`). Configuration is not included. The manifest names the subject (`subject`). `completenessVerified`: "Always false for a
  subject export: the independent check covers whole contexts, not one person's rows." Same archive, links, retention and charge as a
  tenant export; subject exports have their own daily number (`subjectExportsPerDay`), and one export runs at a time per person.
- Read-access log: an `export` entry of a subject export names the person.

### Changed

- **Storage is charged on the exact bytes held over time, per 100 MB (100,000,000 bytes), with no rounding.** A byte held for
  part of a week is charged for that part; a level below 100 MB is charged its exact share. Each storage line's
  `estimatedCredits` / `estimatedCreditsMilli` in `GET /v1/usage` uses the same computation as the charge. The rates are
  monthly; the weekly charge covers only the time since the previous one (a week is 7/30 of the monthly rate).
- **Storage prices.** Data held in the database (records, documents and identity, and the read-access log) is 10 credits per
  100 MB a month. A search index is charged on what it stores: its vectors (semantic and hybrid) at 20 credits per GB a month
  of vector bytes, reported on the new `search.indexStorageBytes.vectors` line, and its keyword text (text and hybrid) at 1
  credit per 100 MB; the text of a semantic index is not charged. Version history is charged on each entry's real size, for
  every type you create or change, on the two `history` lines. Payloads and document bodies are 1 credit per 100 MB.
- **Version history is kept by default and billed on its real size.** Turning history off for a type stops new entries only; the
  entries already kept are billed until your retention setting removes them, and an entry that is removed stops being billed. The
  history of account-wide objects (users, keys, webhooks and account settings) is reported in the account and environment `history`
  totals, not under any one context in `contexts`.
- **New prices.** A record, document or identity write costs 20 credits per 1,000 writes. A read past your
  plan's allowance is 1 credit per 100 reads; an edge cache hit still counts as a third of a read. An equality
  index past the lookup budget adds 3 credits per 1,000 writes. A logged read (the read-access log) is 4 credits per 1,000
  entries. A list, lookup or batch get that returns full payloads stored outside the table, past your read allowance, adds
  2 milli-credits per 10 such items, up to 100 per call. Usage before the change keeps the price it was recorded at.
- **Script execution: each execution is charged a flat fee.** Each execution (a trigger firing, `POST /v1/scripts/execute` or an agent script tool) is charged 10 milli-credits (1 credit per 100 executions) on top of its execution time; one that ends in an internal platform error is not charged. A record or identity write or delete, or a document update or delete, includes 350 ms of execution time. The usage report's `billableMillis` is `totalMillis - includedMillis`.
- Usage recorded before the change still includes the old 200 ms baseline in `billableMillis`, so for that one month the figure can be up to 0.2 s higher per execution; charges are unaffected.
- **The free plan** includes 250 credits a month, 10,000 reads and 1 GB of data out.
- **Webhook delivery** waits 10 seconds for your endpoint's response.
- **Search query prices.** A `TEXT` query is 25 credits per 1,000 queries. A `SEMANTIC` or `HYBRID` query is priced
  by your index size: 30 credits per 1,000 queries under 100,000 vectors, 35 up to 1 million, 40 up to 2.5 million and 50
  up to 5 million.
- **Search is not a read.** `POST /v1/search` does not use your read allowance. Like a write, it is refused with `402` once you reach your monthly credit limit.
- **Indexing is priced per item.** Indexing an item is 50, 75 or 100 credits per 1,000 items (text, semantic, hybrid) for its first 2,000 bytes of text, plus 1, 3 or 3 credits per 1,000 items for each further 1,000 bytes or part of them. A write that changes what the index holds pays it again, and so does a restore from archive; for records, the first write that changes a record's content after you change its schema pays once. Removing an item from the index, by delete or archive, is 25 credits per 1,000 items. A public copy of a record is indexed like the record, and pays the same indexing fee, on the account that owns the record, when it is first published and each time its search mode or its text changes.
- **Turning on public search for a type with existing records is now charged.** Each record re-indexed so a public search can
  filter it by publish time (when a type starts offering public search, or its public view changes between record and projection
  mode) is charged once as an indexed write, the record write plus its indexing; a record that already carries its publish time is
  not charged. The re-indexing stops at the monthly credit limit when overages are off (with overages on, at the limit the overage
  budget sets), leaves the window not ready, and continues when the next billing period starts, or sooner when the schema is saved again. It was not
  charged before.
- **A string range bound that is empty or blank, holds a `*`, a control character such as a line break or whitespace other than a
  plain space, or is the word `TO` (in any case) is refused with `400`.** This applies to `$gt`, `$gte`, `$lt` and `$lte` on `POST
  /v1/search`, RAG and the other search routes; leave a side out for an open range.
- **Concurrent script executions now depend on the plan.** In each environment (live and test) separately: Free 10, Starter 50,
  Pro 200, Scale and Enterprise 500. Each is also bounded by a platform maximum; `limits.scriptExecutions` in `GET /v1/usage`
  reports the limit in force and, except to a token confined to one app context, which bound set it. An execution started over the
  limit is still refused with `429`, and its body names the limit; a `429` given because the limit could not be checked names
  none. Concurrent trigger runs are unchanged.
- **A trusted issuer with `restrictedToDomain` now yields to another account's registration of the same `(issuer, audience)` that has no `restrictedToDomain` and was approved, or verified with `POST /v1/auth/issuers/{issuerId}/verify` on 0.53.0 or later, and it receives sign-ins only while its domain is `VERIFIED`.** Creating, restricting or re-activating one is refused (`400`) in those cases. A domain with an active restricted issuer cannot be deleted (`409`).
- **Export downloads are charged by the bytes each download serves, not when the download links are issued.** `GET /v1/admin/export/{id}` no longer charges the export's size as data-out at its first link mint; each download of a volume or of `manifest.json` counts the bytes it served against your data-out allowance, then 20 credits per GB past it, and a link that is never used adds nothing for the file. The export itself is still charged by size when it completes.
- **Document downloads are charged by the bytes each fetch serves, not once when the link is issued.** `GET /v1/documents/{id}/download` is now metered as an ordinary read, without the file's size. Every fetch of the returned link (valid for 30 minutes, and usable more than once) counts the bytes it actually served, response headers included, against your data-out allowance, then 20 credits per GB past it: a ranged or interrupted fetch counts what it sent, and a link that is never fetched adds nothing for the file. The link's query now carries one more parameter; treat the URL as opaque. Before, the file's size was charged once, at issue, however many times the link was fetched. The usage report's `documents.downloads` line counts served bytes.
- **`POST /v1/auth/token/assume` with a token whose user was deleted after the token was minted now returns `403`, not `409`.** The token is refused before `/assume` runs, as it is on every other route, because re-authenticating cannot restore a deleted user. The `409` still means the access profile or a role behind the token changed.
- **Adding a `publicView` to a schema is refused when its `ownedBy` lists the dimension of a subject whose data was erased and an
  existing record of the schema is owned by that subject.** The save is refused with `400`
  `PUBLIC_VIEW_EXISTING_RECORDS_NOT_ELIGIBLE`, which counts those records as owned by a subject whose data was erased. This holds
  at any time after a full-scope erasure (every context, the subject's identity deleted), for a user, an organisation, a client or
  another namespace subject, and while any erasure of the subject is in progress; it does not hold after an erasure that covered
  only some contexts or that failed.
- **API reference: corrected descriptions; no behaviour change.** The download link of a file-backed document
  (`GET /v1/documents/{id}/download`, and a document's `downloadUrl`) is described as a signed link whose fetches count toward your
  data-out usage, and its example no longer shows a storage-provider query. The usage report's storage estimates say that storage
  is billed each week for the bytes held over that week, and each storage line's `estimatedCredits` that it is the month's charge for
  the bytes stored now. Issuing a publishable key says to revoke the older key first, because revoking a key also revokes every
  older key of the app context. The documented `400` of a trusted issuer update lists every refusal, and a namespace update says
  which partial membership declarations are refused.
- The erasure request's `certificate` member (SDK type `ErasureCertificate`) is described as the result summary, so it is not
  confused with the new `deletionCertificate`. Its shape and values are unchanged.
- **A profile that composes roles through `roleIds` is checked against the scope-size limit when it is written**, as a role and an
  inline profile already were: a composition over the limit is refused with `400`, naming the size, the limit and the roles, instead of
  being discovered at sign-in. A self-signup policy on a trusted issuer whose roles compose over the limit is refused the same way when
  the issuer is registered or updated. A write that changes nothing the size depends on (a status change, `identityOverrides`) is not
  refused. A role edit is still checked against the role alone, so a profile can go over the limit when a role it composes grows.
- **A refusal for the scope-size limit names it, with the measured size and the limit, wherever the caller may see it.** A scoped
  API key whose profile is over the limit gets
  `403` saying so (without the profile's roles), on the data API and on inference (`/v1/chat`, `/v1/rag`, document ask). An agent
  run that uses the key ends as before: a tool call ends `CONTEXT_UNAVAILABLE` and the run fails `RUN_UNAVAILABLE`, or a model call is
  refused and the run fails `CREDENTIAL_REVOKED`. A run reports codes only, so it does not show the size. A developer-portal token mint (`GET /developer/scoped-token`) for a team member whose
  profile is over the limit now returns `409` naming the size, the limit and the roles, not `500`. A token exchange still answers the
  uniform `403` `invalid_grant`.
- **`identityProjection` on an access profile shows only the claim names its app context declares now.** A name removed from
  `identityProjectionClaims` is left out of every read at once (the profile read, the roster, the principal lookup and the context
  export), including for a member who never signs in again; it used to stay until that member's next sign-in. A declared name's value
  still changes only at a sign-in.
- **Replacing a document's text, or uploading a new file for it, writes a version-history entry** in `GET
  /v1/documents/{id}/versions`. The entry says when the change was made and, like any other, who made it, except for a new file
  whose upload link does not name its requester (a link created before this release, one created in the admin app by an account
  owner who has no user record, or an upload in progress when this release was deployed): that entry says the uploader is not
  known. After a new file the entry names the stored file the document now uses (`fileItemId`). It never holds the text or the
  file. Upload, extraction and indexing status changes still write no entry.
- **A record save that changes only what the platform maintains writes no version-history entry.** Before, every save of a record wrote
  an entry in `GET /v1/records/{id}/versions`, including saves that changed only its indexing or storage status, `updatedAt` or its
  schema version. Now an entry is written when a field of the record itself changes. Likewise a user's self-service erasure request
  status writes no entry in `GET /v1/users/{id}/versions`. Entries already written are unchanged.

### Fixed

- **A search refused as incomplete is not charged.** When `requireComplete` is set on `POST /v1/search` or in the
  `POST /v1/rag` search block and the call is refused because the results would be incomplete, the query is not charged.
- **Changing a document's owner, scopes, folder, title, schema, external ID or a filterable field updates search even when its text is unchanged.**
- **Two `POST /v1/app-contexts` for the same new `contextId` sent at the same time no longer fail.** One creates the app context (`201`,
  `created: true`); the other now gets `200` with `created: false` and the stored app context, exactly as a create sent after it would,
  instead of an error (`500`). Nothing from the second request's body is applied, except through `?upsert=true`.
- **An erasure removes a folder together with its stored file-tree entry**, as `DELETE /v1/folders/{id}` does.
- **A record-mode public read serves only the fields the type declares.** A public get, list or search response carries only the
  stored fields that the schema declares, and never a sensitive or an asset field's stored value.
- Deleting an app context no longer returns an error when one of its folders cannot be removed straight away; the deletion keeps
  retrying until the folder is gone.

## 0.52.0 — 2026-12-06

### Breaking changes

- **An upload over 51,000,000 bytes must declare a type text is never extracted from.** `POST /v1/documents/upload` refuses
  (`400`) such a `size` when the file's type is a document format (PDF, Word, text and the others text is extracted from) or is
  not recognized. An omitted or `application/octet-stream` `fileType` is first inferred from the file name's extension
  (`movie.mp4` needs none); only a type still unknown after that is refused. Set `fileType` to the file's type: an image, audio,
  video or archive type (for example `video/x-matroska`) is still accepted up to 104,857,600 bytes (100 MiB), without text
  extraction.
- **A document's `sourceType` is now `Document`** (was `PartnerDocument`) in `POST /v1/search` results, `POST /v1/rag` search
  results (and sources an agent's RAG tool returns), a document hit's `metadata.model_type`, and the developer portal's webhook
  delivery list. `GenericRecord` is unchanged. Every document reads the new value, whenever indexed, from the 0.52.0 deploy on,
  whatever SDK version a client uses.
  - The SDK type `SearchResultSourceType` has `DOCUMENT` (`Document`) in place of `PARTNER_DOCUMENT`. An older SDK does not fail
    on the new value, but comparisons with `PartnerDocument` stop matching (TypeScript and Python hold the string `Document`; Java
    reads it as an unknown value, `visitUnknown("Document")`). A search `filters` entry on `sourceType` takes either name.
- **A write that adds a `scope:<namespace>` must name a registered namespace**, or is refused with `400`. This covers `scopes` on
  records, documents, folders and entities; `identity` and `dataScope` on `POST /v1/auth/token`; `data_scope` and
  `identityOverrides` keys of a role, access profile, trigger rule or invitation; `assumable` keys of a role or access profile;
  and an app context's `meteringAxis`. Register the namespace for the app context (context-owned or tenant-wide) with `POST
  /v1/namespaces`; `entityBacked: false` keeps it a free-form label.
  - Messages: `Namespace '<namespace>' is not registered in this app context. Register it with POST /v1/namespaces before using
    scope:<namespace>.`; `<field>.data_scope['scope:<namespace>'] names namespace '<namespace>', which is not registered in this
    app context. Register it with POST /v1/namespaces first.` (likewise for `identityOverrides` and `assumable`); `meteringAxis
    'scope:<namespace>' names namespace '<namespace>', which is not registered in this app context. Register it with POST
    /v1/namespaces first.`
  - Values and keys a stored row already holds stay writable and removable by an update; a create that names one is refused, even
    when an item with its `externalId` exists. Matching of stored grants is unchanged.
  - `org` and `client` are no exception: they are not registered at signup, and unregistered `scope:org` or `scope:client` values
    were accepted unchecked before; register them before a write adds one.
  - Triggers and scripts that create or update items are writes too: one whose rule or code adds a value in an unregistered
    namespace now fails at run time with the same refusal, so register the namespaces they use before this release reaches you.
- **Version history shows what a read of the item shows, plus its ownership.** In every `GET .../versions` response (records,
  documents, entities, users, folders, schemas, roles, access profiles), `previousContent` holds only the fields a read returns,
  under the same names and form (for a record: `typeName`, `userId`, `scopes`, `geocodeStatus`, ISO-8601 timestamps), plus
  `userId` and `scopes` for a record, document, entity, folder or schema. `changedFields` (with its `summary` and `count`) covers
  only those fields, under those names. Code that reads a field from `previousContent` under its old name, or one a read does not
  return, must change. All of these changes apply to entries recorded before this release too.
  - A sensitive payload value is redacted when an entry is written and stays `[redacted]` for every credential. An entry stored
    without that redaction now has its sensitive values, judged against the type's current schema (so a field marked sensitive
    after the entry was recorded counts too), masked as `[redacted]` when served, unless your credential may reveal them. A diff
    that cannot be computed reports a fixed `error` message.
- **`POST /v1/runs` answers a principal's usage quota for the period with `402` `SUBSCRIPTION_LIMIT_EXCEEDED`** (was `429`
  `PRINCIPAL_QUOTA_EXCEEDED` with `Retry-After: 2`). The `message` is "Per-principal usage quota exceeded for this period.", with
  `meterId`, `limit` and `currentUsage`, and no `Retry-After`. Do not retry: the quota resets with its period.
- **Semantic and hybrid indexing take at most 1 MiB of text per item** (1,048,576 bytes of UTF-8: a document's body plus its
  schema's searchable fields, or a record's searchable fields). A create or update supplying more to a `SEMANTIC` or `HYBRID` item
  answers `400` and stores nothing; before, a text document between 1 MiB and the request size limit (about 6 MB) could be indexed
  semantically. A `SEMANTIC` or `HYBRID` file document whose extracted text is over 1 MiB is not indexed and reports the new
  `indexFailure.code` `INDEXING_TOO_LARGE` (not retried; its text stays stored and readable). `TEXT`-mode items are not limited.

### Added

- **Data export** (`POST /v1/admin/export`, `GET /v1/admin/export/{id}`; root API key), which answered `501` until now. It holds
  the data of the API key's environment, live or test (no `contextScope`), or only the contexts listed in `contextScope`, and runs
  in the background: poll until `status` is `completed` or `failed`, then download its tar volumes and `manifest.json`. `scope:
  "subject"` (one person's data) still answers `501`, and `ExportRequest.includeAuditHistory: true` is refused with `400`
  (`errorCode: audit_history_not_supported`): live data only.
  - `ExportRequest.revealSensitive` (default `false`): without it, sensitive field values are written as `[redacted]`. An export
    with `revealSensitive: true` is recorded in the read-access log with `action` `export` (`GET
    /v1/admin/access-log?action=export`).
  - `ExportRequestResponse.volumes` (`ExportVolume`: `number`, `fileName`, `sizeBytes`, `downloadUrl`); on `ExportManifest`:
    `exportId`, `sourceTenantId`, `complete`, `incompleteReasons`, `revealSensitive`, `readStartedAt`, `readFinishedAt`,
    `totalFiles`, `externalizedPayloads`, `manifestSha256`, `completenessVerified`.
  - An export is charged 20 credits per GB when it completes, and downloading it is charged as data out. The `UsageReport` credit
    breakdown has `dataExport` / `dataExportMilli`, and `UsageReport.limits` has `exportsPerDay` and `exportSizeLimitBytes` (your
    plan's or agreed figures), each with `value` and `source`.
- **New `GET /v1/public/search` parameters.**
  - `textMode`: `or` (any word, default), `and` (every word) or `phrase` (in order, optional `slop` 0 to 10); `stopwords`: `en`
    (default) or `none`. For `text` and `hybrid` searches with a `q`.
  - `minSimilarity`, 0.15 (default floor) to 1, on `semantic` or `hybrid`: it can only raise the floor. `minTextRelevance`, 0 to 1
    (default 0.3), on `hybrid`: how much of the keyword match is kept, as a fraction of the best keyword match's relevance. Each
    needs a `q`.
  - `publishedAfter` / `publishedBefore`: inclusive instants, `YYYY-MM-DDTHH:MM:SS.sssZ` or, on a whole second,
    `YYYY-MM-DDTHH:MM:SSZ`; only records whose `publishedAt` falls in the window, on record-mode and projection types, with or
    without a `q`. A type that offered public search before this release is ready once its schema is next saved (saving it once,
    with any change, starts the background re-index); until then a window answers `400` `PUBLIC_SEARCH_WINDOW_NOT_READY`.
- **Publish time in search results:** on a type whose public view offers search, authenticated search results (`POST /v1/search`,
  RAG, the agents' and MCP server's search tools) can carry `published_at` (epoch milliseconds) in `metadata`.
- **Search near a typed address.** `$near` on `POST /v1/search` also takes `{"address": "...", "radiusMeters": ...}` instead of
  `lat` and `lon`: the address is looked up to a point, and the response carries `resolvedNear`. It needs a `typeName`, the
  searched field must be a `geo` field of that type, and it needs the current Geocoding waiver.
- **`stemming` on a schema** (`POST /v1/schemas`, `PUT /v1/schemas/{id}`, schema responses): `en` or `none` (indexed exactly).
  Omitted, the account default applies, then `en`; an owner sets that default with `PATCH /developer/search-stemming`.
- **`recoveryWindowDays`: how long replaced or deleted copies** of record and document payloads, document text, uploaded files and
  extracted text are kept for recovery: `0` (none), `35` (default), `90`, `180` or `365`. Set it on a schema (`POST /v1/schemas`,
  `PUT /v1/schemas/{id}`), an app context (`POST /v1/app-contexts`, `PUT /v1/app-contexts/{contextId}`) or account-wide in the
  developer portal; the most specific level wins, and a schema or app-context response carries the value set on that schema or app
  context itself (absent when it inherits). A shorter window, or `0`, needs the account owner (root API key or developer portal).
- **Limits and refusals are visible.**
  - `GET /v1/usage` returns `limits`: each concurrency and rate limit in force for your account (`scriptExecutions`,
    `triggerRuns`, `webhookDeliveries`, `concurrentRuns`, `concurrentRunsPerUser`, `requestsPerMinute`) with `value` and `source`;
    and `refusals`, the requests each concurrency limit refused in the last 24 hours.
  - A script execution or run start refused by a concurrency limit carries `limitType` (`concurrency`), `limitName` (as in
    `limits`) and `limit` in its `429` body. A per-minute `429` from the API also carries `limitType` `rate` and `limit`.
    `errorCode` values are unchanged.
  - New `limit.reached` webhook event, sent to the webhooks subscribed to it (at most the ten oldest) when a concurrency limit
    refuses a request, at most once per environment, limit and hour, and never for the webhook delivery limit itself; `data`
    carries `limitName`, `limit`, `limitType`, `hourStart`, `reachedAt`.
- **`GET /v1/ping` reports `apiVersion`**, the version of the API surface the server publishes, the same version number as the
  SDKs generated from it (for example `0.52.0`). Compare it with your SDK's version: a server ahead of your SDK may offer
  operations and fields your SDK does not have yet.
- **`scopeFilters` may name one namespace more than once** (`POST /v1/search`, `POST /v1/rag`'s `search.scopeFilters`, the agent's
  `rag_ask` tool), meaning any of its values (`["org:a", "org:b", "org:c"]`), up to 50 entries (was 16).
- **`extraction.outcome` `CUT_SHORT`:** reading a file was stopped for taking longer than allowed for its size, or more memory
  than one file may use. Any text read by then is kept as for `TRUNCATED`, and `extraction.truncated` is then `true`.
- **An e-mail when public traffic stops** at the reserve kept for your own apps, the monthly limit, or your account's own overage
  limit: to the account owner, at most once a month for each, and not while the account is suspended or public access is off in
  both environments.

### Changed

- **File uploads are charged when the file arrives, by size.** Each upload and re-upload costs 0.1 credit, plus 0.02 credit for
  every started 1,000,000 bytes after the first. This replaces the document ingest fee for uploads (text ingests are unchanged).
  - Stored without its text being read, for a flat 0.1 credit: any file over 51,000,000 bytes, whatever its type
    (`extraction.outcome` `NOT_EXTRACTED`; `TOO_LARGE` appears only on files extracted under the earlier limit), and an image,
    audio or video file in a format recognized from its content. Other files, including archives, executables and images of a
    public-media type, pay the size price.
  - `POST /v1/documents/upload` answers `402` `SUBSCRIPTION_LIMIT_EXCEEDED` when the price of the declared `size` does not fit the
    month's remaining credit limit. A file whose price no longer fits when it arrives is deleted unprocessed and not charged, and
    its document reports `indexFailure.code` `SUBSCRIPTION_LIMIT_EXCEEDED`.
  - `GET /v1/usage` counts `documents.ingest.fileStored` and `documents.ingest.fileProcessed` (uploads charged each price) and
    `documents.ingest.fileRefused` (refused after arrival).
- **Keyword search matches other forms of a word.** Text is indexed with an English stemmed, accent-folded copy (`invoice` finds
  `invoices`, `cafe` finds `café`); an exact match scores higher. `stemming` on `POST /v1/search` and the `POST /v1/rag` search
  block sets it per request: `true` by default in `TEXT` mode, `false` in `HYBRID`; `COMPLEX` is always exact; public search takes
  the same defaults.
  - Items indexed before this release, or of a type whose `stemming` or account default changes, keep their indexing until next
    written.
  - Search storage counts the copy: about 0.8 times the size of English text, up to about the same size for other Latin-script
    text; none for text with no Latin letters or with `stemming: none`. Search ingest counts the text once.
- **Common English words no longer count in an `OR` or `AND` keyword search** (such as `and`, `the`, `of` and `to`, capitalised or
  not), so such a word neither widens an `OR` match nor is required by an `AND` match. A new `stopwords` option on `POST
  /v1/search` and the `POST /v1/rag` search block sets it: `en` (default) drops them, `none` keeps every word.
  - This changes the results of existing `OR` and `AND` searches on `POST /v1/search` and `GET /v1/public/search` (including a
    public search with no `textMode`: its default is `or`, in `text` and `hybrid`), and of the RAG search block in `TEXT` mode,
    the agents' `hybridSearch` tool and the MCP server's `hybrid_search` tool when they use `OR` or `AND`.
  - Unaffected: `PHRASE`, `COMPLEX`, a query made only of stopwords, the semantic leg, and an authenticated `HYBRID` search with
    no `textMode` (`PHRASE` by default). To match a stopword, send `stopwords: "none"` (`stopwords=none` on the public route; the
    RAG search block, the agent-run `search_content` tool and the agents' and MCP server's search tools take it too), or put it in
    a phrase.
- **A suspended account is refused.** Calls with its API keys or tokens answer `403` `errorCode` `ACCOUNT_SUSPENDED` ("This
  account is suspended. Contact Vectros support."), as do inference (`/v1/chat`, `/v1/rag`), a new run (`/v1/runs`), and the
  developer portal's writes and credential-issuing or end-user-data reads.
  - Still open: the public maintenance status, the portal's other reads, accepting the Terms, and actions that revoke, delete or
    turn something off.
  - Public reads and search answer `503` `UNAVAILABLE`.
  - A run in flight gets no new model call (`RUN_NOT_LIVE`) or tool call (`CONTEXT_UNAVAILABLE`); a call already made is charged.
    A trigger does not run; each refused firing shows as a trigger failure `PRINCIPAL_UNRESOLVED`, not retried.
  - Webhooks due while the account is suspended are not sent, either then or after the unsuspend. A file whose bytes arrive while
    the account is suspended is discarded: upload it again after the unsuspend (a public-media-type document as a new document,
    with a new `externalId` or none, because the pending upload URL targets the object that arrived and fails with `412`).
- **An account that has never accepted the Terms of Service is limited to accepting them.** Until then the developer portal and
  CLI can only read Terms status, accept the Terms, read the signed-in profile, list memberships and switch account; other
  developer calls answer `403` `TERMS_NOT_ACCEPTED`.
- **The limit on agent runs in flight at once now depends on the plan.** Per environment (and per user): Free 3 (1), Starter 5
  (2), Pro 10 (3), Scale 20 (5), Enterprise 40 (10); before, every plan allowed 20 (5). Over the limit is still `429`
  `CONCURRENT_RUN_CAP`, retryable. Concurrent script executions and trigger runs are unchanged: 10 per account on every plan.
- **Geocoding is no longer available on the Free plan:** no new `geo` field or geocoding source, no `$near` search, no signing the
  waiver, and no address lookups. Stored geo data is kept; upgrading to any paid plan turns geo back on for a tenant whose waiver
  is signed.
- **The Geocoding waiver has a new version** that also covers addresses sent in a search. A tenant whose owner signed the earlier
  version keeps geo on; to search near an address, an owner signs the current one in the developer portal, under Geo & geocoding.
- **A type is refused when its filterable fields need more search-index keys than the index can hold:** 36 (a `geo` field uses 2,
  a number, date or instant array 3, any other filterable field 1), or 35 for the public copy of a projection type whose view
  offers search, which also indexes the publish time (counted over the fields the view lists).
  - Filterable number, date or instant array fields are also limited in bytes of search-index range keys, each using 2 × (9 + the
    length of its fieldId) + 48: 240 on a record type (230 if it publishes whole records with public search), 253 on a document
    type; a projection type's public copy 240 (215 when its view offers search). A projection `publicView` type is held to its
    public copy's key count and range-key bytes as well. A schema write that adds past the key-count or range-key-byte limit is
    refused with `400`.
  - A type created before this release keeps saving while a change adds no key and no range-key bytes, but a projection type whose
    copies need more than 35 keys cannot start offering public search until a field leaves the view or is made non-filterable.
  - A `SEMANTIC` or `HYBRID` document whose payload would need more search-index keys than a vector can hold (each undeclared
    bounded value counts one) is refused with `400` on the write; a `TEXT` or `NONE` document is not. A `TEXT` or `NONE` document
    is also no longer refused for the size of its filterable payload values (`SEMANTIC` and `HYBRID` documents still are).
- **Newly refused on a write:** a blank `userId` on any write that sets an owner; a document title over 1,024 bytes of UTF-8
  (create, upsert, upload or update that sets it). An update or re-upload that leaves the title as it is keeps saving, even when
  an older `TEXT` or `NONE` document's title is longer.
- **Search refusals:** a semantic or hybrid search whose filters need more than the 100 conditions the index allows now answers
  `400` `SEARCH_FILTER_TOO_LARGE`, naming the count (it failed with a server error, or answered from text alone).
- **Newly reserved names.**
  - Field names starting with `_text_`, in any letter case: such a metadata key is not indexed, and a filterable schema field,
    filter or `sortBy` with the prefix is refused with `400`.
  - A payload or metadata key `parent_chunk_key` is ignored by search, as `text`, `timestamp` and the other platform keys are; a
    metadata key of exactly the name `index_created_at` is not indexed.
  - `published_at`, on a type whose public view offers search: a schema write giving such a type a filterable field of that name
    (or, on record mode, making it the view's publish condition field) is refused. A type that already had one is refused only at
    its next schema write; meanwhile the index holds the publish time under that name, so a filter on `published_at` matches the
    publish time. `sortBy=published_at` on `POST /v1/search` still works for your own field.
- **A projection type's `publishedAt` no longer moves when a published field or the expiry is edited.** On `GET
  /v1/public/records` and `GET /v1/public/search` it was the time the public copy was last rewritten; it now stays at the first
  write for as long as the record stays published. Republishing, or extending a passed expiry (a new publication), gives a new
  value. A copy already rewritten before this release keeps its current value; record-mode types are unchanged (creation time).
- **New `indexFailure.code` `INDEXING_DEADLINE_EXCEEDED`:** semantic indexing did not finish in one run (a hybrid item may still
  be found by keyword search). It is retried once automatically; if it stops again the item is not found by search at all until an
  update that changes it re-runs indexing.
- **Re-indexing is skipped or cheaper when indexed content did not change.** Updating a record field that is neither searchable
  nor filterable no longer re-indexes; re-indexing unchanged text (for example after an owner, folder, filterable field or
  `externalId` change) no longer re-computes embeddings. Search results are the same.
- **Version history entries.**
  - A change made with the root key, or a scoped token minted without a user, records `changedBy` `key:<keyId>` (was `SYSTEM`); a
    scoped token bound to a user records that user, however bound.
  - A record of a history-keeping type, or an upload started but never completed, removed because it expired, gains a `DELETE`
    entry with `changedBy` `SYSTEM` and `changeReason` `Expired by its time to live` (before, its history ended at its last
    write).
  - For both of these changes, entries recorded earlier keep their values.
  - A type with `capabilities.auditHistory` `false` leaves only a tombstone on delete or expiry: no `DELETE` entry, and `GET
    /v1/records/{id}/tombstone` omits `deleteVersionId`. Entries from while it kept history remain; types that keep history are
    unchanged.
  - Finishing a record's indexing no longer adds an `UPDATE` entry (it still writes `indexStatus` and moves `version`), so
    `previousVersion` values in `GET /v1/records/{id}/versions` can skip numbers. Geocoding an address into a `geo` field, or
    requesting a re-geocode, adds one only if coordinates were written or cleared, with `changeReason` `Geocoded:
    recordType=<type>` (was `Updated: recordType=<type>`); a status-only change (not found, failed, held, retried) adds none.
    Earlier entries are unchanged.
- **App contexts.**
  - The CLI's bootstrap credential can change `identityProjectionClaims`, `allowSelfErasure` and `selfErasureGraceDays` of its own
    app context with `PUT /v1/app-contexts/{contextId}` (before, only a root key could). With `POST /v1/app-contexts?upsert=true`,
    a credential confined to one app context may update only that one.
  - `POST /v1/app-contexts` for an existing `contextId` without `?upsert=true` returns only `contextId` and `created` to a
    credential without `app-contexts:r` or confined to another context (it returned the settings). Root keys, credentials that may
    read the context, and `?upsert=true` still get the full body.
- **An access profile's `identityProjection` follows each sign-in** through the app context's identity provider, matching
  `identityProjectionClaims` and the claims asserted now: values are updated, newly declared names added, and names no longer
  declared or asserted removed (an empty result removes `identityProjection`). It used to be filled once. A member who never signs
  in there keeps their values.
  - Captured `exp`, `iat` and `nbf` claims are epoch seconds, as in the token (in `identityProjection` they were epoch
    milliseconds); a value captured before this release reads as an object until that user next signs in.
- **`GET /v1/admin/logs` limits:** a window (`startTime` to `endTime`, or now) of at most **7 days** (longer answers `400` naming
  the limit), and **2** log searches in progress per tenant (more answers `429` with `Retry-After`). Within these limits and in
  time, results are unchanged. A search that does not finish in time answers `400` `LOG_SEARCH_TIMED_OUT` instead of an empty
  list.
- **Concurrent writes from one account are queued, not refused.** Simultaneous script and trigger commits, run starts, and prepaid
  chat and RAG calls no longer refuse each other: a run start or chat call is no longer answered `429 BALANCE_BUSY` because
  another write was in progress, and no script commit refused for a conflict with the account's own metering.
- **Usage counters update about a second after the write.** `GET /v1/usage`, and plan limits reading the same counters, reflect a
  script or trigger commit shortly after it returns.
- **`POST /v1/runs` with an `Idempotency-Key` whose run is still starting** waits up to 3 seconds for it before `409
  IDEMPOTENCY_IN_PROGRESS` with its id; still starting after that, `503` `BALANCE_UNAVAILABLE`, to retry. It never names a run
  that did not start (if the first request was refused, the retry starts the run). Until a run has started, `GET /v1/runs/{id}`
  and `GET /v1/runs` do not return it and `POST /v1/runs/{id}/cancel` answers `404`.
- **Documentation only: matching is exact, case included**, for `externalId` (records, documents, uploads, users, entities), a
  `unique` lookup field and a lookup's `value`: `Ab-1` and `ab-1` differ and nothing is trimmed, so lowercase a human-typed value
  such as an email address first. Behaviour is unchanged.

### Fixed

- **A record or document the keyword index refuses no longer reads `INDEXED`** while keyword search cannot find it. It ends
  `indexStatus: FAILED` with `indexFailure.code` `TEXT_INDEX_FAILED` (still found by semantic search) or `INDEXING_FAILED`
  (keyword-only items), and is not retried.
- **A failed read of a large payload while indexing is no longer treated as no text:** the item ends `FAILED` and is retried,
  instead of ending `SKIPPED` or indexing part of its text. A retry after a failed read during an update does not bill ingest
  again for unchanged text.
- **A create that returns an existing record or document** (`externalId` in use) now carries `payloadPartial: true` when its large
  payload cannot be read, as a read by id does.
- **A CSV file's text is read again.** A CSV with more than a few rows was stored without text (`extraction.outcome`
  `UNSUPPORTED`) and could not be searched; such a file keeps no text until uploaded again.
- **A field named `class` is an ordinary field** in record, document, entity and user payloads (any depth), captured identity
  claims and schema field names. Before, a write could succeed but the item could not be read, listed or updated; such items can
  be read again. Indexing, version history and triggers skipped meanwhile are not replayed.
- **`createdBefore` no longer drops an edited record from a keyword search.** `TEXT` search and the keyword half of `HYBRID`
  (`POST /v1/search` and every route taking `createdAfter` / `createdBefore`) filtered on last indexing time; they now filter on
  creation time, for items indexed from this release on (items last indexed before it keep the old behaviour until their next
  edit). Every mode judges both by the same creation time, allowing 30 seconds either way for caller clock difference, so a record
  first indexed more than 30 seconds after creation is no longer returned by a `createdAfter` later than its creation (until now a
  semantic search could still return it).
- **A semantic range search over the elements of a `number`, `date` or `instant` array field finds its matches** (it answered
  `200` with an empty list; hybrid found such a record only if its text matched too, and now finds it by meaning as well). Text
  search was not affected. Records indexed before this release are found this way once next updated.
- **`auditDisposition: "purge"` works for every subject type** on `POST /v1/erasure-requests`: `user` and any entity-backed
  namespace, including your own (any namespace other than `org` and `client` was refused with `400`). It now finds a version
  through every owner it had when written, and an entity's history through each of its parents. A namespace without entities is a
  label, not a subject, so nothing is found through it.
- **Deleting an app context removes the audit history of entities in namespaces registered to it** (it stayed until the account
  was deleted).
- **A membership record type keeps a single schema.** A second schema of a type an identity namespace uses for membership (a
  `basedOn` variant or another base), or pointing `membershipRecordType` at a type with several in the grant-record app context,
  now answers `400`. Both were accepted, and membership in that namespace then resolved to nothing for every user.
- **A role still in use cannot be deleted.** `DELETE /v1/app-contexts/{contextId}/roles/{roleId}` answers `409` when a trigger
  rule in the context composes it, or a bound issuer assigns it through `selfSignupPolicies` (as already for an access profile),
  or when either cannot be read. Before, the delete succeeded: the rule lost that access (one left with no role no longer runs)
  and new self-signups of that type were refused.
- **A script execution is no longer refused over the concurrency limit while fewer than the limit run** (bursts could be refused
  with free slots). A trigger run waits for a slot as before. During a brief fault in concurrency tracking, a request may be
  admitted unchecked, or refused with this `429` below the limit; retry it.
- **`POST /v1/records/batch`**
  - no longer times out (`504`) on large batches billed as overage;
  - a `429` for too many collisions sends only `Retry-After` (seconds to window reset) with `errorCode` `RATE_LIMITED` as before,
    not `X-RateLimit-Limit` / `X-RateLimit-Remaining` (it sent the collision allowance, 100, as `X-RateLimit-Limit`, which read as
    the per-minute limit).
- **Writes to one record in one all-or-nothing batch, script or trigger run are now charged one version-history entry** (they are
  stored as one change with one entry, but each write was charged audit storage), sized at the record as it was before the batch
  or run; an update or increment of a record created in the same batch or run is not charged. Single writes are unchanged; past
  charges are not adjusted.
- **A record's update triggers no longer run when the platform repairs the record** after a large payload failed to store
  following a script's or batch's writes (the repair ran and billed every update trigger of the type, even for a just-created
  record); no history entry is added.
- **`Retry-After` and error-detail fixes.**
  - `POST /v1/runs` rate limits (`429` `RATE_LIMITED`, `PRINCIPAL_BURST_EXCEEDED`, `PROBE_BUDGET_EXHAUSTED`) give the seconds to
    window reset, 1 to 60 (was always `2`).
  - `POST /v1/scripts/execute` does too when the uniqueness-probe budget is spent (was `60`).
  - `POST /v1/runs`' monthly credit limit `402` now carries `meterId`, `limit` and `currentUsage`, as the principal-quota `402`
    does.
- **API reference corrections.**
  - Nine operations that described their own `429` (`POST /v1/records/batch`, `/v1/scripts/execute`, `/v1/chat`,
    `/v1/documents/{id}/ask`, `/v1/rag`, `/v1/runs` and the three public read routes) now list the headers they send:
    `Retry-After`, and `X-RateLimit-Limit` / `X-RateLimit-Remaining` where sent.
  - Every `POST`, `PUT`, `PATCH`, `DELETE` and `GET` operation documents the `503` `WRITE_FROZEN` (maintenance pause; retry after
    `Retry-After`) and `402` `SUBSCRIPTION_LIMIT_EXCEEDED` (for example your monthly credit limit or an app context's per-user
    cap) it can answer. These already existed; SDKs may now raise their specific error classes.
  - `includedCredits` in `GET /v1/usage` equals `limit` unless an overage agreement sets a different included amount, reported
    even with no monthly limit. The value is unchanged.

## 0.51.0 — 2026-11-25

### Breaking changes

- **`size` is required on `POST /v1/documents/upload`**: the file's exact length in bytes, 1 to 104857600 (for a document of a
  public-media type, up to 10485760, or the type's lower `maxBytes`). Without it the request is a `400` `SIZE_REQUIRED`, and an empty
  file cannot be uploaded. PUT to `uploadUrl` with every header in `requiredHeaders`, which now always includes the `Content-Type` the
  URL was signed for, and a body of exactly `size` bytes; any other type or length is refused (`403 SignatureDoesNotMatch`).
- **Java SDK only:** `size` is the `FileUploadRequest` builder step right after `fileName`
  (`FileUploadRequest.builder().fileName("a.pdf").size(48213L)`), so a chain that sets another field between them no longer compiles;
  `getSize()` returns `long` instead of `Optional<Long>`.
- **Moving or retyping needs create access at the destination.** An update that changes an item's ownership (`scopes`, `userId`) or a document's type (`schemaId`) now also needs the matching create grant (`records:c`, `documents:c`, `entities:c`, `folders:c` or `schemas:c`, typed where the resource is) covering the whole result, unchanged labels included. With no create grant on the type it is a `403`; with one that doesn't cover the result, a `400`. These updates previously returned `200`. Root API keys and edits that change neither are unaffected.
- **`sortBy` on `POST /v1/search` is now a string, not a one-value enum.** It takes `distance` or a field id, so the
  generated `SearchRequestSortBy` type is gone from the SDKs: pass the string `"distance"` instead. The values `distance`
  accepts and returns are unchanged.
- **A `consistent` query parameter on any data endpoint other than `GET /v1/records/{id}` is now a `400`** (record lists, lookups and
  versions, documents, folders, entities, schemas, users and search, writes included). It was previously ignored. It is refused rather
  than ignored because it promises a strongly consistent read that only that endpoint gives (see Added).

- **A version conflict inside a script is now retried, and answers `409`, not `400`.** An update a script does not catch that
  finds the item changed since the script read it (`VERSION_CONFLICT`, sent with `expectedVersion`) is reported as
  `CONCURRENT_MODIFICATION`: a trigger rule runs the script again from fresh reads, and `POST /v1/scripts/execute` or an agent's
  script tool answers `409` instead of `400` `SCRIPT_ERROR`; a caught conflict's message carries `"errorCode":"VERSION_CONFLICT"`.
  An `expectedVersion` that can never match (an item created or updated earlier in the same run, with no stored version, above its
  current version, or below 1) is now a `400` inside a script or an `atomicity: all_or_nothing` record batch, where the item reads
  `invalid` instead of `conflict`.
- **An `externalId` or `unique` field value too long to be kept unique is refused with a `400` naming the field.** Each one is
  now kept unique by a key that also carries its type and field, and that key has a size limit. So a create or
  update that SETS a value longer than about 900 bytes once URL-encoded is refused. For example, about 100 CJK characters in an
  `externalId`, or a long `unique` value, which records and documents accepted before. An item that already holds such a value
  keeps working while that value is unchanged. For entities and users, the same request already failed with a `500`; it is now
  the same `400`.
- **Fewer records fit in one `all_or_nothing` batch or one script run when they carry an `externalId` or `unique` values.**
  Each `externalId` and each value of a `unique` lookup field now adds one row to the transaction (100 rows at most). An
  `all_or_nothing` request to `POST /v1/records/batch` holds up to 49 records that each carry an `externalId` (50 before), about 32
  when each also carries one `unique` value; over that it is refused with `batch_refused` and nothing is written. In a script run,
  creating a folder costs 4 rows (3 before), and a record or document 1 more per `externalId` and per `unique` value. Send larger
  imports as several requests, or with `atomicity: best_effort`, which has no such limit.
- **An update inside a script, a trigger or an `atomicity: all_or_nothing` record batch now commits only if the item is
  unchanged since that update read it.** If a record, document, folder or entity changes between the update call and the end of
  the run or batch (another request, a delete, or a platform write-back such as an index status), nothing staged is written:
  `POST /v1/scripts/execute` answers `409` `CONCURRENT_MODIFICATION`, a trigger rule runs the script again (each run is billed) and
  the batch is retried, even if the script caught the update's error. Previously only a write landing in the last moments before the commit was caught: an earlier one was overwritten,
  fields the update did not send included, and an update could re-create an item deleted meanwhile. A slow script that updates a
  frequently written or searchable item may now be re-run more often.

### Added

- **Atomic increment: `POST /v1/records/{id}/increment` (`incrementRecord`) and `vectros.records.increment` in scripts.** Adds
  `by` to one `number` field in a single operation, optionally only while the new value stays within limits (`where`), with an
  optional `Idempotency-Key`. Requires `records:u` on the type and is charged as a record update; agents get it as the
  `records_increment` tool.
- **Script-only writes: `writePolicy` on a record schema.** A record type can fence `create`, `update` and `delete` so that only
  the script versions it admits, named by their `seal` (now returned on every script version) and by how they run (`execute`,
  `trigger`, `tool`), can make that write; any other write is `403` `WRITE_POLICY_REFUSED`, root API keys included. Removing a
  fence or admitting more needs the new `write-policy-declare` capability.
- **Scripts can call HTTPS endpoints outside Vectros with `vectros.http.request`.** A call goes only to a destination an account owner declared and signed the outbound call waiver for, from a script version that declares `http.request` (which needs the `script-egress-declare` capability) and that an account owner approved for that destination. A destination can authenticate with a named secret that the script never sees, and a trigger's retry of the same call carries the same `Idempotency-Key`.
- **Edge caching for public record types: `publicView.cacheSeconds` and `publicView.purgeListsOnChange`.** `cacheSeconds` (0 to
  86400, default 0) is how long the edge may serve a type's public get, list and search answers. Cached answers are purged when a
  record stops being public, and with `purgeListsOnChange` also when a public record changes; each purged path costs 0.5 credits
  from the public budget.
- **`public_view.changed` webhook event.** Sent when a record of a type with a public view becomes publicly readable
  (`published`), stops being publicly readable (`unpublished`), or, with `purgeListsOnChange`, changes while it stays public
  (`updated`). It carries the record's ids and the time (`changedAt`), never field values: use it to clear your own caches.
- **`Idempotency-Key` on `POST /v1/admin/public-keys`.** A retry with the same value within 30 days returns the original key, and
  the same server secret for a server key.
- **Public cache hits in the usage report:** `reads.calls` adds `edgeHits`, `unitsUsed`, `unitsAllowance`, `unitsRemaining`,
  `edgeHitsOverageCredits` and `edgeHitsOverageCreditsMilli`. The credit breakdown adds `publicAccess` and `publicAccessMilli`, which include edge cache purges.
- `POST /v1/auth/issuers/{issuerId}/request-approval` asks a platform operator to approve a `pending_verification` issuer that cannot
  be verified with a claim challenge; `IssuerResponse` gains `approvalStatus`, `approvalRequestedAt` and `approvalDenyReason`.
- **Public images are processed.** An upload of a public-media type is re-encoded, which removes its metadata (location included).
  The document's `media` gains `url` and `rejectReason`, and the upload response carries `media`.
- **Order search results by a field.** On `POST /v1/search`, `sortBy` also takes the id of a filterable, non-sensitive `number`
  or `date` field of `typeName`, with `order` (`asc` or `desc`), and `query` becomes optional with it.
- **Search with filters and no query.** `POST /v1/search` and `GET /v1/public/search` accept filters without a query and return
  the matching records in a fixed order.
- **Listing records:** the `GET /v1/records` description now says that `type` returns only records of
  that type, and that a page can hold fewer than `limit` records (or none) while `nextCursor` is set: page until it is null.
  The behaviour is unchanged.
- **Public search range filters:** `GET /v1/public/search` takes `filter.<field>.from` and `filter.<field>.to` (inclusive) on a
  public filterable `number`, `date` or `instant` field.
- **Public search set filters:** `GET /v1/public/search` takes `filter.<field>.in=a,b` (1 to 10 values) on a public filterable
  `string`, `enum`, `number` or `instant` field; on an `array` field of `string`, `number` or `instant` elements it matches a record
  when any element is in the set.
- **Public search filters on an `instant` field:** an exact value, a range (`.from`, `.to`) or a set (`.in`), each a moment in UTC
  written `YYYY-MM-DDTHH:MM:SS.sssZ`.
- **Order public search results by a field: `sortBy` and `order` on `GET /v1/public/search`.** `sortBy` takes a filterable
  `number`, `date` or `instant` field the type's public view publishes, `order` is `asc` (the default) or `desc`, and `q` is
  optional with it.
- **A public search near a place whose page is flagged `incompleteResults` and has no results is no longer billed or cached.** A flagged page with some results, cut short by a limit, is not cached either.
- **`itemType` on an `array` schema field** (`string`, `number`, `boolean`, `date` or `instant`): when set, each element of a
  value must be of that type.
- **New field type `instant`:** a moment in time, sent as an RFC 3339 date-time with an offset and stored and returned in UTC to
  the millisecond; lookups, filters and `sortBy` compare it by time. `FieldDef.fieldType` gains the value `instant` in every SDK:
  an exhaustive `switch` over it needs a case for it, and a client on an older SDK that rejects unknown enum values may fail to
  read a schema that declares one.
- **Address geocoding is charged: 1 credit for each address looked up** for a `geo` field filled from an address, charged when the
  result is written to the record. The usage report adds a `geocoding` section, and the credit breakdown adds `geocodeStored` and
  `geocodeStoredMilli`.
- **`POST /v1/records/{id}/geocode`** looks up one geo field's address again (body `{"field": "<geo field id>"}`, scope
  `records:u:<type>`) and answers `202`. The re-check is charged 1 credit when its result is saved on the record.
- **`geocodeStatus.status` has a new value, `LOW_CONFIDENCE`:** the address matched only uncertainly, so the field gets no
  coordinates; code that handles every status value should handle it.
- **A strongly consistent read by id: `GET /v1/records/{id}?consistent=true`** (`consistent` on `getRecord` in the SDKs,
  `vectros.records.get(id, { consistent: true })` in scripts) reflects every write to the record that completed before the request.
  It is metered as one ordinary read.
- **A script can ask to be run again: `vectros.retry({ reason })`.** It ends the run without writing anything and reports it as
  `CONCURRENT_MODIFICATION` with the `reason`, so a trigger rule runs it again from fresh reads and `POST /v1/scripts/execute`
  answers `409`.

### Changed

- **An issuerId retired by an app context's deletion can be registered again by the same provider:** `POST /v1/auth/issuers`
  under it succeeds when `issuer`, `jwksUri`, `audience` and `subClaim` match exactly, and is otherwise `400` `ISSUER_ID_RETIRED`.
  An `issuerId` retired by an operator release, or before this release, stays retired. The deleted context's access profiles are
  gone: invite each user again.

- **The opt-in per-principal burst limit is now charged.** An account opted in to it is charged 1 credit for every 2,500 requests it counts, totalled for each context each month; a request refused for being over the limit is not charged. Requests before this release are not charged.
- **Per-principal usage tracking is charged on each context's monthly total.** An account opted in to it is charged on the total of the writes and deletes it counts across all of a context's users and scope values for the month.
- **A public projection type can be listed by any lookup field it publishes:** `GET /v1/public/records/{type}?<field>=<value>`
  on a `projection` with `publishWhen` answers with the published records for the value, instead of `400`
  `PUBLIC_LIST_FIELD_NOT_ALLOWED`. Existing published records gain the lookup when the type is republished
  (`POST /v1/schemas/{id}/republish`); until then the type lists as before. A public copy's write fee now counts its lookup slots.
- **An `asset` or `assets` field can be declared on any base schema**, not only on one with a `publicView`; its images are public
  only while the record is public under a `publicView` that serves the field.
- **`GET /v1/documents/{id}/download` on an image** (a type with `fileProfile: PUBLIC_MEDIA`) returns a link to a
  private copy of the processed image, whether or not the image is public; the uploaded file itself is not kept. A rejected,
  still-processing or taken-down image answers `409` `NO_DOWNLOAD_FOR_MEDIA`.
- **A trigger refused for your app's rate or concurrency limit now tries again for up to 75 seconds** before the 15-minute
  retry, so it usually runs within about a minute. Every run that executes is metered; time spent waiting is not.
- **`GET /v1/public/search` can answer `429` `PUBLIC_SEARCH_BUSY`** when too many public searches are in progress at once. Retry after the `Retry-After` delay (about a second). The search is not charged.
- **Public reads and search no longer answer `503` `PUBLIC_ACCESS_NOT_LAUNCHED`.** An account whose public access is ready is served; the code stays defined but is never returned.
- **A token minted with `userId` alone now counts toward that user's per-user limits** (the burst limit and the monthly write
  cap, where enabled). It still does not act as that user; when `scope.identity.userId` is also set and differs, that one is
  counted. Tokens minted before this release are counted once re-minted.
- A chat, RAG or document-ask call that ends early after streaming part of its answer is now billed for its input and the output already streamed; a call that streamed nothing is still not billed.
- `POST /v1/runs/{id}/cancel` is no longer refused when the account is over its monthly credit limit or the user is at their usage quota.
- **Public cache hits count against your read allowance, at a third of a read each.** Public traffic can therefore push authenticated
  reads into overage sooner. With no public cache hits, nothing changes.
- **`reads.calls.overage` counts read-call equivalents**, so it includes public cache hits at a third each.
- **Geo fields, geocoding and search near a place are turned on per tenant by an owner of the account**, who signs the Geocoding
  waiver in the developer portal (an account that holds a Business Associate Agreement accepts its current version first). While it
  is off, a schema write that adds a `geo` field or a `geocode.from` source and a `$near` filter are `400`, and public `near.*` is
  `400` `PUBLIC_SEARCH_NEAR_NOT_AVAILABLE`; a schema that already has a geo field stays editable.
- **Search filters on `date` fields compare ISO-8601 operands by time.** On a field the schema declares `date`, an ISO-8601
  operand in `POST /v1/search` and RAG `search.filters` is converted to the stored time; before, only epoch milliseconds matched.
- **The type of a `rangeEnabled` lookup field can no longer change.** A schema update that re-declares its `fieldType` is now `400`;
  before it was accepted and the existing records dropped out of range lookups. Add a new field instead.
- **Schemas of one name must agree on the types of a lookup they both declare:** a save that adds such a lookup, or changes the
  type of one of its fields, so that its types differ from another schema of that name is now `400`; before it was accepted. A
  declaration saved unchanged is always accepted.
- **A unique value of a record, document or folder can no longer change hands within one script run or one `all_or_nothing`
  batch.** Freeing an `externalId`, a `unique` value or a folder slug and giving it to another item in the same run or request now
  writes nothing (the batch reports `batch_refused` for every item); this includes deleting a record and creating a new one with its
  `externalId`, which used to create it. Free the value in one request and reuse it in the next, or update the existing item.
- **`POST /v1/documents/upload` naming an `externalId` another document holds now answers `403` when your credential cannot update
  that document** (`documents:u`). It answered a `400` when the document was outside your credential's data scope or was a text
  document, a `409` (`PUBLIC_MEDIA_IMMUTABLE`) for an uploaded public-media document, and the `403` for any other file document.
  With `documents:u` on it, the answers are unchanged.
- An account owner's `vectros login` session can push a script version that declares `http.request`.
- The `providerAlias` description of `POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask` says that a request without it is served by the platform.
- **Plan request rate limits are higher:** Free 200 requests per minute (was 60), Starter 1,000 (was 300), Pro 2,000 (was 600), Scale and Enterprise 4,000 (was 1,200).

### Fixed

- **`validation.minItems` and `validation.maxItems` are now enforced on `array` fields:** a write outside the limits is `400`,
  naming the field; they were accepted but not checked. A write that leaves the array as stored is still accepted, so existing
  records stay updatable. On a `sensitive` array field, a write that sends the array is accepted unchanged only with a token that
  carries the reveal scope for the type. A schema that sets either limit on another field type (except `maxItems` on an `assets`
  field), a negative value, or `minItems` greater than `maxItems` is now `400` when the limit is added or changed.
- Scoped tokens (`st_*`) now apply the limits agreed for your account (rate limit, monthly credit limit, extra models, key cap), the same as API keys. Tokens minted earlier get the new limits once re-minted.
- `POST /v1/folders`, `PATCH /v1/folders/{id}` and `PUT /v1/folders/{id}` return the folder's stored `version`. A create returned
  `null` and an update returned the version from before the write. Passing the returned `version` back as `expectedVersion` now
  works as documented.
- **An exact `filter.<field>` on a public `date` field of `GET /v1/public/search` now matches.** The value is a calendar day,
  `YYYY-MM-DD` in UTC, and matches records whose date falls on that day; before, such a filter matched nothing. Any other spelling is
  `400` `PUBLIC_SEARCH_FILTER_NOT_ALLOWED`.
- **A search filter that matches any of several numbers now answers correctly when one of them is negative** (`$in`, `$nin` or a
  list of values on `POST /v1/search`, keyword and hybrid modes): it matched every item. The same fix applies to `GET /v1/public/search` on a type whose
  public view publishes by a number field with a negative published value.
- A search filter naming one value of an `array` field now matches a record when any of its `string`, `number` or `boolean`
  elements equals it; the whole list was compared as one string, so a filter on one element never matched. Records written before
  this release are found by an element once a write changes them.
- `POST /v1/users/invite` and `POST /v1/users/invite/resend` now send the invitation email to an address containing any character
  other than letters, digits, `.`, `_` and `-` before the `@`, such as `+` in `name+team@example.com`. Before, no email was sent to
  such an address and the response read `emailSent: false`.
- Lookups by range, prefix, or `value` on a range-enabled field, and lookups beyond the fast lookup slots, now return each record's and each document's current `version`. Before, they could return a lower value when the lookup field was added to the record, or the lookup was added to the type, after the record was created.
- **A repeated or concurrent create of a record, document or folder no longer writes a second one with the same
  `externalId`, `unique` field value or folder slug.** It returns the existing item as an idempotent create does (`200`,
  `created: false`) or the ordinary duplicate `400`; two creates at exactly the same moment can get a retryable `409`. An update
  moving a `unique` value, or a document's type, onto one another item has just taken is the `400` too, not a `409`. Items stored
  before this release are checked as before.
- On a searchable type, the platform's indexing no longer runs the type's `UPDATE` trigger rules: a write runs them once, and a create runs none.
- A record or document written again soon after it was created has one search entry, and no second entry is indexed or charged.

## 0.50.0 — 2026-11-14

### Breaking changes

- **Reserved names:** a `filterable` schema field whose id starts with `_geo_`, or is named `publicCopy` or `public_copy_owner`
  (any case), is a `400` on schema create and update, and an existing schema that declares one is refused on its next update until
  the field is renamed or made non-filterable. A search filter on `publicCopy` or `public_copy_owner` is a `400`, and payload keys
  with these names are not indexed. A record already indexed with such a key is left out of search until it is next written
  with a change: after renaming the field, re-save those records or ask for a reindex.
- **`fileType` on `POST /v1/documents/upload` is optional, and when sent must be a media type (`type/subtype`)**; any other string
  is a `400`. When omitted it is inferred from `fileName`; it is stored lower case, without parameters.
- **Java SDK only:** `SearchRequest.getQuery()` and `FileUploadRequest.getFileType()` return `Optional<String>`, because both fields
  are optional. Builder chains compile unchanged. The REST API is not affected.

### Added

- **`GET /v1/runs`** lists runs, newest first, filtered by `status` and `agentId` and paged with `startFrom`/`nextCursor`; the root
  key must name `contextId`, `userId` or both. A page may hold fewer runs than `limit`, or none, while `nextCursor` is present.
- **`runs:c:<agent>` and `runs:r:<agent>`** limit a role to the stored agents it names; a bare `runs:c` or `runs:r` still covers all.
- **Per-agent spending caps:** `budget.periods` sets a `maxInferenceCents` per `HOUR`, `DAY`, `WEEK` or `MONTH` (`402`
  `AGENT_BUDGET_EXHAUSTED`; `BUDGET_EXCEEDS_PERIOD_CAP` for a run that can never fit). `GET /v1/agents/{id}` returns `periodUsage`.
- **The `rag_ask` run tool** answers from the content the run's caller can read, billed from the run's budget;
  `budget.ragMaxInferenceCents` caps what one run's `rag_ask` answers may cost.
- **Stored scripts as agent tools:** a tool entry may name a `script` (`{ name, version }`) that declares an `inputSchema`, run with
  the caller's permissions (read-only unless `allowWrites`). `POST /v1/scripts/execute` also enforces a declared `inputSchema`.
  Each call may run up to 10 seconds and a run may make up to 12; a call refused before it ran (a rate, credit or concurrency
  limit) is listed with `toolCalls[].outcome` `NOT_STARTED` and does not count against the 12.
- **`optInOperations` on `POST /v1/scripts`** and in script responses (omit it or send an empty list), and two capability names for
  `granted_capabilities`: `public-publish` and `script-egress-declare`.
- **End-user account deletion, `/v1/me/erasure`:** `POST` schedules the deletion of the signed-in user's data and access in the app
  context after its waiting period, given an ID token from a sign-in in the last 5 minutes; `GET` and `POST .../{id}/cancel` show and
  cancel it. Turn it on per app context with `allowSelfErasure` (otherwise `403` `SELF_ERASURE_NOT_ENABLED`) and set
  `selfErasureGraceDays` (0 to 30, default 7). Issuers gain `acceptedIdTokenClientIds`. `/v1/erasure-requests` shows a waiting
  self-requested deletion as `accepted`, and one cancelled before it started as `failed` with `failureCode: cancelled` (do not resubmit it).
- **A self-signup policy can bind more than one role:** `additional_role_ids` (up to 9), composed after `role_id`.
- **The `geo` field type and location search.** `geo` is in a limited pilot and is refused unless it is enabled for your account. On
  `POST /v1/search`, a `$near` filter (`lat`, `lon`, `radiusMeters`) keeps content within the radius, results carry
  `distanceMeters`, `query` becomes optional, `sortBy: "distance"` orders a `TEXT` search nearest first, and `incompleteResults`
  marks a distance-ordered result that hit its limits. An item whose location is not a valid point is `INDEXED` with `indexFailure`
  `LOCATION_NOT_INDEXED` (so `indexFailure` can now be present on an `INDEXED` item: if your code treats its presence as a failure,
  check `indexStatus` instead); one with a location and no searchable text ends `INDEXED`, not `SKIPPED` (unless its `indexMode` is
  `SEMANTIC`). `$near` (on `POST /v1/search` and MCP `hybrid_search`) is a `400` unless location search is enabled for the account.
- **Geocoding for `geo` fields (limited pilot):** a `geo` field of a record schema can declare `geocode: { "from": [...] }`, up to
  10 distinct fields of the same schema that hold its address (`string`, `enum` or `number`, never `sensitive`; a `400` otherwise, and
  on a schema whose `allowedSurfaces` include `document`). When a write changes the address and sends no value for the geo field, the
  write succeeds, the field is cleared, and its location is looked up afterwards; a geo value you send is kept for its address.
  Records gain a read-only `geocodeStatus` per field: `status` (`SUPPLIED`, `OK`, `NOT_FOUND`, `FAILED`, or the in-progress value the API reference lists), an optional
  `reason`, an open string to which values may be added (now `DAILY_LIMIT`, `TEMPORARILY_UNAVAILABLE`, `ADDRESS_TOO_LONG` for an
  address longer than 200 characters, `METADATA_LIMIT`, `NOT_ENABLED` or `ADDRESS_REJECTED`), and once found `provider`,
  `attribution` and `geocodedAt`. Lookups are limited per account per day (a record over the limit waits with `DAILY_LIMIT` and is retried on a later day);
  a `TEMPORARILY_UNAVAILABLE` lookup is retried a limited number of times, then stays `FAILED` until the address changes, as every other failure
  reason does (editing other fields does not retry it). The lookup cache holds
  only a keyed one-way value of the address and the location, removed with the record, its app context or the account, and after
  180 days without use. Existing records are geocoded when next written. Geocoding a record sends only its address to Amazon
  Location Service; nothing else about the record is sent. Address geocoding runs on Amazon Location Service under our AWS BAA;
  the location provider may process the address outside the US. Addresses in Japan are not geocoded.
- **Public record types:** `publicView` on a base record schema (`mode` `projection`, the default, publishes the listed `fields`
  through a public copy billed as record writes; `record` publishes the whole record), with `publishWhen` and `ownedBy`; records carry
  `publicId` and `publicState`. New: `GET /v1/records/{id}/public-view`, `POST`/`GET /v1/schemas/{id}/republish`. A `publicView`
  needs the `public-publish` capability and the tenant's public access turned on by the account owner. `pv_` type names are reserved. A published
  projection record takes two rows of an `all_or_nothing` batch (about 40 fit in one).
- **A `geo` field on a public `projection` copy, at a declared precision (`publicView.geoPrecision`):** each listed `geo` field maps
  to `"exact"` or a whole number of metres from 100 to 100000, the minimum edge of a grid cell; the public copy holds only the
  centre of the cell that contains the location (cells are somewhat larger away from the equator). The record, and searches with
  your own credentials, keep the exact location. A listed `geo` field with no entry is `400 PUBLIC_VIEW_GEO_PRECISION_REQUIRED`; a
  value outside the range, an entry for a field that is not a listed `geo` field, `geoPrecision` in `record` mode, or a variant
  whose listed field is `geo` when its base's is not (or the reverse) is `400 PUBLIC_VIEW_GEO_PRECISION_INVALID`. Changing a
  published precision, in either direction, needs the `public-publish` capability and public access, as listing another field
  does, and rewrites the public copies: the grids of two cell sizes do not line up, so a location seen before and after a change
  narrows to where the two cells overlap. A coarsened location still shows roughly when a moving record crossed a cell boundary,
  because a copy is rewritten only when its cell changes, or when a geocoded field's address changes (the copy then has no location
  until the new one is found). `GET /v1/records/{id}/public-view` and the public record and list responses carry a `geoPrecision`
  map beside `fields`. Geo fields are enabled per account on request.
- **Publishable app keys:** `POST`, `GET /v1/admin/public-keys` and `DELETE /v1/admin/public-keys/{keyId}`, under the new
  `public-keys` scope resource. `DELETE /v1/app-contexts/{contextId}` can answer `503` `PUBLIC_KEY_EDGE_PENDING` or `409`, with
  nothing deleted; retry it.
- **Anonymous public reads:** `GET /v1/public/records/{type}/{publicId}`, `GET /v1/public/records/{type}` and
  `GET /v1/public/search` (`text`, `semantic` or `hybrid`, as the type's `publicView.search` offers) read published records with
  a publishable key in `k`. Where public serving is not open, all three answer `503` `PUBLIC_ACCESS_NOT_LAUNCHED` for an account whose public access is otherwise ready; an account that is not ready gets the `503` code for what is missing first (for example
  `PUBLIC_ACCESS_NOT_ENABLED` or `PUBLIC_BUDGET_MODE_UNSET`).
- **Public search near a place:** `GET /v1/public/search` takes `near.lat`, `near.lon` and `near.radius`, all three together (one or
  two alone is `400 PUBLIC_REQUEST_INVALID`). `near.lat` (-90 to 90) and `near.lon` (-180 to 180) are plain decimals with at most 6
  decimal places, sent as strings; `near.radius` is whole metres, 1 to 200,000 (the public limit; authenticated search allows 2,000,000). With no `q`, the type's published records within
  the radius come back nearest first: the type must offer `text` and the account must allow it (another `mode` with no `q` is a
  `400`), it is charged as a `text` search, and it counts as more than one request toward the visitor's and the account's public
  rate limits. With a `q`, the radius filters the results, which keep their usual order. Each result carries `distanceMeters`, and
  a nearest-first page that stopped at a search limit carries `incompleteResults: true` (nearer records may be missing). The centre
  is rounded to 3 decimal places (about 110 m) and the radius up to the next of 1, 2, 5, 10, 25, 50, 100 or 200 km, so nearby
  searches share one cached answer; `distanceMeters` is measured from the rounded centre, and on a type with a `geoPrecision` the
  distance and the radius apply to the public cell centre, never the real location. The type must publish exactly one location field and location search must be enabled for the account
  (enabled per account on request); otherwise the answer is `400 PUBLIC_SEARCH_NEAR_NOT_AVAILABLE`. A location field cannot be used
  in `filter.<field>`. A record whose location is filled from an address is not found while that location is unknown (being looked
  up, `NOT_FOUND` or `FAILED`): until a later day under `DAILY_LIMIT`, and until its address changes otherwise.
- **Public-media document types:** `fileProfile: "PUBLIC_MEDIA"` on a document schema (`mediaKinds`, `maxBytes`, `contentTypes`); an upload of another format is
  `400` `MEDIA_FORMAT_NOT_ACCEPTED` (with `acceptedTypes`) and one above `maxBytes` is `400` `MEDIA_TOO_LARGE`. A self-signed-up user's upload of one is refused (`403`
  `SELF_SIGNUP_UPLOAD_NOT_ALLOWED`) unless the account owner allows it. `GET /v1/documents/{id}/text` on one answers `409`
  `NO_TEXT_FOR_MEDIA`.
- **The `asset` and `assets` field types** hold the `id` of one, or up to 20, public-media documents of the `documentTypes` listed.
  An asset field needs a schema with a `publicView`; public record and search responses do not include it. In this version
  no uploaded image completes processing, so a record write that names one is a `400` `ASSET_NOT_ATTACHABLE`.
- **Bounded uploads:** `size` on `POST /v1/documents/upload` (1 to 104857600 bytes) signs the file's type and length into
  `uploadUrl`, and the response's `requiredHeaders` lists every header the PUT must send. `size` is required for a public-media
  type (`400` `SIZE_REQUIRED`) and optional for every other upload.
- **`GET /v1/usage`:** `credits` gains `admissionLimit`, `includedCredits` and `overage`.
- **`detectedType` on documents**, and the `extraction.outcome` value `NOT_EXTRACTED`.

### Changed

- **Text is extracted only from document formats, detected from the file's bytes.** Any other file is stored but not read
  (`NOT_EXTRACTED`): archives are not unpacked and audio tags are not read. An Office file that expands more than 500
  times, or whose zip structure is damaged, ends `UNREADABLE`. Images end `NOT_EXTRACTED` (they ended `NO_TEXT`);
  documents uploaded before this release keep their extracted text.
- **`POST /v1/auth/token/exchange` can answer `429`:** self-service sign-ups are limited per issuer registration by your plan
  (`temporarily_unavailable`, with `Retry-After`; existing users and invitations are not limited), and the endpoint has a per-IP
  limit (`RATE_LIMITED`).
- **Overage on paid self-service plans continues past the monthly credit limit, up to your monthly budget** (at most $100 on Starter,
  $500 on Pro, $1,000 on Scale). The credit `402` (`SUBSCRIPTION_LIMIT_EXCEEDED`) says "Monthly credit limit reached; contact
  support or review your plan", or "Monthly overage cap reached; ..." at the cap, and its `limit` is the cap the request was held to.
- **`credits.limit` in `GET /v1/usage` is the limit that applied in the month.** A negotiated credit limit, and negotiated free read
  and data-out allowances, apply to scoped tokens as to API keys.
- **More reads are in the read-access log:** version-history reads, reading and listing folders, and a create that returns an
  existing resource (`created: false`). Entity and user reads follow the schema's `readAccessLog` setting, and an entity's entries go
  to its own app context.
- **Cancelling a run lets a running tool call finish for up to about 45 seconds** (was 30).
- **A script run that frees an entity's `externalId` and reuses it in the same run fails** (`400`); reuse it in the next run.

### Fixed

- A create that races an identical create (a schema, a user or entity with an `externalId`, an owned schema variant, a trigger rule)
  returns the existing resource instead of an error or a duplicate. `PUT /v1/schemas/{id}` that moves a variant to an owner who
  already has that `typeName` is a `400` (it was a `409`).
- `POST /v1/app-contexts` stores `readAccessLogDefault` and the per-principal metering fields sent at creation, and `?upsert=true`
  applies them to an existing context; an invalid value, or an invalid `identityProjectionClaims` list, is a `400` that creates nothing.
- Scoped tokens from `POST /v1/auth/token/exchange` carry your plan's limits, as tokens from `POST /v1/auth/token` do; an exchange for
  an account whose record cannot be found is a `500` (`server_error`), not a token.
- The token exchange refuses an `invite_token` issued by another account with `403` `invalid_grant`.
- An `externalId` longer than 1,536 bytes once encoded is a `400`, not a `500`.
- Downloaded files keep their exact names.
- Documentation: a self-signup role cannot invite members with `member-lifecycle`, and the script examples use the supported
  form (no `export default`).

## 0.49.0 — 2026-11-07

### Breaking changes

- **Java SDK only:** the getters of 18 request fields on `EntityRequest`, `FolderRequest`, `DocumentRequest`, `UserRequest`,
  `AppContextRequest`, `RoleRequest`, `NamespaceRequest`, `SchemaRequest`, `TriggerRuleRequest` and `AccessProfileRequest` return
  `Optional`, and their builders are plain, not staged (code that reads one of them, or names a staged-builder interface such as
  `FolderRequest.NameStage`, needs a change). The REST API is not affected.
- **Inference amounts are reported in milli-cents (1 cent = 1000) and the whole-cent fields are removed:**
  `inferenceBalanceCentsCharged` is now `inferenceBalanceCentsChargedMilli` on the `done` event of `POST /v1/chat`, `/v1/rag` and
  `/v1/documents/{id}/ask`, and `balanceCents` is now `balanceCentsMilli` in the usage report's `inference` section. Amounts you
  send are unchanged.

### Added

- **Stored agents:** `POST` and `GET /v1/agents`, `GET`, `PUT` and `DELETE /v1/agents/{id}`, `GET /v1/agents/{id}/versions`. An agent
  is a named, versioned definition (model, system prompt, tool whitelist, limits, spending cap); every change writes a new version,
  and `PUT` takes `expectedVersion` (`409` `VERSION_CONFLICT`). New scopes: `agents:r`, `agents:c`, `agents:u`, `agents:d`.
- **Agent runs:** `POST /v1/runs` (answers a `text/event-stream`), `GET /v1/runs/{id}`, `POST /v1/runs/{id}/cancel`. A run's tool
  calls act with the caller's own permissions. New scopes: `runs:c` (start, cancel) and `runs:r` (read). A run's record is kept at
  least 30 days after it ends.
- **Runs are off for a tenant until an account owner turns them on** in the developer portal (Settings); until then `POST /v1/runs`
  answers `403` `AGENT_RUNS_NOT_ENABLED`. The `web_fetch` tool is also per tenant (and under a BAA needs the owner's acceptance), and
  `web_search` is off until the platform turns it on: a run of an agent that offers a tool that is off answers `403`
  `AGENT_TOOL_NOT_ENABLED`.
- **Run billing:** `budget.maxInferenceCents` caps a run's model calls (`BUDGET_EXCEEDED`); a fixed fee per run, tool calls and run
  time are billed separately against your plan. A start can be refused with `402` (`INSUFFICIENT_BALANCE`,
  `SUBSCRIPTION_LIMIT_EXCEEDED`), `429` (`CONCURRENT_RUN_CAP`, `RUN_HOLD_CAP`, `BALANCE_BUSY`) or `503` (`WRITE_FROZEN`). Send an
  `Idempotency-Key` to make a retried start safe (`409` `IDEMPOTENCY_IN_PROGRESS`, `422` `IDEMPOTENCY_KEY_REUSED`).
- **Agents can read and search your data**, including the tools `search_content` and `documents_text`, and `documents_query` takes
  `type`. Scripts and trigger rules can call `vectros.search.content` and `vectros.documents.text`.
- **`actingVia` on version-history and access-log entries** names the agent run (`kind`, `actorId`, `runId`, `tool`) that made a
  change or a read; it is absent for direct calls.
- **`GET /v1/documents/{id}/text`** takes `offset` and `limit` (counted in characters) and returns `offset`, `totalLength` and
  `nextOffset`. **`GET /v1/documents`** takes `type`.
- **`extraction` on file-uploaded documents** (`outcome`, `truncated`, `message`) says how text extraction went. Extraction keeps up
  to 1,000,000 characters (it cut at 100,000) and reports a longer file as `TRUNCATED`.
- **`cachePricing` on `GET /v1/models`** gives the prompt-cache rates per 1K tokens for each region, and `InferenceCallStats` in the
  usage report gains `cacheReadTokens` and `cacheCreateTokens`.

### Changed

- **Prompt-cache tokens are charged at the model's cache rates** on `/v1/chat`, `/v1/rag` and `/v1/documents/{id}/ask`; on a prepaid
  balance the hold at the start of a call covers the 5-minute cache-write rate, so a balance close to the hold can be refused with
  `402`.
- **The per-call platform fee on those three endpoints follows the call's duration:** 0.2 credits up to 60 seconds, then 1 credit
  per 5 minutes (it was a flat 0.2), reported in `platformCreditsCharged`.
- **Update operations no longer mark as required the fields they keep when you omit them:** `EntityRequest.externalId`,
  `FolderRequest.name`, `DocumentRequest.title`, `UserRequest.externalId`, `AppContextRequest.contextId` and `name`,
  `RoleRequest.roleId`, `name` and `scopes`, `NamespaceRequest.namespace` and `specificityRank`, `SchemaRequest.typeName`,
  `displayName` and `allowedSurfaces`, `TriggerRuleRequest.name`, `firingSource` and `scriptRef`, `AccessProfileRequest.principalId`.
  They are optional in the TypeScript and Python SDKs; a create without one is still `400`.
- **Version 2 of the bring-your-own model provider waiver is published;** version 1 stays in force for tenants that signed it.
  `WAIVER_TEXT_CHANGED` now means the waiver in force for the tenant is no longer current (status and code unchanged).

### Fixed

- A script version you just pushed is the one `latest` resolves to (`POST /v1/scripts/execute`, trigger rules, `POST /v1/triggers`,
  `DELETE /v1/scripts/{id}`, `GET /v1/scripts?name=&latest=true`); in a rare window `POST /v1/scripts` and `DELETE /v1/scripts/{id}`
  answer `409` ("Try again in a few seconds").
- A file with no extractable text (an image, or a scanned, protected, corrupt or empty file) is no longer indexed with placeholder
  text: `extraction.outcome` says why, `GET /v1/documents/{id}/text` is `404`, `POST /v1/documents/{id}/ask` is `409` without a
  charge, and `indexStatus` is `SKIPPED`. A file whose extraction cannot finish ends `UNREADABLE` instead of waiting in
  `PENDING_UPLOAD`.
- Replacing a document's file no longer occasionally keeps the old file's text.
- Version history no longer lists internal index keys in `changedFields`.
- Clarified the API reference wording for run events, token counts and the document-ask limit; no behaviour change.

### Security

- **The account owner's user is protected:** `PUT /v1/users/{id}`, `POST /v1/users?upsert=true`, `DELETE /v1/users/{id}` and the
  owner's access-profile routes answer `403` to every credential except the root API key and a scoped API key bound to the owner
  (not one created by delegation; a scoped token never counts). The owner's user can no longer be suspended or given a status other
  than `ACTIVE` (`400`).
- **Java SDK:** Jackson is 2.18.12 and the Kotlin standard library is declared at 2.4.21 (OkHttp stays 4.12.0).

## 0.48.0 — 2026-10-25

This release adds no operation to the SDKs. It adds one optional request field (`reasoning`) and one stream event
(`reasoning_delta`) to the three streaming routes (`POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask`), and
a request that does not set `reasoning` gets exactly the stream it got before. The generated SDKs gain `ReasoningDeltaEvent`
and the `reasoning` field of the three request types, and more operations raise the SDKs' existing typed errors
(`ConflictError`, `NotFoundError`, `ServiceUnavailableError`) because their responses are now documented. It also changes the
documented responses of several routes: the `403` of the three streaming routes for a request that names a `providerAlias`
whose provider waiver is not in force, the `429` and `503` of the three streaming routes for a pre-paid inference balance step
that did not complete, and the `409` of the update routes and of `DELETE /v1/schemas/{id}`.

It has **two breaking changes**: one for code that handles every member of a stream event union, and one for accounts whose
users were created with an `externalSubject` through the API. Several further changes make a request that succeeded before
fail or answer a different status. Read every entry marked **BREAKING** and every entry that says it
changes an outcome you may be relying on.

### Breaking changes

- **BREAKING for SDK code that handles every member of a stream event union: `ReasoningDeltaEvent` is a new member of the
  event union of `POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask`.** The stream does not change on the wire
  unless you set `reasoning`, but code that is checked for completeness at build time stops compiling until it handles the new
  event. **To migrate:** handle `reasoning_delta`, or ignore it.
  - **TypeScript:** a `switch (event.type)` whose `default` branch assigns the event to `never`, or a `Record` keyed by every
    event `type`, needs a `"reasoning_delta"` case.
  - **Java:** an implementation of `ChatStreamEvent.Visitor<T>`, `RagStreamEvent.Visitor<T>` or
    `DocumentAskStreamEvent.Visitor<T>` must implement `visitReasoningDelta(ReasoningDeltaEvent)`.
  - **Python:** a type checker that requires an exhaustive `match` over `ChatStreamEvent`, `RagStreamEvent` or
    `DocumentAskStreamEvent` needs a case for `ChatStreamEvent_ReasoningDelta` (respectively
    `RagStreamEvent_ReasoningDelta`, `DocumentAskStreamEvent_ReasoningDelta`).
- **BREAKING for accounts whose users were created with an `externalSubject` through the Vectros API: such a person no longer
  counts as a member of your account.** A subject stored with `PUT /v1/users/{id}` (rather than bound when the person signs in
  or accepts an invitation) is ignored for the tenant claims in sign-in tokens, the developer portal's memberships list, tenant
  switching and the check of an active session, and for an ownership transfer. **To migrate:** delete the user and invite them
  again; accepting the invitation binds the subject and counts it.

### Added

- **Receive a reasoning model's reasoning as its own stream event (opt-in).** `POST /v1/chat`, `POST /v1/rag` and
  `POST /v1/documents/{id}/ask` take an optional request field `reasoning`: `"omit"` (the default) or `"stream"`. With
  `"stream"`, a model that reasons sends each chunk of its reasoning as a `reasoning_delta` event (`type`, `event` and
  `delta`) before the `content_delta` events of the answer (on RAG after `search_results` and any `truncation_warning`, on
  document-ask after `document_context`); a model that does not reason sends none. The reasoning counts against `maxTokens`
  and is billed as output whether or not you ask for it, and `done` is unchanged. Vectros does not log or store it. Any other
  value of `reasoning` is a `400`. A request routed through `providerAlias` ignores a valid value of the field.

### Changed

- **A request that names a `providerAlias` whose stored provider key cannot be opened now answers `503` before the stream
  starts.** A provider key you enter from this release on is stored encrypted, and only such a key can produce this `503`: a
  key stored before this release is read as it is, and becomes an encrypted key the next time you enter it. If the platform
  cannot open an encrypted key (for example its encryption service is unavailable, or the stored value is unreadable), the three
  streaming routes answer `503` with a JSON body, nothing is sent to the provider and nothing is charged. The call does not
  fall back to another route, and the response never carries the key. Retry shortly; if it persists, enter the key again in the
  developer portal. Creating or updating a provider configuration whose key cannot be stored securely also answers `503`, and
  nothing is saved.

- **A request that names a `providerAlias` and is refused because the account's provider waiver is not in force now says
  which case it is.** The status is still `403`; the response body now carries an `errorCode`:
  - `WAIVER_NOT_SIGNED`: the waiver has not been signed for this tenant. An account owner can sign it in the developer
    portal (Model Providers).
  - `WAIVER_TEXT_CHANGED`: the waiver was signed, then its text changed, so the earlier signature no longer counts. An
    account owner must review and sign the current text in the developer portal (Model Providers).
  - `WAIVER_REVOKED`: the waiver is revoked for this tenant. An account owner can sign it again.

  The message names the action an account owner takes and says nothing about any other tenant. A client that only checks
  for `403` is unaffected. A client that wants to react (for example, to alert an owner when a text change has paused
  unattended calls) can now key on `errorCode`. The documented `403` description of the three routes lists the `errorCode` values.

- **Changes an outcome you may be relying on: a call on a pre-paid balance whose balance step did not complete is no longer
  reported as a shortage.** When that step
  was rejected by concurrent requests of yours or interrupted by a temporary fault, the response was `402` (as if the balance
  were short). It is now:
  - `429` with `errorCode` `BALANCE_BUSY` and a `Retry-After` header: your balance is momentarily busy with other
    concurrent requests of yours, so the call did not start. It is not a shortage and not a rate-limit breach: do not top up;
    retry after the seconds in `Retry-After`.
  - `503` with `errorCode` `BALANCE_UNAVAILABLE` and a `Retry-After` header: a temporary service fault interrupted the
    pre-paid balance step of the call. It is not a shortage either: do not top up; retry after the seconds in `Retry-After`.

  Within the balance step, `402` (`INSUFFICIENT_BALANCE`) now means only a shortage; the plan-limit, monthly credit-limit and
  usage-cap `402`s (`SUBSCRIPTION_LIMIT_EXCEEDED`) are unchanged. On `POST /v1/rag` the existing `503` (a retrieval leg was
  unavailable and `requireComplete` was set) carries no `errorCode`: branch on `errorCode` to tell the two apart. The documented
  `429` and `503` descriptions of the three routes list these codes.

- **Changes an outcome you may be relying on: an update that meets another change to the same item at the same moment now
  returns `409` (`VERSION_CONFLICT`) instead of overwriting it, and an update of an item that was deleted a moment earlier
  returns `404` instead of bringing it back.** This applies to updates and `?upsert=true` requests on records, documents
  (including the upload that re-uses an existing document), folders, entities, trigger rules, schemas, issuers, app contexts,
  roles and namespaces, and to resending an invitation. It happens whether or not the request carries `expectedVersion`. Nothing is
  written and the other change is kept; re-read the item and retry. The update reads the item with a strongly consistent
  read, so a write that had already finished is always seen, and a `409` means another request changed the item after that
  read. The documented `409` (and, for `?upsert=true`, `404`) of these routes says so. Writes made from inside a script, a
  trigger or a transactional batch are not covered by this and keep their earlier behaviour.

- **Changes an outcome you may be relying on: a delete that meets another write to the same item at the same moment now
  returns a retryable `409` instead of `500`.** Nothing is deleted when it does, except that a delete of a user confined to one app context may already have removed
  the user's access profile in that app context.

- **Changes an outcome you may be relying on: `DELETE /v1/schemas/{id}` is now also refused with `409` while users or
  entities bound to the schema still exist, and `PUT /v1/schemas/{id}` is refused with `409` when it removes the `user` or
  `entity` surface while rows are bound to it.** This applies to a schema that declares the `user` or `entity` surface; the
  `409` also answers when the tenant holds more rows than can be checked, and then asks you to retry. Delete the users or
  entities, or bind them to another schema, first.

- **Changes an outcome you may be relying on: an item whose schema no longer exists is no longer served.** Reading such a
  record, document, entity or user returns `500` instead of its content; updating it, reading its version history, and reading
  a document's text, download or answers (`/text`, `/download`, `/ask`) are refused; and lists, batch reads and lookups leave it
  out. Search and RAG results are not covered by this. Delete the item.

- **Changes an outcome you may be relying on: a request body larger than 8 KB to `POST /v1/auth/token/exchange` or to the
  developer portal's unauthenticated request-access and invitation-redemption routes now returns `413`,** counted in
  bytes. A `GET` or `DELETE` that carries a body longer than the limit of its router (counted in characters) now returns `413`
  as the other methods do.

- **The `400` for a request body that is not valid JSON, or does not have the expected shape, no longer repeats the JSON
  parser's own text.** The message is fixed and names the offending field where there is one.

- **Changes an outcome you may be relying on: a webhook delivery is now sent over HTTP/1.1 with the `User-Agent`
  `Apache-HttpClient/<version>`; it was `Java-http-client/<version>`.** A receiver, firewall or allow-list that matches on the
  `User-Agent` of a delivery needs updating. The signature headers and the body are unchanged.

- **API reference: corrected descriptions and documented responses.** The reference states the defaults of `minSimilarity`
  (0.15), `minTextRelevance` (0.3, HYBRID mode only) and `uniqueDocuments` (true); documents more `409` and `404` responses (the
  create routes with `?upsert=true`, the delete routes, access profiles, issuers, schema update and delete), the `413` of
  `POST /v1/auth/token/exchange`, and the `sourceType` and `typeName` of a RAG `search_results` entry; describes `POST /v1/admin/export`,
  `GET /v1/admin/export/{id}` and `POST /v1/records/lookup/batch` as reserved operations that answer `501`; and corrects the
  descriptions of the usage report's read-access credits, the billing of `POST /v1/chat`, the credential types, the
  `expectedVersion` fields and the invitation `fromName` default.

### Fixed

- **The Python SDK sends its own version in its `User-Agent` header.** It sent the version of an earlier release.
- **A record update whose schema your credential's scope does not reach answers a uniform `400` (`Schema not found`) instead of
  `500`.**
- **A plan change, a limit override or a signed global-region waiver now reaches your existing API keys.** It takes effect at
  your account's next plan, override or residency change; keys are not updated retroactively.
- **A call's pre-paid balance hold is applied once.** A transient storage fault could debit the hold twice.

## 0.47.0 — 2026-10-12

This release changes the default model, adds two models, lets streamed answers run for up to five minutes, and
changes what a request that names a `providerAlias` (a model provider you configured yourself) receives. It adds no
operation to the SDKs. The generated SDKs gain one optional field in the model catalog (`longContext`, of the new type `LongContextPricing`, on one model), two
optional fields on the read-access record (`destinationAlias` and `destinationHost`), the documented `404` and `413`
responses of `POST /v1/chat` and `POST /v1/rag`, the documented `409` responses of `POST /v1/users` (with `?upsert=true`) and `PUT /v1/users/{id}`, the documented `400` of `POST /v1/chat` for a conversation that ends with an `assistant` message or cannot fit the context window, and updated descriptions of the three streaming routes, `POST /v1/users`, `PUT /v1/users/{id}`, `GET /v1/models` and of `model`, `temperature`, `topP`,
`providerAlias`, `query`, `instructions`, `defaultModel`, the credit-rate fields of the model catalog, and the `403` responses of the three streaming routes and the `413` response of `POST /v1/documents/{id}/ask`.

It has **four breaking changes**, and several further changes make a request that succeeded before fail or cost more.
Each affects only the callers it names; read every entry marked **BREAKING** and every entry that says it changes an
outcome you may be relying on.

### Breaking changes

- **BREAKING: a request that omits both `model` and `providerAlias` is now served by `claude-haiku-5-5` (Claude Haiku
  5.5); it was `claude-haiku-4-5`.** This applies to `POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask`,
  and `GET /v1/models` reports the new `defaultModel`. For such a request:
  - `temperature` and `topP` are ignored.
  - The model can reason before it answers. The reasoning is not streamed, counts against `maxTokens` together with the
    answer and is billed as output, so a small `maxTokens` can return little or no text: the stream ends with `done` and
    an output-token count at or near `maxTokens`. Leave headroom (1024 or more for a short answer).
  - `POST /v1/chat` returns `400` when the last message does not have role `user` (for example an `assistant` prefill), before anything is
    charged.
  - The price per token falls to a tenth for a prompt of up to 100,000 tokens (see the entry on `claude-haiku-5-5` under
    Added). The new model's tokenizer counts about 30% more tokens for the same text, so the same text costs about 87%
    less, before reasoning tokens, which are billed as output.
  - The retrieved-context budget of `POST /v1/rag` follows the model's context window of 1,000,000 tokens (it was
    200,000), so a retrieval that filled the old budget can now be larger, with a larger prompt, charge and balance hold.

  **Migration:** name `claude-haiku-4-5` in `model` to keep the previous behaviour. It stays in the catalog, on every
  plan, and a request that names it is served by it.
- **BREAKING for accounts that have accepted the Business Associate Agreement with Vectros in the developer portal: a
  request that names a `providerAlias` is refused with `403` until an owner has attested the provider config.** The attestation states that the account
  holds its own agreement with the provider at the config's endpoint. Until it is recorded, `POST /v1/chat`,
  `POST /v1/documents/{id}/ask` and `POST /v1/rag` answer `403` with a message that says an attestation is needed. An
  owner records it in the developer portal (Model Providers) or with
  `POST /developer/provider-configs/{id}/baa-attestation`. The attestation covers the endpoint address and provider
  type saved on the config: changing either withdraws it, and calls are refused until an owner attests again. It
  applies to a waiver Vectros granted and to a test tenant. If Vectros cannot establish whether the account has accepted
  the agreement, the request is refused. An account that has not accepted it is unaffected.
- **BREAKING for a provider config stored with the `PLATFORM_BILLED` billing mode: it is refused with `403`.** A
  provider config is now always billed by your provider (`CUSTOMER_DIRECT`). The `PLATFORM_BILLED` mode and the
  `platformTokenFactor` and `platformOutputWeight` fields of a provider config no longer exist, and a call through a routed config always
  reports `inferenceBalanceCentsCharged` of `0`. Update the config to `CUSTOMER_DIRECT` or recreate it.
- **BREAKING for a stream parser you wrote yourself: a streamed answer from `POST /v1/chat`, `POST /v1/rag` and
  `POST /v1/documents/{id}/ask` may now carry comment lines.** A comment line starts with a colon (the platform sends
  `: keepalive`): one as the stream opens, before the first event, and then about every 15 seconds until the `done` or
  `error` event, between events and while the model is still working. Comment lines are part of the Server-Sent Events
  format and a conforming reader ignores them; the TypeScript, Python and Java SDKs skip the platform's `: keepalive` line, and no event changes. **A parser
  you wrote yourself must skip any line that starts with a colon and must not treat a block with no `data:` line as an
  event.** No comment line follows the `done` or `error` event, and none is counted as output or billed.

### Added

- **`claude-haiku-5-5` (Claude Haiku 5.5) is in the model catalog, on every plan, priced by the length of the
  prompt.** A request whose prompt is up to 100,000 tokens is charged $0.10 per million input tokens and $0.50 per
  million output tokens (0.01 and 0.05 credits per 1,000 tokens). A request whose prompt is longer than 100,000 tokens is
  charged 5 times those rates on every token of that request, input and output. The existing 10% premium on US-served
  requests applies to both. `GET /v1/models` lists its context window of 1,000,000 tokens, its standard rates in
  `inputCreditsPer1kTokens`, `outputCreditsPer1kTokens` and `regionPricing`, and the rates for a longer prompt in a new
  optional `longContext` object (`promptTokensOver`, `multiplier`, and `base` and `us` rates); no other model has that
  object. The length of the prompt is the one the model provider reports when the call completes. The balance hold taken before the call assumes the higher rate when the
  prompt looks near or over the line, and the unused part is refunded, so a balance-mode account whose balance covers the
  real cost but not the held amount can be refused with `402`. As for every model, token cost is rounded to whole cents per call, so a small
  call costs 0 cents in tokens and only the per-call platform fee applies. The model can reason before it answers; the
  reasoning is not streamed, counts against `maxTokens` and is billed as output, so leave headroom in `maxTokens`.
- **`claude-sonnet-5-5` (Claude Sonnet 5.5) is in the model catalog, on the Starter plan and up** (the same plans as
  `claude-sonnet-5`), with a context window of 1,000,000 tokens, billed on the same pass-through basis as the other Claude models, at $2 per million input tokens and $10 per million
  output tokens (0.2 and 1.0 credits per 1,000 tokens), with the existing 10% premium on US-served requests. `temperature`
  and `topP` are ignored for it, and `POST /v1/chat` answers `400`, before anything is charged, to a conversation that
  ends with an `assistant` message.
- **The read-access record names where a routed call delivered what it disclosed.** For a disclosure into a request that
  named a `providerAlias` (`POST /v1/rag`, `POST /v1/documents/{id}/ask`), the record carries `destinationAlias` (the
  config's alias) and `destinationHost` (the host of the endpoint, no path). Both are `null` for every other read,
  including a request served by the platform's own models.

### Changed

- **An account owner now accepts the risk waiver for routing to your own provider in the developer portal (Model
  Providers), separately for the live and the test environment, and can revoke it there.** A waiver accepted against a
  text that has since changed no longer counts, and revoking a waiver switches off the provider configs that depend on
  it; a request that names a `providerAlias` is then refused with `403`. A waiver that Vectros granted to your tenant, for which your tenant has no signed acceptance, is not affected by a change of the text; an owner can still revoke it. Signing again does not switch the provider configs back on; switch each one on again. A change in whether a waiver is in force takes effect
  within moments.
- **Changes an outcome you may be relying on: a provider config you set up yourself is validated when you create or
  update it.** `billingMode` must be `CUSTOMER_DIRECT` (the default when omitted), `waiverType` must be
  `byo-model-inference:customer-key`, and the endpoint must use port 443 and carry no credentials, query or fragment, so a self-hosted endpoint on another port is refused. The alias is 1 to 64 lowercase letters, digits, `-`
  or `_`; changing the provider type needs the endpoint stated in the same request (an empty string means the Anthropic default); changing the endpoint host needs the provider key entered again; the key is printable ASCII of at most 4096
  characters; and a tenant can hold at most 25 provider configs. A request outside these rules answers `400`. An alias, endpoint or waiver type the config already holds is accepted unchanged; `billingMode` must be `CUSTOMER_DIRECT` on every save. A save that loses a race with another change
  answers `409` (it answered `404`).
- **Changes an outcome you may be relying on: a routed call re-checks the address of the provider's endpoint when it
  opens a connection.** A call to a provider whose endpoint resolves to
  an address that is not publicly routable, and a provider response larger than the platform's size limits, end the stream with an `error` event (code `inference_error`).
- **`POST /v1/chat` answers `400`, before anything is charged, to a conversation that ends with an `assistant`
  message on `claude-sonnet-5` and `claude-opus-5-5`;** it ended the stream with an `error` event (code `inference_error`).
- **Changes an outcome you may be relying on: webhook registration and delivery, domain registration, a provider config's
  endpoint and the fetch of an issuer's key set refuse a destination that resolves to a special-purpose address block** (for example documentation, benchmarking and reserved ranges, and the NAT64, 6to4 and Teredo IPv6 ranges). A registered webhook whose host resolves there is no longer
  delivered to and is disabled with `disabledReason` `ssrf_blocked`.
- **A streaming request (`POST /v1/chat`, `POST /v1/rag`, `POST /v1/documents/{id}/ask`) can run for up to 5 minutes
  while it keeps sending data.** A long generation (a large
  `maxTokens`) now completes. A call served by the platform's own models, and a call routed to your own provider
  (`providerAlias`) even if the provider is still sending, ends after at most 5 minutes in total: the stream ends with an `error`
  event and nothing is billed for it.
- **`POST /v1/chat` accepts a request body of up to 1 MiB (1,048,576 bytes); the limit was 8 KB.** A longer conversation,
  a prompt with supplied context, or a prompt long enough to reach the 100,000-token pricing tier of `claude-haiku-5-5`
  can now be sent. `POST /v1/documents/{id}/ask` stays limited to 1 MiB. A chat or document-ask body over 1 MiB is refused with `413` and the value `PAYLOAD_TOO_LARGE`, in the field
  `code` when the edge firewall answers and `errorCode` when the platform does (read either), before anything is charged.
  `POST /v1/chat` also refuses, with `400` and `errorCode: CONTEXT_WINDOW_EXCEEDED`, a conversation that cannot fit the
  model's context window, before anything is charged; the check compares an estimate of the conversation plus `maxTokens`
  with the model's `contextWindow` from `GET /v1/models`, so it is approximate near the limit, and a call routed to your
  own provider is not checked. `POST /v1/rag` is unchanged: its request body is limited to 8 KB, so a large RAG context
  belongs in your indexed content.
- **A `POST /v1/chat` prompt may contain code, URLs and file paths; it is no longer refused for them.** Chat prompts are
  passed to the model as they are. `POST /v1/rag` can still answer `403` for such text.
- **The price of `claude-sonnet-5` is lowered from $3 / $15 to $2 / $10 per million input / output tokens**, the same as
  `claude-sonnet-5-5`. This applies to calls billed to your inference balance or usage; the existing 10% premium on
  US-served requests is unchanged. `GET /v1/models` reports the new rates.
- **Changes an outcome you may be relying on: `claude-sonnet-5` and `claude-opus-5-5` report a context window of
  1,000,000 tokens (it was 200,000).** The retrieved-context budget of `POST /v1/rag` follows it, so a retrieval that
  filled the old budget can now be larger, with a larger charge and balance hold. The size of a retrieval stays in your
  hands through `search.limit` and `maxTokens`.
- **Changes an outcome you may be relying on: the platform's estimate of a prompt's size is now per model.** For
  `claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5` and `claude-opus-5-5`, whose tokenizer counts more tokens
  for the same text, the estimate is larger (for `claude-sonnet-5` and `claude-opus-5-5`, larger than before). It sizes
  the balance hold taken before a call (still refunded down to the actual cost, but a larger hold can be refused with
  `402` on a balance that is close to it), and the retrieved-context budget of `POST /v1/rag` (less text fits the same token
  window). A call whose client disconnects can still run to completion and is then billed on the provider's reported
  usage; the platform does not currently stop the model call when the client disconnects on the public API.
- **`GET /developer/me` accepts `?tenant=test|live` and returns your own principal in that tenant,** so the CLI's
  `--principal me` resolves correctly in the test tenant. A value other than `test` or `live` answers `400`, and a
  tenant where you have no membership answers `404`.
- **The per-1,000-token rates and `regionPremiumFactor` in `GET /v1/models` are exact decimals for every model** (for
  example `1.1`, not `1.100000023841858`).
- **API reference: documented responses and limits.** `PUT /v1/users/{id}` and `POST /v1/users?upsert=true` document
  their `409` (`errorCode` `VERSION_CONFLICT`). `POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask` document
  the `404` for an app context that is being deleted, the `403` for a provider config with an unsupported billing mode,
  that a stream can end with an `error` event instead of `done`, and that a stream can carry comment lines. `POST /v1/chat`
  documents its `400` for a conversation that ends with an `assistant` message and for `errorCode`
  `CONTEXT_WINDOW_EXCEEDED`. `POST /v1/rag` documents its 8 KB request-body limit for `query` and `instructions`, and
  `GET /v1/models` documents that it lists the whole catalog whatever your plan.

### Fixed

- **A request body that is not JSON returns `400` with the message `Malformed JSON body` on `POST /v1/chat`,
  `POST /v1/rag` and `POST /v1/documents/{id}/ask`, and `400` (`Invalid request body`, or `Invalid request body at field '<name>'` for a value of the wrong type) on `POST /v1/users` and `PUT /v1/users/{id}`.** It returned `500`. The same holds for the developer API routes that create or change a domain,
  a webhook or a provider config.
- **A request for `claude-sonnet-5` or `claude-opus-5-5` on `POST /v1/chat`, `POST /v1/documents/{id}/ask` or
  `POST /v1/rag` no longer fails with an `inference_error` event when `temperature` is omitted or greater than 0.**
  These models do not accept a temperature setting, so `temperature` and `topP` (`topP` exists on `POST /v1/chat` only)
  are ignored for them, and they sample at their own default. The descriptions of `temperature` and `topP` say so.
- **A failure the platform did not anticipate while it called the model, and a call the platform interrupts while it is
  streaming, send an `error` event (code `inference_error`) and no `done` event, with no charge.** The
  cost hold on the call is released before the stream closes, and the platform cancels its request to the model. A client that already handles the `error` event needs no change.
- **A request to a model that reasons before it answers, such as `claude-opus-5-5`, no longer ends with an `inference_error`
  event when the model sends nothing for more than 30 seconds while it reasons.**
- **A request with enough inference balance is no longer refused with `402` (`Insufficient inference balance`) while
  another operation on your account updates the balance.** A balance that is too low is still refused.
- **The API logs page shows the real duration of a call to `POST /v1/chat`, `POST /v1/documents/{id}/ask` or
  `POST /v1/rag`, and every call has its entry,** including a streamed call or one that was refused. The entry for a
  call that failed after the stream started records the status your client received, `200`.
- **Adding a payment method on the developer Billing page works, and the card you save becomes the default payment
  method.** The page answered with an error; now the Billing page shows the saved card and inference auto-recharge uses
  it.
- **`PUT /v1/users/{id}` and `POST /v1/users?upsert=true` no longer fail with `500` when a `DELETE` of the same user
  arrives at the same moment.** Once the delete has committed, `PUT` answers `404` and the user stays deleted (a `PUT` that
  activates an invited user is not covered). `?upsert=true` answers `409` with `errorCode: VERSION_CONFLICT` when it meets
  the delete while it updates. If another write keeps changing the user while either call updates it, the call answers `409` with `errorCode: VERSION_CONFLICT`
  and writes nothing; send the request again. A rename to an `externalId` another user already holds answers `400`.
- **The quick start in each SDK's README ingests a document with a `title`, the `text` the API requires and an `indexMode`
  (required unless the schema supplies a default), lists the scoped API key (`ssk_*`) among the credentials the API
  accepts, states that the rate limit counts per environment and that writes, deletes, searches, `POST`-shaped lookups
  and inference count against it, and gives the Java client a base URL.**

## 0.46.0 — 2026-10-01

This release has **four breaking changes**, and several further changes make a request that succeeded before fail.
Read every entry marked **BREAKING**, and every entry that says it changes an outcome you may be relying on, if the
surface is part of your integration.

The four breaking changes:
1. `POST /v1/documents` and `POST /v1/documents/upload` refuse an `externalId` supplied without a `schemaId`
   unless the request passes `confirmUntyped=true`.
2. The TypeScript and Java request for `PATCH /v1/documents/{id}` has a new shape, so existing calls do not
   compile; in Python, a call that passes `index_mode` or `external_id` raises `TypeError`.
3. The model alias `claude-opus-4-8` is retired: a request that names it without `providerAlias` returns `400`.
   `claude-opus-5-5` replaces it.
4. `hasMore` is a required field of the `search_results` event in the generated types, so code that constructs the
   event must supply it.

The further changes that make a request that succeeded before fail or behave differently: creating an app
context beyond 100, a RAG `search.limit` outside 1-100, a RAG `instructions` and `query` over the size limit, a
non-`https` or IP-literal `acceptUrl` when no email is sent, `auditDisposition: "purge"` for a custom-namespace
subject, a partial erasure that keeps the identity, a trigger rule that keeps its saved role grant, a stored
`documents:<ops>:<type>` scope entry that used to be ignored, `DELETE` returning `409` under contention, and
webhooks whose domain is not verified.

### Changed

- **BREAKING — `POST /v1/documents` and `POST /v1/documents/upload` refuse a request that supplies `externalId`
  without `schemaId`, unless it also sets `confirmUntyped=true`.** `externalId` is unique per schema, so a request
  without `schemaId` would create or update a document in the untyped namespace instead of the typed document you
  meant; it is refused with a `400` that names both ways out. This covers idempotent re-ingests, `?upsert=true`
  and re-uploads. A request with neither `externalId` nor `schemaId` is unaffected. **To migrate:** pass the
  `schemaId` of the typed document, or `confirmUntyped` to confirm that an untyped document is intended.
  - **TypeScript:** `ingestDocument({ body: { title, externalId } })` becomes
    `ingestDocument({ confirmUntyped: true, body: { title, externalId } })`.
  - **Python:** `ingest_document(title=title, external_id=external_id)` becomes
    `ingest_document(title=title, external_id=external_id, confirm_untyped=True)`.
  - **Java:** `IngestDocumentRequest.builder().body(body).build()` becomes
    `IngestDocumentRequest.builder().body(body).confirmUntyped(true).build()`; a call to the
    `ingestDocument(DocumentRequest)` overload moves to `ingestDocument(IngestDocumentRequest)`, which can carry
    the flag.

  The upload requests take `confirmUntyped` in the same way. Scripts and trigger rules that call
  `vectros.documents.create` are unaffected.

- **BREAKING — the TypeScript and Java request for `PATCH /v1/documents/{id}` has its own shape, in which every
  field is optional.** A merge patch such as `{ "status": "ARCHIVED" }` compiles and sends without
  re-sending the document's `title`. The wire contract is unchanged, and `POST` and `PUT`, where `title` is
  required, are unaffected. The patch request has no `externalId` or `indexMode`. **To migrate:**
  - **TypeScript:** pass the fields beside `id` instead of under `body`:
    `patchDocument({ id, body: { title: 'x' } })` becomes `patchDocument({ id, title: 'x' })`. The request type
    `PatchDocumentRequest` is now `DocumentPatchRequest`.
  - **Java:** build a `DocumentPatchRequest` with the fields directly, in place of wrapping a `DocumentRequest`
    in the removed `PatchDocumentRequest`: `DocumentPatchRequest.builder().title("x").build()`.
    `patchDocument(id)` with no request is also available.
  - **Python:** the keyword arguments are unchanged except that `title` is optional and `index_mode` and
    `external_id` are removed, so a call that passes them raises `TypeError`. `status` is typed
    `DocumentPatchRequestStatus`.

- **BREAKING — the model alias `claude-opus-4-8` is retired; `claude-opus-5-5` replaces it.** A request that names
  `claude-opus-4-8` on `POST /v1/chat`, `POST /v1/rag` or `POST /v1/documents/{id}/ask` without `providerAlias`
  returns `400`, and
  `GET /v1/models` does not list it. `claude-opus-5-5` is available on the same plans at lower credit rates.
  **To migrate:** send `claude-opus-5-5`, and update any model allow-list that names `claude-opus-4-8`.
  `amazon-nova-2-lite`, `meta-llama-4-scout` and `meta-llama-4-maverick` are also available on every plan, beside
  `amazon-nova-lite`.

- **BREAKING for code that constructs the event — the `search_results` event of `POST /v1/rag` carries a required
  `hasMore`.** It is `true` when more matching results may exist than `results` returned: raise `search.limit`
  (maximum 100) or narrow your filters. `hasMore` is required on `SearchResultsEvent` in TypeScript, as `has_more`
  in Python, and as a required step of `SearchResultsEvent.builder()` in Java. Code that only reads events from a 0.46.0 API is
  unaffected.

- **`POST /v1/app-contexts` refuses to create an app context once an environment already holds 100 of them.** The
  refusal is a `402` with errorCode `SUBSCRIPTION_LIMIT_EXCEEDED`. Test and live are counted separately, the
  `default` and reserved contexts count, a context that is being deleted counts until it is removed, and a request
  for a `contextId` that already exists is unaffected. An environment that already holds more keeps its contexts
  and cannot create more. **This changes an outcome you may be
  relying on** if you create app contexts without bound.

- **`POST /v1/rag`'s `search.limit` accepts 1-100, and a value outside that range returns `400`.** The maximum is
  100, matching `POST /v1/search`, and a request for 51 to 100 results is served in full. **This changes an outcome you may be relying on:** a value of 0 or below, or
  above 100, is refused.

- **`POST /v1/rag`'s `instructions` and `query` have a combined size limit** of roughly 8,000 estimated tokens
  (about 32K characters); a larger request returns `400`. These fields are for a question and prompt-shaping
  text. Put large context in your indexed content and retrieve it with search. **This changes an outcome you may
  be relying on** if you send large `instructions` or `query` text.

- **`POST /v1/users/invite` and `POST /v1/users/invite/resend` validate `acceptUrl` whenever it is supplied.** It
  must be an `https://` URL with a domain-name host, never an IP literal, or the request returns `400`. With
  `sendEmail=false`, `acceptUrl` remains optional. **This changes an outcome you may be relying on** if you pass
  a non-`https` `acceptUrl`, for example a mobile deep link, with `sendEmail=false`: use an `https://` landing
  page that redirects to your scheme, or omit `acceptUrl` and build the accept link from the returned
  `inviteToken`.

- **A `POST /v1/erasure-requests` that lists only some of your contexts keeps the subject's identity.** The
  subject's identity (its user or entity record) is account-wide, so it is deleted only by a request that covers
  every context of your account, by omitting `contextScope` or listing them all; an entity that belongs to a
  single context is deleted when that context is listed. A partial request erases exactly the listed contexts,
  including a user subject's access profiles in them, leaves the identity and every unlisted context untouched, and
  reports `identityRetained: true`; send a final request without `contextScope` to finish. An erasure that fails
  before the identity is deleted leaves the subject in place and can be resubmitted. Removing the subject's own
  identity history happens after the identity is deleted and is retried; if it still fails, the request cannot be
  resubmitted. Omitting `contextScope` (or sending `[]`) sweeps every context of your account, whether or not the
  subject holds data in it. **This changes an outcome you may be relying on** if you expected a partial request
  to delete the identity.

- **`auditDisposition: "purge"` is accepted for `user`, `org` and `client` subjects only.** A request for any
  other subject type (a custom namespace) returns `400` before anything is erased; use `retain-redacted`. **This
  changes an outcome you may be relying on** if you sent `purge` for such a subject.

- **`purge` removes the audit history of the rows the erasure deleted.** That includes the audit payloads stored
  outside the database for those rows and, when the request deleted the identity, the subject's own identity
  history, and excludes the history of a row
  the erasure kept because another principal also owns it. `purge` finds history through the owner each version
  carried when it was written, so versions written under a different owner are not found, and the history
  of an already-deleted row that another owner shared is removed with the erased owner's. Stored audit payloads
  are deleted asynchronously: the request completes once the audit records are removed and the payloads follow
  shortly after.

- **A trigger rule composed from roles runs with the role clauses as they were when the rule was last saved.**
  Clauses added to or changed in a role afterwards apply to the rule when it is saved again; clauses removed from
  the role stop applying at once. A rule created before 0.46.0 is pinned to its roles as they stand at its first
  firing after the upgrade. **This changes an outcome you may be relying on** if you widen a role and expect
  existing rules to follow.

- **`DELETE` on records, documents, folders, entities, schemas, scripts and trigger rules can return `409`
  (`VERSION_CONFLICT`) when the row keeps changing under every retry.** Nothing is deleted, and the request can be
  retried. Where the resource keeps history, the delete's history entry is recorded before the call returns. **This
  changes an outcome you may be relying on** if a `DELETE` that succeeded before can now fail under contention.

- **Webhook target domains are re-verified.** A verified domain is re-checked for its DNS TXT record after a
  webhook that uses it is created or re-enabled, and periodically from then on. When the checks keep failing the
  domain becomes `REVOKED` and the webhooks that use it are disabled with `disabledReason` `domain_unverified`. A
  delivery to a webhook whose domain is not verified fails, and the webhook is disabled. **This changes an
  outcome you may be relying on** if a webhook's domain loses its TXT record. Re-enabling a webhook requires its domain to be verified at that moment (`403` otherwise); verify
  it again with `POST /developer/domains/{id}/verify`.

### Added

- **`POST /v1/chat`, `POST /v1/rag` and `POST /v1/documents/{id}/ask` take `providerAlias` — route a request through
  your own model provider instead of platform-hosted Bedrock.** Set it to the alias of a provider config your
  account has activated: a customer-supplied Anthropic key, or an OpenAI-compatible endpoint such as a
  self-hosted vLLM or TGI cluster. The call is served by your provider and sent to the endpoint on that config;
  `allowGlobalRegion` and your residency settings do not apply to it, and it leaves Vectros's AWS BAA boundary.
  `model` then names the model on that provider's own id space (an opaque string to Vectros) and falls back to the
  config's default model; a request with neither returns `400`. Your account must hold the matching risk-acceptance
  waiver; Vectros activates it for your account and there is no self-service step. An unknown or inactive alias, or
  a missing waiver, returns `403`. Depending on the config, the provider
  bills you directly or Vectros bills at the config's rates; `inferenceBalanceCentsCharged` on the `done` event
  reflects which. The account owner manages provider configs in the developer API and with
  `vectros provider-config`. A request without `providerAlias` is served by platform-hosted Bedrock.

- **`documents:<ops>:<type>` scope entries are a narrowing grant.** A qualifier applies to `documents` on every
  operation (`c`, `r`, `u`, `d` and `s`), the way it does for `records` and `entities`: `documents:r:invoice`
  grants read access to `invoice`-typed documents only, on reads, lists, updates, deletes, search, RAG and document
  ask. Changing a document's `schemaId` requires a grant over the new type. An untyped document matches only an
  unqualified `documents:r` grant. Unqualified `documents` grants are unaffected. A stored token, access profile or role scope that already
  carries a `documents:<ops>:<type>` entry, which was ignored and so granted the unqualified action on every
  document, now covers only the named type, and a request for another type returns `403`; re-author it as an
  unqualified entry if you meant all documents. **This changes an outcome you may be relying on.**

- **The erasure certificate carries `identityRetained` (`GET /v1/erasure-requests/{id}`).** It is `true` when the
  subject's identity was kept because the request did not cover every context, and absent when the identity was
  deleted. When it is `true`, `identityRowsDeleted` is 0 in every context.

- **Scripts and trigger rules can call `vectros.entities.create`, `get`, `update`, `delete`, `query` and
  `lookup`.** Each takes the entity namespace as its first argument and is the in-process equivalent of the matching
  `/v1/entities/{namespace}` call, authorized the same way (`entities:c`, `r`, `u` or `d` on the namespace) under
  the grant the script executes with: the caller's credential for `POST /v1/scripts/execute`, the rule's grant for
  a trigger. `update` replaces the entity's mutable fields. A trigger rule's manifest can list these verbs.

- **Account owners can set retention for audit history in the developer portal.** For each environment, and
  optionally per app context, the owner sets how long audit history, deletion records and read-access log entries
  are kept (a number of days, or indefinitely) and what happens after that: `delete` removes expired entries,
  while `retain` and `retain-redacted` keep them. A level that is not set uses the platform default of about seven
  years with `retain-redacted`, which removes nothing. A shorter period applies to entries written after you set
  it; entries written before that are kept for at least the platform default. Expired entries are removed by a background
  pass, not at the instant they expire. The setting is not part of the `/v1` API.

- **The developer API gains two owner-only routes:** `POST /developer/issuers/{issuerId}/verify`, which verifies
  an issuer that is awaiting verification, and `GET /developer/users/{id}/profiles`, which lists a member's access
  profiles across app contexts.

### Fixed

- **Erasure removes a user subject's access profiles** in every context it covers, and retries row deletions that
  contend with other writes instead of failing the request.

- **Archiving or deleting a record or document removes all of its search entries,** including duplicate entries
  left by a re-index.

- **A `POST /v1/records/batch` with `atomicity: all_or_nothing` that meets a write conflict is retried before
  `batch_conflict` is returned.**

## 0.45.0 — 2026-09-22

**One breaking change to an existing flow.** A trusted-issuer registration created **without**
`restrictedToDomain` now starts as `pending_verification` and accepts no token exchange until you prove
you control the issuer (see **Changed**, below). A script that registers an issuer and immediately
exchanges a token against it must add the verification step.

### Added

- **`POST /v1/auth/issuers/{issuerId}/verify` (`verifyIssuer`) — prove you control a registered issuer.**
  Send `{ "token": "<jwt>" }`: a JWT your identity provider issued for a real login, carrying the
  `verificationClaim` claim set to the registration's `verificationNonce`. On success the registration
  becomes `active`. The token is checked and discarded — never stored, logged, or used to sign anyone in.
  It must verify against the key set your issuer publishes in its own OpenID Connect discovery document
  (`<issuer>/.well-known/openid-configuration`), and the `jwksUri` you registered must be **exactly** that
  document's `jwks_uri`: a registration pointing at a key set the issuer does not publish cannot be
  verified. An issuer that publishes no discovery document, or an identity provider with no way to add a
  claim to its tokens (for example raw "Sign in with Google" for personal accounts), cannot be verified
  this way. A failure leaves the registration `pending_verification` and returns `400`; an unknown or
  another tenant's `issuerId` returns `404`; a registration changed or removed while it was being verified
  returns `409` and this request activates nothing (read the registration back: another verification
  may already have). Same gate as `registerIssuer`. The request body is limited to 8 KB, like every other
  request on this surface.
- **`IssuerResponse` gains `verificationClaim`, `verificationNonce` and `verificationExpiresAt`,
  present only while `status` is `pending_verification`.** `verificationClaim` is always
  `https://vectros.ai/claims/issuer_challenge` — fixed by the platform and never chosen by the registrant.
  Configure an admin-controlled rule at your identity provider (an Auth0 Action, an Okta inline hook, an
  Entra claims-mapping policy, a Keycloak protocol mapper) that adds it to the tokens it issues, set to
  `verificationNonce`. Never map it from an attribute your end users can edit. The challenge expires after
  7 days; an expired registration can no longer be verified — delete it and register again.
- **`IssuerResponse.status` can now be `pending_verification`** (alongside `active` and `suspended`).

### Changed

- **BREAKING — a trusted-issuer registration without `restrictedToDomain` is created
  `pending_verification` and accepts no token until `verifyIssuer` succeeds.** Until then a token exchange
  against it is refused exactly like an unregistered issuer (`404`), and `PUT` refuses any status change on
  it (`400`) — including `active` — so verification cannot be skipped. Registrations created before this
  release are unaffected and stay `active`. A registration that names a verified `restrictedToDomain`
  is `active` at once, as before: it routes only that domain's users, so it needs no proof of the issuer.
- **A registration without `restrictedToDomain` claims its `(issuer, audience)` pair only once
  `verifyIssuer` succeeds** — a registration scoped with `restrictedToDomain` still claims its
  `(issuer, audience, domain)` triple at registration. A pair another active registration already
  holds is refused at `verifyIssuer` instead (`400`).
- A registration awaiting verification also holds its app context: one app context may still have at most
  one registration, and the refusal for a second now says that a registration awaiting verification counts.
- **`CREDIT_LIMIT_EXCEEDED`, `PRINCIPAL_QUOTA_EXCEEDED`, `TIMEOUT` and `SCRIPT_ERROR` trigger failures are
  now reported as `retryable: false`.** `GET /v1/trigger-failures` records the failure, and the
  `trigger.failed` webhook fires, as soon as one of these four occurs, instead of after several redelivery
  attempts — and a later-firing trigger rule on the same record is no longer held up waiting on one of
  them. A `TIMEOUT` failure is now billed for a single execution attempt. A failure row recorded before
  this release keeps the `retryable` value it was written with.

### Fixed

- **Clearing `restrictedToDomain` (`PUT restrictedToDomain: ""`) is now refused (`400`) unless the
  registration holds the unrestricted `(issuer, audience)` pair** — that is, unless it was registered
  without a domain and verified. To move to an unrestricted registration, register a new issuer without
  `restrictedToDomain` and verify it.

## 0.44.0 — 2026-09-17

This release includes **four breaking changes to existing response shapes** and several further
endpoints that now refuse requests they previously accepted. Read every entry below marked
**BREAKING**, or carrying a "this changes an outcome you may be relying on" note, if any of the
affected surfaces are part of your integration.

The four response-shape changes:
1. `GET /v1/admin/access-log` rows now carry a `subjects[]` array in place of the single
   `subjectType`/`subjectId` pair (query parameters are unchanged).
2. `GET /v1/scripts` no longer returns each row's full `source` by default.
3. `GET /v1/scripts`'s response schema is separately now a `oneOf` union — this changes the
   generated SDK return type for every caller of this endpoint, not only those passing
   `?latest=true`.
4. `GET /v1/records/{id}/tombstone`'s response now carries a strict subset of its previous fields.

Several further changes are new refusal conditions rather than shape changes — a previously-succeeding
request can now fail where it did not before, with no change to any response's shape: `POST`/`PUT
/v1/triggers` refusing a control-plane grant without a new capability; self-signup refusing a role
that authors, updates, or deletes scripts; a credential bound to a deleted user, or minted into an
app context that is being deleted; an invited user moved to `ACTIVE` without accepting the
invitation; the tombstone endpoint's own new AppContext/record-type/`data_scope` checks (alongside
its shape change above); and a bare `PUT` to a presigned upload URL with no extra header. Each is
called out individually below with its own migration guidance.

### Security

- **A scoped API key (`ssk_*`) bound to a DELETED user is now refused immediately, rather than
  remaining valid until an asynchronous cleanup step completes — and no new credential or access
  grant can be created in an app context that is being deleted.** **This changes an outcome you may
  be relying on:** `POST /v1/admin/keys/scoped`,
  `POST /v1/app-contexts/{contextId}/profiles` (including `?upsert=true`),
  `POST /v1/users/invite` and
  its resend, `POST /v1/auth/token` with a `contextId`, and `POST /v1/auth/token/exchange` now return the
  same not-found (or, for the exchange, the uniform `403 invalid_grant`) response for a context that is
  being deleted as for one that does not exist; `POST /v1/auth/token/assume` returns `403`. The same
  `404` now also answers `POST /v1/app-contexts/{contextId}/roles`, `PUT` and `DELETE` on
  `/v1/app-contexts/{contextId}/roles/{roleId}`, and `DELETE` on
  `/v1/app-contexts/{contextId}/profiles/{principalId}` for a context that is being deleted. `PUT` on a
  profile stays available there, so a profile can still be suspended while its context is torn down. A request with a key whose
  bound user no longer exists is refused — `403` on the Vectros API, `401` on inference routes — within about five minutes of the deletion, the same bound
  as suspending an access profile, because resolved key scopes are cached for that long. No response
  shape changes.

- **Activating an invited user now always requires the invitation to have been accepted, regardless of
  what status transitions preceded it.** **This changes an outcome you may be relying on:** moving a
  user who still has an unaccepted invitation to `ACTIVE` by either `PUT /v1/users/{id}` or
  `POST /v1/users?upsert=true` now fails with `400`.
  Accepting the invitation is unaffected. Setting such a user to `SUSPENDED` still succeeds, but the
  invitation can then no longer be accepted at all — to recover, delete the user and invite them again.
  A user who has already accepted an invitation is unaffected, including being suspended and
  reactivated. No response shape changes.

- **`POST`/`PUT /v1/triggers` refuses a grant carrying a control-plane verb** (`keys`, `profiles`,
  `users`, `app-contexts`, `access-log`, or `scripts` — any op) or the bare wildcard `*`, which grants
  every resource, **unless your credential holds the new `trigger-control-plane-grant` capability.** A
  trigger's grant executes unattended, on every matching record write, for as long as the rule exists,
  which now requires this explicit, separately-granted capability beyond the scope itself. Not a known
  exploit: no shipped blueprint declares a trigger with a control-plane scope, and this ships closed by
  default (no credential is granted the new capability). **This changes an outcome you may be relying
  on**: if you had been declaring one of the six resources (or `*`) on a trigger's own `scopes`/composed role, that declaration now fails with
  `403` naming the capability, whether or not you already held the underlying scope yourself.

- **A self-signup role that authors, updates, or deletes scripts (`scripts:c`/`u`/`d`) is refused —
  self-signup roles that only READ or EXECUTE scripts are unaffected.** Script creation lets the
  holder push code that then runs under whatever grant a `version:"latest"` trigger rule stores —
  potentially a DIFFERENT principal's authority — which is not something an anonymous, self-vetted
  external-IdP signup should be able to hand itself. **`scripts:x` (execution) and `scripts:r`
  (listing/reading) are deliberately NOT refused**: script execution is a normal, expected part of a
  self-signup role's product surface, and — unlike creation — it can already be narrowed to specific
  scripts by name (`scripts:x:<name>`), so a blueprint author who wants a self-signup role to run only
  its own approved scripts already has the tool to say so.

- **A write past a trigger chain's cascade-depth cap no longer dispatches at all — it is suppressed
  before any trigger, failure record, or webhook is produced**, rather than dispatched to every
  matching rule for it to individually refuse. **This changes an outcome you may
  be relying on:** `GET /v1/trigger-failures` will no longer show a `CASCADE_DEPTH_EXCEEDED` entry
  for an automation that silently stopped running because its chain got too deep — that category is
  now a defense-in-depth path only, not one you should expect to observe. If your monitoring alerts
  on that specific category, it will go quiet; the underlying condition (a chain that's grown too
  deep) still exists and is still worth knowing about, but this release removes the per-hop signal
  for it. Shortening the trigger chain remains the only remedy, as before.

- **`POST /v1/auth/issuers` now requires an `https://` `jwksUri`, and `POST /v1/auth/token/exchange`
  only ever fetches a signing-key set over `https://`, including for an existing registration.**
  `jwksUri` is otherwise immutable, so both the registration write and every subsequent exchange
  fetch needed to move together.
  **This changes an outcome you may be relying on:** a registration attempt with an `http://` `jwksUri`
  now fails with `400`, and — if you registered one before this change — every exchange through that
  issuer now fails uniformly (`401`) as of this release, since the fetch itself is refused. There is no
  in-place fix: `jwksUri` cannot be edited (it is a trust-anchor field) and deleting a registration with
  bound users is refused regardless of their `status`. **There is also no same-context self-service
  replacement**: the app context's one-active-issuer claim is released only when this registration is
  deleted, so a new registration targeting the same context is refused for the identical reason.
  Suspend this issuer and register a replacement under a **different** app context with a new
  `(issuer, audience)` pair and an `https://` endpoint. A Vectros operator can force-release a bound
  registration instead, but that **permanently retires its `issuerId` and leaves its bound users
  unable to ever exchange through it again** — their existing accounts are lost either way, so this
  buys nothing over the different-context option above beyond staying in the same app context.

- **`PUT /v1/auth/issuers/{issuerId}` refuses a `subClaim` change once the issuer has a bound user.**
  `subClaim` names which verified JWT claim becomes a federated user's internal identity key. It is
  now refused with `400` once any user has ever bound through the issuer — the same "has anyone bound" condition
  `DELETE` already enforces — and remains freely updatable before an issuer's first real login.
  Supplying the current value back is still a no-op, even on a bound issuer.

- **`POST /v1/auth/issuers` caps a tenant at 50 registered issuers.** Bounds how many
  platform-global `(issuer, audience)` pairs a single tenant account can hold at once. Registering
  past the cap returns `400`; deregister an unused issuer to free a slot. This does not, by itself,
  verify that a registrant controls the issuer it names — that remains a known, tracked gap.

- **`POST /v1/auth/issuers` now requires an `https://` `userinfoUri`, and the userinfo fallback
  only ever calls one over `https://`, including for an existing registration.** `userinfoUri` sends
  your presented token as an `Authorization: Bearer` header and supplies the email used for
  first-login matching and every `capturedClaims` value, so it gets the same treatment as `jwksUri`
  above. **This changes an outcome you may be relying on:** a registration
  or update attempt with an `http://` `userinfoUri` now fails with `400`, and — if you registered one
  before this change — the userinfo fallback now fails closed (the exchange proceeds without it,
  identically to `userinfoUri` never having been configured) rather than fetching over plaintext.
  **Unlike `jwksUri`, `userinfoUri` is a plain safe field, not a trust anchor — fix it in place with
  one call**, `PUT /v1/auth/issuers/{issuerId}` `{"userinfoUri": "https://…"}`, which works even on a
  registration with bound users; no context migration and no operator involvement needed.

- **New optional `restrictedToDomain` on `POST /v1/auth/issuers` — prove control of your users'
  company domain before your issuer registration binds.** `restrictedToDomain` scopes an
  `(issuer, audience)` pair's uniqueness to a specific, domain-verified population: registrants whose
  users authenticate under a company domain (captive enterprise SSO). Name a domain you've already
  verified for your account (`POST
  /developer/domains`, add the DNS TXT record, then `POST /developer/domains/{id}/verify`), and this
  registration's uniqueness is scoped to that specific domain rather than the bare pair — so it is
  **never blocked by an unrelated tenant's existing, unverified registration on the same
  `(issuer, audience)` pair**, and at exchange time this registration is matched only when the
  presented token carries an `hd` claim (the OIDC hosted-domain convention) equal to your verified
  domain. Google Workspace emits `hd` natively; other IdPs need a claims-mapping rule configured to
  emit a claim literally named `hd`. Updatable via `PUT` (an empty string clears it back to
  domain-less) — a new value must also already be verified. **What this does NOT close:** a
  domain-less registration (the only option for an issuer with no company-domain population, e.g. a
  shared consumer IdP) is completely unaffected — same first-come claim as before, no proof required.
  A token carrying no `hd` claim at all can only ever match a domain-less registration, even when a
  domain-bound one exists for the same pair.

- **A trigger rule's input no longer discloses `userId`/`scope.<namespace>` for a row the rule's grant
  cannot read.** A rule declaring no `fields` now receives the same ownership-projection treatment as
  one that does: only rows within the rule's own grant reach have their ownership axis included.
  `event` and `recordId` are unaffected: they are dispatch facts, not row content.

- **A trigger rule's `principalId` can no longer be set to a principal other than the caller without
  the `delegate-principal-stamp` capability.** Every write a script makes is attributed to its rule's
  `principalId` in the audit trail. This is the same capability `POST /v1/records` (and every other CREATE-path ownership stamp) already
  requires to stamp a `userId` other than your own — declaring a trigger whose `principalId` is your
  own identity needs no new grant.

### Added

- **`readAccessLogDefault` on app contexts, now settable as well as readable** — whether PHI
  read-access logging (the HIPAA §164.528 accounting of disclosures) is on by default for an app
  context. Previously only the per-schema `capabilities.readAccessLog` flag was visible, which left
  an empty `GET /v1/admin/access-log` result ambiguous: "no one accessed this subject" and "nothing
  was being recorded" looked identical. `AppContextResponse.readAccessLogDefault` shipped earlier in
  this same version as a read-only projection; `PUT /v1/app-contexts/{contextId}` now also accepts
  `readAccessLogDefault` to set it (omit to leave unchanged — same PATCH-if-non-null shape as
  `meteringAxis`/`principalUsageCap`). A schema that sets the capability still overrides this; a
  schema that does not inherits it. Null means no context default is set, so logging is off.
- **The accounting-of-disclosures query answers on every ownership dimension of a disclosure.** A
  read of a record owned by a user *and* an organisation *and* a team is now retrievable by
  `subjectType=user`, `org` **and** `team` — one disclosure with three subjects. Most consequentially
  the patient-centric query works: `subjectType=client` returns the disclosures of a record held
  about that client, which previously returned nothing and was answerable only by a caller who
  already knew the custodian organisation. No request or response shape changes.
- **`POST /v1/documents/{id}/ask` is now recorded in the read-access log.** Interrogating a
  document reads its full text into the model's context, and that disclosure previously left no row,
  so it could not appear in a §164.528 accounting. It is recorded like the equivalent `/v1/rag`
  retrieval, subject to the same opt-in gating.
- **`provisionedBy` on script objects** (`ScriptRequest`/`ScriptResponse`) — an optional provenance
  marker naming the blueprint that provisions a script's name, the same convergence idea
  `TriggerRuleRequest`/`TriggerRuleResponse` already carry (not currently set by `vectros bootstrap
  --blueprint`, which does not yet send this field for scripts). Optional on `POST /v1/scripts`: leave
  it unset for a script you manage yourself. MAY BE SET ON ABSENT, NEVER CHANGED, evaluated against
  the CURRENT LATEST version of the name at push time: if that version has no marker recorded, the
  push may set any value; if it already has one, an omitted value inherits it forward and a
  DIFFERENT value is refused with `400`. This is a live comparison against whichever
  version is newest at push time, not a value fixed for the name's whole history — deleting the
  version(s) carrying a given marker and pushing again is unconstrained by it.
- **`GET /v1/users/{id}/versions` is now readable after the user has been deleted, for an
  account-level (root) API key.** The delete-audit trail was always written and retained; the route
  simply refused to serve it once the parent row was gone. A context-confined credential (a scoped API
  key or scoped token) still gets `404` after the delete — serving one would require relaxing what that
  credential could read while the user was live, a separate, larger decision this change does not make.
- **`GET /v1/admin/logs`'s `resource` filter now accepts `scripts` and `triggers`.** Both surfaces'
  rows were already being logged — this only widens the filter's own allow-list to admit values every
  row could already carry, so log traffic from script pushes/executes and trigger rule CRUD is now
  reachable by filter, not just visible unfiltered. `trigger-failures` is deliberately not a separate
  value: `GET /v1/trigger-failures` rows are logged under `triggers`.

### Changed

- **BREAKING — `GET /v1/admin/access-log` rows now carry `subjects[]` instead of
  `subjectType`/`subjectId`.** A disclosure has as many subjects as the accessed row had ownership
  dimensions, so the response reports all of them:
  `"subjects": [{"type": "user", "id": "usr_1"}, {"type": "org", "id": "org_1"}]`.
  The singular pair could name only one, which meant silently picking a winner among a record's
  owners — in the store whose whole purpose is to answer *whose data was seen*. `subjects` is empty
  only when the accessed row carried no ownership at all (the read is then accounted at tenant level).
  **The `subjectType` and `subjectId` QUERY PARAMETERS are unchanged** — you still ask about one
  subject at a time.
  - Migrating: replace `row.subjectType`/`row.subjectId` with a scan of `row.subjects`. If you were
    displaying the single subject, note that you were displaying an arbitrary one of several.
- **`AdminLogsResponse.errorCode` no longer claims a closed set of eight codes.** The description
  named eight, and the field has never been limited to them: it carries the name of whichever typed
  failure occurred, from several producers, so no fixed list can track it. Code that branches on
  the published eight silently drops the rest — `SCRIPT_ERROR`, `RESULT_TOO_LARGE` and
  `AUTHORIZATION_DENIED` among them. The field's shape and behaviour are unchanged; what changed is
  that the documentation now says the set is open, gives examples rather than an enumeration, and
  points at the per-endpoint error responses that document each call's own codes. **If you match
  `errorCode` against a hard-coded list, add a fallback branch for unrecognised values.**

- **BREAKING — `GET /v1/scripts` no longer returns each row's full `source` by default.** Scripts are immutable
  per version, so a name's version history accumulates one full copy of `source` per push — an
  ordinary, actively-developed script pushed a hundred times over a few months could make a plain
  version-history listing exceed the response-payload ceiling and fail as an unhandled `502` with no
  error contract. Each list row now carries `sourceOmitted: true` in place of `source`; pass
  `?includeSource=true` to get the full text back inline (at the same per-row weight a by-id `GET`
  pays), or fetch one version's full source with `GET /v1/scripts/{id}`, which is unaffected — a by-id
  read and a create response both still return the complete `source` unconditionally, with no
  `sourceOmitted` field at all. **This changes an outcome you may be relying on:** code reading
  `.source` directly off a list response now gets `undefined`/absent unless you add
  `?includeSource=true`.

- **BREAKING — `GET /v1/scripts`'s response schema is now `oneOf` a `{data, nextCursor}` page or a
  single script version object.** New: `?name=<n>&latest=true` returns the single newest version of
  `name` directly — one bounded call to answer "what is the current version of this name," instead of
  draining every page of its version history to compute the max version yourself; respects
  `?includeSource=true` exactly like the paginated list, `400` if `name` is omitted, `404` if no
  version of `name` exists. **This changes an outcome you may be relying on, for every caller of this
  endpoint, not only ones passing `?latest=true`:** a statically-typed SDK client's generated return
  type for `GET /v1/scripts` is now a union instead of a single page type. Regenerate/update your SDK
  and handle both shapes (distinguish by the presence of a top-level `data` array) before adopting this
  release, even if you never intend to pass `?latest=true` yourself.

- **Presigned document upload URLs (`POST /v1/documents/upload`) are now single-use, enforced by an S3
  conditional-write precondition baked into the URL's own signature.** `FileUploadResponse` carries two
  new fields, `requiredHeaderName` and `requiredHeaderValue` — **your PUT to `uploadUrl` MUST include
  that exact header, set to that exact value, or the request fails.** This is not optional: the header
  is part of the SigV4 signature, so omitting it (or changing its value) fails with a `403
  SignatureDoesNotMatch` — the PUT never reaches this API, so this is not this API's usual JSON error
  shape. Every upload URL — a first upload, a damaged-document heal, and a re-upload replacing an
  existing document's body alike — now uses the same precondition, `If-None-Match: *` against a fresh,
  never-before-used object key: a replay of a URL that already succeeded once, while the object it named
  still exists, is rejected by S3 with a `412`; a genuine concurrent-delete race can surface as a `409`.
  Whichever you receive, the remedy is the same: re-initiate the upload for a fresh URL rather than
  retrying the same PUT. (The guarantee is "single-use while the object exists", not "exactly once,
  ever" — an object that is subsequently deleted re-arms a still-valid, unexpired URL of any of the
  three kinds; narrowing this further needs a different mechanism and is not attempted here. This
  applies uniformly now — earlier drafts of this release described the re-upload case differently; the
  shipped mechanism is identical across all three.)

  **This changes an outcome you may be relying on:** a bare `PUT` to `uploadUrl` with no extra header —
  which is what every SDK/example predating this release does — now fails outright. **Deploy-sequencing
  requirement for anyone consuming this API from a long-lived client (our own included):** update the
  client to read `requiredHeaderName`/`requiredHeaderValue` from the upload-init response and set that
  header on the PUT *before* this API version is in front of it. A client written defensively — set the
  header only when the response actually carries `requiredHeaderName`, do nothing otherwise — is safe to
  deploy in either order: against an older API (no such fields yet) it sends no extra header and behaves
  exactly as it does today; against this version it becomes correct. A client that assumes the fields
  are always present, or that hardcodes today's unconditioned PUT, is not.

  The presign window is also shortened, 60 minutes → 15, reducing how long a captured or leaked URL
  stays usable independent of whether it has been consumed.

- **An uploaded file now downloads instead of rendering in-browser.** `GET /v1/documents/{id}/download`'s
  signed URL now always carries a `response-content-disposition: attachment; filename=<your fileName>`
  override, regardless of the file's content type.
  **This changes an outcome you may be relying on:** if you (or a UI you built against this API) opened
  `downloadUrl` expecting inline rendering of a safe type (PDF, image) rather than a save-file prompt,
  that behavior is gone for every file type — the fix does not content-type-sniff.

- **BREAKING — `GET /v1/records/{id}/tombstone` now returns a smaller, purpose-built response
  (`id`, `recordType`, `deletedBy`, `deleteVersionId`, `deletionReason`, `deletedAt`) and enforces the
  same AppContext + record-type scope every other record route already enforces.** A scoped credential
  now also needs `records:r:<type>` for the deleted record's own type, in its own AppContext — a
  caller lacking either now gets the same `404` a nonexistent id gets, not the tombstone.
  - **A credential whose grant carries a `data_scope` restriction can no longer read tombstones.** The
    owner of a deleted record cannot be checked on this route, so a scoped credential confined to an
    ownership compartment (e.g. `data_scope: {scope:org: [org_A]}`) now gets the same `404` for every
    tombstone of that type — including one for a record its own compartment owned. A grant of
    `records:r:<type>` (or `records:r`) with no `data_scope`, a grant whose `data_scope` is exactly the
    all-rows wildcard `{"*": ["${{ any }}", null]}` (as Dev Admin tokens and an account owner's initial
    access profile carry), and root API keys are unaffected.
  - Migrating: if you were reading `ownerKey`/`eraseOwnerKey`/`eraseClientKey`/`eraseContextId` off
    this response, that data is no longer served here (it was never intended to be exposed on this endpoint).
    If a scoped credential you use for this call is confined to one AppContext or one record type, it
    now needs to match the deleted record's own context and type or the call will 404 where it
    previously returned 200. If it is confined by `data_scope`, read tombstones with a credential whose
    `records:r` grant has no `data_scope` instead.

- **Documentation: `POST /v1/documents/upload` and `FileUploadResponse.created` no longer describe a
  re-issued upload URL as pointing at the document's existing object.** Every upload — a create, a
  re-upload, and a recovery upload for a document whose earlier file is missing — targets a new object,
  which the document adopts once the upload is validated. The descriptions now say so. No behaviour changed.

- **Documentation: internal references removed from published descriptions.**
  - **Issue numbers:** removed from `POST /v1/documents/upload`, issuer registration and update
    (`restrictedToDomain`), the scripts list's `includeSource` and `latest` parameters, and
    `TriggerFailureResponse.category`.
  - **Internal design-document name:** removed from the token exchange request's `invite_token`.

  Otherwise the wording is unchanged, and a build check now keeps both kinds out. No behaviour changed.

- **Packaging metadata in the published Java (`pom.xml`) and Python (`pyproject.toml`) SDK artifacts
  no longer references internal documentation.** Build-config comments only; the packages themselves
  are unchanged. No behaviour changed.

### Fixed

- **A retried `record.indexed`, `record.failed`, `document.indexed` or `document.failed` webhook
  notification no longer duplicates.** These fire when a record or document reaches a terminal
  indexing outcome. An at-least-once retry of that notification on our side — after a timeout or an
  error, before we could confirm it was queued — previously minted a fresh envelope `id` per attempt,
  so a retried notification for the SAME outcome could reach you twice, with no shared field to
  recognize the two as one event. The envelope `id` is now deterministic per (record or document,
  webhook, event type, and the specific indexing outcome that produced it), so a genuine retry of the
  same outcome reuses the SAME `id` — deduplicate on it directly. A GENUINELY LATER outcome for the
  same record/document (a real re-index after a content update, or an admin re-drive) still produces
  its own new `id`, exactly as before; only a true retry of an already-processed outcome is now
  deduplicated. **One gap this does not close:** a message already in flight at the moment this change
  deployed could still mint a random (non-deterministic) `id` and duplicate once, since the
  deterministic derivation needs a field that only a message produced after the deploy carries — a
  one-time, self-resolving exposure, not a standing gap.

- **A replayed `trigger.failed` webhook notification no longer duplicates.** A redelivery of the
  terminal notification for a firing a notification was already queued for — a timeout or crash
  before we could confirm the notification was queued, or a failed firing being retried again later
  on our side — previously minted a fresh envelope `id` per attempt, so you could receive
  two `trigger.failed` events for the one firing with no field in common to recognize them by. The
  envelope `id` is now deterministic per firing + webhook, so a replayed notification reuses the
  SAME `id` instead: deduplicating on the envelope's own `id` now works for this case too, in
  addition to the `data.id` guidance already given when this event shipped (0.43.0, below). **One
  `trigger.failed` per firing per subscribed webhook, while the original notification's delivery
  record is retained (7 days if it never delivered):** if a failed firing is retried later on our
  side and fails again, you will generally **not** receive a second `trigger.failed` event for it — a
  notification was already queued for this firing, and the platform does not distinguish "retried
  and failed again" from "the original notification, replayed." Two cases still produce a genuinely
  new event, neither a bug: a webhook you subscribed to `trigger.failed` AFTER the original failure
  gets its own first delivery on that retry; and a retry more than 7 days after the original
  failure — past the delivery record's own retention window — is indistinguishable from a fresh
  firing. A firing that instead SUCCEEDS after a retry still behaves as documented when this event
  shipped (its `GET /v1/trigger-failures` record is removed).

- **Deleting a role, access profile, user, token issuer or identity namespace no longer records duplicate
  or stale delete history.** Two deletes of the same row arriving close together (a retried or
  double-submitted `DELETE`) each wrote a delete entry to that row's version history, and a delete that
  followed an update closely could record the row as it was before the update. A delete now records exactly
  one entry, of the row as it was when it was removed; a second delete of a row that is already gone records
  nothing. **This changes an outcome you may be relying on:** a `DELETE /v1/users/{id}` or
  `DELETE /v1/app-contexts/{contextId}/profiles/{principalId}` whose target keeps changing throughout the
  request now answers `409` (`errorCode` `VERSION_CONFLICT`) instead of deleting whichever version happened to
  be current. The target was not deleted — retry the request. One exception: when a context-confined
  credential deletes a user, the user's access profile in that credential's own app context is removed
  first, and stays removed if the user delete is then refused this way; retry with a credential that can
  still reach the user.

- **A duplicate `DELETE /v1/users/{id}` is no longer billed twice.** Storage and the delete's write charge
  were recorded before the user row was removed, so each of two near-simultaneous deletes of the same user
  was billed, and a delete refused after that point was billed too. They are now recorded only once the
  user is actually deleted, from the row that was deleted.

- **Deleting an app context now also removes its trusted-issuer registrations.** A registration
  (`POST /v1/auth/issuers`) is bound to one app context; its cleanup is now included as part of the
  context's teardown, before it finishes deleting. `POST /v1/auth/issuers` also
  now refuses a new registration into a context that is being deleted, the same way it already refuses
  one naming a context that does not exist. **One outcome to be aware of:** if any user had ever
  authenticated through the registration before its context was deleted, its `issuerId` is
  permanently retired at that point — the same "cannot be reused" `400` `POST /v1/auth/issuers`
  already documents for an operator-released bound registration now also names this trigger — so that
  exact `issuerId` can never be registered again for the tenant, under any identity provider. Choose a
  new `issuerId` when re-registering after a context that had real sign-ins is torn down.

- **A read-access row is no longer discarded when the operation that produced it fails.** Rows
  written during a script execution rode that execution's transaction, so any non-success outcome
  rolled them back along with the data writes — losing the record of disclosures precisely on the
  failure paths an investigation cares about most. The read had already happened; the accounting now
  says so regardless of how the surrounding operation ended.

- **`DELETE /v1/scripts/{id}` now refuses (`409`) when a live trigger rule still references the version
  being deleted** — directly, by a pinned `scriptRef`, or via `"latest"` when the version being deleted
  is the current newest of its name. The declare-time half of this symmetry (a rule cannot be created
  against a script with no versions, or a version that does not exist) has existed since trigger rules
  shipped; the delete-time half was never built, so a version could be deleted out from under a live
  rule with no refusal and no warning. The `"latest"` case was the more serious of the two: deleting
  the newest version of a name silently re-resolves every `"latest"` rule to the next-newest version —
  no error, no failure record, no signal of any kind, so rolling back a bad push by deleting
  its newest version would unknowingly revert every `"latest"` rule to older behaviour. A version
  pinned by name+number was already loud (`SCRIPT_NOT_FOUND` on every subsequent firing); it is now
  refused up front instead. The `409` names the offending rule — delete or re-point it first.

- **Retrying an interrupted "replace file" now consistently requires update authority (`documents:u`).**
  A repeat call against a file left in the re-upload-pending state now correctly requires the same
  authority the initial replace attempt required, in every case.

- **An oversize file upload is no longer silently indexed with `"File too large…"` as its
  extracted text, on any upload shape.** The 100 MB cap is now checked at byte-arrival for a
  first-time upload, a damaged-document heal, and a re-upload alike; the object is deleted and the
  prior body — for a re-upload — is left untouched and live.

- **Document upload, heal, and re-upload now share one "stage, then promote" mechanism instead of three
  different ones — and re-upload no longer writes directly to a live document's object.** Every
  upload — first, heal, or re-upload — now targets a fresh, throwaway key and only repoints the
  document once the new bytes have durably landed; an interrupted or rejected replacement leaves the
  document's current body untouched throughout.

  **This changes an outcome you may be relying on:** re-initiating an upload against a document that
  already exists at the target `externalId` now uniformly requires update authority (`documents:u`),
  regardless of whether any bytes were ever previously uploaded for it. A token holding only
  `documents:c` can no longer retry its own abandoned first upload; re-authorize it with `documents:u`
  or complete the original upload attempt's URL before it expires.

- **`GET /v1/documents/{id}/download` on a document with an interrupted upload/heal now returns a clean
  404** instead of a `200` naming a signed URL to an object that was never written. Affects any document
  recovered via the documented damaged-document heal path (re-initiating an upload on a damaged document)
  whose subsequent PUT does not complete, and — traced wider while fixing the heal case — any brand-new
  document whose first PUT has not yet landed either. A document with an *armed re-upload* in progress
  (`REUPLOAD_PENDING`) is unaffected: its prior body remains live and downloadable, as before.
- **Deleting a file upload that was never completed no longer drifts a folder's displayed item count
  negative.** The count is a display/accounting value only; no data was lost.

- **`DELETE /v1/schemas/{id}` now refuses (`409`) while a document is still bound to the schema**
  (`schemaId`), not just while records of its type still exist. A schema declaring the `document`
  surface could previously be deleted out from under any document bound to it, silently orphaning
  the document's `schemaId` — its lookup-by-`externalId` stopped resolving it and its schema-declared
  searchable fields silently dropped out of the search index, both without error. Delete the bound
  document(s) first, the same requirement records already had.

### Pricing

- **Read-access-log storage is now billed at 5 credits per 100 MB per month**, the rate every other
  structured surface uses. The usage report previously forecast this line at a rate
  the platform did not charge; the forecast and the charge now derive from one table. Read-access
  logging remains opt-in and off by default, so this affects only accounts that turned it on. The
  per-read write count (`readAccessRows`) is still reported and still unpriced.

- **`POST /v1/records/lookup`, `POST /v1/documents/lookup`, `POST /v1/users/lookup`,
  `POST /v1/entities/{namespace}/lookup`, `POST /v1/records/batch-get`, and `POST /v1/search` now meter
  identically to their GET equivalents** — the same per-call and data-out allowances, the same overage
  rate. Previously these accrued nothing: the meter keyed on HTTP verb (`GET`/`HEAD`), and every one of
  these reads happens to arrive as `POST`. `/v1/search` has no `GET` form at all, so it was entirely
  unmetered. **If you were routing a sensitive-field lookup through the documented `POST` spelling to
  keep the value out of the URL** (still the correct, required choice — that guidance is unchanged), that
  traffic now counts toward your read allowance the same as any other lookup; most accounts stay within
  their existing free allowance and see no change on their invoice. `vectros.records.lookup()` from a
  trigger script is metered the same way.

- **The same six metered routes now take the free-allowance read ENFORCEMENT path too, not just the
  metering above — plus a SEVENTH, `POST /v1/records/lookup/batch`, which is not part of the metering
  fix above (it is a reserved `501` stub — nothing to meter yet) but takes the same enforcement
  classification since enforcement runs before any response is produced.** An account over its
  monthly credit ceiling but still within the free per-call/data-out read allowance was, until now,
  blocked (`402`) calling `POST /v1/records/lookup` (and its six siblings, `/lookup/batch` included)
  where the identical `GET /v1/records/lookup` would be served for free — the metering fix above made
  six of the seven routes bill as reads, but the pre-request enforcement check still gated purely on
  HTTP verb, so the two halves of one classification disagreed. **This is a strict loosening**: a
  request that was previously blocked may now succeed if you are within your free read allowance,
  whichever `POST`/`GET` spelling you use — for `/lookup/batch` specifically, it now reaches its `501`
  response instead of being `402`-blocked before ever getting there. Nothing that was previously served
  is now blocked. **Burst-rate-limit and per-principal-quota enforcement (where you've opted into the
  latter) are UNCHANGED on all seven routes** — they took the write-path branch before this fix and
  still get both checks; only the
  monthly-credit-ceiling treatment moved to the free-allowance form described above.

- **Manual inference-balance top-ups paid by bank transfer now credit only once the transfer actually
  settles, not at checkout.** Card payments are unaffected — they still confirm and credit synchronously.
  A bank-transfer top-up can take several business days to settle; the balance updates when it does, and
  a transfer that ultimately fails credits nothing. (Auto-recharge already worked this way for a
  bank-transfer default payment method and is unchanged by this entry — this closes the same gap on the
  manual top-up flow specifically.)

## 0.43.0 — 2026-09-07

### Added

- **New `POST /v1/scripts/execute` — run a stored script synchronously, as one atomic transaction.**
  Send `{ scriptRef: { name, version | "latest" }, input: { ... } }` and the script you pushed to
  `POST /v1/scripts` runs under your own credential, in the same sandbox and with the same
  `vectros.records` / `vectros.documents` / `vectros.folders` host functions a trigger rule uses. Every
  write it makes is committed as **one transaction after the script finishes** — all or nothing — and
  the response `{ result, execution: { id, durationMs } }` is sent only after the commit, so everything
  in `result` is committed state. The motivating case: create a folder and file documents into it in
  one call instead of several independently-failing round trips. `result` is whatever the script
  returned, opaque to the platform, capped at 256 KB serialised.

  Requires the new **`scripts:x`** scope — the permission to *execute*, separate from `scripts:c` —
  either bare (every script) or qualified as `scripts:x:<name>` (that script, every version). Inside
  the script every read and write is enforced by your data scopes exactly as the equivalent REST call
  would be.

  Your script sees `input.event` (`"execute"`), `input.userId`, and `input.params` (your `input`
  object) — the same grammar a trigger firing uses, so one script can serve both. Budget: 15 s of wall
  clock, a bounded number of statements and host calls, and 100 storage rows per transaction (a folder
  is 3 rows; a plain text document or record 1 row plus one per range-indexed lookup field and one per
  reference) — the error names `total` and `limit`, and nothing is committed. Failures map the trigger
  taxonomy onto HTTP: the script's own thrown message is a `400 SCRIPT_ERROR`, a concurrent
  modification a `409` naming the ids to re-read, a timeout a `504`. The request takes the write-path
  limits once, before the script runs; reads and writes inside it are metered as such, and execution
  time beyond what they include is charged as script execution time (see `GET /v1/usage` below).

- **Optional `Idempotency-Key` header on `POST /v1/scripts/execute`.** A request repeated under the
  same key within 24 hours receives the first attempt's response without executing again; a duplicate
  still in flight is `409 IDEMPOTENCY_IN_PROGRESS`, the same key on a different request
  `422 IDEMPOTENCY_KEY_REUSED`.

  **Exactly two outcomes are replayable**, and this is the part to write your retry loop around: a
  success, and the undetermined outcome below. Every other response — a `400`, a `403`, a `504`
  timeout, a refusal at the concurrency ceiling — records nothing, so the key stays spendable and a
  retry under it **runs the script again**. That is deliberate: those are the outcomes where retrying
  is what you want. If you need a failed attempt to stay failed, use a new key rather than the same
  one. When an execution's outcome cannot be determined (the script did not
  finish inside the budget while its writes may have committed) the response is
  `500 EXECUTION_OUTCOME_UNKNOWN` carrying `execution.id`, and a keyed retry receives that same answer
  — inspect what the script would have written, then use a new key for a new attempt. **With a key
  present the serialised `result` is capped at 16 KB** rather than 256 KB. This is a platform header, available on this
  endpoint only.

- **`GET /v1/usage` now reports script execution time and its charge.** A new `execution` section
  carries `executions`, `totalMillis`, `includedMillis`, `billableMillis`, `credits` and
  `creditsMilli`; `credits.breakdown` gains `scriptExecution` / `scriptExecutionMilli` so the
  per-category breakdown continues to sum to `credits.used`. Script execution bills at **1 credit per
  100 seconds**, and each billable operation your script performs includes execution time at no charge
  — 350 ms for a simple record write, 1000 ms for a document ingest, and 150 ms for a read charged
  as overage (a read inside your plan's allowance earns nothing) — with a 200 ms per-execution
  platform baseline. You are charged only for time beyond what your operations
  included, so a script that does real work and returns promptly pays nothing. An indexed, foldered or
  oversized write earns a different amount because it is priced differently;
  `execution.includedMillis` reports the exact total actually applied against your execution time —
  including the full duration of any execution we do not charge for at all — so the arithmetic stays
  checkable without reconstructing it. Firings refused before your script runs — rate limits, credit
  ceiling, concurrency limits, a missing script — are never charged and never metered. The section
  covers both trigger firings and synchronous `POST /v1/scripts/execute` calls.

- **New `/v1/scripts` endpoints** for storing versioned script source. `POST /v1/scripts` pushes a
  new, immutable version of a named script (`scriptVersion` auto-increments per `name`, starting at
  1); `GET /v1/scripts/{id}` retrieves one version by its id; `GET /v1/scripts` lists your scripts,
  optionally filtered by `?name=` to list every version of one script; `DELETE /v1/scripts/{id}`
  removes one version. Requires the new `scripts:c`/`scripts:r`/`scripts:d` scopes — there is no `u`
  scope, because a script version is immutable once pushed. Your SDK will still show an
  `updateScript` method for `PUT /v1/scripts/{id}`: that route exists only to refuse, and returns
  `400` for every caller regardless of scope. Push a new version instead.

  `source` is capped at 300,000 UTF-8 bytes and `declaredInputContract` at 50,000. One caveat worth
  stating rather than discovering: the request-size limit is applied to the encoded request body,
  while `source`'s cap counts UTF-8 bytes — so a script that is mostly non-ASCII, sent by a client
  that escapes non-ASCII characters, can be refused below its own documented byte cap. Ordinary ASCII
  source has ample headroom.

  **Deliberately narrow access:** scripts carry no ownership dimension, so an ordinary role grant with
  a bare, non-empty `data_scope` clause (the routine shape of a blueprint-issued role) does not reach
  scripts at all — reaching them requires a clause with no `data_scope`, the explicit null-sentinel
  opt-in in the clause's value list, or a root credential. This is intentional: script authoring is a
  design-time, admin-shaped surface, not one meant for ordinary confined partner roles.

- **New `/v1/triggers` endpoints** for declaring async trigger rules, **and trigger rules now fire.**
  `POST /v1/triggers` declares a new rule ("when a schema record fires this event, invoke this script
  version under this grant"), or with `?upsert=true` reconciles an existing one of the same name to
  the submitted shape; `GET /v1/triggers/{id}` retrieves one by id; `GET /v1/triggers` lists your
  rules; `PUT /v1/triggers/{id}` reconciles an existing rule (unlike scripts, a trigger rule is
  upsert-based, not immutable-per-version — a blueprint re-apply updates it in place);
  `DELETE /v1/triggers/{id}` removes one. Requires the new `triggers:c`/`r`/`u`/`d` scopes.

  A record write on a triggers-enabled schema dispatches the rule's script, which runs asynchronously
  in a sandbox under the rule's own grant — so a rule's `scopes`/`roleIds` are live authority, not a
  declaration awaiting a future release.

  A rule's `scriptRef.version` is a pinned decimal version or the literal `"latest"` (resolved at fire
  time); its grant is XOR — either `roleIds` (role composition) or an inline
  `scopes`/`dataScope`/`capabilities` clause — mirroring the shape an access profile already uses. An
  optional `manifest` narrows which host-object verbs (e.g. `records.update`) the triggered script may
  call, and **is enforced at execution**: a verb outside it is refused even where the grant would
  permit it. A trigger's optional `principalId` (the identity the script executes under) must resolve
  to an existing user of `type: "SERVICE"` with an AccessProfile already provisioned in the same
  tenant and context — rejected with a `400` otherwise. `principalId` is immutable once set (`400` on an attempt
  to change it), alongside `name` and `provisionedBy`; to run a trigger as a different service
  principal, delete it and re-create it.

  A trigger also carries an optional `provisionedBy`: the name of the blueprint that manages it.
  `vectros bootstrap --blueprint <file>` sets this, and deletes only the triggers carrying its own blueprint's name when you
  remove one from that blueprint — so a trigger belonging to another blueprint, or created directly
  through this API, is never removed by someone else's apply. Leave it unset for a trigger you manage
  yourself.

  Because a rule's grant is executed, declaring or reconciling one is subject to the same
  scope-monotonicity rule every other authority-granting surface applies: a scoped credential cannot
  declare a trigger whose grant exceeds its own, on `POST` or on `PUT`, and an unresolvable `roleIds`
  entry is rejected with a `400` rather than stored. A root API key is unaffected. Same deliberately
  narrow, ownerless-resource access posture as `/v1/scripts` above.

  Three further consequences to plan for:

  - **`${{ self.* }}`, `${{ under.self.* }}` and `${{ member.* }}` are rejected (`400`) in a trigger's
    grant** — inline or via a composed role. They resolve against the trigger principal's identity,
    not the author's, so the reach they describe is not bounded by the author's own and the platform
    cannot admit them here. They remain valid everywhere else they were before (roles, access
    profiles, blueprint fragments). Use `${{ input.* }}` to confine a trigger's grant to the record
    that fired it, or name literal values.
  - **A trigger firing that fails for a retryable reason is redelivered** rather than dropped. A
    transient condition — a platform write freeze, a rate limit, a concurrency limit — no longer loses
    the firing permanently. Deterministic failures (an unresolvable script, a manifest violation, an
    authorization denial) are still consumed, since redelivering them cannot change the answer.
  - **`vectros bootstrap --blueprint` can now fail where it previously succeeded**: if two blueprints declare a
    trigger of the same name in one app context, the second apply is rejected with a `400` instead of
    silently taking the row over. Rename one of them, or move it to its own context.

- **A trigger script receives the record that fired it — and a rule declares which fields, in a new
  required `fields` list.** What a trigger script sees as `input`: `event` (`CREATE`, `UPDATE` or
  `DELETE`), `schemaId`, `recordId` (the id `vectros.records.get` accepts), `userId` and
  `scope.<namespace>` (the record's stamped ownership — the values the rule's own `${{ input.* }}`
  grant resolved against), **`record`** (the rule's declared `fields` from the row as written — or,
  on `DELETE`, from the deleted row, which is the only way a script can see anything of it) and, on
  `UPDATE` only, **`previous`** (the same fields from the row before the write, so a script can act on
  what actually changed). A field the record does not carry is absent (`undefined`), never null.

  `fields` is **required** on `POST /v1/triggers`: a rule states what it needs, and `[]` projects
  nothing beyond the record's identity. The generated SDKs type it as optional, because the same body
  serves `PUT /v1/triggers/{id}` where omitting it means "unchanged" — so omitting it on a create is a
  runtime `400 "fields is required"`, not a compile error. Every entry must name a field the schema keeps **inline** —
  declared `inline: true` (new, below), `filterable`, or as a lookup field — and not `sensitive`;
  anything else is a `400` listing the projectable fields. This is a bound by construction rather than
  a runtime surprise: a record's payload moves out of the row above 4 KB (or always, on a
  `LARGE_PAYLOAD` schema), and only the schema's inline fields ride the change event a trigger fires
  from — so a field that is not inline could reach a script for small records and silently vanish for
  large ones. Restricting `fields` to the inline set makes the projection identical whatever the row's
  size. **A rule that declares `fields` must be able to read every record it fires on**: its grant
  must hold a `records:r` clause covering the schema's type — a grant with no read at all is rejected
  with a `400` — and that clause may not carry a literal `data_scope` constraint (a
  `${{ input.userId }}` / `${{ input.scope.<namespace> }}` placeholder is fine — it is the firing
  record's own value) or the rule is rejected with a `400`; and if at execution the rule's grant cannot
  read the firing record (a composed role narrowed after declaration, say), `record` and `previous`
  are delivered as empty objects — the image never discloses what the script's own read would be
  refused. On `PUT /v1/triggers/{id}`, omitting `fields` leaves the stored declaration unchanged, like
  `manifest`. Together, `record` and `previous` are limited to **224 KB serialised**; a firing whose
  projected input exceeds that is not run and is recorded as a new **`INPUT_TOO_LARGE`** failure
  category naming the size and the limit — narrow the rule's `fields` to what the script reads.

  One thing to plan for: a record last written before its schema inlined a field, or before the rule
  was declared, may not yet carry that field on its row, so `previous` on its first `UPDATE` (or
  `record` on its `DELETE`) can lack it until the record is written again; `record` on `CREATE`/`UPDATE`
  is always complete.

- **Schema fields accept a new `inline` flag.** `inline: true` keeps the field on the record row when
  the payload is stored out of line: it then appears in list and lookup projections without
  `includePayload`, and is projectable into a trigger's `input.record`. It cannot be combined with
  `sensitive`, and `PUT /v1/schemas/{id}` is rejected with a `409` if it would stop keeping a field
  inline (by dropping `inline`, `filterable` or the lookup that carried it) while a trigger rule still
  projects that field — narrow the rule's `fields` first, matching the endpoint's existing refusal to
  turn `triggersEnabled` off under live rules.

- **Schemas opt in to firing triggers, via `capabilities.triggersEnabled`.** Set it to `true` on the
  schema named by a rule's `firingSource.schemaId` before declaring the rule, or the create is
  rejected with a `400`; records of a schema fire triggers only when that schema opts in. It defaults
  to `false` and is independent of `capabilities.auditHistory` — turning audit history off does not
  turn triggers off.

  Symmetrically, `PUT /v1/schemas/{id}` is rejected with a `409` if it would turn `triggersEnabled`
  off while trigger rules still fire off that schema, and `DELETE /v1/schemas/{id}` is refused with a
  `409` while any rule fires off it — delete those rules first, matching the endpoint's existing
  refusals for records of the type and for lineage variants. The `PUT` case matters because a schema
  update replaces `capabilities` **in full when you supply it**: omitting the block preserves it, but
  supplying a partial map (to change `auditHistory`, say) drops `triggersEnabled` along with it and
  would otherwise disable every trigger on the schema with no error.

- **Trigger scripts can now reach documents and folders, not just records.** The `vectros` host object
  gains two namespaces alongside `vectros.records.*`:
  `vectros.documents.create/get/update/delete/query/lookup` and
  `vectros.folders.create/get/update/delete/query` (folders have no `lookup` — there is no
  `/v1/folders/lookup` endpoint to mirror). Each verb is the in-process equivalent of the same
  `/v1/documents` or `/v1/folders` call, running through the identical scope, placement and validation
  path, so a script can do exactly what a scoped credential holding the same grant could do over HTTP
  — and nothing more. `update` is a partial (JSON Merge Patch) update on both, matching
  `records.update`. A trigger's `manifest` can now name these verbs (`documents.get`,
  `folders.create`, …); an entry naming a verb that does not exist — including `folders.lookup` — is
  rejected with a `400` listing the recognized set. Presigned-URL routes
  (`POST /v1/documents/upload`, `GET /v1/documents/{id}/download`) are deliberately **not** exposed to
  scripts: they hand back a credential that outlives the execution, which is a different capability
  from calling the API in-process. Purely additive — an existing trigger, script and manifest behave
  exactly as before.

- **A per-tenant ceiling on concurrent script executions.** At most **10** run concurrently per
  tenant — and trigger firings and `POST /v1/scripts/execute` draw from **separate pools of 10**, so
  a burst of synchronous calls cannot starve your triggers, or the other way round. A firing refused
  at the ceiling is recorded as the retryable category `TENANT_CONCURRENCY_LIMIT` and redelivered
  rather than dropped, and is neither charged nor metered; a synchronous call refused there fails the
  request. This is a fixed platform limit in this release, not a per-plan or per-request setting.

- **New `GET /v1/trigger-failures` endpoint** — find automation that has stopped running. Returns a
  page of trigger executions that failed: what went wrong (`category`, a closed set server-side but
  typed as a plain string in the SDKs, so match on the value and treat an unrecognised one as
  unknown rather than assuming your enum is exhaustive — among them `SCRIPT_ERROR`, `TIMEOUT`,
  `AUTHORIZATION_DENIED`, `MANIFEST_VIOLATION`, `CONCURRENT_MODIFICATION`, `RESOURCE_LIMIT_EXCEEDED`,
  `WRITE_BUFFER_CAP_EXCEEDED`, `RATE_LIMITED`, `CREDIT_LIMIT_EXCEEDED`, `TENANT_CONCURRENCY_LIMIT`
  and `INTERNAL_ERROR`), whether the platform will
  retry it, how many attempts it has made, and which of your rules, schemas and records were involved.
  Filter by `ruleId`, `category`, `retryable`, and a `from`/`to` time window; paginates like every
  other list endpoint. Requires the existing `triggers:r` scope — no new scope to grant. Until now a
  failing trigger left no partner-visible trace at all.

  **A record appears once per firing, not once per attempt.** If the platform retries a retryable
  failure, the same record's `attempts` count rises rather than a second record appearing — and **if a
  retry later succeeds, the record is removed**. So this endpoint tells you what is broken *now*; it
  is not an append-only history, and you should not build a permanent audit on it. Records also expire
  30 days after the firing first failed.

  **A refusal your script does not `catch` is categorised as that refusal**, not as an internal
  error: a `vectros.*` call your credential or manifest does not allow is recorded as
  `AUTHORIZATION_DENIED` or `MANIFEST_VIOLATION` naming the refused operation, and any other `4xx` a
  `vectros.*` call returns (a not-found, a validation failure, a version conflict) as `SCRIPT_ERROR`
  carrying that message — the same categories you get if the script catches the error and throws its
  own, and all of them bill execution time like any other script failure. `INTERNAL_ERROR` is reserved
  for a genuine platform fault: unbilled, and not retried as a script error.

  `detail` is safe to surface to your own users: it carries only your own content (a script's own
  thrown message) or public API vocabulary (verb names, scope dimensions, record ids), never platform
  internals. For `INTERNAL_ERROR` it is absent and a `correlationId` is returned instead — quote that
  to support. A `CONCURRENT_MODIFICATION` **names the specific records, documents and folders**
  another writer changed (by id, with no type word — an id is globally unique), so you know which rows
  to re-read; it deliberately does not return their current version numbers, because re-applying your
  change on top of a returned version overwrites the concurrent writer instead of reconciling with
  them. Re-read, re-apply, retry.

- **New `trigger.failed` webhook event** — subscribe a webhook to it to be told when a trigger
  execution fails, instead of polling the endpoint above. `data` carries the failure's own fields —
  the same ones a `GET /v1/trigger-failures` record carries, except its `createdAt`/`updatedAt`
  timestamps; the envelope's own `created` is the delivery's.

  **It fires once per problem, when the platform gives up** — immediately for a failure that cannot be
  retried, and only on the final attempt for one that can. A transient failure that succeeds on retry
  sends no webhook at all.

  **If you alert on this event, deduplicate on `data.id`**, which is stable for a given firing. Do
  **not** deduplicate on the envelope's own `id`: that is the delivery's id, minted fresh per
  delivery, so one firing fanning out to two subscribed webhooks produces two of them. In rare recovery cases we may re-send an event for a firing you were already told about, or
  recover a firing after telling you it failed — in which case the matching `GET /v1/trigger-failures`
  record is removed and that id will no longer resolve. Treat the event as "this failed" rather than
  as a durable handle. (The `GET` endpoint still shows the in-progress failure meanwhile, so you can
  see a retry in flight if you look; the webhook deliberately stays quiet until the outcome is
  settled.)

- **`POST /v1/records/batch` is now implemented** (closing a contract previously reserved as an HTTP
  501) — writes multiple records in one call. Each item in `items` has the same shape as a single
  `POST /v1/records` body and goes through the same schema validation, `externalId` idempotency,
  unique-field enforcement, and `records:c:<type>` scope check, applied **per item** against that
  item's own record type. `atomicity` selects how the batch commits: `best_effort` (the default, up to
  50 items) writes each item independently, so some can succeed while others fail; `all_or_nothing`
  (up to 50 items) commits every item in one transaction, and if any item fails nothing is written at
  all — reported with an `error.code` of `batch_not_committed` (a different item failed),
  `batch_refused` (the batch is too large to commit atomically; the practical maximum is below the
  item limit) or `batch_conflict` (a concurrent writer). The response is HTTP 200 whenever the batch
  was processed — including when every item failed —
  so always inspect the per-item `results` rather than the status code, matching each result to the
  item you sent via its `index`. `?upsert=true` and `?allowClear=true` are honored per item, exactly
  as on a single create.

  **In an `all_or_nothing` batch, an item may depend on a row written earlier in the same batch** — a
  child record can carry a `reference` to a parent created by an earlier item, and the batch commits.
  See the read-your-own-writes entry under *Changed* for the full rule, which applies identically to a
  script execution.

- **`BatchWriteResult.status` carries six values** — `created`, `updated`, `conflict`, `invalid`,
  `forbidden` and `not_committed` — and `succeeded` + `failed` account for every item you submitted.
  `forbidden` means your credential lacks the scope or ownership that item required, so the fix is to
  your credential rather than to the item; `not_committed` means the item itself was fine but an
  `all_or_nothing` batch was aborted by a different item, so nothing was written and resubmitting with
  that item fixed will write this one unchanged.

- **Issuer registrations (`POST /v1/auth/issuers`, `PUT /v1/auth/issuers/{issuerId}`) accept a new optional `capturedClaims`
  field** — a list of additional OIDC claim names (beyond `emailClaim`, which keeps its own dedicated
  field) to capture from that issuer's tokens on every successful token exchange, stored as your
  tenant's golden identity-provider-asserted copy for the signed-in user. Not a fixed set: name
  whatever claims your identity provider actually asserts (standard claims like `name` or
  `phone_number`, or your provider's own custom claims). Each claim is read from the verified token
  first, falling back to the registration's `userinfoUri` (if configured) only for names still missing
  after that. Purely additive — omit entirely to capture nothing beyond email (unchanged default
  behavior for every existing registration).

- **App contexts (`POST`/`PUT /v1/app-contexts`) accept a new optional `identityProjectionClaims`
  field** — declares which of your tenant's captured identity-provider claim names (see
  `capturedClaims` above) get projected, read-only, onto access profiles in this context. Filled in
  once per profile, the first time a sign-in for that principal can supply a value — usually at
  profile-creation, but for an invited member not until they actually accept and sign in for the first
  time. Once filled, a profile's projection does not update again even if this declaration or the
  underlying identity data changes later. Requires a root API key or your platform provisioning
  credential; an ordinary `app-contexts:u`-scoped token cannot set it. Projected values surface as a
  new read-only `identityProjection` object on `AccessProfileResponse`
  (`GET`/`POST`/`PUT` on `/v1/app-contexts/{contextId}/profiles/*`) — absent when your context
  declares no projection, when none of the declared names have a captured value for that principal
  yet, or before that principal's first successful sign-in. Platform-write-only: it cannot be set or
  changed via the profile's own `POST`/`PUT` body.

- **Role/AccessProfile scope clauses accept a new optional `assignable_roles` field** — a
  designated-roleId allow-list restricting WHICH named roles a clause may compose into a delegated
  AccessProfile (`roleIds` composition), independent of how much data the clause's own `data_scope`
  reaches. Absent/null means no roleId restriction (default-open), matching `data_scope`'s existing
  default-open-for-reads posture — every existing clause keeps behaving exactly as it does today; a
  tenant opts into the restriction by adding this field to a clause that grants `profiles:c`-shaped
  authority. Capped at 20 entries; purely additive — omit entirely for unchanged
  behavior. **Adoption note:** "unchanged behavior" holds only for non-adopters — once you add
  `assignable_roles` to a clause, that clause can only compose the roles the list NAMES — so plan a
  rollout that names every roleId the restricted clause still needs BEFORE adding the field, not
  after.

  One further condition, and it is the one that catches a common shape: a composed role that itself
  grants role-composing authority (`profiles`, `users`, `keys` or `triggers` with `c`, `u` or `d`, or a
  wildcard `*` — `users:c` is "can invite team members", so this is not an exotic case) must ALSO carry an
  `assignable_roles` no broader than yours. Without that, composing such a role would hand the
  delegate unrestricted composing power one hop later, which is the escalation the field exists to
  close. So those roles need updating before you adopt; an ordinary role that grants no composing
  authority of its own does not, and composing one keeps working exactly as it does today.

- **`POST /v1/auth/token`, `POST /v1/auth/token/exchange`, and `POST /v1/auth/token/assume` now return
  a new `resolvedScope` object** alongside the minted/exchanged/re-minted token —
  `{allowedActions: string[], identity: Record<string, string>}`, the same plaintext data baked into
  the token's own (compressed) `scope` claim, resolved server-side so you no longer need to decode the
  token to read it. `allowedActions` is the union of `allowed_actions` across every clause the token
  carries (`["*"]` for a wildcard-scoped credential); `identity` is the token's own `identity` claim,
  keyed by the same public dimension names (`userId`, `scope:<namespace>`) you send on mint. Purely
  additive — every existing response field is unchanged.

- **`POST /v1/search` and `POST /v1/rag` accept a new optional `scopeFilters` array** (on `/v1/rag`
  it sits inside `search`) — narrow a search or RAG retrieval by more than one ownership dimension in
  a single request, for example
  `["org:<id>", "client:<id>"]` to narrow to one specific client within one specific org. Mutually
  exclusive with the existing `scope` field: use `scope` for a single dimension, `scopeFilters` when
  you need more than one. Purely additive — omit entirely for unchanged behavior.

### Security

- **`POST /v1/admin/keys/scoped` no longer mints a key against a `suspended` access profile.** It
  returned `201` and handed back a working `ssk_*` bound to a profile that had already been suspended,
  so suspending a profile did not stop new credentials being issued against it. It now returns `409`
  naming the profile, before anything is written. **This changes an outcome you may be relying on:** a
  mint that previously succeeded against a suspended profile now fails, for every credential including
  a root `sk_*`, and a repeat `POST` of a tuple whose key already exists is refused too rather than
  returning its metadata with `200`. Reactivate the profile
  (`PUT /v1/app-contexts/{contextId}/profiles/{principalId}` with `status: active`) and retry.

  The status is `409`, not `403`, on purpose: every `403` this endpoint returns is about your
  credential being insufficient, while this one is about the referenced profile's state — if you
  handle `403` by re-issuing a broader credential, that is the wrong remedy here.

  **The token exchange is fixed in the same release, so issuance is now immediate on both paths.**
  `POST /v1/auth/token/exchange` could also mint a brand-new `st_*` against a suspended profile for up
  to five minutes, because the resolved-scope cache served a memoized scope without re-reading the
  profile's status — and since an `st_*` carries its own one-hour lifetime, that produced credentials
  valid roughly 65 minutes past the suspension. The exchange now reads the profile's status on every
  request and returns its usual uniform `403 invalid_grant`. `AccessProfileRequest`'s `status`
  description previously described both paths as returning "a uniform 403"; they are now described
  separately, because they answer differently.

  **What is NOT changed: credentials already issued.** An `ssk_*` or `st_*` handed out before you
  suspended may keep working for up to five minutes while the access-profile cache expires, and an
  `st_*` keeps its own one-hour lifetime regardless. Suspension is immediate containment against new
  credentials and eventually-consistent against existing ones; to stop a specific credential now,
  revoke that credential.

- **`POST /v1/admin/keys/scoped` no longer mints a key for a `SUSPENDED` user.** Suspending a user via
  `PUT /v1/users/{id}` does not suspend their access profiles, and the mint did not check the user's
  own status — so a suspended user could still have new keys minted for them, though `status`'s own
  documentation says `SUSPENDED` users are blocked from new operations. It now returns `409` naming
  the user. `PENDING` users are deliberately unaffected: a pending user is an outstanding invitation,
  and minting against one is a supported bootstrap step. Note this prevents ISSUANCE only — a key
  minted before the user was suspended is unaffected, since user status is not consulted when a
  credential authenticates.

  Two details worth knowing if you automate around this. The check is **case-insensitive and
  allow-listed**: `status` on a user is `ACTIVE`/`SUSPENDED`/`PENDING` in upper case, while `status`
  on an access profile is `active`/`suspended` in lower case, and any value that is not recognisably
  `ACTIVE` or `PENDING` is treated as not mintable. And the developer-portal token route
  (`GET /developer/scoped-token`) got the same rule in this release — a suspended member is refused
  there too, with that route's usual uniform `404`, since it does not distinguish refusal causes.

### Changed

- **A record or document write is refused (`400`) when the fields its schema keeps `inline` total more
  than 224 KB on that item** — the same limit as a trigger's projected input, which is what `inline`
  exists to feed. Without it the identical write reached the storage row's 400 KB ceiling as a `500`. Only
  `inline: true` fields can reach this; `filterable` fields and lookup fields keep their existing,
  smaller budgets.

- **A root API key can no longer file a document, record or folder into an AppContext other than
  `default`.** `POST`/`PUT /v1/documents`, `POST /v1/documents/upload`, `POST`/`PUT
  /v1/records` and `POST /v1/folders` previously accepted a `folderId`/`parentFolderId` naming a
  folder in any of the tenant's contexts when called with an unscoped root key; they now return the
  same uniform `400 "Folder not found"` that every other credential already received.

  **This never did what it appeared to do.** A root key's writes are always stamped with the
  `default` context, so the child landed in `default` while its folder lived elsewhere — the row's
  containment and its context partition disagreed permanently. Such a row is listed by
  `GET /v1/documents?folderId=` only for callers in `default`, and is invisible to the context that
  owns the folder. No coherent placement is lost: the accepted shape was the incoherent one.

  **The same rule now applies to the SCHEMA a row is bound to**, for the same reason and on the same
  credential. `POST`/`PUT`/`PATCH /v1/documents`, `POST /v1/documents/upload`, and the `schemaId` of a
  trigger rule's `firingSource` previously accepted a schema belonging to another AppContext when
  called with an unscoped root key; they now return `400 "Schema not found"`. A root-written row is
  stamped `default`, so binding it to another context's schema left the row pointing at a definition
  no caller confined to the row's own context could resolve. Records are unaffected on update — a
  record's `schemaId` is immutable once created — and unchanged for every scoped credential, which
  could always bind only its own context's schemas.

  **If you were relying on either**, the supported route is a scoped key or token bound to the target
  context (`POST /v1/admin/keys/scoped` with that `contextId`), which could always file into and bind
  within its own context and still can. Rows written in the old shape are unchanged by this release
  and are still readable, updatable and deletable: an update that omits `folderId` preserves the
  existing placement, one that carries the existing `schemaId` forward keeps working, and supplying a
  `default`-context folder or schema re-files the row into a coherent shape.

- **Inside one script execution or one `all_or_nothing` batch, reads and guards see that operation's
  own uncommitted writes.** Each read and each guard was previously answered from the state that
  existed before the operation started, so a script or a batch could contradict itself. Now:

  - `vectros.records.query(...)`/`lookup(...)`, `vectros.documents.query(...)`/`lookup(...)` and
    `vectros.folders.query(...)` subtract what the same execution has deleted, and show a row the same
    execution re-saved with its updated content — so a script that removes rows and then returns "what
    remains" hands back a list consistent with the commit it reports. Previously `get(id)` on such a
    row already returned 404 while a list still returned it. This is a property of every paginated
    read the execution makes, not of the three `query` functions by name.
  - Uniqueness and existence guards see rows staged earlier in the same operation. A second write of
    the same unique field value in one operation is refused rather than both writes being admitted to
    collide at commit; and a row that references or requires another row staged earlier in the same
    operation resolves against it instead of failing as missing. This is what lets an
    `all_or_nothing` batch file a child under a parent it creates in the same call.
  - A second write to the *same* row within one operation builds on the first, not on the state before
    the operation began. Two partial updates of one record in one execution previously each merged
    onto the pre-operation baseline, so the second silently discarded the first's fields.
  - An idempotent create still finds a row this operation has written to. Re-sending a create for an
    `externalId` a row already held — or a folder slug — returns that row, carrying this operation's
    own updated content, rather than colliding with the operation's own staged write. Claiming an
    identifier that only a SIBLING of this operation staged stays refused, on records, documents and
    folders alike: creating one identifier twice in a single operation is a mistake, not an
    idempotent repeat, and the two cases are deliberately answered differently.

  Two limits are deliberate and unchanged. A list does not show a row the same operation *created* —
  you hold its id from `create()`. And what your credential is *permitted* to do is always decided
  from committed state, so a script cannot widen (or narrow) its own permissions mid-execution by
  editing the records that grant them. Nothing changes for reads made outside an execution or batch.

- **A `filterable: true` field may no longer be declared with a field id the platform owns in the
  search index.** `POST`/`PUT /v1/schemas` now rejects, with a `400`, a filterable field whose
  `fieldId` collides with a platform-written search-index metadata key for a surface the schema binds
  to: `tenantId`, `owner_id`, `folderId`, `rootFolderId` and `recordType` for a schema allowing the
  `record` surface, and those plus `model_type` and `title` for one allowing `document`. Such a field
  shadowed the platform's own value in the index, silently costing recall and precision on
  type-scoped searches. **This changes an outcome you may be relying on:** an existing schema
  declaring such a field is rejected the next time you `PUT` it, and a blueprint that declares one
  fails to apply. Rename the field, or leave it non-filterable — a non-filterable field of any name is
  unaffected, as is a schema that binds only to `user`/`entity` surfaces.

- **Records no longer publish their lifecycle `status` into search-index metadata.** The key was
  information-free — an archived record is removed from the index entirely — and nothing read it, but
  it meant a record schema could not safely use `status` as a filterable field of its own. It now can:
  `status` is reserved on neither surface. **This changes an outcome you may be relying on:** a
  `POST /v1/search` `filters` clause on `status` no longer matches the platform's lifecycle value —
  for a schema that declares its own filterable `status` field it now matches that field, and for one
  that does not it matches nothing. **`POST /v1/search`'s own published `filters` example used to be
  `status`, and is now the neutral, non-colliding `category`** — if you started from that example,
  yours is the clause this changes. Documents are unaffected: they
  have always kept lifecycle off the index, on the dedicated `lifecycleStatus` field.

- **Webhook delivery history is now retained for 30 days.** A successfully delivered webhook left a
  permanent record carrying the full event payload, with nothing to reclaim it. A delivered record
  now expires **30 days after the delivery record was created** (not 30 days after it succeeded) —
  long enough to review recent deliveries in the developer portal, and a bound on how long the
  platform retains your event payloads. Undelivered and failed records keep their existing 7-day
  window, measured the same way.

- **`status` descriptions on `UserRequest` and `EntityRequest` corrected.** Both said `SUSPENDED`
  records "are retained but blocked from new operations", which promised enforcement the platform does
  not perform. Suspending a **user** stops new credentials being issued for them and does **not**
  revoke credentials they already hold — those keep working until they expire or are revoked.
  Suspending an **entity** does nothing at
  all: the field is a label you set and read back, and a suspended entity is still readable, updatable
  and referenceable. Enforce entity status in your own application if you need it to have an effect.
  No behaviour changed here — the documentation did.

### Removed

- **`PENDING` is no longer an accepted value of the `status` request field on `POST`/`PUT /v1/users`.**
  It is a server-managed state and the field's own description already said you could not set it
  directly, but it was listed among the accepted values, so the OpenAPI spec and all three SDKs
  published it as settable. Sending it now returns `400` (see *Fixed* below). **Nothing about reading
  changes:** a user is still returned with `status: "PENDING"` while an invitation is outstanding, and
  the response field still carries all three values. An invited user is still activated exactly as
  before — `status: "ACTIVE"` together with `inviteToken`, `externalSubject` and
  `emailVerifiedAttestation: true`.

  In a typed SDK this narrows a generated enum, so code that names the `PENDING` member of the
  *request* type will no longer compile; switch to the response type's enum, or to the string literal.

### Fixed

- **`status: "ARCHIVED"` now reliably keeps a DOCUMENT out of search.** Archiving is documented to
  retract an item from search and recall while keeping it stored, and it did — but a later write to a
  document could silently put it back. Writing new content to an already-archived document re-created
  its search-index entry, leaving the document reporting `ARCHIVED` while still being returned by
  `POST /v1/search` and RAG, with no error on either side. Creating a document directly with
  `status: "ARCHIVED"` indexed it for the same reason. **Records were not affected by either of
  those** — they have refused to index an archived record since 0.35. Both document paths are now
  fixed, and writing to an archived document no longer moves its `indexStatus` to `PENDING_INDEX`:
  nothing is queued for an archived document, so the field keeps the value it already had rather than
  reporting work that will never happen.

  **For documents and records alike:** re-sending the archive now re-asserts the retraction instead of
  doing nothing, so an item found archived-but-still-searchable can be repaired without a hard delete;
  and background re-index passes drop an archived item's index entry rather than refreshing it.

  **If you have an item that is already archived-but-still-searchable, it stays that way until it is
  written to.** Nothing sweeps for the existing ones — the periodic reconcile pass only revisits items
  whose indexing did not complete, and a stranded item's index entry looks perfectly healthy to it.
  Re-sending `status: "ARCHIVED"` on the item is the fix, and now works.

- **`createdAt` on a search hit is documented accurately.** The field was described as when the source
  item was created. It is when the item was added to the *search index*, which is the same moment in
  the common case but is later for anything that was re-indexed onto a new entry. The description now
  says so and points at `documents.get` / `records.get` for the source creation time. No behaviour
  changed — the value was always the index time.

- **The update paths now validate `status` the way the create paths always did.** Three endpoints
  stored whatever `status` string you sent:

  - `PUT /v1/users/{id}`
  - `PUT /v1/entities/{namespace}/{id}`
  - `POST /v1/entities/{namespace}?upsert=true`, when it matches an existing entity

  On users, `POST /v1/users` and `POST /v1/users?upsert=true` both already normalised and rejected, so
  the same request was accepted or refused depending only on which verb you used. On entities, only
  the create branch did.

  **This changes an outcome you may be relying on.** On all three endpoints:

  - a lowercase or mixed-case `status` is now normalised — send `"suspended"`, read back `"SUSPENDED"`
    (previously it was stored verbatim);
  - a value outside `ACTIVE`/`SUSPENDED` — including the empty string — now returns `400` instead of
    being stored;
  - `status: "PENDING"` on `PUT /v1/users/{id}` now returns `400`. This includes echoing a pending
    user's own status back in a read-modify-write, which is the one case where a request that used to
    succeed now fails. Omit `status` from the body to update a pending user's other fields.
    `POST /v1/users?upsert=true` already refused `PENDING`, so the two write paths now agree.

  An explicit `"status": null` still means "leave it unchanged", exactly as omitting the field does.

  **One consequence specific to entity upsert.** A re-applied upsert whose content matches the stored
  entity is a documented no-op — no version bump, no audit row, no write fee. Because the incoming
  `status` is now normalised before that comparison, an upsert that re-sends `"suspended"` against an
  entity stored as `"suspended"` no longer matches and is written once, canonicalising the row. From
  then on it matches and is a no-op again. Only entities holding a non-canonical status are affected,
  and each is affected once.

  **Activating a pending user now requires the invite token however their status is spelled.** A user
  whose stored status was a non-canonical spelling of `pending` was not recognised as pending, so
  sending `status: "ACTIVE"` for them set them active **without an invite token**, on
  `PUT /v1/users/{id}` and on `POST /v1/users?upsert=true` alike. Both now compare the stored value
  case-insensitively. If you have such a user and no longer hold their invitation, re-invite them.

  Sending a non-canonical `status` to `PUT /v1/users/{id}` had real consequences. A user stored as
  `"active"` rather than `"ACTIVE"` was refused at `POST /v1/auth/token/exchange` with a uniform `403`
  — the sign-in path compares the value exactly. Repair such a row by sending `status: "ACTIVE"`; the
  update now rewrites it to the canonical value. Sending `status: "PENDING"` was worse: it demoted a
  live user into the invitation state, with no way back through the API, because the pending-to-active
  transition requires the `inviteToken` from an invitation that a demoted user never had. That door is
  now closed at the entrance.

- **A browser SDK caller now sees the API's shaped error instead of a CORS failure.** Preflight for a
  request that never reaches the API's own handlers — an unmatched route, an expired or rejected
  token, a throttled or firewall-blocked request — was answered with an allow-list that omitted
  headers every generated SDK sends on every request, so the browser refused to send the real request
  and the developer saw a bare CORS error with no status. All three allow-lists now carry the same
  full set, so those responses arrive as the `404`, `401` or `403` they were shaped to be. Affects
  browser-hosted integrations only; server-side callers were never subject to preflight.

- **Webhook deliveries are no longer silently stranded or dropped.** Two paths lost a delivery with no
  retry, no failure record, and nothing to see: an attempt killed part-way through never incremented
  its attempt count or scheduled a retry, and a failure to enqueue the attempt at all left the
  delivery permanently pending. Both now record the failure and schedule the retry the delivery policy
  calls for. No partner-visible field or payload changed — deliveries that would previously have
  vanished now arrive, or surface as failures.

- **A refused document update no longer leaves the new text already written over the old.**
  `PUT /v1/documents/{id}` wrote the supplied `text` to storage before the checks that can reject the
  request, and reused the document's own object key, so a rejected update replaced the live body and
  then returned `400` — while the document's metadata and search index still described the previous
  text. The write now happens after every such check. A valid update behaves exactly as before.

- **Moving an `externalId` onto one another resource already holds is now rejected** — on documents
  via a re-type, and on identity entities directly. An `externalId` is unique per type for a document
  (`(tenant, context, type)`) and, for an entity, per namespace **within its placement** — a namespace
  registered to one app context is a separate space from a tenant-wide one of the same name, so the
  same `externalId` may legitimately exist in both. Nothing on either update path re-checked that
  uniqueness, so the identifier could be moved onto an occupied slot and two resources would end up
  sharing one. After that, every lookup keyed on that `externalId` resolved to an arbitrary one of the
  two: the idempotent-create echo, `GET /v1/entities/{namespace}?externalId=`, and — the sharp end —
  `POST /v1/documents?upsert=true`, which could overwrite the wrong document with no error anywhere.

  **What this is, precisely:** a check performed against the current state when your request is
  processed — not a reservation. Two requests moving onto the *same free* identifier at the same
  instant can still both succeed, exactly as two simultaneous creates of the same `externalId` always
  could. If you rely on an `externalId` being held by exactly one resource, treat this as the safety
  net it is and keep your own writes serialised.

  Two ways to reach it, both now refused with `400`:

  - **Documents.** `PATCH`/`PUT /v1/documents/{id}` changing `schemaId` to a type on which the
    document's `externalId` is already taken. (The `externalId` *value* was already immutable on
    update; its uniqueness *scope* was not, because the scope is the bound schema's type.)
  - **Identity entities.** `PUT /v1/entities/{namespace}/{id}` changing `externalId` to one another
    entity in that namespace already holds.

  **This changes an outcome you may be relying on**, but only in the colliding case. Re-typing a
  document onto a type where its `externalId` is free still works, as does binding a schema to a
  previously untyped document, re-typing a document that has no `externalId` at all, and moving an
  entity onto an unused `externalId`. Re-sending a resource's current `schemaId` or `externalId` is
  unaffected. If you hit the refusal, the identifier is genuinely in use — pick a different one, or
  delete the resource holding it first. The error names the conflict but never identifies the other
  resource.

- **`DELETE /v1/folders/{id}` no longer deletes a folder that still holds documents or records.** The
  emptiness guard saw sub-folders and file-backed documents but was blind to text-ingested documents
  and to records, so deleting such a folder returned `204` and left its documents and records readable
  and listable behind a `folderId` that no longer resolves. The endpoint now rejects with `400` unless
  the folder is empty across all three populations. **This changes an outcome you may be relying on:**
  a `DELETE` that previously succeeded on a folder holding text documents or records now fails. Empty
  the folder first — `GET /v1/documents?folderId=`, `GET /v1/records?folderId=` and
  `GET /v1/folders?parentFolderId=` enumerate what is in it.

  Two consequences worth knowing before you hit them:

  - **The guard counts everything in the folder, including items your credential cannot read.** If
    your credential is scoped to a subset of a shared tenant and someone else files a document or
    record into a folder you own, that folder now refuses to delete for you, and your own
    `GET /v1/documents?folderId=` will not show you why. This is deliberate — the alternative is
    deleting the container out from under data you were not allowed to see — but it means such a
    folder needs a credential that can reach the whole folder to empty it. The refusal discloses only
    that *something* is filed there: never what, whose, or how many.
  - **Folders already orphaned by the old behaviour are not repaired by this change**, and there is no
    endpoint that enumerates them: `GET /v1/documents?folderId=` needs the folder id, which is exactly
    what is gone. To clean them up, page `GET /v1/documents` and `GET /v1/records` and re-file
    (`PATCH` the `folderId`) any row whose `folderId` no longer resolves via `GET /v1/folders/{id}`.

- **Two schemas can no longer be created with the same `recordType`.** Two concurrent
  `POST /v1/schemas` calls naming one `recordType` could both succeed, and the duplicate then broke
  subsequent record writes against that type — for every caller, not just the two racing creates. The
  type name is now claimed atomically, so one of the two creates wins and the other is refused. A
  sequential create of a duplicate `recordType` was, and remains, refused.

## 0.42.0 — 2026-08-30

### Added

- **`GET`/`POST /v1/documents/lookup` now accept `sortFrom`/`sortTo`**, narrowing an exact-value
  document lookup by the lookup field's declared `sortBy`, on either index tier — the document
  surface's equivalent of the existing `sortFrom`/`sortTo` on `/v1/records/lookup`. Purely
  additive: both fields are optional and every existing request is unaffected. Composite
  (multi-field) lookups remain records-only; documents keep single-field lookups.
- **App contexts (`POST`/`PUT /v1/app-contexts`) accept a new optional `companyName` field**,
  distinct from the existing `name` field. `name` is your app's own identity; `companyName` is
  your own organization's display name, used to personalize platform-sent correspondence (e.g.
  sub-user invitation emails) with your own branding instead of a generic app name. Purely
  additive — optional on every request, absent on every context that predates this release.

- **New `delegate-principal-stamp` capability**, grantable in `granted_capabilities`. Without it, a
  record's `userId` on create must match the credential's own identity. With it, a `data_scope`
  clause that already authorizes the write may also explicitly name a different `userId` in your
  own tenant, so an admin role can create a membership-shaped record on behalf of a known user
  instead of only itself. Grants nothing by itself — the clause authorizing the write must still name
  `userId` (the capability itself may be granted on a different clause of the same role) — and does
  not extend to updates, which continue to reject any principal reassignment regardless of this
  capability.

- **`POST /v1/rag`'s `truncation_warning` event now reports two independent drop reasons
  separately.** It previously fired only when results were dropped for exceeding the model's
  context window; it now also fires when a result had no groundable text to include at all,
  regardless of budget. The event carries two new fields, `truncatedCount` and `noContentCount`,
  so you can tell the two apart instead of inferring the cause from `resultsUsed` alone — the two
  call for different responses (raise `maxTokens` / narrow your query vs. nothing actionable on
  your end). `reason` gains two new values, `no_groundable_content` and
  `context_window_budget_and_no_content`, alongside the existing `context_window_budget`. Purely
  additive; the event's existing fields and firing name are unchanged.

### Security

- **Registering a trusted issuer (`POST /v1/auth/issuers`) now closes a race on the
  `(issuer, audience)` uniqueness check.** Two concurrent registrations for the same pair under
  different `issuerId`s could previously both succeed, which `POST /v1/auth/token/exchange` would
  then need to arbitrate between arbitrarily. Registration now atomically claims the pair before
  writing, and token exchange refuses (rather than picks) if it ever finds more than one active
  registration sharing a pair.
- **Token exchange no longer trusts an unverified external-identity binding.** `PUT /v1/users/{id}`
  lets you record a user's `externalSubject` yourself, but — as its operation description has
  always stated — that binding is informational only and was never meant to enable sign-in;
  `POST /v1/auth/token/exchange` is supposed to compute and trust only the value it independently
  verifies from a real credential. Previously the two kinds of binding weren't actually
  distinguished internally, so a self-reported binding could, in practice, still be matched at
  exchange time. Exchange now requires the stronger, independently-verified provenance before
  honoring a match; a self-reported binding remains exactly as useful as documented — a record of
  which of your own users an account corresponds to — and can never itself grant a session. No
  action needed: every binding that predates this release already had the verified provenance.

### Changed

- **The `member-lifecycle` capability now also covers resending an invitation and attaching an
  existing member to an additional app context**, matching its existing reach over creating and
  removing one. A credential scoped to a single app context, holding `member-lifecycle` plus the
  matching unqualified `profiles:*` grant(s), can now do everything a tenant-wide
  `users:c`/`users:r`/`users:u` credential could already do on `POST /v1/users/invite` and
  `POST /v1/users/invite/resend` — but the grant needed is not the same three letters in every
  case, so grant only what the specific operation requires:
  - `profiles:c` is the pre-existing baseline for both endpoints — unchanged by this release, but
    still required: it's what gates entry to `POST /v1/users/invite` at all (including every case
    below), and `POST /v1/users/invite/resend` requires it explicitly alongside `profiles:r`/
    `profiles:u`. Omitting it is not an option for either endpoint.
  - `POST /v1/users/invite/resend`, and `POST /v1/users/invite` when the invited email already
    has a PENDING invitation (in the SAME context, or elsewhere in your tenant), all rotate a live
    credential and therefore need `profiles:r` **and** `profiles:u` together (disclosure and
    mutation, correlated) — on top of the `profiles:c` baseline above.
  - `POST /v1/users/invite` attaching an **already-ACTIVE** member to a new context mints no
    token — nothing is mutated — so it needs only `profiles:r` on top of the baseline; granting
    `profiles:u` too is unnecessary for this case specifically.
  See the operation descriptions on `POST /v1/users/invite` and `/invite/resend` for the exact
  per-branch requirement.

### Fixed

- **Listing records/documents/folders/entities by `scope`/`userId` filters no longer requires
  restating every ownership dimension your role holds.** A role authorized over more than one
  ownership dimension at once (e.g. both `scope:org` and `scope:client`) previously couldn't
  successfully list anything: the list endpoints rejected any `?scope=`/`?userId=` combination
  that didn't name every dimension a clause carried, but a single call only accepts one
  `namespace:value` pair. Listing now succeeds once your filter is backed by at least one clause
  dimension; every returned row is still filtered against your full data scope exactly as before,
  so nothing you couldn't already read is now visible.
- **Sub-user invitation emails now carry the app context's own branding, not your account's
  internal name.** The email previously named your own vendor/account organization name and
  unconditionally signed off "on Vectros," regardless of whether the app context inviting the
  recipient is white-labeled. It now uses the app context's `name` (and `companyName`, when set)
  and drops the hardcoded Vectros branding, so an invitee sees the product they're actually
  joining rather than your platform vendor relationship.
- **A duplicate `externalId` on `POST /v1/users` under concurrent requests now returns the
  documented `400 already exists` instead of an unhandled `500`.** Two near-simultaneous creates
  for the same `externalId` could previously race past the initial duplicate check and have the
  loser fail with a generic server error; it now resolves to the same clean "already exists"
  response a non-racing duplicate request already got.
- **`POST /v1/erasure-requests` now validates `contextScope` up front.** Each entry must name an
  app context that actually exists for the caller's tenant; an unknown or mistyped context id now
  returns `400` immediately instead of being silently accepted. Previously such a request was
  accepted and, due to a separate erasure-engine bug now also fixed, still erased the subject's
  data in every *real* context named alongside the bad one — masking the typo. With that bug fixed,
  an unvalidated bad context would instead have let the request report `completed` having erased
  nothing at all for that context. If you scope erasure requests to specific contexts, double-check
  the context id spelling against `GET /v1/app-contexts`.
- **`score` on a search/RAG result is now documented accurately — no wire-shape change.**
  The field's description previously implied a single, roughly 0–1 "relevance confidence"
  in every mode; in `HYBRID` mode it is actually a Reciprocal Rank Fusion value — small and
  tightly clustered (a top single-leg hit scores ~0.016, a top dual-leg hit ~0.033) — on a
  genuinely different scale from `TEXT`- or `SEMANTIC`-only mode's own native score. The
  description and example on `GET /v1/search`'s `SearchResult.score` and `POST /v1/rag`'s
  `RagSearchResult.score` now explain the per-mode scale so a `HYBRID` score of `0.02`
  isn't mistaken for "2% relevant," and a similarity-style threshold isn't set against it
  expecting it to behave like a 0–1 confidence.

## 0.41.0 — 2026-08-27

### Added

- **`PUT /v1/auth/issuers/{issuerId}` — update a registered trusted issuer's safe fields.**
  Previously a registered issuer's `subClaim`/`emailClaim`/`status`/`selfSignupPolicies` could only
  be set once, at registration — getting one wrong (or needing to change a self-signup policy after
  initial setup) meant delete-and-re-register, which was itself refused once any real user had ever
  bound through the issuer, leaving no recovery path at all. The new endpoint updates just that
  "safe" field set (fields that only affect *future* first-logins, or whether the issuer's tokens
  are currently honored). `issuer`/`jwksUri`/`audience` (the cryptographic trust anchor) and
  `contextId` (the routing pin) stay immutable via this route — supplying a differing value is
  rejected with `400`, naming the field; echoing the current value back is a no-op. As part of this,
  `status: "suspended"` is now actually reachable: setting it rejects the issuer's tokens at
  exchange time identically to an unregistered issuer (the enforcement already existed; nothing
  could set the status before this).

- **A registered issuer can now resolve an invitee's email via the IdP's OIDC userinfo endpoint,
  when the presented token doesn't carry it directly.** `POST /v1/auth/token/exchange` presents your
  IdP's access token, and access tokens generally don't carry an `email` claim under OIDC unless your
  IdP was specifically configured to add one — previously, a first-login attempt against such a token
  failed with no way to recover except that per-deployment IdP-side workaround. Set the new
  `userinfoUri` field (`POST /v1/auth/issuers`, or `PUT /v1/auth/issuers/{issuerId}`) to your IdP's
  userinfo endpoint to enable a fallback: when the configured `emailClaim` is absent from the
  presented token, Vectros calls `userinfoUri` (with that same token as the bearer credential) and
  reads `emailClaim` from its response instead. The fallback is tried only on a miss, never
  unconditionally, and is entirely opt-in — omit `userinfoUri` to leave today's behavior unchanged.

- **An access profile can now reference SEVERAL roles.** `POST`/`PUT /v1/app-contexts/{id}/profiles`
  accepts `roleIds: ["case-handler", "hr-admin"]` in place of the single `roleId`. The effective grant
  is each named role's own clauses concatenated in the order you list them — roles compose additively
  and are never merged, so every clause keeps meaning exactly what its own author wrote. Every id must
  name a role in the same app context, and no id may repeat. `roleId` still works and is now
  deprecated: sending both is a `400`, and reads return `roleIds` always plus `roleId` only when
  exactly one role composes.

- **`POST /v1/auth/token/assume` accepts more than one namespace per call.** The body may now name
  several `scope:<namespace>` keys at once — provided a SINGLE one of your roles grants all of them
  together. The combination is never assembled across two roles, because no role author would have
  vouched for it.

### Changed

- **`POST /v1/auth/token/assume` checks your entitlement LIVE, against your roles as they are right
  now** — not against a copy captured when your token was minted. Three consequences worth planning
  for:
  - **A token produced by `/assume` can no longer assume again** (`403`). Every assume starts from the
    token you exchanged for, so the identity you end up with is always one a single role explicitly
    granted rather than a combination reached by chaining calls. Keep your original token if you need
    to switch more than once, or exchange for a new one.
  - **A new `409` response** means your credential's basis changed: the access profile or a role it
    was minted from has since been edited, suspended or deleted. Re-authenticate to get a current
    token, then retry the same request. Existing `400`/`401`/`403` cases are unchanged.
  - **What survives the re-mint is now stated per clause.** `/assume` previously promised "every other
    claim preserved verbatim". It now preserves every clause whose reach does not DEPEND on a namespace
    you are changing; clauses that do are kept only if they come from a role that authorized the new
    value. A clause depends on a namespace when it filters on it OR when one of its values resolves
    against your own value for it (`${{ self.scope.<ns> }}`, `${{ under.self.scope.<ns> }}`) — the
    latter can sit under a different key, so it is not always the key you would expect. A role that does not authorize it loses its clauses touching that namespace,
    including any scoped to the value you already held. Assume into a value one role grants and you
    keep that role's reach, not the reach of roles that never vouched for it.

- **An `assumable` grant may no longer use `${{ under.self.scope.<namespace> }}`** (`400` at authoring
  on `POST`/`PUT` of a role or profile). That form resolves against your own current value for a
  namespace `/assume` can itself change, so what it admitted would depend on what was last assumed.
  Use `${{ under.self.userId }}`, `${{ member.scope.<namespace>[:level] }}`, or a plain literal — all
  of which mean the same thing before and after an assume. The same matcher remains valid in
  `data_scope`, where it is re-derived per write.

- **A role or access profile's `scopes` list is now size-limited.** Authoring a `Role` or
  `AccessProfile` (`POST`/`PUT /v1/app-contexts/{id}/roles`, `.../profiles`) with more than 300
  clauses, or whose `scopes` **and `assumable` combined** serialize to more than 5.5 KiB once
  compressed, now returns a clear `400` at authoring time. Previously nothing bounded this, so an
  oversized role could silently save and then fail unpredictably at request time once its holder's
  token exceeded API Gateway's header budget. Existing scoped tokens (`st_*`) are unaffected in shape
  — this only bounds new/updated authoring.

### Fixed

- **`POST /v1/users/invite` no longer rejects inviting an email that already has an identity in
  your OTHER tenant (test vs. live).** Previously this returned `409` unconditionally — even for
  the common case of inviting yourself, or a teammate who has already used your live tenant, into a
  freshly-created test tenant. That email now gets a genuine second, independent membership in the
  tenant you're inviting into, exactly like a brand-new email would.

- **`POST /v1/users/invite` also grants access to an ADDITIONAL app context in the SAME tenant, for
  an email that already resolves to an existing member there** — including the tenant owner's own
  email, the account's founding identity every tenant has from creation. Previously this
  unconditionally `409`'d, exactly like the cross-tenant case above, and for the owner's own email it
  was unconditional and permanent: nothing about it could ever be worked around, since the owner's
  identity exists from the moment the tenant does. If the email resolves to an ACTIVE member with no
  existing access to the app context you're inviting into, that access is granted immediately (`201`,
  no email is sent — there is nothing to accept, `emailSent` is `false` and the token/link fields are
  absent) — this case additionally requires the `users:r` scope alongside `users:c`, since the
  response names the existing member's `userId`. If it resolves to a member whose ORIGINAL invitation
  is still pending, the new context's access is attached to that same outstanding invitation and its
  token is rotated — requiring `users:r`+`users:u`, same as an ordinary same-context resend. A
  collision within the SAME app context (an active/suspended member of that exact context, or another
  outstanding invitation for that email under that exact context) still returns `409` as before, and a
  SUSPENDED identity is never granted new-context access this way — reactivate it explicitly first.

- **The immediate-grant case above now checks that the existing member can actually sign in to the
  new context before granting it silently.** An active member's credential only works for the identity
  provider it was originally created through — granting them a context that uses a DIFFERENT provider
  (a different `POST /v1/auth/issuers` registration) left no way to ever authenticate into it, a silent
  dead end previously reachable by, for example, a tenant owner (Cognito-only) being granted a context
  federated through your own registered IdP. When the existing member's credential is compatible —
  the new context has no registered issuer of its own AND the member isn't already proven bound
  exclusively through a different, BYO IdP, or they're already bound through that exact issuer —
  behavior is unchanged from above. When it isn't, a normal, independent invitation is created instead
  — its own new `userId`, and a real token/accept link when `sendEmail` is `false` — exactly as if the
  email had no existing identity in the tenant at all.

- **`org` and `client` are no longer auto-provisioned at account creation.** Every namespace, `org`/
  `client` included, now requires the same explicit `POST /v1/namespaces` registration before use —
  matching what this reference doc already described (`docs/features/vectros/identity-access/
  reference.md`, on `main` since before this release) but the platform didn't yet do. For a **new**
  account: `GET /v1/namespaces` no longer lists `org`/`client` until you register them, and
  `POST /v1/entities/org` (or `client`) 400s with "not entity-backed" until you do. Existing accounts'
  already-provisioned `org`/`client` registrations are unaffected — this changes provisioning-time
  behavior only, not existing rows. As a side effect, a `?scope=org:...`/`?scope=client:...` list
  cursor issued before this release is invalidated on first use after deploy (`400`, fail-closed) —
  the same precedent as the prior `scopes2`→`scopes3` cursor-format change.

### Added

- **Entity responses now carry `contextId`.** `GET`/`POST`/`PUT /v1/entities/{namespace}/...` never
  surfaced which app context an entity belongs to — tenant-wide vs. a specific context — even though
  0.40.0's split-registry work made a namespace registration's placement visible in its own response.
  Every entity response now carries `contextId` (`null` for a tenant-wide entity), the same convention
  `GET /v1/namespaces` already uses. Additive; no existing field changes.

- **A blueprint's bootstrap credential can now register a tenant-wide namespace.** `POST
  /v1/namespaces` previously 403'd unconditionally whenever a bootstrap credential omitted
  `?contextId=` — a tenant-wide registration required a direct root API key. The bootstrap credential
  now carries a second, independent, owner-only capability that permits exactly that one case (a
  `null`-target registration visible to every app context); naming any other context still confines
  the credential to its own, exactly as before. **This is live today for any account OWNER**, not
  merely a platform-side capability awaiting a client: every bootstrap token minted via
  `GET /developer/cli-bootstrap-token` carries the new capability unconditionally, the same way it has
  always unconditionally carried the cross-context app-context-create capability — so a direct API
  caller (no CLI required) can register a tenant-wide namespace as soon as this ships. The
  CLI/blueprint-schema convenience surface — a `tenantWide` blueprint field
  (`@vectros-ai/blueprints` 0.14.0) and an `--allow-tenant-wide-namespaces` flag (`@vectros-ai/cli`
  0.17.0) that lets `vectros bootstrap` request this deliberately and refuse otherwise — is **already
  shipped**, not pending; it's a **client-side courtesy**, not the authorization boundary, since the
  OWNER check on the bootstrap mint is and remains the actual control.

- **New endpoint: `POST /v1/auth/token/assume`** (supersedes the never-released `/switch` design
  from this same still-open section — see below). Re-mints the presented `st_*` scoped token with
  exactly one `identity.<namespace>` value changed — for a caller whose ROLE explicitly grants
  assuming more than one value in that namespace (for example, an invited hr-admin or a multi-org
  case-handler) and needs to change which one new writes are placed under. The request body names
  exactly one namespace in canonical `scope:<namespace>` form, e.g. `{"scope:org": "orgB"}`, and the
  value must be a plain literal — never a `${{ ... }}` placeholder. `st_*`-only — a root API key or
  scoped API key gets `403`; neither needs this. The requested value must be explicitly granted by the
  role's new `assumable` field (below) for that namespace — a POINT check against the one value
  requested, deliberately separate from what the role's `data_scope` permits reading or writing:
  holding broad `data_scope` reach in a namespace does NOT by itself grant assuming any value in it.
  The re-minted token's `exp` is identical to the presented token's — this call can never extend a
  session's life, only change which value is active within the window the original exchange already
  established. Every other claim (including `data_scope` itself) is preserved verbatim. A fresh,
  independently-revocable `jti` is stamped on every call, and the token also carries a `root_jti`
  revocation-lineage claim so revoking the FIRST token in a chain closes every value ever assumed from
  it at any depth. Uses the ordinary `{"message":...}` error shape, not the OAuth envelope
  `POST /v1/auth/token/exchange` uses.

  _(Design note, not part of the shipped surface: an earlier `/switch` draft of this endpoint computed
  entitlement as a union across every clause's `data_scope` — a value legitimately present in an
  unrelated, possibly read-only clause silently widened a different clause's write authority once
  assumed, and re-assuming the same value could launder a revoked token. That design never shipped;
  `/assume`'s point-checked `assumable` grant plus `root_jti` lineage close both holes from the start.)_

- **`Role`'s `assumable` field — the entitlement grant `POST /v1/auth/token/assume` reads.** A new,
  optional, role-level map (unlike `scopes`' per-clause `data_scope`) naming which values, per
  `scope:<namespace>`, a holder of that role may assume: `{"scope:org": ["org_engineering",
  "org_sales"]}`. The principal (`userId`) can never be named. Each value accepts a
  plain literal, `${{ under.self.userId }}`, or `${{ member.scope.<namespace>[:level] }}` — never
  `${{ under.self.scope.<namespace> }}` (see above), a bare `${{ self.<dim> }}`, or `${{ any }}}`, all
  rejected at authoring time. Omitting the field grants no assumption of anything, the safe default.
  Present on `Role` create/update/upsert, and directly authorable on an `AccessProfile` too — but only
  alongside that profile's own inline `scopes`; setting it alongside `roleId`/`roleIds` is rejected
  outright with `400` (it would never be read — a role-composed profile's `/assume` entitlement comes
  from each referenced role's own `assumable`, checked live against the caller's current roles, never
  from anything stored on the profile). A non-root credential authoring an `assumable` grant broader
  than its own live composed reach gets `403`. Blueprint-loader and CLI schema support for authoring
  this field are **already shipped** — a top-level `roleAssumable` map (`@vectros-ai/blueprints`
  0.15.0), wired into role creation and `vectros role get`/`blueprint plan` (`@vectros-ai/cli` 0.18.0,
  which requires this SDK build for `Role.assumable`) — in addition to the direct `PUT`/`POST
  /v1/roles` call.

### Fixed

- **The last-OWNER delete refusal no longer names an endpoint the caller can't reach.** `DELETE
  /v1/users/{id}`'s `409` when deleting the account's last OWNER pointed at `POST
  /developer/account-owner` — a route gated on the developer-portal session surface, not reachable by
  the partner-API root key that hits this endpoint (nor by a human without developer-portal access).
  The message no longer names it; it directs you to contact support until a partner-API-reachable
  transfer path exists. Message text only — the `409` status and refusal condition are unchanged.

### Changed

- **Clarified `externalSubject` on `PUT /v1/users/{id}`'s invitation-activation request.** No
  behavior change — the description now states plainly that this field is stored exactly as sent,
  with no normalization, and is informational record-keeping only — not an authentication binding
  and not a correlation key (use `externalId` for your own correlation/bookkeeping needs). Setting
  it never grants sign-in to the Vectros DevPortal, Admin App, or other Vectros-hosted web apps, and
  it separately does not enable — or deduplicate against — a later sign-in via
  `POST /v1/auth/token/exchange` either. If you want an invited person to be able to sign into any
  Vectros-hosted surface, send them the invitation directly (the invite link for dev-portal/web-app
  access, or the raw `inviteToken` for a party redeeming it themselves via token exchange) rather
  than calling this endpoint on their behalf — it exists for a caller running their own backend who
  wants Vectros to record which of their own users a given account corresponds to.

- **`GET /v1/users/{id}/versions`'s `404` now documents both causes.** No behavior change: the `404`
  fires both when the user doesn't exist and when a context-confined credential's own app context holds
  no access profile for it, and the two are indistinguishable.

- **`POST /v1/users`'s collision-echo and `?upsert=true` are now context-mediated.** A context-confined
  credential colliding on `externalId` with a user outside its own app context receives the uniform
  `400` ("already exists") instead of being shown that user's data (plain create) or allowed to
  overwrite it (`?upsert=true`). This is in addition to the existing rule that a plain collision echo
  also requires the `users:r` scope. A root API key, or a credential with cross-context reach, is
  unaffected.

- **The CLI bootstrap credential can be echoed a user across app contexts on a plain (non-upsert)
  collision.** A narrow carve-out for the platform-minted `provisioning:c` capability — only
  `vectros bootstrap` mints it, and no partner-authored role can acquire it — so a blueprint re-applying
  against a service principal in a non-`default` app context isn't blocked by its own bootstrap
  credential. Does not extend to `?upsert=true` or to `GET`/`PUT`/`DELETE`.

### Added

- **End-subject erasure requests are live.** `POST /v1/erasure-requests` + `GET /v1/erasure-requests/
  {id}` — previously reserved as a `501` stub with the request/response shapes already frozen — now
  perform a real, asynchronous right-to-erasure sweep for a single subject (`user`, or an ownership
  namespace such as `org`/`client`/a custom namespace you've registered). `POST` returns `202` with a
  `requestId`; poll `GET .../{id}` until `status` reaches `completed` for the verifiable completion
  certificate (contexts swept, per-context deletion counts, dangling-reference and shared-row reports)
  or `failed`. Requires the root API key, exactly as documented since the reservation — a scoped
  credential still gets `403`. The request/response shapes themselves are unchanged from the reserved
  contract; only the previously-`501` behavior is now real. See `POST /v1/erasure-requests`'s
  description for the full semantics (what "solely owns" means for co-owned data, what's reported vs.
  erased for shared/dangling references, and the `auditDisposition` options).

- **App contexts can now declare a per-principal metering axis.** `PUT /v1/app-contexts/{id}` accepts
  three new optional fields: `meteringAxis` (`user`, or `scope:<namespace>`) declares what "per-
  principal" means for that context; `principalBurstLimit` sets a per-principal, per-minute request
  cap; `principalUsageCap` sets a per-principal, per-billing-period operation cap. All three are
  additive, `null`/omitted by default (no behavior change unless set), and only take effect for an
  account with the corresponding feature enabled. `GET`/list app-context responses echo all three.

- **Batch get-by-id is live.** `POST /v1/records/batch-get` — previously reserved as a `501` stub with
  the request/response shapes already frozen — now fetches multiple records by id (`ids`,
  maximum 100) in one call. Returns only the records you can access: any id that does not exist,
  belongs to another account/AppContext, or is outside your token's scope is silently omitted, with no
  per-id existence signal (matching the not-found behavior of the single-record GET, not a difference
  worth documenting further — that indistinguishability is the point). Payloads are hydrated the same
  way a by-id GET hydrates them. Requires the `records:r` scope, same as before. The request/response
  shapes are unchanged from the reserved contract; only the previously-`501` behavior is now real.

## 0.40.0 — 2026-08-19

### Added

- **Scope clauses can grant named platform capabilities.** Every scope clause — in a role, an access
  profile, or an invitation — accepts an optional `granted_capabilities` array alongside `allowed_actions` and
  `data_scope`. A capability names a bounded effect that reaches across a partition boundary, which the
  `resource:ops` verb grammar cannot express.

  Four names are accepted in this release. **`member-lifecycle`** — create and remove identities in your
  tenant. Adding someone who already has an identity here resolves them by email or `externalId` as part
  of that operation; it does not let the credential look an identity up on its own.
  **`forensic-read`** — read the access log across every context in your tenant, by the credential that
  performed each read (*"what did key K read"*). **`context-directory-read`** — read your tenant's app
  context directory (which contexts exist, their roles and access profiles, and which contexts a given
  principal is in) across every context, not just the credential's own; see the `GET
  /v1/principals/{id}/profiles` entry below for its concrete effect. It confers no data-plane reach —
  records, documents, folders, schemas and entities are outside it entirely — and no write.
  **`delegate-mint`** — mint a scoped API key (`ssk_*`) bound to a *different* principal than your own via
  `POST /v1/admin/keys/scoped`; see the entry below for the behavior it replaces. The list is
  closed and versioned with the API: a later release may accept further names, and a name this release
  does not accept is rejected when you author the clause rather than stored inert.

  Three rules govern the field, all fail-closed, and all worth knowing before you author one:

  - An **absent or empty** list grants no capability. Absence is silence, not a wildcard.
  - An **unrecognized name denies that whole clause** rather than being ignored — so a typo fails loudly
    at the first request instead of quietly downgrading the grant to its surviving verbs.
  - A **`"*"` in `allowed_actions` confers zero capabilities.** `"*"` is not a wildcard in this list, and
    is rejected as a name; name each capability explicitly.

  Each capability's reach is fixed by its own definition and the clause carries names only. Where a
  capability acts on individual records the clause's `data_scope` narrows it as well — but neither name in
  this release is per-record, so `data_scope` does not narrow either one.

  `member-lifecycle` is bounded by the app contexts the credential can reach. Grant it deliberately for
  that reason: its reach is any app context the credential can already administer. That is an ordinary
  grant where app contexts separate your *apps* — but not where you have modelled your own *customers*
  as separate app contexts.

  `forensic-read` is bounded by the **tenant**, not by the credential's app context — answering
  *"what did this key read"* crosses contexts by design, and it confers nothing on its own: the endpoint
  still requires the `access-log:r` action, so the effective grant is `access-log:r` **plus** this name.
  Grant it to an audit or support role.

  `context-directory-read` is likewise bounded by the **tenant**, not by the credential's app context —
  it is tenant-wide by design and not narrowed by the credential's own app context. Grant it only to an
  admin or support role, for the same reason as `forensic-read`.

  `delegate-mint` is also bounded by the **tenant**, not by the credential's app context: the credential
  it lets you mint literally *is* another principal, wherever that identity is later used, so it is
  tenant-wide by design in the same way `forensic-read` and `context-directory-read` are. The target must
  still already be a member of your own app context, and the minted key's effective scope can never
  exceed your own — this capability lifts only *who* the minted key may be, not *what* it may do. Grant
  it to an operator or automation role that provisions credentials on other members' behalf.

  **On self-signup, precisely — and this cuts one way, not all four:** a role carrying
  `forensic-read`, `context-directory-read`, or `delegate-mint` is refused when a self-signup policy
  creates a profile, so no *new* self-signup can be created against such a role. `member-lifecycle` is
  the deliberate exception — it is bounded by app context rather than the tenant, so a self-signup role
  may carry it. *(Corrected in 0.50.0: this entry originally said that granting it to your default
  self-signup role lets a founder sign up and invite their own team. It does not: inviting also needs
  an unqualified `profiles:c`, which no self-signup role may hold.)* For the three refused names, the
  check runs at profile-creation time rather than continuously — so adding one of them to a role your
  users can **already** sign up to grants it to those existing members at their next token. Treat re-scoping such a role as the
  authoring decision it is.

- **`GET /v1/admin/logs` now returns a `delegationChain` field on each entry.** Present only for a
  request made under a delegate-minted `ssk_*` key (`delegate-mint`, above) — a JSON-encoded record of
  who delegated the credential. Absent (`null`) for the overwhelming majority of requests, which carry
  no delegation. Purely additive; no existing field changes shape or meaning. Separately, `?resource=`
  no longer accepts `clients`/`orgs` as filter values (`400` instead) — the `/v1/orgs` and `/v1/clients`
  routes were retired in an earlier release and no log row has ever carried either value.

- **`profiles:c`/`u`/`d` now accept an optional qualifier confining WHICH principal the grant may act
  on** — a literal `usr_<id>`, or the bare `self` sentinel. `self` matches only when the target of the
  request is the credential's own bound principal; it never widens a grant, and it is a plain literal in
  the qualifier position, not a `${{ }}` template. A bare, unqualified entry (`profiles:cru`) is
  unchanged and stays broad — it remains the context-admin grant. `profiles:r` does not accept a
  qualifier: `GET`/list routes are unaffected by this release. Example:
  `{"allowed_actions": ["profiles:u:self"], "data_scope": {}}` lets a credential update only its own
  access profile in a context, never another principal's.

### Changed

- **A namespace registration now declares where its entities — and its membership — live.**
  `/v1/namespaces` is TENANT-WIDE by default (the behavior you have today: the namespace's entities are
  shared by every app context, the way `org` and `client` are) and becomes CONTEXT-OWNED when you supply
  `?contextId=` on `POST /v1/namespaces`. A context-owned registration belongs entirely to that one app
  context: two different contexts can each register a `team` namespace with no collision, no shared
  configuration, and no visibility into each other — registering, reading, updating or deleting one
  context's `team` namespace never touches another context's. **A registration's `contextId` is fixed
  once set** — an entity's partition is part of its key, so a namespace cannot be re-homed after
  registration. The response carries `contextId` (`null` for a tenant-wide registration); there is no
  `placement` field.

  **`?contextId=` applies to every `/v1/entities/{namespace}` operation, not only creation** — `GET`
  (both the by-id form and every list and lookup mode), `PUT`, `DELETE`, `GET .../versions`, and `POST
  .../lookup` all take it. It is **required** for a context-owned namespace and **rejected** for a
  tenant-wide one, and a context-confined credential may only name its own context. A context-owned
  namespace's entities are invisible from the other contexts: a read naming context A never returns,
  updates or deletes an entity belonging to context B. **A context-confined credential explicitly
  naming a context other than its own is refused with `403`** before the lookup ever runs — it can
  never reach a sibling context's entities to receive a `404` for them. Within its own context
  (named or omitted), an entity that doesn't exist there answers `404`, same as anywhere else; an
  unconfined (root) credential naming a context an entity doesn't live in also gets `404`, since only
  confined credentials are restricted at context selection. Reading a namespace's own registration
  (`GET /v1/namespaces/{name}`, `GET /v1/namespaces`) is likewise confined: a credential may read only
  its own context's registration, or the tenant-wide one — never a sibling context's.

  **Writing a namespace registration — create, update, or delete — always requires a root API key.**
  The CLI bootstrap's provisioning capability may additionally CREATE one, confined to its own bound app
  context (the same confinement every other provisioning-gated write already has); it may not update or
  delete any registration, and it may not create one in a context other than its own.

  A schema whose `allowedSurfaces` is `["entity"]` is now written by an ordinary scoped credential in the
  caller's own context, where it previously required the root API key — so a blueprint can provision one.
  A schema binding the `user` surface is unchanged and still root-only: partner users are tenant-global,
  so their schema has one tenant-wide home. `GET /v1/schemas?surface=entity` reads the caller's context
  and the tenant-wide home together, newest context first, through a single cursor.

  **One naming collision to know about: a credential confined to an app context literally named
  `default` does not get a private, context-owned entity schema.** `default` is also the name of the
  tenant-wide home that `user`-surfaced schemas use, so a credential confined to that context writes its
  entity-surfaced schema into the shared tenant-wide home instead — visible from every other context
  too, not private to `default`. It is still gated on the ordinary `schemas` scope, so this doesn't widen
  who can write; it only means `default` can't hold a context-private entity schema of its own. If you
  need a private entity-schema home, use an app context named anything other than `default`.

- **A namespace registration can declare where its MEMBERSHIP lives, resolved per request.** A
  registration may additionally carry `membershipRecordType` / `membershipTargetField` (which record
  type and field name the grant, together, all-or-nothing) and, optionally, `membershipLevelField` +
  `membershipLevels` (a closed set of tier labels, e.g. `admin`/`viewer`). A tenant-wide registration
  also needs `membershipContextId` — which app context holds the grant records — since a context-owned
  registration's grants live in its own context by construction and need no separate field.

  Declaring a membership backing grants nothing by itself. A `data_scope` clause opts in explicitly with
  `${{ member.scope.<namespace> }}` (every membership, any level) or `${{ member.scope.<namespace>:<level>
  }}` (one level only) — the bare and level-qualified forms are independent grammar, and authoring a
  level the namespace has not declared is rejected at write time, before it can ever resolve to an
  inert, silently-widening clause later. Resolution happens **once per request**, never at mint time, so
  a revoked membership takes effect on your very next request rather than waiting out the token's
  lifetime.

- **`org` and `client` are ordinary namespace registrations — reserved names, not built-ins.** They were
  previously entity-backed by virtue of their names, with no stored row behind them. Now they are real
  registrations, on the same terms as any namespace you register yourself: they appear in
  `GET /v1/namespaces`, and can be updated or (once empty) deleted like any other. No request or response
  shape changes. The retired `/v1/orgs` and `/v1/clients` routes remain retired.

  **Register both explicitly before creating an `org`/`client` entity** — `POST /v1/entities/org`/`client`
  returns `400` ("not entity-backed") until you do. Register each with a root API key:
  `POST /v1/namespaces {"namespace": "org", "entityBacked": true, "specificityRank": 1000}` and the same
  for `client` at `specificityRank: 2000`. This is a one-time step per account; once registered, both
  behave identically to any other namespace.

- **`GET /v1/principals/{id}/profiles` no longer answers cross-context unconditionally.** Previously any
  credential holding `profiles:r` received the requested principal's access profiles across every app
  context in your tenant, regardless of which context the credential itself was confined to. Now:
  looking up your **own** principal — or holding the new `context-directory-read` capability (see
  Added, above) — still returns the profiles across every context you administer. A context-confined
  credential looking up a **different** principal instead sees only that principal's profile in the
  credential's own context, at most one result. **If you rely on `profiles:r` alone to enumerate another
  principal's access across contexts, grant `context-directory-read` to the calling role as well.**

- **Reading or deregistering a trusted issuer is now confined to the caller's own app context.**
  `GET /v1/auth/issuers/{issuerId}`, `GET /v1/auth/issuers`, and `DELETE /v1/auth/issuers/{issuerId}`
  previously let any credential holding the root API key or the CLI bootstrap's provisioning capability
  read or deregister an issuer registered in **any** app context in the tenant. A credential confined to
  one context (the bootstrap token) now sees and may only delete issuers registered in its **own**
  context; naming or listing a sibling context's issuer now behaves exactly as if it doesn't exist
  (`404`). A root API key is unaffected. **Separately**, `POST /v1/auth/issuers`'s idempotent-echo no
  longer returns a sibling context's full issuer configuration when a confined credential's request
  happens to collide on `issuerId` with a registration it doesn't own — that collision now fails with
  `400` instead of echoing the other context's `jwksUri`/`audience`.

- **Internal:** most writes on the app-context, access-profile, role, issuer, namespace and user
  surfaces now pass through a shared partition check before they are persisted. No request or response
  shape changes — the check confirms, at the moment a row is written, that it belongs to the tenant and
  app context the caller is already confined to. It changes no outcome on its own; the
  behaviour changes in this release are called out separately below.

- **Registering a trusted issuer is now confined to the caller's own app context.**
  `POST /v1/auth/issuers` previously let a credential carrying the CLI bootstrap's provisioning
  capability register an issuer against *any* app context in the tenant. It now requires `contextId` to
  be the context that credential is bound to; naming another one returns **403**, exactly as every other
  context-bound operation already did. A root API key is unaffected and may still register an issuer for
  any of its contexts.

  This matters because a blueprint's `issuers` block is applied with the bootstrap credential, and a
  blueprint may come from outside your organization. Without this, a pack could name an app context it
  had nothing to do with and attach an identity provider to it.

  **If you apply a blueprint whose `issuers` target a context other than the bootstrap credential's,
  `@vectros-ai/cli` 0.16.0+ handles it transparently** — the bootstrap credential re-mints itself,
  pinned to the blueprint's own context, specifically to register those issuers; no blueprint authoring
  change is needed. If you register issuers directly against this endpoint outside the CLI, the
  restriction is real and by design: the credential `vectros bootstrap` mints is bound to the `default`
  app context, so a request naming a different context returns `403` — register those issuers with a
  root API key instead, or apply the blueprint with a credential bound to the target context.

- **A scoped credential can no longer tell *why* an invitation collided on an email address.**
  `POST /v1/users/invite` returns 409 when the address is already taken. Previously one of the three
  causes — the address belonging to an identity elsewhere in your account — returned a distinct body
  carrying an `email_already_associated` code, so a caller could learn whether an arbitrary address
  belonged to someone in your organization by inviting it and reading the error.

  All three causes now return the **same 409** to a scoped credential (`ssk_*` / `st_*`). A **root API
  key still receives the structured `email_already_associated` body**, since it can list its own users
  directly and so learns nothing new from it. If you branch on that error code, do so on a root key, or
  treat any 409 from this endpoint as "address unavailable".

- **Minting a scoped key no longer reveals whether a user id exists elsewhere in your tenant.**
  `POST /v1/admin/keys/scoped` requires the named user to have an access profile in the named app
  context. Previously a user id that existed nowhere returned `404 User not found: …`, while a user id
  that existed but had no profile in that context returned `404 AccessProfile not found for user …`.
  A credential confined to one app context could tell those apart, and so could test arbitrary user ids
  against your whole tenant.

  Both cases now return the **same** `404`, the one naming the access profile — which keeps the
  actionable part (*create one via `POST /v1/app-contexts/{contextId}/profiles` first*). **If you branch
  on the text of this 404, match on the access-profile message.** A user id that exists and has a
  profile in that context is unaffected.

- **Minting a scoped key bound to a *different* principal now requires the `delegate-mint` capability.**
  `POST /v1/admin/keys/scoped` lets a caller name any `userId` with an access profile in the named app
  context, and the minted `ssk_*` resolves to that profile's identity — every `${{ self.* }}` clause it
  carries evaluates as the named user, not the caller. Previously the `keys:c` action plus the existing
  scope-subset check (the minted key's scope may not exceed the caller's) was sufficient on its own; a
  scoped credential holding `keys:c` could mint a key that *is* any co-member of its own app context, with
  no separate authorization for choosing someone other than itself.

  **Minting a key bound to your own principal is unaffected — no capability is needed.** Minting a key
  bound to someone else now additionally requires `granted_capabilities: ["delegate-mint"]` on the calling
  credential; without it the request now returns `403` instead of succeeding. A root API key is unaffected
  and may continue to mint against any principal. **If your integration uses a scoped credential to
  provision `ssk_*` keys on behalf of other members, grant that credential's role `delegate-mint`.**

- **A context-confined credential's reach on the `users` resource is now mediated by access-profile
  membership in the credential's own app context.** Previously a scoped credential holding
  `users:r`/`u`/`d` could read, update, or delete *any* user in your tenant, regardless of app context —
  `users` had no per-context reach limit, unlike most other resources. Now, for a context-confined
  credential: `GET`/`PUT`/`DELETE /v1/users/{id}`, `GET /v1/users` (list), `GET /v1/users?externalId=`,
  and `GET`/`POST /v1/users/lookup` only reach a user who holds an access profile in the credential's own
  app context. A user who exists but isn't a member of that context answers exactly as if it didn't exist
  — `404` on the id-addressed routes, silently absent from a list/lookup result — the same
  uniform-not-found shape used elsewhere on this API. **If your integration uses a context-confined
  credential to manage users across your whole tenant, this is a live break: grant it cross-context
  reach, or scope the workflow to per-context member management.** A root API key, or a credential with
  cross-context reach, is unaffected.

- **`DELETE /v1/users/{id}` now refuses to delete your account's last OWNER.** Deleting the OWNER user
  that removes your account's only remaining owner access now returns `409` instead of succeeding — an
  account must always retain at least one owner; contact support if you need to change who holds it. If
  your account has more than one owner-eligible principal, or you are deleting a non-owner (`SUB_USER`)
  identity, this change has no effect on you.

  **Separately, called by a context-confined credential, it also refuses when the user has access in an
  app context other than the caller's own** (`409`) — deleting a user's identity removes it everywhere,
  so a context-confined credential can no longer delete a user out from under access it can't see.
  Remove the user from your own context first (`DELETE /v1/app-contexts/{contextId}/profiles/{principalId}`),
  or use a credential with cross-context reach to delete the identity outright.

- **`POST /v1/auth/token` returns the standard error body on its `404` and `400` responses.** This route
  assembled those bodies by hand, so they carried only `{"message": …}` with no `requestId`, and the
  response set no `Content-Type`. Every `404` (app context not found) and `400` (a malformed body, a
  missing or invalid `scope`, an unrecognized `userId`/entity id, or an `expiresInSeconds` over the
  1-hour maximum) now returns the same envelope as every other error on the API — `requestId` included,
  `Content-Type: application/json`. Status codes and message text are unchanged; if you parse these
  bodies generically, nothing breaks.

- **`POST /v1/auth/issuers` now enforces one active IdP per app context.** Registering a second issuer
  against a context that already has an active one now returns `400` instead of succeeding — a context
  has exactly one active IdP at a time. Registering the SAME issuer against several DIFFERENT contexts
  (each via its own `audience`) is unaffected and remains the supported way to serve more than one
  context from one IdP. If your integration only ever registers one issuer per context, this change has
  no effect on you.

- **`DELETE /v1/auth/issuers/{issuerId}` now refuses to deregister an issuer that has ever bound a
  user.** Previously unconditional — deleting an issuer registration succeeded even if a prior
  self-signup or accepted invite had already created a user via it, silently orphaning that user's
  future ability to obtain a new token. It now returns `409` in that case; deactivate the affected users
  first, or register a replacement issuer, before removing this one. An issuer that has never
  successfully completed a `POST /v1/auth/token/exchange` can always be deregistered.

- **`POST /v1/auth/token/exchange` accepts an optional `context_id` field.** If your issuer is
  registered against more than one app context (each via its own audience), `context_id` selects which
  one to target, disambiguating a `subject_token` whose `aud` claim could otherwise match more than one
  of your registered contexts. Omit it when your token's `aud` claim matches only one registered context
  — the common case, and the field's addition changes nothing about that path. Naming a context this
  issuer is not registered against is refused identically to an unrecognized issuer (`404`, no
  distinguishing information).

- **`GET /v1/usage` no longer returns account-wide totals to a context-confined credential.**
  Previously the `credits`, `search`, `documents`, `records`, `identity`, `inference`, `readAccess`, and
  `tenants` sections always summed your **whole account** — both the live and test environment, every
  app context — regardless of which app context the calling credential was confined to; only the
  `contexts` breakdown itself respected `contextId`. A credential confined to one app context now sees
  every section narrowed to that context alone, and the environment (`tenants.live` / `tenants.test`)
  its context is **not** bound to is now `null` rather than the other environment's real totals. A root
  API key, or a scoped credential with cross-context reach, is unaffected — you continue to see your
  full account-wide totals, and `contextId` continues to work as a display-only filter on the `contexts`
  breakdown. **If your integration reads top-level usage totals from a context-confined token, those
  numbers now reflect only that context** — read `contexts[]` if you need the full picture, or use a
  credential with cross-context reach. Supplying `contextId` on a context-confined credential now
  requires it to name that credential's own context; naming another one returns `403`.

  **Two narrower exceptions, worth knowing precisely rather than assuming "everything narrows":**
  `reads.calls.used` and `reads.dataOut.bytes` — the raw call-count and egress-byte counters — have no
  per-app-context breakdown to narrow to at all (they're metered per account, not per context), so a
  context-confined credential sees `0` for both rather than a narrowed figure; the corresponding
  **charge** fields (`reads.calls.overageCredits`, `reads.dataOut.overageCredits`) *do* narrow correctly,
  since overage is charged per context. Don't read `reads.calls.used == 0` as "this credential made no
  calls this period" — it means "this dimension isn't visible at context granularity." Separately,
  `credits.limit` continues to reflect your whole plan's ceiling (a property of your plan, not of any
  one context's usage); only `credits.used`/`credits.remaining` narrow, so `credits.remaining` may
  overstate the account's true remaining room for a context-confined credential.

- **`POST /v1/app-contexts/{contextId}/profiles` now requires a `usr_` principal to be a real user.**
  Previously the endpoint validated only the *format* of `principalId`, so a request naming a user that
  does not exist — or one that exists in a different tenant — created an access profile anyway. Those
  profiles conferred no access (a token mint resolves the user before it reads the profile), but they
  accumulated with no limit and there was no way to notice. A `usr_`-prefixed `principalId` that does not
  name a live user in your tenant is now rejected with `400`, and no profile is created. **Create the user
  first, then grant it an access profile.** `key_` principals are unaffected. `?upsert=true` is checked the same way,
  because it rewrites a grant. The plain idempotent-collision response is NOT: it writes nothing, so an
  access profile whose user was deleted still returns its existing row rather than an error, and can
  still be removed with `DELETE`.

  If your credential holds `users:r` the error names the reason; otherwise the response is deliberately
  indistinguishable from the malformed-`principalId` rejection, so a credential that cannot list your
  users cannot use this endpoint to discover which user ids exist.

### Fixed

- **The Vectros-hosted admin app and CLI bootstrap credentials can mint a `delegate-mint`-requiring key
  again.** When `delegate-mint` shipped above, the two first-party credential shapes that fill it out on
  your behalf — the admin app's session token and the CLI's per-context bootstrap token, both minted
  through `GET /developer/scoped-token` — were not given the capability, so binding a scoped key to
  anyone but yourself through either of them returned `403`. Both now carry `delegate-mint` by default,
  restoring the behavior that existed before this release: minting an `ssk_*` bound to a different
  member of your own tenant, from either surface, works as it did. **No action needed** — this affects
  only Vectros's own first-party credentials, never a role or access profile you authored yourself; the
  entry above (*"grant that credential's role `delegate-mint`"*) still applies unchanged to your own
  integrations.

- **Revoking a leaked CLI bootstrap token now takes effect immediately on the writes its bootstrap
  capability gates — issuer registration and namespace registration (see Changed, above), and app-context
  creation.** The capability check previously read only the token's declared scope, not whether it had
  since been revoked, so a bootstrap token you revoked in response to a known leak could still succeed at
  these writes — including registering a trusted issuer with an attacker-controlled `jwksUri` — for the
  remainder of its normal lifetime (up to one hour) after revocation. Revocation status is checked on
  every request now, closing that window. No action needed — this only affects what a token could do
  *after* you had already revoked it.

- **`POST /v1/entities/{namespace}/lookup` and `GET /v1/entities/{namespace}/{id}/versions` now honor
  their own `?contextId=` reliably.** On a Lambda container reused across requests, either route could
  read the `contextId` left by a *prior*, unrelated request instead of its own. The effect differed by
  caller shape and by whether the container had ever served this route before:

  - An **unconfined (root or provisioning) caller** could have a lookup silently resolve against the
    wrong app context instead of the one actually named.
  - A **context-confined caller was not immune** — a stale, non-null leftover value could make a
    request that supplied *no* `contextId` at all fail with
    a spurious `403` (or, on a tenant-placed namespace, a spurious `400` naming a `contextId` the request
    never sent), because the stale value was still compared against the caller's own context even though
    the caller's own context is resolved independently.
  - On the **very first** request either route ever served on a given container, the field had never been
    set at all and the request failed with a `500` rather than resolving against the wrong context.

  If you have observed an unexplained `403`/`500` on these routes, or a lookup answer for the wrong app
  context, this is fixed; no request shape changed.

## 0.39.0 — 2026-08-07

### Added

- **Register a trusted external IdP issuer.** `POST /v1/auth/issuers` registers an
  `(issuer, audience)` pair your tenant trusts. `GET /v1/auth/issuers/{issuerId}` and
  `GET /v1/auth/issuers` read back a single registration or the full tenant list (a
  `{data, nextCursor}` envelope).

  Registration is idempotent by `issuerId` within your tenant — registering the same `issuerId`
  again returns the existing registration unchanged (`200`) rather than erroring. The
  `(issuer, audience)` pair itself must be globally unique across tenants; a second registration
  naming a pair already claimed elsewhere is rejected (`400`).

  This is a provisioning-time operation — it requires a root API key or the credential minted by
  `vectros bootstrap`, and there is no grantable scope for it.

- **Exchange a third-party identity provider token for a Vectros token.** `POST
  /v1/auth/token/exchange` implements [RFC 8693 OAuth 2.0 Token
  Exchange](https://www.rfc-editor.org/rfc/rfc8693): trade a JWT issued by an identity provider
  you've registered (above) for a Vectros `st_*` scoped bearer token — no Vectros credential
  required to call it. The exchanged token's permissions are resolved entirely server-side from
  the matched user's access profile; the endpoint accepts no caller-supplied scope, so a
  compromised or malicious caller can never request broader access than that user already has.

  This closes the loop opened by issuer registration: once you've registered your identity
  provider, your own users can authenticate directly against it and exchange their token for a
  Vectros credential, with no backend service of yours minting tokens on their behalf.

  Uses the standard OAuth error envelope (`{"error": ..., "error_description": ...}`, per [RFC
  6749 §5.2](https://www.rfc-editor.org/rfc/rfc6749#section-5.2)) rather than this API's usual
  `{"message": ...}` shape, since its caller is generic OAuth tooling rather than the Vectros SDK.

- **Access profiles now inline the principal's email.** `AccessProfileResponse` (returned by every
  `/v1/app-contexts/{contextId}/profiles*` read/write, and `GET /v1/principals/{principalId}/profiles`)
  carries a new `email` field — the `usr_` principal's email when it resolves to a user in your
  tenant AND your token also holds `users:r`, absent otherwise (a `key_` principal, a `usr_`
  principal with no matching user, or a token that holds `profiles:r` alone). `GET
  /v1/app-contexts/{contextId}/profiles` resolves the whole page in one batched lookup, closing the
  N+1 a "who's on my team" UI previously had to pay per principal.

- **Check whether a user exists by email, scoped to one app context.** `GET /v1/users/exists-by-email`
  answers "does a user with this email hold an ACTIVE access profile in this app context" — a narrow
  existence check (`{exists, userId, status}`), not a lookup of the full user record. `exists` is
  `false` both for an email that was never a member of the context and for one whose access there has
  been suspended. The answer is scoped to the `contextId` you supply and does not reveal whether the
  email exists anywhere else in your tenant or account. Useful for resolving an email to a `userId`
  (for example, before referencing an existing member in another operation) without paging through the
  full context member list. Requires the `users:r` scope.

- **Self-service signup — let end users create their own account, no invite required.** Registering an
  issuer (above) can now also declare `selfSignupPolicies`: a list of `{signup_type, role_id}` pairs.
  When a first-time `POST /v1/auth/token/exchange` caller matches no existing user and presents no
  invite, but names a configured `signup_type` (or the registration has exactly one policy and the field
  is omitted), a brand-new active user is created and bound to that policy's role — no admin, no invite
  email, no separate provisioning step.

  `signup_type` is a plain value the caller supplies; it does not need to come from your identity
  provider. This is deliberate and safe: every policy entry is, by construction, something you already
  decided any caller may have — that's what "no invite required" means — so naming a different
  configured entry than your frontend intended isn't a privilege escalation, only a different (equally
  pre-approved) role. To enforce that, no `selfSignupPolicies` entry may ever target a role that carries
  elevated (provisioning, wildcard, or key/profile/user/context-management) scope — checked when you
  register the policy and always re-checked, unskippable, at the moment a caller actually signs up.

  **Read this before enabling it: "any caller" means literally anyone who can obtain a token from the
  registered issuer for the registered audience** — not "any employee," regardless of how narrow your
  frontend UI makes signup_type look. If your issuer is a typical IdP tenant with open or social-login
  signup, that's the entire internet, not your internal directory. Self-signup is only as narrow as who
  can authenticate against your identity provider — restrict that there, not here, if you need it
  narrower. A good fit: an internal tool backed by an IdP tenant only your organization's members can
  authenticate against, where any successfully-authenticated caller becoming a member is exactly what
  you want.

- **`DELETE /v1/auth/issuers/{issuerId}`** deregisters a trusted issuer. Requires a root API key or the
  bootstrap's provisioning capability, same as registering one. Existing user accounts a prior
  self-signup or invite created via that issuer are not deleted or modified, but they lose the ability
  to obtain a *new* token this way — every exchange call against the deregistered issuer 404s. Register
  a replacement issuer (or restore this one) before affected users' current tokens expire if you want
  their access to continue uninterrupted.

### Changed

- **Scoped tokens (`st_*`) now last at most 1 hour.** `POST /v1/auth/token` previously accepted an
  `expiresInSeconds` of up to 86400 (24 hours); the maximum is now **3600**, and a larger value is
  rejected with a `400`.

  **This breaks no caller who did not choose a TTL.** 3600 was already the default on this endpoint,
  and is the fixed lifetime of a token from `POST /v1/auth/token/exchange` — so the change removes only
  the ability to opt *above* the default. If you were explicitly passing a value over 3600, lower it to
  3600 (or omit the field). A scoped token is a bearer credential that carries its permissions inline,
  and shortening its life is the most direct way to bound what a leaked one can do.

- **`GET /v1/ping` now reports a scoped token's own id in `principalKeyId`.** For an `st_*` credential
  this field is the token's JWT id (`jti`) — unique per mint, so two tokens issued for the same user
  report different values. It previously echoed the bound user id (or, for a token minted with no user
  identity, the id of the API key that minted it), which never matched this field's documented meaning.

  `principalKeyId` is unchanged for `sk_*` and `ssk_*` keys, where it remains the key id. If you are
  using this value to identify the *user* behind a scoped token, read the user id from your own token
  claims instead — this field identifies the **credential**. Tokens minted before this release carry no
  `jti` and continue to report the previous value until they expire; if you minted one with a long
  `expiresInSeconds` shortly before upgrading, that can be up to 24 hours, since the new cap applies
  only to tokens minted after it takes effect.

- **Clearer error documentation on three endpoints, with no behaviour change.** Creating or updating an
  access profile now documents that `roleId` must name a role that already exists in the app context
  (a `400`), and the update endpoint documents its `400` responses at all. Minting a scoped API key
  (`POST /v1/admin/keys/scoped`) now documents that `keys:c` alone is not sufficient for a scoped
  caller: the referenced profile's permissions may not exceed your own, and you may only mint against a
  profile whose identity values you hold yourself. All three were already enforced; only the
  descriptions were incomplete.

### Removed

- **The `create_own_scoped_key` literal `allowed_actions` verb has been removed.** It was never wired to
  any enforcement path — no handler ever checked for it — so authoring a scope with this literal granted
  no actual capability beyond what was otherwise already true of the credential; the 0.34.0 entry
  describing it as a valid, working option was inaccurate for the entire time it stood. Correcting the
  record here rather than editing that historical entry, which stands as released. An `allowed_actions`
  entry naming `create_own_scoped_key` now fails author-time validation with a 400, same as any other
  unrecognized colon-less string (e.g. bare `read`); the compact `resource:ops[:qualifier]` form and `*`
  remain the only grantable shapes. If you were authoring this literal, remove it — it was not doing
  anything for you regardless.

## 0.38.0 — 2026-07-29

**Upgrading — three things need action; everything else is additive.**

1. **Page on the cursor, not the page size.** Keep requesting while `nextCursor` is non-null and stop
   only when it is null. A short or empty page does **not** mean you are done. If you built a
   `startFrom` yourself from a record id, that now returns `400` — echo back `nextCursor` verbatim.
2. **`lookupFields[].fieldName` is now optional**, so typed SDK clients that read it must handle its
   absence. It is the only change in this release that can stop a client compiling.
3. **A cursor issued before this release is refused** with `400`; start the query again. This affects
   only a page turn that straddles the deploy.

### Added

- **Look records up by several fields at once.** A schema's `lookupFields` entry can now name two or
  three fields together instead of one, and the lookup then matches all of them — *"every record where
  `status` is `open` **and** `area` is `billing`"*, exact, completely, in a stable order, with the same
  cursor pagination every other lookup has. Declare it with `fieldNames` in place of `fieldName`:

  ```json
  { "lookupFields": [{ "fieldNames": ["status", "area"] }] }
  ```

  Query it by joining the field names with commas as `field`, plus one value per field in the new
  `values` parameter — repeated on `GET`, or an array in the body on `POST`:

  ```
  GET /v1/records/lookup?type=ticket&field=status,area&values=open&values=billing
  ```

  `values` is a **new, optional** parameter that sits alongside `value`; supply one or the other. A
  single-element `values` is exactly `value`, so nothing you already send changes meaning.

  **The order of `fieldNames` matters, and it is not something you can change later.** Re-declaring the
  same fields in a different order creates a *separate* lookup, indexed independently and at its own
  index cost, matching only records written after you declare it — it does not reorder the original. So
  choose the order deliberately: you can match on the first field alone, the first two together, and so
  on — any leading run of the list — but never on a later field by itself. Declare a separate lookup for
  that.

  **Supplying fewer values than the lookup declares is allowed, and returns the records grouped by the
  fields you left unspecified.** Matching only `status` on a `[status, area]` lookup returns every `open`
  record, ordered so that records sharing an `area` come out together. `sortBy` orders records *within*
  each group, not across them — so if you need a single overall ordering, or a `sortFrom`/`sortTo`
  window, supply a value for every field.

  Available on record lookups. A lookup over several fields cannot set `unique` (tuple-uniqueness is not
  enforceable) or `rangeEnabled` (it is an exact-match index — declare the range lookup separately), and
  its schema must list `record` as its only entry in `allowedSurfaces`. Document, user and entity lookups
  match a single field and are unchanged.
- `users:crud` to the standard scope-action catalog, so the `users` verbs are selectable in the
  developer portal's scope editor.
- **`Vectros-Version` request header — pin the response shape your client expects.** Send
  `Vectros-Version: 2026-08-01` to lock the shape of what you get back: fields, envelope, pagination,
  enum values, error bodies. It never affects behaviour — authorization, tenant isolation, quota
  enforcement and security fixes are identical under every version.

  **Sending nothing changes nothing.** Requests without the header are served exactly as they are today.
  Responses echo `Vectros-Version` so you can confirm which shape you received; a version we do not
  publish returns `400` with `errorCode: UNSUPPORTED_WIRE_VERSION` and the list of supported versions.

  `2026-08-01` is the only published version and describes the API as it behaves today. Versions are
  supported for 12 months after a successor is published, and deprecated versions carry `Deprecation`
  (RFC 9745) and `Sunset` (RFC 8594) headers first.

  Two limits to know: the streaming endpoints (`POST /v1/rag`, `POST /v1/chat`,
  `POST /v1/documents/{id}/ask`) ignore the header for now — note `POST /v1/documents` honours it while
  `POST /v1/documents/{id}/ask` does not — and the SDKs do not send it yet, so SDK calls use your
  account's default. Both land before a second version is published.

  **`Vectros-Version` is not the SDK version.** The SDK version moves on any change to the API surface,
  including additive ones like a new endpoint or field. A new `Vectros-Version` is published only when
  the shape of an existing response changes in a way that would break a client. Upgrading your SDK
  therefore does not change the response shape you are served — this header does.
- **`sortFrom` / `sortTo` on record lookup.** An exact-`value` lookup on `GET` or
  `POST /v1/records/lookup` can now be narrowed to a window of the lookup field's sort key — for
  example, one session's records from a given timestamp onward — instead of paging the whole match.
  Both bounds are inclusive, either may be given on its own, and they are expressed in the sort
  field's own units (epoch milliseconds when the lookup sorts by `createdAt` or `lastUpdated`).
  Records with no value for the sorted field are never included in a bounded window — they sort
  ahead of every record that has one — so the sorted field does not need to be `required`.
  Results page with the usual `{data, nextCursor}` envelope — **keep
  requesting until `nextCursor` is `null`**, since a page can come back empty or shorter than
  `limit` while further results remain.
- **Placement matchers in `data_scope`.** A clause can now claim a whole ownership dimension without
  enumerating its values. `"${{ any }}"` matches any value present in that dimension — deliberately
  *not* an item with no value there, so combine it with `null` to cover both.
  `"${{ under.self.userId }}"` and `"${{ under.self.scope.<namespace> }}"` match values whose immediate
  parent is your credential's own — one level, not a full ancestor walk — so a credential confined to an
  organization can work with the clients under it without naming each one at mint time. The existing
  `"${{ self.* }}"` forms are unchanged.
- **The `"*"` dimension wildcard in `data_scope`.** `{"*": ["${{ any }}", null]}` states a rule for
  every dimension the clause does not name explicitly; a named dimension always takes precedence over
  it. Use it to grant across all ownership dimensions without enumerating them.
- Any other `${{ … }}` spelling in a `data_scope` value is now **rejected when you author it**, rather
  than being stored as a literal that quietly matched nothing.

### Security

- **A user's `email` can no longer be changed while an invitation to them is outstanding.**
  `PUT /v1/users/{id}` and `POST /v1/users?upsert=true` now return `400` for that one
  case; every other mutable field is unaffected, and the address is editable again once the
  invitation is accepted or the user is removed. Revoke and re-invite to change where an outstanding
  invitation goes. Previously the change was accepted, leaving the invitation addressed to one
  mailbox and the user record pointing at another.

- **An access profile can no longer name a role that does not exist.** A `roleId` naming no role in the
  app context now returns `400` identifying it — on `POST /v1/users/invite`, on
  `POST /v1/app-contexts/{contextId}/profiles` (including `?upsert=true`) and
  `PUT /v1/app-contexts/{contextId}/profiles/{principalId}`, and when creating a scoped key bound to
  such a profile. Previously the reference was accepted and stored: the profile looked valid, the
  principal it named could never obtain a scoped token, and nothing indicated why.

- **Changing or clearing an access profile's `identityOverrides` now requires that you hold the value you
  are replacing.** A scoped credential could already only *set* an identity value it holds itself. It could
  still point another principal's established identity at its own value, or wipe it by sending an empty
  map — neither of which is setting a value you do not hold, so neither was refused. Both now return `403`
  on `PUT /v1/app-contexts/{contextId}/profiles/{principalId}` and on
  `POST /v1/app-contexts/{contextId}/profiles?upsert=true`.

  **`DELETE /v1/app-contexts/{contextId}/profiles/{principalId}` is covered by the same rule**, because
  deleting a profile removes its identity just as completely: a scoped credential can no longer delete a
  profile whose `identityOverrides` hold a value it does not. Deleting a profile that carries no
  `identityOverrides` — the ordinary case — is unchanged.

  Also unchanged: giving your own identity to a profile that has none, editing or deleting a profile whose
  identity is already yours, omitting `identityOverrides` to leave it alone, and root API keys, which are
  exempt throughout. If you manage profiles with a scoped credential that carries no identity of its own,
  note that it can no longer clear `identityOverrides`, nor delete an identity-bearing profile — use a
  root key for those.
- **Minting a scoped API key now requires that you hold the identity it would carry.** `POST
  /v1/admin/keys/scoped` already refused to mint a key whose *scopes* exceed your own; it did not check the
  bound access profile's `identityOverrides`, even though a scoped key acts as that identity when it reads
  and writes. A scoped caller binding a key to a profile whose identity it does not hold now gets `403`.
  Root API keys are unaffected, and a profile with no `identityOverrides` mints exactly as before.
- Resending an invitation requires `users:r` and `users:u` in addition to `users:c`. Without them, a
  re-invite collision returns `409`.
- An API key administers scoped API keys (`ssk_*`) only in its own environment; a key in your other
  environment returns `404`.
- **A clause that says nothing about an ownership dimension no longer authorizes writing data into it.**
  Previously a clause with no `data_scope` — or one omitting a dimension — could place a record in that
  dimension. Reading is unaffected: a dimension a clause does not mention still does not narrow reads.
  If a credential needs to place data in a dimension, name that dimension in `data_scope` (or use `"*"`).
- **Pagination cursors are now encrypted, so a cursor no longer reveals anything about the row it
  resumes from.** A cursor has always been documented as opaque — *echo it back, do not parse it* — but
  it was only encoded, so a determined caller could decode one. What that exposed matters when your
  credential's data scope narrows what you may read: a listing filters results **after** reading a page,
  and the cursor necessarily points at the last row *read* rather than the last row *returned*. A caller
  could therefore decode their own cursor and learn the id — and, for a lookup ordered by a text field,
  the field value — of a row their scope had just denied them, one row per request and with no entry in
  the read-access log. Cursors are now sealed: the id and field values a cursor carries can no longer be
  read out of one.

  **Nothing changes for a conforming client.** If you echo the cursor back unmodified, as the contract has
  always required, you will notice only that the token looks different. If you have code that inspects,
  parses, stores long-term, or **compares** cursors, it will stop working — comparison in particular, since
  the same resume position now encrypts to a different token every time.

### Changed

- **`lookupFields[].fieldName` is now optional.** This is the one change in this release that can stop a
  typed SDK client compiling, so it is worth stating precisely: a lookup now declares either `fieldName`
  or `fieldNames`, so `fieldName` became optional on `LookupDef` in the TypeScript, Python and Java SDKs.
  Code that *reads* `fieldName` off a schema response must handle it being absent — a lookup over several
  fields reports `fieldNames` instead. This affects reading a schema as much as writing one: if you GET a
  schema, change something, and PUT it back, a lookup over several fields must carry its `fieldNames`
  through, or the update is rejected.

  Nothing else about lookups changed shape. `values` is a new optional parameter everywhere it appears
  (`GET`/`POST /v1/records/lookup` and `BatchLookupInput`); no existing parameter changed type, and no
  request you send today means anything different.

- **Scope values now have a character grammar.** The `<value>` half of a `<namespace>:<value>` pair must
  be 1–128 characters, start with a letter or digit, and otherwise contain only letters, digits, `_` and
  `-`. This applies everywhere a scope value is written or filtered on: the `scopes` array on records,
  documents, folders, schemas and entities; the `?scope=` list filter; an access profile's
  `identityOverrides`; and the `identity` block of `POST /v1/auth/token`. Entity IDs and identifiers such
  as `eng-team` or `org_x` are unaffected — but a value containing a colon, a space, or other punctuation
  is now rejected with `400` where it was previously accepted and stored. A stored value containing a
  colon could cause scoped list and search requests in your account to fail, so such values are now
  refused at the point they are written rather than at the point they are read.
- The scoped-API-key plan limit is counted per environment rather than per account.
- **A credential's `identity` no longer limits which value it may write into a scope dimension — the
  clause does.** `identity` supplies the default value stamped when you do not state one, and is what
  `${{ self.* }}` resolves against. So a credential whose identity is `org:A` and whose clause admits
  `["A","B"]` may now create *and* update records into `B`; previously it could do neither on update,
  and the two verbs disagreed. To confine a credential to its own value, write that in the clause as
  `"${{ self.scope.<namespace> }}"`.
- **The owning user (`userId`) remains server-attributed**, on create and update alike: a request whose
  `userId` conflicts with the credential's identity is rejected rather than silently overridden, even
  when the clause would otherwise admit the value.
- **An update rejected because its resulting ownership falls outside your `data_scope` now returns `400`
  consistently.** Some of these previously returned `403` and some `400` — which one you got depended on
  whether your clause happened to name the dimension you were writing to, not on anything you did
  differently. The verdict is unchanged; only the status is now predictable, and it matches what the same
  denial has always returned on create. `403` on an update is now reserved for reassigning the
  server-attributed `userId`, and a record your credential may not write remains a uniform `404`.
- **Creating an identity entity no longer matches your clause against the entity's own namespace
  dimension.** An entity in namespace `team` is always in scope `team:<its own id>`, and that id is
  generated by the create you are making — so no clause written beforehand could name it, and until now
  a credential confined to `{"scope:team": ["${{ under.self.userId }}"]}` could read the entities it
  owned but never create one. That single dimension is now exempt from the match on
  `POST /v1/entities/{namespace}`, and only there: every other dimension in the same clause still
  decides, and reads, updates and deletes match it normally. One consequence worth knowing when you
  write roles — a clause whose `data_scope` names **only** that dimension does not restrict what you may
  create, and the entity it creates may fall outside it once the id exists.
- **`startFrom` is now an opaque token on every lookup and list endpoint, and must be echoed back
  unchanged.** Pass back the `nextCursor` you were given, verbatim. If you built a `startFrom` yourself
  from a record id — which worked on some endpoints — that now returns `400`.

  The one exception is the `/versions` history reads (on records, documents, folders, schemas, entities,
  roles and access profiles), which still resume from a row id. Handing one of those a cursor from a
  list call returns a `400` naming `startFrom`.

- **`RecordLookupResponse` is renamed to `RecordLookupPage`.** SDK type name only — the JSON is
  byte-identical. **Typed SDK clients that name the class must rename it**; clients reading the JSON
  need no change.
- **A cursor is valid only for the exact query that returned it.** Keep every other parameter identical
  while paging. Changing the lookup mode mid-pagination (dropping `sortTo`, switching from `from`/`to`
  to `value`) returns a `400` explaining what to do.
- **A transient storage fault on a listing now returns an error instead of an empty page.** These
  previously returned `200` with `{data: [], nextCursor: null}` — indistinguishable from "you have no
  matching records". Retry on `5xx` rather than treating an empty page as authoritative.
- **In-flight pagination does not survive this release.** A cursor issued before it is refused with
  `400`; start the query again. Cursors are short-lived by design, so this affects only a page turn
  that straddles the deploy. **`Vectros-Version` does not shield you from this** — it pins the *shape*
  of a response, not the validity of a token already issued, and a cursor is a value rather than a
  shape.

### Fixed

- **A listing or lookup could report itself complete while results remained.** These endpoints decided
  "there are no more pages" by checking whether a page came back full. A page comes back short for a
  reason unrelated to being the last one: the storage layer returns at most 1 MB per read, so a page of
  large records ends early with more behind it. You would receive a handful of records and
  `nextCursor: null`, and correctly conclude that was all of them. A range lookup reads as exhaustive
  ("everything between these two values"), so the wrong answer looked right.

  Affected: `GET /v1/records` and `GET /v1/documents` on every filter (`?type=`, `?folderId=`,
  `?recent=true` and unfiltered); `GET`/`POST /v1/records/lookup` and `/v1/documents/lookup` narrowed by
  `from`/`to` or `prefix`, and the same modes on `/v1/users` and `/v1/entities/{namespace}`; and
  `GET /v1/records`, `/v1/documents`, `/v1/folders`, `/v1/schemas` and `/v1/entities/{namespace}`
  narrowed by `userId` or `scope`. On the range and prefix modes your `limit` never reached the query at
  all.

  **How exposed you were depended on a setting you chose.** A schema with `storageProfile: LOW_LATENCY`
  keeps record payloads inline, so on those types as few as **three large records** could fill a read and
  truncate the listing. `STANDARD` and `LARGE_PAYLOAD` schemas were far less affected. This applied to
  every credential, including root API keys.

  All of these now page on a cursor, which is the only sound completeness signal. **The affected case is
  a page that came back SHORTER than your `limit`**, not one that came back full.

- **A schema could be deleted while records of its type still existed.** Deleting a schema checks first
  that no records reference it, but a transient storage fault during that check was indistinguishable
  from "no records found", so the delete proceeded and left those records pointing at a schema that no
  longer existed. The check now fails loudly on a fault, and the delete is refused.
- **Lookup ordering on text fields is now the field's natural order**, and an item that leaves the sort
  field empty sorts consistently ahead of the items that fill it rather than being placed among them by
  creation time. Ordering by a number, date, boolean or timestamp field is unchanged. Applies to every
  lookup that accepts `order` — records, documents, folders, users and entities.

  **Both apply to items written from this release onward.** Items written earlier keep their previous
  ordering until they are next updated, so a lookup spanning both can show the two groupings side by
  side; any update to an item brings it onto the new ordering.

- Ownership-constrained scoped credentials no longer receive a spurious `404` on app contexts, roles and
  access profiles, for any verb their scope grants. Also affects `POST /v1/admin/keys/scoped` and
  `POST /v1/users/invite[/resend]`.
## 0.37.0 — 2026-07-27

### Added

- **`contextId` on `POST /v1/auth/token`.** A root API key can now mint a scoped token targeting any
  app context that already exists in your account, not just the one your own key operates in — omit
  it to keep minting into your key's own context as before. Must reference an existing context; an
  unrecognized value returns a uniform `404 not found`.
- **`basedOn` on record schemas.** A schema can now declare `basedOn: <schemaId>` to mark itself as a
  customization of another schema sharing its `typeName` — a team or user tweaking a context-wide type
  (an added field, a stricter validation) while remaining the same conceptual type for references,
  listings, and blueprints. The first schema created under a name has no `basedOn` and becomes that
  name's shared base; every other schema of that name must declare it. `basedOn` is immutable once set
  and must point directly at the base (one hop). See `POST /v1/schemas`.
- **`specificityRank` on scope namespaces.** `POST /v1/namespaces` now requires an explicit, account-unique
  `specificityRank` for every custom namespace — an integer position in your account's specificity order,
  used to break a tie when a caller holds two scope dimensions at once during `basedOn` schema resolution
  (see below). `PUT /v1/namespaces/{namespace}` accepts it too; omit to leave it unchanged.
- **`userId`/`scope` selectors on document lookup.** `GET`/`POST /v1/documents/lookup` accept `userId`
  and `scope` (root API key only) to resolve the looked-up type's schema as a specific owner would,
  mirroring the selector already on `GET /v1/schemas?recordType=`.
- **`externalId` on search hits.** `POST /v1/search` results and `POST /v1/rag` citations now carry the
  matched item's `externalId` alongside `documentId`, so you can correlate a hit back to your own record
  identity without a follow-up lookup. Null when the item was ingested without one, or when it was
  indexed before this field existed and hasn't been updated or reindexed since.
- **`hasMore` on search responses.** `POST /v1/search` now returns an explicit `hasMore` boolean — true
  when more matching results are available past this page, false once you've reached the last page or
  the `offset` maximum (200) — so you no longer need to infer it yourself from `totalResults`, which
  reports an approximate matching-pool size and is not a reliable paging signal on its own.

### Changed

- **`POST /v1/search` `limit` now honors its full advertised range (1–100).** Previously a `limit` above
  50 was silently capped to 50 with no error and no signal that results were incomplete, even though the
  documented maximum was always 100. Requests with `limit` in 51–100 now return up to that many results,
  matching the OpenAPI contract. Pair with the new `hasMore` field to detect when more results remain.
- **Search-index status docs clarify semantic-search timing.** The `indexStatus` description on record
  and document responses now states plainly that `INDEXED` means keyword (TEXT) matching is immediate,
  while the semantic (vector) index is eventually consistent for queries — typically queryable a second
  or two later, longer under heavy indexing load. A HYBRID or RAG query that shares keywords with a
  freshly indexed item still surfaces it immediately via the keyword leg; a query that can only match it
  semantically (a `mode: SEMANTIC` search, or a HYBRID/RAG query sharing no words with the item) may not
  return it for those first few seconds. No behavior changed; this documents an existing, previously
  unstated timing characteristic.
- **`textScore` in TEXT mode is no longer always `0`.** `POST /v1/search`'s TEXT-mode results now carry a
  real, descending-by-relevance `textScore` for each hit (previously hardcoded to `0` for every TEXT-mode
  result, which also made the keyword-relevance guidance surfaced by AI-agent clients spuriously trigger
  on every non-empty TEXT-mode search). It reflects the result's rank, not a normalized BM25 magnitude —
  treat it as meaningful for ordering within one response, not as a value comparable across requests or
  against HYBRID/SEMANTIC scores. `/v1/rag`'s `RagSearchResult.textScore` carries the same clarification.
- **`recordType` resolution now shadows by ownership instead of failing loud on cross-owner ambiguity.**
  `GET /v1/schemas?recordType=`, `POST /v1/records`/`POST /v1/documents` by `typeName` alone, and the
  record/document lookup-by-field endpoints resolve a same-named type to the caller's own `basedOn`
  variant when one exists, otherwise the shared base — replacing the `400 AMBIGUOUS_RECORD_TYPE` these
  endpoints returned when more than one owner had defined the type name (0.36.0). That errorCode is now
  reserved for a should-be-impossible data-integrity state, not a normal multi-owner situation.
- **Creating a second schema with an already-used `typeName` now requires `basedOn`.** Previously any
  owner could freely define a schema under a name another owner already used, with no relationship
  between the two. A create that omits `basedOn` when the name already exists is now rejected with a
  `400`; the first schema under a name must additionally be created by a root/unscoped credential with
  no `userId`/`scopes` (it becomes that name's shared base). This is a breaking change for a caller that
  relied on same-name schemas coexisting with no declared relationship.

## 0.36.0 — 2026-07-23

### Added

- **`requestId` and `errorCode` on activity-log entries.** Each `GET /v1/admin/logs` entry carries
  the call's `requestId` — the same id returned in an error response body, and the one to quote to
  support. A failure rejected with a typed code also carries that `errorCode`: `RATE_LIMITED`,
  `SUBSCRIPTION_LIMIT_EXCEEDED`, `INSUFFICIENT_BALANCE`, `RESOURCE_IN_USE`, `VERSION_CONFLICT`, or
  `SESSION_REFRESH_REQUIRED`. Request and response bodies are never logged, so a failure carrying
  only a message reports no `errorCode`.
- **Inference error responses carry an `errorCode`.** A `402` from `/v1/chat`, `/v1/rag`, or
  `/v1/documents/{id}/ask` now includes the typed code in its body, so you can branch on the cause —
  `INSUFFICIENT_BALANCE` (top up your pre-paid balance) versus `SUBSCRIPTION_LIMIT_EXCEEDED` (upgrade
  your plan or raise your cap) — without matching the message text.
- **`indexFailure` on record and document responses.** Present when `indexStatus` is `FAILED`, and
  absent otherwise. It carries a stable `code` you can branch on and a human-readable `message`
  suitable for showing to an end user:
  - `SOURCE_UNAVAILABLE` — the underlying item could not be loaded and may have been deleted.
  - `TEXT_INDEX_FAILED` — keyword indexing failed; the content may still be findable by semantic search.
  - `EMBEDDING_FAILED` — semantic indexing failed; the content may still be findable by keyword search.
  - `INDEXING_FAILED` — no index leg is serving this content, so it is not findable by search at all.
  - `VECTOR_LIMIT_EXCEEDED` — your vector storage limit was reached, so semantic indexing was skipped;
    keyword search is still serving this content.
  - `INTERNAL` — an error on our side; retry, and contact support if it persists.

  Branch on `code`, not on `message` — the wording may change between releases. Several codes mean
  the content is still partly findable, which is the practical difference between "retry this" and
  "this one needs attention".
- **`indexFailure` on the `record.failed` and `document.failed` webhook payloads**, in the envelope's
  `data` block, with the same `code` and `message`.
- **`AMBIGUOUS_RECORD_TYPE` errorCode.** `GET /v1/schemas?recordType=`, `POST /v1/records` by
  `typeName` alone, and the record/document lookup-by-field endpoints now return a `400` with this
  errorCode when more than one schema in the context shares that type name under different owners,
  instead of guessing one. Resolve by `id` (schemas) or `schemaId` (records) instead.

### Changed

- **Every number must fall within the signed 64-bit range**, `-9223372036854775808` to
  `9223372036854775807` — whole or fractional, in any field, whether or not your schema declares it,
  and in a search request body as well as a record or document payload. A value outside the range is
  refused with a `400` naming the field, as are values carrying more than 38 significant digits,
  magnitudes below roughly `1e-130`, and values that are not finite. Send large whole numbers as
  strings: a field declared as `string` stores them exactly and supports exact-match lookup.

  **A record written before this release may hold an out-of-range value.** A whole number beyond the
  64-bit range was lost at write — the create returned `201` and echoed the value back, but the record
  reads back as not found and is absent from lists. A value written in exponent or decimal notation
  was stored, but a field your schema declares as `number` returns it as a string rather than a
  number. Updating either is refused with a `400` until the field is brought into range or changed to
  a string.
- **Ownership placement is authorized against a single scope clause.** A create or update that sets
  `scopes` succeeds only if **one** clause of the credential permits the operation, matches the
  resulting ownership, and — on update — is confined to every namespace the change touches, **including
  one it removes**. Removing a label moves the item out of that compartment and widens who can read it,
  so it is authorized exactly like adding one: a credential with no grant over a namespace can neither
  add nor clear a label in it.

  `scopes` on a `PUT` is a complete declaration, so a client that round-trips an item re-sends labels
  it did not change. If one of those is in a namespace the granting clause does not cover, the `PUT`
  is rejected with a `403` naming the namespace. Send only the labels the credential is scoped for,
  or use `PATCH`.
- **`userId` is authorized as a placement, on create as well as update.** A credential may attribute
  an item to a user other than its own only if the clause authorizing the write constrains the user
  dimension. If a credential now returns a `403`, list the user ids it may write in that clause's
  `userId` values — do not remove its `dataScope`, which would grant it strictly more.
- **A credential with a `dataScope` but no `identity` must state ownership on create.** Omitting
  `scopes` is refused rather than producing an account-wide item. To create account-wide items
  deliberately, include `null` in the `dataScope` value list.
- **Access-profile identity overrides are authorized like scopes.** Setting `identityOverrides` on a
  profile is subject to the same authority check as `scopes` and `roleId`, even when the request body
  contains *only* `identityOverrides`. A scoped credential may set an override only to an identity
  value it holds itself (a `403` otherwise); a root key's override values must reference entities that
  exist in your account (a `400` naming the value otherwise).
- **An idempotent create returns the existing item only if your credential can read it.** A `POST` that
  collides with an existing item by `externalId` (or, for folders, by slug) returns that item — `200`
  with `created: false` — only when a single clause of your credential permits reading it *and* matches
  its ownership. A credential that can create but not read the colliding item — or that holds a read
  grant only on a *different* resource or namespace — now receives the uniform `already in use` `400`
  instead of the item's id, ownership, and contents, so a create grant can no longer reveal items in
  compartments you cannot read. This applies uniformly to records, documents, folders, identity
  entities, schemas, users, roles, and access profiles, and to the file upload-init re-issue — for a
  role or access profile the read grant is `profiles:r` (a create-only credential colliding on an
  existing `roleId`/`principalId` receives `already exists` rather than the existing scopes or grant).
  Full-authority API keys are unchanged.
- **Referencing a folder requires read access to it.** Creating a record or document with a `folderId`,
  or a sub-folder with a `parentFolderId`, now requires a single clause of your credential to grant
  `folders:r` and match that folder's ownership. Previously any clause whose `dataScope` matched the
  folder was accepted — even a grant on a different resource, or one with an empty `dataScope` — so a
  credential that could not read a folder could still file into it and probe whether it exists. A folder
  your credential cannot read now returns the uniform `Folder not found` `400`, the same response as a
  folder that does not exist. Filing into your context's default folder (omitting `folderId`) is
  unchanged, and full-authority API keys are unaffected.
- **A qualifier is rejected on an op that doesn't correlate it.** `allowed_actions` entries in the
  `resource:ops:qualifier` form correlate their qualifier on two independent axes: `records`/`entities`
  correlate it for **every** op (c/r/u/d/s — qualified by record type / namespace); `documents`/`users`
  correlate it **only for the `s` (sensitive-reveal) op** (qualified by record type). An entry whose
  qualifier is inert on **every** op it names — e.g. `folders:c:bar`, `schemas:r:baz`, or `documents:r:foo`
  (read has no qualifier axis on documents) — was previously accepted at authoring but silently ignored
  at read/write time, granting the unqualified action on **every** item, not the named subset.
  `POST /v1/auth/token`, and access-profile/role authoring, now reject such an entry with a `400` naming
  the resource and op(s). **Remediation depends on which op(s) are inert — read carefully, this is not
  always "drop the qualifier":**
  - `folders:c:bar`, `schemas:r:baz` (resource has no qualifier axis at all): drop the qualifier — no
    capability is lost, it was never narrowing anything.
  - `documents:r:foo`, `users:c:foo` (op has no qualifier axis on this resource, but `s` does): drop the
    qualifier from this entry, but if you intended to narrow **sensitive-field reveal** specifically,
    author a **separate** `documents:s:foo` / `users:s:foo` entry instead — do not simply widen a
    sensitive-reveal grant to match the (already-unrestricted) read grant.
  - `documents:rs:foo`, `users:crs:foo` (a **mixed** entry — `s` correlates the qualifier here, the other
    op(s) don't): split it into two entries, e.g. `documents:r` + `documents:s:foo` — the combined form
    can't express "unrestricted read, reveal-restricted-to-foo" with one qualifier segment, and is
    rejected rather than silently doing the wrong thing for one of the two ops.
  This validation runs at authoring only: a token or stored access-profile/role scope minted before this
  release that already carries a rejected-shape entry keeps working exactly as before. If you have one,
  re-author it per the remediation above — check whether any of its ops were `s` before deciding a
  qualifier is safe to drop.

### Fixed

- **The activity-log `resource` filter accepts the identity surfaces.** `GET /v1/admin/logs` filters
  on `entities` and `namespaces`, which have been accepted since 0.35.0 but were not listed among the
  documented values, so there was no way to discover that the identity surface is filterable at all.
  `clients` and `orgs` remain accepted, and match log rows written before those surfaces were folded
  into `entities`.
- **`requestId` identifies a single call.** One `requestId` could be repeated across many different
  calls, in both error responses and activity-log entries, so quoting it to support did not identify
  the request. Each call now reports its own.
- **Activity-log entries report the app context the call actually ran in.** An entry could carry the
  context of an earlier call, so filtering by `contextId` could return calls that never ran in that
  context.
- **Ownership parents are validated on update.** Updating an item to reference a non-existent entity
  in an entity-backed namespace fails with a `400` naming the missing parent, matching the
  create-time validation.
- **The bootstrap CLI's own credential can complete an idempotent create-or-get on retry.** Per the
  read-requirement described above, re-running `vectros bootstrap` (or `--rotate`) against an
  already-provisioned tenant collided on the existing user/entity and received `already in use`
  instead of the existing record, so a bootstrap re-run that used to converge could fail. The
  bootstrap token now also carries the paired read scope on the surfaces it creates.

## 0.35.0 — 2026-07-19

**One ownership vocabulary.** Organizations and clients are no longer special-cased types with their
own endpoints, fields, and scopes — they are ordinary namespaces alongside the ones you define. The
same endpoints that serve your `team` or `project` entities now serve `org` and `client`, and
everything that used to speak `orgId`/`clientId` speaks `scope:<namespace>`.

**This is a breaking release**, and deliberately a clean one: there is no compatibility shim and no
deprecation period, because the alternative was carrying two spellings for two privileged namespaces
forever. Every change is mechanical, and every removed form fails loudly — as a compile error or a
`400` that names its replacement. Nothing about *how* ownership behaves changes: the values, the
matching rules, and the `null` tenant-level opt-in are all exactly as before.

### Added

- **`/v1/entities/{namespace}` — one CRUD surface for every identity entity.** Create, read, update,
  delete, list, look up, and read version history for an entity in any entity-backed namespace —
  including the built-in `org` and `client`. Supports `externalId` idempotent create, `?upsert=true`,
  sensitive-field masking, `?scope=<namespace>:<value>` parent listing, and the full schema field
  lookup surface (`?type=&field=&value=`, plus `POST /v1/entities/{namespace}/lookup` for sensitive
  values) — the same capabilities the per-type endpoints had, now uniform across namespaces.
- **`/v1/namespaces` — declare your own entity-backed namespaces.** Register a namespace with
  `entityBacked: true` and it gains a full identity-entity surface, ownership references that are
  existence-checked on create, and parent listing. Reads are open to any credential; writes require
  a root API key. `org` and `client` are built in and read-only.
- **Ownership parents are validated.** Creating an item scoped to an entity-backed namespace now
  fails with a clear 400 if the referenced entity does not exist in your account, instead of storing
  a dangling reference.

### Changed

Ownership is declared and filtered one way, everywhere:

- **Declare it with `scopes`** — an array of `namespace:value` entries — on records, documents,
  folders, schemas, and uploads. On update the array is the complete declaration: what you omit is
  removed, and `[]` clears ownership. `userId` is unchanged and remains its own field: the user is a
  separate dimension, not a namespace.
- **Read it back from `scopes`** on those same responses and on the webhook envelope.
- **Filter by it with `?scope=<namespace>:<value>`** on the list endpoints, and with
  `"scope": "<namespace>:<value>"` in search and in the RAG `search` block. One entry per query — pair
  it with `?userId=` when you need both dimensions.
- **Bind a credential to it with `scope:<namespace>`** in a token's `dataScope`/`identity` and in an
  access profile's `identityOverrides`; reference it with `${{ self.scope.<namespace> }}`. Grant
  access to it with `entities:<verb>:<namespace>` — mirroring the existing `records:<verb>:<type>`
  grammar. `GET /v1/ping` reports the resulting binding as `dataScope.scopes`.
- **`subjectType` is a plain string**, not a fixed enum, on `ErasureRequest`, `ExportRequest`, and
  read-access-log rows: it takes `user` or any ownership namespace, including one you define. A
  subject kind is your data, not our list.
- **`scopes` is a reserved payload field name**, alongside `userId`/`externalId` — it
  is a first-class top-level field, so it cannot double as a payload key or a schema lookup field.
- **Schemas bind to `entity`, not to `org` or `client`.** A schema's `allowedSurfaces` takes `record`,
  `document`, `user`, or `entity`. Identity entities in *every* namespace — the built-in `org` and
  `client` included, alongside any you register — bind under the single `entity` surface, and the
  schema's `typeName` tells them apart. `allowedSurfaces: ["org"]` is rejected with a 400 naming the
  replacement, and `GET /v1/schemas?surface=` filters on the same set. There cannot be a per-namespace
  bind surface: the list is fixed, so a namespace you register tomorrow would have nowhere to bind.
- **`GET /v1/usage` reports one `identity.entities` line** in place of `identity.orgs` and
  `identity.clients` — the same fold, on the billing side. This also closes a gap: identity-entity
  writes were being metered but were missing from the usage breakdown entirely.
- **A schema reference can point at any entity namespace.** A `reference` field's `targetSurface` takes
  `record`, `document`, `user`, or the name of an identity namespace — `org`, `client`, or one you
  registered, such as `team`. It is no longer a fixed enum, since the namespaces are yours to define.
  Referencing an `org` or a `client` is unchanged; referencing a namespace of your own is new. The
  namespace must already be registered and entity-backed, or the schema is rejected — a reference that
  could never resolve now fails when you define it, rather than on every write against it.
- **More reserved namespace names.** `record`, `document`, and `entity` join `user`, `self`, `tenant`,
  `context`, and `scope` as names a namespace may not take, and `versions` and `lookup` are reserved
  too. The first three would collide with a reference `targetSurface`; the last two with the
  `/v1/entities/{namespace}/...` sub-paths.

### Removed

The dedicated `org`/`client` vocabulary, in favour of the generic forms above. If you are upgrading
from 0.34.0, every one of these is a compile error or a `400` that names its replacement — there is no
silent behaviour change to hunt for:

- `/v1/orgs` and `/v1/clients` (use `/v1/entities/org` and `/v1/entities/client`), and the
  `orgs:<verb>` / `clients:<verb>` action scopes.
- The `org` and `client` schema surfaces (use `entity`), and the `identity.orgs` / `identity.clients`
  sections of `GET /v1/usage` (use `identity.entities`).
- The `orgId` / `clientId` request-body fields, response fields, list filters, lookup `field=` values,
  and search/RAG filters.
- The `orgId` / `clientId` keys in `dataScope`, `identity`, and `identityOverrides`; the
  `${{ self.orgId }}` / `${{ self.clientId }}` placeholders; and `dataScope.orgId` on `/v1/ping`.

One narrowing is deliberately not carried over: `?scope=` takes a single entry, so filtering on two
scope dimensions at once is no longer expressible (`?userId=` plus one `?scope=` still is). Repeated
`?scope=` is additive and may land later.

### Fixed

- **A declared `number` is returned as a number, not a string.** Reading a record,
  document, user, or identity entity returned `"priority": "30"` where it
  should have returned `"priority": 30` — on every read: fetch by id, list, and
  lookup. Nothing needs to be re-saved; your existing data returns the declared
  type immediately.

  If you worked around this by parsing the string form, you can drop the
  workaround. **In Java it must go:** code that cast the value to `String` will
  now fail against a number.

- **Updating an item no longer fails on a number field you did not send.**
  Renaming a record, archiving it, moving it to another folder, or changing its
  owner could be rejected with `400 Field 'priority' must be a Number` even though
  the request never mentioned `priority`. Sending a string for a declared `number`
  is still rejected, as before.

- **Version history returns declared numbers as numbers.** Entries from
  `GET /v1/records/{id}/versions` (and the document, user, and entity
  equivalents) could carry the string form of a number field inside
  `previousContent` and `changedFields` for history written before this
  release. All entries — old and new — now serve the declared types. Values are
  typed against the item's current schema; an entry written under a schema
  whose field types have since changed reports its values in the current types.

- **Re-pointing a document to a compatible schema works.** A `PATCH` that
  changes a document's `schemaId` to a schema declaring the same field types
  (the common v1-to-v2 migration) was rejected with a `400` on an untouched
  number field. It now succeeds. Re-pointing to a schema that declares
  DIFFERENT types for stored fields is validated honestly: include the
  re-typed values in the same request, or the response names the fields to fix.

- **Identical re-applied writes are no-ops again.** Re-sending an unchanged
  item with `?upsert=true`, or re-applying the same update, could bump the
  version, write an audit entry, and re-index — every time — when the payload
  contained a declared `number`. An unchanged write is now recognized as
  unchanged: no version bump, no audit entry, no re-index, no write fee.

- **Search indexing status no longer sticks in `PENDING_INDEX`.** An update to
  a record with a numeric payload field could leave `indexStatus` reporting
  `PENDING_INDEX` after indexing had in fact completed.

- **A storage outage can no longer truncate a large item.** For items whose
  payload is stored externally (large payloads), an internal storage failure
  during an update, upsert, or re-upload could silently persist only the small
  indexed subset of the payload — permanently losing the rest. Such writes now
  fail whole with a `500` and leave the stored item untouched; retry when the
  incident clears. Reads are unaffected: they keep returning the indexed subset
  with `payloadExternalized: true` until the payload is reachable again.

## 0.34.0 — 2026-07-10

Custom ownership scopes: organize records, documents, and folders under your own
namespaces — teams, projects, departments, anything — and confine tokens, lists,
and search to them, exactly like the built-in org and client scopes.

### Added

- **`scopes` on create — namespaced ownership values.** `POST /v1/records`, `POST /v1/documents`,
  `POST /v1/documents/upload` (file uploads), and `POST /v1/folders` accept a `scopes` array of
  `<namespace>:<value>` entries (e.g.
  `group:eng-team`, `project:apollo`). A namespace is 2–32 characters, starts with a lowercase
  letter, and may contain lowercase letters, digits, `_`, and `-`; `org` and `client` are the
  built-ins, and a handful of reserved words (`user`, `self`, `tenant`, `context`, `scope`) are
  rejected. An item carries up to **two** scope values alongside its owning user. The values you
  select must come from the credential's own identity, and the resulting ownership must still be
  readable under the credential's `data_scope` (400 otherwise). Omitting `scopes` keeps today's
  behavior — the credential's full identity is stamped. An empty array (`[]`) creates a
  **private, user-owned item** with no shared scopes; it requires a user-carrying identity.
- **`scopes` read-back everywhere.** Record, document, and folder responses — and their webhook
  envelopes — now include the canonical `scopes` list. The existing `orgId`/`clientId` response
  fields are unchanged.
- **`scope` filter on lists, search, and RAG.** Record and document lists accept
  `?scope=<namespace>:<value>`; search and RAG requests accept the same value in a `scope` field.
  For the built-ins, `scope=org:<id>` / `scope=client:<id>` are equivalent to the existing
  `orgId`/`clientId` filters (sending both forms with different values is a 400).
- **`scope:<namespace>` keys in `data_scope`.** Scoped tokens, scoped keys, and access profiles
  can now confine a credential by any custom namespace — per-namespace value lists with the same
  matching rules as the built-ins, including the explicit `null` opt-in for scope-less items.
  Access-profile `identityOverrides` accept the same namespaced keys (at most two scope
  namespaces per identity).
- **Record expiry with `expiresAt` (auto-delete).** `POST`/`PUT /v1/records` accept an optional
  `expiresAt` (ISO-8601 UTC timestamp); the record is automatically deleted at (or shortly after)
  that time — removed from search and storage, the same as an explicit delete. It requires the
  record's schema to opt in with `capabilities.ttlEligible: true` (otherwise the request is
  rejected), and must be at least 10 minutes in the future. Omit it to leave a record's expiry
  unchanged; records have no expiry by default. Record responses echo `expiresAt` when set. In this
  release an expiry can be set or extended but not removed once set.
- **`payloadPartial` on list/lookup responses.** When a large record's or document's payload is
  stored externally, a list or lookup response returns only the indexed projection and now sets
  `payloadPartial: true` so you can tell the payload in hand is incomplete (distinct from
  `payloadExternalized`, which is also true on a by-id read that returned the full payload). Fetch
  the full payload with a by-id `GET` or `includePayload=true`, and use `PATCH` (not `PUT`) to
  update such a record without clearing the omitted fields.

### Changed

- **Canonical scope keys on read-back.** `orgId` and `clientId` remain accepted wherever you
  author a `data_scope` or identity, as before — but stored and minted credentials now report
  those dimensions canonically as `scope:org` / `scope:client` (the `userId` key is unchanged).
  Treat the authored form as write-only sugar; read the canonical form.
- **Record `status` is now a lifecycle: `ACTIVE` or `ARCHIVED`.** `POST`/`PUT`/`PATCH /v1/records`
  accept only `ACTIVE` (the default) or `ARCHIVED` for `status` (any other value is a 400).
  `ARCHIVED` retracts a record from search and recall (`POST /v1/search` and RAG) while keeping it
  stored, retrievable by id, findable by structured-field lookup, and returned by `GET /v1/records` —
  set `status` back to `ACTIVE` to re-index and restore. This matches how documents' lifecycle already
  works, and is the recommended way to retire a record from search without deleting it. (Previously
  `status` was a free-form label with no effect on search.)
- **Document search filters are now limited to structured fields.** A document's free-text payload
  values are no longer indexed as exact-match search filters; only schema-declared `filterable` fields
  and short scalar values (≤256 bytes) become `?filters=` targets. Free text remains fully full-text
  searchable (via the document body, and via schema-declared `searchable` fields). This prevents a
  large free-text field from silently breaking a document's indexing.
- **`PUT` is guarded against silently clearing externally-stored fields.** For a large record or
  document whose payload is stored externally, a list/lookup response returns only the indexed
  projection — so a `PUT` built from one would omit (and therefore clear) the stored fields it never
  saw. Such a `PUT` is now rejected with a clear error naming the fields that would be cleared. Send
  those fields explicitly, use `PATCH` (which preserves omitted fields), or pass `?allowClear=true`
  to confirm a full replacement. `PATCH` semantics are unchanged.

- **Scope `allowed_actions` must use the compact `resource:ops` form.** When you author an access
  profile, role, or scoped token, each `allowed_actions` entry must be `*`, the compact
  `resource:ops[:type]` form (e.g. `records:cru`, `documents:r`, `search:r`, `keys:crd`,
  `profiles:cru`), or the literal `create_own_scoped_key`. Bare verbs (`read`, `write`, `delete`)
  and the older `admin:keys` / `admin:profiles` shorthand are **no longer accepted**: they matched
  no resource at runtime, so a credential authored with them was silently granted nothing. They are
  now rejected when you save, so the mistake surfaces immediately. The `s` letter inside the compact
  form still grants sensitive-field reveal for a record type (e.g. `records:rs:patient`).
- **Scope `data_scope` honors the public `userId` ownership key.** A `data_scope` may key on
  `userId`, `orgId`, or `clientId`. Previously a filter keyed on `userId` was silently ignored — a
  credential confined that way matched no records, including its own; it now scopes correctly to the
  named user's records. An unrecognized ownership key is rejected when you save, instead of being
  stored inert.

### Fixed

- **Re-indexing no longer drops documents whose extracted text was discarded.** A
  `storeText: false` file document that was re-indexed after its text had been discarded
  previously fell out of search results silently; the index now re-extracts from your original
  upload transparently. The retention contract is unchanged — the text remains unretrievable via
  `/text` and `/ask`.
- **Authoring a `data_scope` that names both an alias and its canonical form** (e.g. `orgId`
  and `scope:org` with different values) now returns a clear 400 instead of a server error.
- **A document with too much filterable metadata now fails fast at ingest instead of silently.**
  Previously a document whose filterable fields exceeded the search engine's per-item limit could be
  accepted but never become searchable, with no signal. Ingest now rejects it with a clear 400 naming
  the oversized fields, so you can shorten them, mark them non-filterable, or move the text into the
  document body.
- **A corrected re-ingest now actually re-applies its metadata.** Re-ingesting a document or record
  (or editing a filterable field) previously re-indexed against the values captured at first ingest, so
  a fix to a filter field never took effect; it now re-reads the current values on every re-index.

## 0.33.0 — 2026-07-05

Control whether a file's extracted text is retained, and rely on retention
behavior that finally matches its documentation.

### Added

- **`storeText` on the file-upload request — choose text retention at upload time.** File uploads
  (`POST /v1/documents/upload`) now accept `storeText`. The default (`true`) retains the text
  extracted from your file: it stays retrievable via `GET /v1/documents/{id}/text` and powers
  `POST /v1/documents/{id}/ask`. Set `false` to discard the extracted text once indexing
  completes — search results and the original-file download are unaffected, but `/text` returns
  404 and `/ask` returns 409 for that document. The choice is fixed at ingest: it cannot be
  changed later, and a re-upload keeps the original choice. Previously the flag existed only on
  document responses and could not be set on uploads at all.

### Changed

- **Text-ingested documents always retain their body, and it is always metered.** `storeText` is
  no longer part of the text-ingest request (`POST /v1/documents`): the ingested body is the
  document, is always retrievable via `/text`, and now always counts toward text-storage usage.
  Requests that still send the field are accepted and the value ignored. Previously a
  `storeText: false` text document stored fully retrievable text without being metered for it.
- **`storeText` is immutable after ingest.** `PATCH /v1/documents/{id}` requests naming
  `storeText` are now rejected with 400 (previously accepted). Retention is decided when the
  document is created.
- **`/ask` availability is now determined by actual text presence.** Documents whose text exists
  can always be interrogated (including text documents created under the old opt-in flag), and
  documents whose extracted text was discarded return an actionable 409. Previously the guard
  keyed on the stored flag and rejected some documents whose text was fully available.

### Fixed

- The `/text` endpoint, `/ask` 409, and document-response `storeText` descriptions now describe
  the implemented behavior exactly, including how documents created before this release report
  the flag.

## 0.32.0 — 2026-07-03

Soft-retract documents, and re-index a file document by re-uploading it.

### Added

- **Document lifecycle `status` — archive and restore without deleting.** Documents now carry a
  caller-settable `status` of `ACTIVE` (the default) or `ARCHIVED`. Setting it to `ARCHIVED`
  soft-retracts a document — it is pulled from search and recall but kept and fully retrievable — and
  setting it back to `ACTIVE` restores it. This is the documents analog of the record lifecycle
  `status`, so you can model a review/retirement workflow (or a reversible delete) without destroying
  content. Requires the `documents:u` scope.
- **File-backed documents re-index when you re-upload them.** Re-initiating a file upload with the same
  `externalId` re-issues a presigned URL to the existing document; uploading new bytes now re-extracts
  the text and re-indexes the document, so search reflects the new content. Previously a re-upload
  replaced the stored file but its searchable content did not change.

### Changed

- **Document responses split lifecycle state from processing state.** The document response `status`
  field now reports the lifecycle state (`ACTIVE`/`ARCHIVED`, above); the extraction/indexing state
  (`PENDING_UPLOAD`, `EXTRACTING`, `PENDING_INDEX`, `INDEXED`, `SKIPPED`, `STORED`, `FAILED`) moves to a
  new `indexStatus` field — matching how records already separate the two. If you read a document's
  `status` expecting `INDEXED`, read `indexStatus` instead.
- **Re-uploading over an existing document requires the `documents:u` scope.** A re-upload overwrites
  (and now re-indexes) the document's body, so it is treated as an update: creating a new document still
  requires `documents:c`, but re-uploading over an existing one requires `documents:u`. A create-only
  credential can still create new documents but can no longer overwrite an existing document's file.

## 0.31.0 — 2026-06-29

Tell a created record from a returned one, and overwrite by `externalId` on purpose.

### Added

- **`created` flag on every create response.** Creating a record, document, schema, user,
  organization, client, app context, folder, role, or access profile now returns a `created`
  boolean: `true` when a new entity was created, `false` when one with the same identity key
  (`externalId`, `typeName`, `contextId`, slug, `roleId`, or `principalId`) already existed and was
  returned. Previously the two outcomes were indistinguishable, so a re-create over changed content
  looked like it succeeded even though the submitted fields were not applied. The HTTP status now
  mirrors the flag (see Changed).
- **`?upsert=true` on every create endpoint — explicit overwrite-by-identity-key.** By default a
  create is still idempotent (an existing entity is returned unchanged). Pass `?upsert=true` to
  instead apply the submitted fields to the existing entity and bump its version — the first-class
  way to sync changed content without a separate fetch-then-update. The immutable identity and
  ownership fields (`externalId`, `schemaId`/`typeName`, owner) are never changed, and a re-applied
  upsert whose content already matches is a no-op (no version bump). Upsert requires the resource's
  **update** scope (e.g. `records:u:<type>`) in addition to its create scope, so a create-only
  credential cannot overwrite through the flag.

### Changed

- **Idempotent create now returns `200 OK`, not `201 Created`.** When a create returns an existing
  entity (same identity key) it now responds `200`; a genuinely new entity still responds `201`.
  This makes created-vs-returned visible at the HTTP layer, consistent across all create endpoints
  (it matches what app-context create already did). Clients that treat any `2xx` as success are
  unaffected; a client that strictly asserted `201` on a re-applied create will now see `200` —
  which is the created-vs-existing signal, not an error. Read the `created` field for a
  transport-independent check.

## 0.30.0 — 2026-06-26

Search by document type, clearer rate-limit signals, and usage-report read metering.

### Added

- **Document-type search facet.** `typeName` on `POST /v1/search` (and the RAG search block)
  now applies to **documents as well as records** — scope a relevance search to a single
  schema type across either content type. On its own it narrows both documents and records to
  that type; combine it with `contentTypes` to narrow within one (for example
  `contentTypes: ["documents"]` with `typeName: "runbook"` searches only runbook documents).
- **Rate-limit response headers.** A `429` (rate-limited) response now carries `Retry-After`
  (seconds until the limit window resets) plus `X-RateLimit-Limit` and `X-RateLimit-Remaining`,
  so clients can pace and retry intelligently instead of blind-retrying. The `429` body now
  carries an `errorCode` of `"RATE_LIMITED"`.
- **Rate-limit documentation.** `429` is now documented across the rate-limited write and
  search operations in the API reference, and a new rate-limits guide covers the per-plan
  limits, what counts toward them, and recommended backoff.
- **Usage report — read metering.** The usage report (`GET /v1/usage`) gains a `reads` section
  (a per-call axis and a data-out/egress axis, each with your plan's allowance and any overage)
  plus `reads` and `dataOut` lines in the credit breakdown.

### Changed

- **`typeName` is no longer record-only.** Previously `typeName` implicitly restricted a search
  to records; it now filters whichever content types are in scope. A search that sent `typeName`
  **without** `contentTypes` and relied on getting records only will now also return matching
  documents — pass `contentTypes: ["records"]` to keep the prior behavior.

### Notes

- **Existing documents need reindexing for the `typeName` facet.** Documents ingested before
  this release do not carry the type index key and will not match a `typeName` filter until they
  are reindexed (re-ingested or updated). New and updated documents pick it up automatically;
  records are unaffected.

## 0.29.9 — 2026-06-25

A record or document with no indexable text now reports a clear `SKIPPED`
index status instead of `FAILED`.

### Added

- **`SKIPPED` index status** — a record (`indexStatus`) or document (`status`)
  saved with no searchable text now resolves to `SKIPPED`: it is stored and
  retrievable but was not added to the search index, and this is not an error.
  Populate a searchable field (or re-ingest with extractable text) to index it.
  Previously such items reported `FAILED`.

## 0.29.8 — 2026-06-24

Documentation — **no API or wire changes**. Each SDK now ships a curated,
hand-maintained README in place of generated or outdated content.

### Changed

- **READMEs** for the TypeScript, Python, and Java SDKs are now consistent,
  customer-focused, and verified against the generated client surface,
  correcting earlier TypeScript examples that used outdated method names
  (hybrid search is `client.search.content(...)`; document ingestion is
  `client.documents.ingestDocument(...)`).

## 0.29.7 — 2026-06-24

Licensing correction — **no API or wire changes**. The SDKs are now released
under **Apache License 2.0**, unified with the rest of the Vectros open-source
artifacts, and every package and source mirror now ships the full `LICENSE`
file. (0.29.6 declared MIT but shipped no `LICENSE` file; that version remains
available under MIT on the package registries.)

### Changed

- **License → Apache-2.0** for the TypeScript (`@vectros-ai/sdk`), Python
  (`vectros`), and Java (`ai.vectros:vectros-sdk`) SDKs. The `LICENSE` file is
  now included in each published package and GitHub source mirror.

## 0.29.6 — 2026-06-21

Initial public release of the Vectros SDK — a typed client for the Vectros
API, available for **TypeScript**, **Python**, and **Java**, with the
same surface and wire contract verified across all three.

### Added

- **Structured records** — create, read, update (full and partial `PATCH`),
  delete, and look records up by indexed field, with range and prefix lookups
  and caller-controlled ordering.
- **Documents & folders** — ingest, organize, retrieve, and look up documents by
  field; folder listing and a filter grammar for search.
- **Schemas** — define and evolve record/document schemas, with version history.
- **Hybrid search & in-perimeter RAG** — vector + keyword search and grounded
  document Q&A over your indexed corpus.
- **Inference** — region-aware model invocation with per-tenant residency
  controls.
- **Identity & access** — manage clients, organizations, and users; mint and
  revoke scoped credentials; define least-privilege access profiles and roles.
- **Consistent response envelopes** — paginated list endpoints return a uniform
  `{ data, nextCursor }` shape with cursor-based paging.
- **Audit & version history** read surfaces for records, documents, and schemas.
