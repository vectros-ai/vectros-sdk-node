# Reference
## Auth
<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getJwks</a>() -> Vectros.JwksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the platform's JWT signing public key in RFC 7517 JWKS format. Use it with any JWKS-aware JWT library to verify `inv_*` invite tokens, `st_*` scoped tokens, and other platform-signed tokens locally, without calling back to the API for each verification. The response carries a one-hour `Cache-Control`, so cache it and re-fetch roughly hourly rather than on every verification. The `kid` value changes when the key rotates; re-fetch this document whenever you encounter a token signed with an unknown `kid`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getJwks();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAccessLog</a>({ ...params }) -> Vectros.ReadAccessLogPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of per-subject PHI read-access rows: who read which subject's PHI, when, against which resource, and whether any sensitive value was actually revealed in plaintext. Metadata only — never the PHI itself. Rows exist only where read-access logging is enabled. Provide at least one query axis: a subject (`subjectType` + `subjectId`) within a `contextId` for the primary accounting query; `resourceType` + `resourceId` within a `contextId` for 'who read this resource' (both are required for that axis: rows are keyed by the pair, so `resourceId` alone matches nothing); `callerKeyId` for 'what did this credential read' (account-wide forensic); or `contextId` alone to enumerate a whole context. `from`/`to` bound the time window. Results are scoped to your account, derived from your token — never from input. Requires the `access-log:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAccessLog({
    subjectType: "user",
    subjectId: "user_abc123",
    contextId: "ctx_intake",
    action: "read",
    callerKeyId: "key_abc123",
    resourceType: "intake_form",
    resourceId: "rec_456",
    actingViaKind: "mcp-connector"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAccessLogRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listScopedKeys</a>() -> Vectros.ScopedKeyPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists your scoped API keys (`ssk_*`) in your credential's own environment — a live key lists live keys, a test key lists test keys. A credential confined to one app context sees only that context's keys. Revoked keys are excluded. Requires the `keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listScopedKeys();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createScopedKey</a>({ ...params }) -> Vectros.ScopedKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a scoped API key (an `ssk_*` secret) that inherits its permissions from an existing access profile in your account. The call is idempotent on the combination of tenant, context, user, and key name: re-issuing the same request returns the existing key WITHOUT re-disclosing its raw secret. The raw key is returned ONLY in this response — store it securely, as it cannot be retrieved again. Requires the `keys:c` scope. If you use a scoped credential, `keys:c` alone is not sufficient: because the minted key is durably bound to the profile you name, the profile's effective scopes may not exceed your own, and you may only mint against a profile whose `identityOverrides` values your own identity holds. Minting a key bound to your OWN principal needs nothing further; minting one bound to a DIFFERENT principal additionally requires the `delegate-mint` capability (`granted_capabilities`) on your credential — without it the request is refused. A root API key (`sk_`) is exempt from all three bounds. The profile you name must be `active` AND the user you name must not be `SUSPENDED`: either is refused with `409`, and no root exemption applies to that. Both refusals stop ISSUANCE only. Suspending the profile or the user additionally stops credentials already bound to it, within about five minutes. A `PENDING` user is fine.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createScopedKey({
    keyName: "research-bot production",
    tenantId: "ten_live_xxx",
    contextId: "myapp",
    userId: "alice-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateScopedKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getScopedKey</a>({ ...params }) -> Vectros.ScopedKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the metadata for a single scoped API key. The raw secret is NOT included — it is only ever returned once, when the key is first created. Requires the `keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getScopedKey({
    keyId: "keyId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetScopedKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">revokeScopedKey</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revokes a scoped API key. Its status changes to `revoked` and it stops working within about 5 minutes, the maximum time authorization is cached. Revocation is permanent. Requires the `keys:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.revokeScopedKey({
    keyId: "keyId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RevokeScopedKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAdminLogs</a>({ ...params }) -> Vectros.AdminLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns recent API call logs for your account. Each entry represents one API request; request and response bodies are never logged. The window from `startTime` to `endTime` may span at most 7 days (a longer one is refused with a 400), and a tenant may have at most 2 log searches in progress at a time, counted separately for live and test, (a third is refused with a 429 and a `Retry-After` header, and while that limit cannot be checked a search answers 503 and runs nothing). A search that does not finish in time is stopped and answers 400 with `errorCode` `LOG_SEARCH_TIMED_OUT`: narrow the window or add a filter. `startTime` and `endTime` must be ISO-8601 UTC (e.g. `2025-01-15T09:00:00Z`); `endTime` defaults to now. Filter by resource, method, key id, or context id, or set `errorsOnly` to see only failures. Results are scoped to your account, derived from your token — never from input. Requires the `logs:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAdminLogs({
    startTime: "startTime",
    resource: "documents",
    method: "POST",
    keyId: "key_abc123",
    contextId: "ctx_intake"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAdminLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listAccessProfiles</a>({ ...params }) -> Vectros.AccessProfilePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the access profiles assigned within the given app context — in effect, who has access to this context and with what scopes. Each profile binds a principal to either a set of inline scopes or a referenced role. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listAccessProfiles({
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListAccessProfilesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createAccessProfile</a>({ ...params }) -> Vectros.AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new access profile under the given app context. This call is idempotent by `principalId`: if a profile with the same `principalId` already exists, the existing profile is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing profile was returned) tells the two apart. To overwrite an existing profile's `scopes`/`roleIds`, `identityOverrides`, `assumable`, and `status` instead of returning it unchanged, set `?upsert=true` (this also requires the `profiles:u` scope, and applies the same `identityOverrides` bounds the update endpoint documents — a scoped credential may not repoint or clear an identity value it does not itself hold). The `principalId` must name a principal that already exists: a `usr_` principal must be a live user in your tenant, so create the user before granting it a profile. A `usr_` id that names no such user is rejected, and no profile is created. `key_` principals are not checked this way. You must provide exactly one of `scopes` (an inline list of scopes) or `roleIds` (references to one or more roles); supplying both, or neither, is rejected. `identityOverrides` is keyed by ownership namespace in `scope:<namespace>` form — `scope:org` and `scope:client` for the reserved namespaces, or any namespace you have registered — and may name at most two; any other key (including the account identifier or `userId`) is rejected. If you use a scoped credential, the profile's effective scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createAccessProfile({
    contextId: "contextId",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateAccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listAppContexts</a>({ ...params }) -> Vectros.AppContextPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the app contexts in your account. Each app context is a namespace that groups the access profiles and roles for one of your applications. Requires the `app-contexts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listAppContexts();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListAppContextsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createAppContext</a>({ ...params }) -> Vectros.AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new app context. This call is idempotent by `contextId`: if an app context with the same `contextId` already exists, the existing app context is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing context was returned) tells the two apart. Fields applied when the context is created: `name` (required), `description`, `companyName`; `readAccessLogDefault` (the PHI read-access-logging context default); the per-principal metering trio (`meteringAxis`, `principalBurstLimit`, `principalUsageCap`, which only take effect for an account with the corresponding feature enabled); `identityProjectionClaims` (requires the platform provisioning capability; see its own field description); `allowSelfErasure` and `selfErasureGraceDays` (end-user account deletion; they also require the provisioning capability); `excludeUntypedFromPersonExport` (person-level exports; the same provisioning requirement); `allowSelfExport`, `selfExportMasksSensitive`, `selfExportReadyEmail`, and `selfExportReadyEmailOptional` (exports people run of their own data; the same provisioning requirement); and `recoveryWindowDays` (how long replaced and deleted copies are kept). An omitted (or null) field is left unset (for `readAccessLogDefault`, no context default: read-access logging is then off unless a schema turns it on). When an existing context is returned, none of the submitted fields are applied and a value that differs from the stored one is not an error: the response shows the stored values. (Sending `identityProjectionClaims` without the provisioning capability is refused either way.) To apply the submitted fields to an existing context instead, set `?upsert=true`, which then also requires the `app-contexts:u` scope. The reserved `contextId` value `vectros-admin` cannot be created through this endpoint; it is provisioned automatically for your account. Requires the `app-contexts:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createAppContext({
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateAppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listRoles</a>({ ...params }) -> Vectros.RolePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the roles defined under the given app context. A role is a reusable, named bundle of scopes that access profiles can reference instead of listing scopes inline. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listRoles({
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListRolesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createRole</a>({ ...params }) -> Vectros.RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new role under the given app context. This call is idempotent by `roleId`: if a role with the same `roleId` already exists, the existing role is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing role was returned) tells the two apart. To overwrite an existing role's `name`/`description`/`scopes`/`assumable` instead of returning it unchanged, set `?upsert=true` (this also requires the `profiles:u` scope). If you use a scoped credential, the role's scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createRole({
    contextId: "contextId",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateRoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAccessProfile</a>({ ...params }) -> Vectros.AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single access profile by its `principalId` within the given app context. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAccessProfile({
    contextId: "contextId",
    principalId: "principalId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">updateAccessProfile</a>({ ...params }) -> Vectros.AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an access profile. This is a partial update: any field you omit (or send as null) keeps its existing value. A profile must reference either inline `scopes` or `roleIds`, never both — so setting `scopes` clears any `roleIds`, and setting `roleIds` clears any inline `scopes`. The `contextId` and `principalId` are immutable. Status changes (for example active to suspended) take effect within about five minutes for scoped API keys; a scoped token already issued keeps working until it expires. If you use a scoped credential, the profile's effective scopes may not exceed your own, and its `identityOverrides` are bounded twice: you may only set a value your own identity holds, and you may only change or clear a value the profile already holds if that value is yours as well. Repointing or clearing another principal's established identity therefore returns 403. A root API key (`sk_`) is exempt. If you set `roleIds`, each must name a role that already exists in this context. Requires the `profiles:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.updateAccessProfile({
    contextId: "contextId",
    principalId: "principalId",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateAccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">deleteAccessProfile</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an access profile. Within about five minutes (the access-profile cache lifetime), token minting for this principal in this context will be denied. If you use a scoped credential and the profile carries `identityOverrides`, you may only delete it when you hold those values yourself — deleting a profile removes its identity, so the same bound applies as when clearing it. A profile with no `identityOverrides` is unaffected, and a root API key (`sk_`) is exempt. Requires the `profiles:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.deleteAccessProfile({
    contextId: "contextId",
    principalId: "principalId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteAccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAppContext</a>({ ...params }) -> Vectros.AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single app context by its `contextId`. Requires the `app-contexts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAppContext({
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">updateAppContext</a>({ ...params }) -> Vectros.AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an app context. This is a partial update: any field you omit (or send as null) keeps its existing value. The `contextId` is immutable and is taken from the URL path, so any `contextId` in the request body is ignored. Patchable fields: `name`, `description`, `companyName`; the per-principal metering trio (`meteringAxis`, `principalBurstLimit`, `principalUsageCap` — only takes effect for an account with the corresponding feature enabled); `readAccessLogDefault` (the PHI read-access-logging context default); `identityProjectionClaims` (requires the platform provisioning capability on top of the ordinary scope below — see its own field description); `allowSelfErasure` and `selfErasureGraceDays` (end-user account deletion; the same provisioning requirement); `excludeUntypedFromPersonExport` (person-level exports; the same provisioning requirement when the value changes); `allowSelfExport`, `selfExportMasksSensitive`, `selfExportReadyEmail`, and `selfExportReadyEmailOptional` (exports people run of their own data; the same provisioning requirement when a value changes); and `recoveryWindowDays` (how long replaced and deleted copies are kept). Requires the `app-contexts:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.updateAppContext({
    contextId: "contextId",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateAppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">deleteAppContext</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an app context and everything in it — every record, document, folder, schema, role, access profile, and trusted-issuer registration belonging to the context. This is irreversible. If users signed in through an issuer registered in the context, its issuerId is retired. Only the same provider can register it again: the same issuer, jwksUri, audience and subClaim. Each user must then be invited again to regain access. The deletion runs asynchronously: the call returns 202 immediately and the context's data drains in the background. Poll the context's `status` field to observe when the teardown completes (`purging` while draining, then `deleted`). To guard against accidental deletion, you must echo the contextId back in the `confirm` query parameter (`?confirm={contextId}`). The reserved `default` and `vectros-admin` contexts cannot be deleted. This operation requires a root API key (one beginning with `sk_`): no scoped credential, not even one with full wildcard (`*`) scope, can trigger this teardown.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.deleteAppContext({
    contextId: "contextId",
    confirm: "confirm"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteAppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getRole</a>({ ...params }) -> Vectros.RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single role by its `roleId` within the given app context. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getRole({
    contextId: "contextId",
    roleId: "roleId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">updateRole</a>({ ...params }) -> Vectros.RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a role. This is a partial update: any field you omit (or send as null) keeps its existing value. The `roleId` and `contextId` are immutable. Scope changes take effect for access profiles that reference this role within about five minutes. If you use a scoped credential, the role's scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.updateRole({
    contextId: "contextId",
    roleId: "roleId",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateRoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">deleteRole</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a role. A role that is still referenced by an access profile, a trigger rule, or an issuer's `selfSignupPolicies` in this app context cannot be deleted: the request is rejected with 409. Reassign or delete those references first, then retry. Requires the `profiles:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.deleteRole({
    contextId: "contextId",
    roleId: "roleId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteRoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAccessProfileVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for an access profile, most recent first. Version history is always recorded for every access profile; there is no setting to turn it off. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAccessProfileVersions({
    contextId: "contextId",
    principalId: "principalId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAccessProfileVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getAppContextDeletionCertificate</a>({ ...params }) -> Vectros.DeletionCertificate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the certificate issued when this app context's deletion completed: identifiers, times and counts only, with a fingerprint you can recompute. Available to your account's root key. A context id that was deleted and later re-created returns the certificate of its most recent completed deletion.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getAppContextDeletionCertificate({
    contextId: "contextId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAppContextDeletionCertificateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getRoleVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for a role, newest first. Version history is always recorded for every role; there is no setting to turn it off. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getRoleVersions({
    contextId: "myapp",
    roleId: "roleId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRoleVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getUsage</a>({ ...params }) -> Vectros.UsageReportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns full usage detail for the requested calendar month, broken down by category (such as search, documents, records and script execution time) with per-category credit estimates and a split between your live and test environments. Defaults to the current month when `year` and `month` are omitted. Requires the `billing:r` scope on scoped tokens; API keys always have access. **A token confined to a single app context sees only that context's usage**: totals, the environment split, and the `contexts` breakdown narrow to it, and the environment your context is not bound to is omitted (`null`), not zeroed. Only a token with cross-context reach sees your full account-wide totals. Two exceptions to the narrowing, since they have no per-context breakdown to narrow to: `reads.calls.used`/`reads.dataOut.bytes` (metered per account, not per context) read as `0` for a confined token rather than a narrowed figure — the corresponding overage-credit charge fields narrow correctly; and `credits.limit` stays your whole plan's ceiling, so `credits.remaining` may overstate the account's true remaining room (`credits.admissionLimit`, `credits.includedCredits` and `credits.overage` are not reported to a confined token). The `execution` section narrows correctly for a confined token, like the other per-context charge fields — but note its credits carry sub-credit remainders forward across your whole account for the period, so compare `execution.creditsMilli` against your account-wide figure rather than recomputing it from one context's `billableMillis`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getUsage({
    contextId: "default"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetUsageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">getIssuer</a>({ ...params }) -> Vectros.IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single registered issuer by issuerId. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context sees only an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key sees every context. An ordinary bootstrap credential that didn't specify a context resolves to the `default` app context specifically, not every context — so this call returns 404 for an issuer registered under any other context unless you re-minted the bootstrap token pinned to that context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.getIssuer({
    issuerId: "auth0-prod"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetIssuerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">updateIssuer</a>({ ...params }) -> Vectros.IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of a registered issuer: `subClaim`, `emailClaim`, `userinfoUri`, `emailVerifiedCheck`, `capturedClaims`, `acceptedIdTokenClientIds`, `authorizedParties`, `restrictedToDomain` (a new non-blank value must already be a VERIFIED domain for your account; an empty string clears it where permitted; see `IssuerUpdateRequest.restrictedToDomain` for the full semantics), `status` (`active`/`suspended` — a registration awaiting verification (`pending_verification`) accepts no status change until it is verified; a suspended registration is not used at token exchange, see `IssuerUpdateRequest.status`), and `selfSignupPolicies`. Fields omitted from the body are left unchanged (partial update). `issuer`, `jwksUri`, `audience`, and `contextId` are trust-anchor / routing-pin fields and are immutable via this route — supplying a value that differs from the current registration is rejected with 400; supplying the current value back is a no-op. Rotating a trust anchor requires deleting and re-registering the issuer, which is itself refused while any user is bound through it. **`subClaim` is identity-determining, not merely cosmetic**: it names which verified JWT claim is read as the federated user's identifier, so changing it on an issuer that already has bound users would silently re-identify (or, under self-signup, orphan) every one of them — changing it is therefore refused once any user has bound through this issuer, the same guard `DELETE` already applies, and is only free before the first real login. Requires a root API key or the bootstrap's provisioning capability, gated identically to every other operation on this surface. A credential confined to one app context may only update an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key may update any issuer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.updateIssuer({
    issuerId: "auth0-prod"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IssuerUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">deleteIssuer</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deregisters a trusted third-party IdP issuer. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context may only deregister an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key may deregister any issuer. Refused if any user account was ever created or matched via this issuer (by a prior self-signup or accepted invite, through `POST /v1/auth/token/exchange`) — that access cannot be silently orphaned. This is unconditional on the affected users' `status`: suspending them first does not lift the refusal. **A bound registration cannot be replaced, self-service, within its own app context**: registering a replacement issuer under a different issuerId in the SAME context also fails, because the context's one-active-issuer claim is released only when THIS registration is deleted. Two real options: suspend this issuer (stops new exchanges immediately) and register a replacement under a DIFFERENT app context — note that targets a different context, so this context's existing users/roles/access profiles are not carried over; or contact support, who can force-release this registration so a replacement may be registered in the SAME context under a new issuerId. **The support path is not a lighter-weight alternative to the first — it PERMANENTLY RETIRES this issuerId and leaves every bound user unable to ever exchange through it again; it does not preserve continuity for them any better than registering under a different context does.** An issuer that has never been used for an exchange (no bound users yet) can always be deregistered.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.deleteIssuer({
    issuerId: "auth0-prod"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteIssuerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listIssuers</a>({ ...params }) -> Vectros.IssuerPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the issuers registered in your tenant. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context sees only the issuers registered in that context; a root API key sees every context. An ordinary bootstrap credential that didn't specify a context resolves to the `default` app context specifically, not every context — so this call returns an empty page for a tenant whose issuers are all registered under a different context unless you re-minted the bootstrap token pinned to that context. Returns a `{data, nextCursor}` envelope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listIssuers();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListIssuersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">registerIssuer</a>({ ...params }) -> Vectros.IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a trusted third-party IdP issuer that BYO-IdP token exchange (`POST /v1/auth/token/exchange`) may accept a `subject_token` from. Requires a root API key or the CLI bootstrap's provisioning capability — never an ordinary grantable scope. A credential authorized only via the provisioning capability may register only against the app context it is bound to; naming a different one returns 403. A root API key is unaffected and may register against any of its contexts. A registration without `restrictedToDomain` is created `pending_verification` with a one-time challenge (`verificationClaim`, `verificationNonce`, `verificationExpiresAt`) and accepts no token until you prove you control the issuer with `POST /v1/auth/issuers/{issuerId}/verify` or, when it cannot be verified with a claim challenge, until Vectros approves it (`POST /v1/auth/issuers/{issuerId}/request-approval`); it claims no `(issuer, audience)` pair until then, so registering never reveals whether another tenant holds one. A registration scoped to an already-verified domain with `restrictedToDomain` is `active` at once. Idempotent by `issuerId` within your tenant. If `issuerId` collides with a registration owned by a different app context than the one you're confined to, the request fails with 400 rather than returning that context's configuration. An app context may have one issuer registration at a time, including one still awaiting verification — delete the existing one first if you need to replace it. One issuer MAY serve several contexts, each via its own registration row with a distinct `audience`. Optionally name `restrictedToDomain` to scope this registration's (issuer, audience) uniqueness to a specific VERIFIED domain rather than the bare pair — see that field's own description. A domain-scoped registration proves control of the DOMAIN, not of the issuer itself: it routes only tokens carrying that domain's `hd` claim.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.registerIssuer({
    issuerId: "auth0-prod",
    issuer: "https://your-tenant.us.auth0.com/",
    jwksUri: "https://your-tenant.us.auth0.com/.well-known/jwks.json",
    audience: "https://api.your-app.example.com",
    contextId: "casework"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IssuerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">requestIssuerApproval</a>({ ...params }) -> Vectros.IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks Vectros to approve a `pending_verification` registration that cannot be verified with a claim challenge: you cannot add a claim at the identity provider, or the issuer publishes no OpenID Connect discovery document. An operator can approve an issuer that many organizations share, for example that of Google (`https://accounts.google.com`). Self-signup with Google needs `restrictedToDomain` or `authorizedParties`. With personal Microsoft accounts it needs `authorizedParties`. GitHub Actions and gitlab.com cannot have self-signup. Until Vectros approves it, the registration accepts no tokens. The first request extends the challenge to 30 days from the request; repeating it updates the note. After a denial you may request once more. Requires a root API key or the provisioning capability. A credential confined to one app context can only request approval for an issuer registered in that context; any other issuerId returns 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.requestIssuerApproval({
    issuerId: "auth0-prod",
    note: "note"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IssuerApprovalRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">verifyIssuer</a>({ ...params }) -> Vectros.IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Proves you administer the IdP application a `pending_verification` registration names, activating it. A registration created without `restrictedToDomain` accepts no tokens until this succeeds. Configure your IdP, with an admin-controlled rule (an Auth0 Action, an Okta inline hook, an Entra claims-mapping policy, a Keycloak protocol mapper), to add the registration's `verificationClaim` to the tokens it issues, set to its `verificationNonce`; sign in once; and send that token here. The `jwksUri` you registered must be exactly the `jwks_uri` your issuer's OpenID Connect discovery document (`<issuer>/.well-known/openid-configuration`) publishes, and the token must verify against that key set — an issuer that publishes no discovery document cannot be verified this way; ask Vectros to approve it instead with `POST /v1/auth/issuers/{issuerId}/request-approval`. The token is checked and discarded; it is never stored. The `(issuer, audience)` pair is claimed at this moment, so a pair another registration already holds is refused with 400. A challenge expires 7 days after registration, or 30 days after a request for approval; an expired registration cannot be verified — delete it and register again. Requires a root API key or the bootstrap's provisioning capability, gated identically to every other operation on this surface. A credential confined to one app context may only verify an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.verifyIssuer({
    issuerId: "auth0-prod",
    token: "token"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IssuerVerifyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">ping</a>() -> Vectros.PingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the identity bound to your credential — your account, principal type, key id, and scope details — so you can confirm who you are authenticated as and that the credential is valid. MCP clients use this to render "signed in as ..." in a chat UI without a separate identity endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.ping();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listProfilesForPrincipal</a>({ ...params }) -> Vectros.AccessProfilePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the access profiles for the given principal. Looking up your OWN principal — or holding the `context-directory-read` capability — returns the profiles across ALL of your contexts, letting you answer questions like "which apps does this user have access to?". A context-bound credential looking up a DIFFERENT principal instead sees only that principal's profile in your credential's own context (at most one result), never across contexts it has no authority over. Results are always confined to your account. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listProfilesForPrincipal({
    principalId: "usr_6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListProfilesForPrincipalRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">listPublicAppKeys</a>({ ...params }) -> Vectros.PublicAppKeyPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the publishable app keys of your credential's environment, active and revoked, a page at a time. A credential confined to one app context lists only that context's keys, so its page can be shorter than `limit` while `nextCursor` is not null: keep paging, passing `nextCursor` as `startFrom`, until it is null. Server secrets and token secrets are never listed. Requires the `public-keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.listPublicAppKeys();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListPublicAppKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createPublicAppKey</a>({ ...params }) -> Vectros.PublicAppKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Issues a publishable app key for one app context. Anonymous visitors send it as the `k` query parameter to read that context's public views; it grants nothing else. A browser key (`pub`) is meant to ship in web pages. A server key (`pubs`) also gets a server secret, returned in this response, which your server sends in the `X-Vectros-Public-Server-Secret` header. Requests that carry it get a higher limit on uncached reads and searches, 10 times a browser key's. One address is still limited to 9,000 public requests per 5 minutes across all keys. A browser key issued with `tokenMode` `required` also gets a token secret, returned in this response: your server uses it to sign a short-lived token for each visitor, and every request with the key must carry one in the `X-Vectros-Public-Token` header. An app context holds at most two active keys, browser and server keys counted together. To replace a key without a gap, the context must hold only one active key: issue the new key, move your pages to it, then revoke the old one. If it already holds two, revoke the older key first: revoking a key also revokes every older key of the app context, so revoking the newer one revokes both. Pages using a revoked key stop working until you issue its replacement. Send an `Idempotency-Key` header to retry safely: a retry returns the key the first request issued, with the same server secret for a server key and the same token secret for a key that requires tokens. Requires the `public-keys:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createPublicAppKey();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreatePublicAppKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">revokePublicAppKey</a>({ ...params }) -> Vectros.RevokedPublicAppKeys</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revokes a publishable app key. Revoking a key also revokes every older key of the same app context, because a revocation applies to every key version below a minimum: the response lists every key it covers. Revoked keys stop being accepted shortly after the revocation. Revocation is permanent; issue a new key to replace it. Revoking an already revoked key repeats the revocation and returns the same list. Requires the `public-keys:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.revokePublicAppKey({
    keyId: "keyId"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RevokePublicAppKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">mintToken</a>({ ...params }) -> Vectros.MintTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a short-lived JWT bearer token restricted to specific actions and, optionally, to a particular user or identity entity (in any namespace). Use this to hand a narrowly-scoped credential to a browser or downstream service so it never sees your root API key. Only callable with a root API key (`sk_*`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.mintToken({
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: {
        allowedActions: ["records:crud", "schemas:r"],
        identity: {
            "userId": "550e8400-e29b-41d4-a716-446655440000"
        },
        dataScope: {
            "scope:org": ["6ba7b810-9dad-11d1-80b4-00c04fd430c8"]
        }
    },
    expiresInSeconds: 3600
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.TokenRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">createInvite</a>({ ...params }) -> Vectros.CreateInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invite a new member to one of your app contexts by email, OR grant an existing member access to an additional app context by inviting their same email again. Idempotent on the combination of context and email: re-inviting the same email into the SAME context rotates the token and resends the invitation rather than creating a duplicate — this requires the `users:r` and `users:u` scopes in addition to `users:c`, because resending rotates a credential on an existing invitation and invalidates any link already sent. Without them the collision returns 409 instead, with no invitation details and no change to the outstanding invitation. Inviting the SAME email into a DIFFERENT app context in this tenant, where that email already resolves to an existing member: if that member is active AND already has (or, once accepted, will have) a credential that works for the new context's own identity provider, this immediately grants them access to the new context (no email is sent — there is nothing to accept, `emailSent` is false) — this additionally requires the `users:r` scope (no `users:u`, since nothing is mutated), because the response names the existing member's userId, a fact about them your credential could not otherwise learn through this endpoint. If that active member's ONLY existing credential is for a DIFFERENT identity provider than the one the new context uses, a normal, independent invitation is created instead (its own new member id, a real token/accept link) — attaching them silently would leave no way for them to ever actually sign in to that context. If the existing member's original invitation is still pending, this attaches the new context's access to that same outstanding invitation and rotates its token (`users:r`+`users:u`, same as an ordinary resend — both the disclosure and the credential rotation apply here). A SUSPENDED member's email does not get new-context access this way — reactivate them explicitly first. Returns HTTP 201 in every one of those cases. Returns 409 if that email already belongs to an active or suspended member of THIS specific app context, already has a PENDING invitation for THIS specific app context, or resolves to an existing member elsewhere in the tenant and your token lacks the additional scope the grant/attach requires (`users:r`, or `users:r`+`users:u` for the still-pending case). An email that already has an identity in your OTHER tenant (test vs. live) is not a collision either — it creates an additional, independent membership in this tenant for that same identity. When `sendEmail` is false, the response includes the raw token and a ready-to-use accept link so you can deliver the invitation through your own email provider. Requires the `users:c` scope — or, for a credential scoped to a single app context, the `member-lifecycle` capability plus the matching `profiles:c`/`profiles:r`/`profiles:u` grant(s) in that context, as an equally sufficient alternative to every `users:c`/`users:r`/`users:u` requirement in this description. Invitation emails are limited per environment and UTC day on the Free, Starter and Pro plans. Past that number, a request that would send an email is refused with 429 (`INVITE_EMAIL_DAILY_LIMIT`) and nothing is created or changed. Requests with `sendEmail` false are not limited.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.createInvite({
    email: "bob@example.com",
    contextId: "myapp",
    accessProfile: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateInviteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">resendInvite</a>({ ...params }) -> Vectros.CreateInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resend an outstanding invitation, identified by its email and app context. Rotates the invitation token and extends its expiry, then (when `sendEmail` is true) re-delivers the email. Rotating the token invalidates any previously issued link for this invitation, so only the newest link works. The invitee's pending permissions are left unchanged: the request body requires `accessProfile`, but its value is ignored here. Because this rotates a credential on an existing invitation, it requires the `users:c`, `users:r` and `users:u` scopes — or, for a credential scoped to a single app context, the `member-lifecycle` capability plus the matching `profiles:c`/`profiles:r`/`profiles:u` grant(s) in that context. Invitation emails are limited per environment and UTC day on the Free, Starter and Pro plans. Past that number, a request that would send an email is refused with 429 (`INVITE_EMAIL_DAILY_LIMIT`) and nothing is created or changed. Requests with `sendEmail` false are not limited.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.resendInvite({
    email: "bob@example.com",
    contextId: "myapp",
    accessProfile: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateInviteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">assumeToken</a>({ ...params }) -> Vectros.TokenAssumeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Re-mints the presented `st_*` scoped token with one or more `identity.<namespace>` values changed — for a caller whose role or access profile explicitly grants assuming those values (an invited hr-admin, a multi-org case-handler) and needs to change which value new writes place records under. The request body names one or more namespaces in canonical `scope:<namespace>` form, e.g. `{"scope:org": "orgB"}` — each value must be a plain literal, never a `${{ ... }}` placeholder. When you name MORE THAN ONE namespace, a single one of your roles must grant all of them together: the combination is never assembled from two different roles. An access profile with inline `scopes` counts here as one role, with its own `assumable`. `st_*`-only — a root API key or `ssk_*` scoped API key gets 403. 

**Only an original token may assume.** A token produced BY this endpoint cannot assume again (403) — every assume starts from the token you exchanged for, so the identity you end up with is always one a single role explicitly granted rather than a combination reached by chaining calls. Keep your original token if you need to switch more than once, or exchange for a new one. 

**Entitlement is checked LIVE, against your roles as they are right now** — not against a copy frozen into your token when it was minted. The requested value must be explicitly granted by a role's `assumable` field for that namespace: a POINT check against the one value requested, and a deliberately separate, explicitly-authored question from what the role's `data_scope` permits reading or writing. Holding broad `data_scope` reach in a namespace does NOT by itself grant assuming any value in it. 

**What is preserved, and what is not.** Every clause of your token that does not reference a requested namespace is preserved verbatim, as are all other claims (`partner_user_id`, `context_id`, mint attribution). Clauses that DO reference a requested namespace are kept only if they come from a role that authorized the new value. A role that does not authorize it loses all of its clauses touching that namespace — including any scoped to the value you already held. Assume into a value one role grants and you keep that role's reach, not the reach of roles that do not grant it. 

The re-minted token's `exp` is IDENTICAL to the presented token's — this call can never extend a session's life. An `st_*` token cannot be revoked: it ends at its expiry, and one that names a user is refused with 403 within about two minutes of that user being deleted or suspended. Errors use the ordinary Vectros `{"message":...}` shape, not the OAuth envelope `POST /v1/auth/token/exchange` uses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.assumeToken({
    "scope:org": "orgB"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Record<string, unknown>` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="/src/api/resources/auth/client/Client.ts">exchangeToken</a>({ ...params }) -> Vectros.TokenExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

OAuth 2.0 token exchange, modelled on RFC 8693, with differences: the request body is JSON (an OAuth library that sends a form body does not work with this endpoint and is answered `400`), a `subject_token` that fails verification is answered `401`, and an unknown issuer `404`. Trades a JWT issued by a third-party identity provider you've registered (`POST /v1/auth/issuers`) for a Vectros `st_*` scoped bearer token — no Vectros credential required to call this endpoint. The exchanged token's scope is resolved entirely server-side from the matched user's access profile; this endpoint accepts no caller-supplied scope, resource, or audience parameter (RFC 8693 §2.1's `resource`/`audience`/`scope` are not used: the registered `(issuer, audience)` pair alone pins the target tenant and app context). On a first-time login (no existing Vectros identity for this subject), two opt-in binding paths exist: `invite_token` (a `PENDING` sub-user invitation), and — if the registration declares one or more self-signup policies — `signup_type` (a brand-new user is created and bound to the policy's configured role). If `invite_token` is present at all, it is the ONLY path tried — a failed invite never falls through to self-signup. A first sign-in whose verified email has a pending invitation to this app context is not signed up either: it is refused with 403 until the user signs in with the `invite_token`. Neither field is required for a subject with an existing identity. If your issuer is registered against more than one app context (each via its own audience), `context_id` selects which one to target; omit it when your token's `aud` claim matches only one registered context — the common case. Uses the OAuth-standard error envelope (`{"error":..., "error_description":...}`, RFC 6749 §5.2), NOT this API's usual `{"message":...}` shape. The one exception is the per-IP `429`, which the edge returns before the request reaches this endpoint, in this API's rate-limit shape (`{"errorCode":"RATE_LIMITED",...}`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.auth.exchangeToken({
    grant_type: "urn:ietf:params:oauth:grant-type:token-exchange",
    subject_token: "subject_token",
    subject_token_type: "urn:ietf:params:oauth:token-type:jwt"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.TokenExchangeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Migrations
<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">listMigrationFailures</a>({ ...params }) -> Vectros.MigrationFailurePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The records a migration's script could not finish with, newest first, each with what went wrong. A failure is listed for 30 days. To try these records again, start a migration with `failuresOf`. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.listMigrationFailures({
    id: "9f86d081884c7d659a2feaa0c55ad015"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListMigrationFailuresRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">getMigration</a>({ ...params }) -> Vectros.Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A migration, its status and its counts so far. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.getMigration({
    id: "9f86d081884c7d659a2feaa0c55ad015"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetMigrationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">listMigrations</a>({ ...params }) -> Vectros.MigrationPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The migrations of your app context, newest first, dry runs included. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.listMigrations();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListMigrationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">startMigration</a>({ ...params }) -> Vectros.Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs one of your scripts over the records a type already has, in the background, a batch at a time. The script receives each batch as `input.records` and changes the records itself, so its writes are ordinary ones: they are versioned, charged, and fire webhooks and triggers. The writes of one batch are saved together or not at all. A record the script cannot finish with is listed as a failure and the migration goes on. Records created after the start are not walked. Use `dryRun` first to see what the script would do. One migration runs per type at a time, and two in each environment (live and test separately). If a migration started with the same request is still running, that one is returned when you hold `migrations:r`. Send an `Idempotency-Key` to make a retry safe after the first migration has ended too. Requires the `migrations:c` scope, and `scripts:x` on the script.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.startMigration({
    idempotencyKey: "backfill-region-2027-01",
    schemaId: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    scriptRef: {
        name: "notify-assignee",
        version: "3"
    },
    principalId: "usr_1a2b3c4d"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.MigrationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">resumeMigration</a>({ ...params }) -> Vectros.Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Continues a migration that was stopped, failed or reached the credit limit, from where it was. Records already walked, the failed ones included, are not walked again; start a migration with `failuresOf` to try those. Whoever resumes needs everything starting it needs. Requires the `migrations:u` scope, and `scripts:x` on the script.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.resumeMigration({
    id: "9f86d081884c7d659a2feaa0c55ad015"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ResumeMigrationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="/src/api/resources/migrations/client/Client.ts">stopMigration</a>({ ...params }) -> Vectros.Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops a migration or dry run. A batch being run when you stop it is not saved. Records already changed stay changed and stay charged. Resume the migration to go on from where it stopped. Stopping one that has already ended changes nothing, except that one waiting at the credit limit no longer continues by itself. Requires the `migrations:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.migrations.stopMigration({
    id: "9f86d081884c7d659a2feaa0c55ad015"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.StopMigrationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MigrationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agents
<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">listAgents</a>({ ...params }) -> Vectros.AgentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of the agents in the app context, newest first, each at its latest version. A caller holding `runs:c` but not `agents:r` gets only each agent's `id`, `name`, `description`, `latestVersion` and `status`, and only for the agents its `runs:c` grant covers: a grant naming agents (`runs:c:<agent>`) lists those agents alone, in one page with no `nextCursor`. Retired and purged agents are left out unless `includeRetired=true`. Requires `agents:r` or `runs:c`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.listAgents();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListAgentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">createAgent</a>({ ...params }) -> Vectros.AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a new agent at version 1, or returns the existing agent of this name unchanged. With `?upsert=true` an existing agent whose definition differs gets a new version instead. Requires the `agents:c` scope; with `?upsert=true` and an existing agent of that name it also requires `agents:u`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.createAgent({
    body: {
        model: "claude-sonnet-5-5"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateAgentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">getAgent</a>({ ...params }) -> Vectros.AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the agent at its latest version, or at `version`, with `periodUsage`: what its runs have spent and hold in the current instance of each period it counts. Requires the `agents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.getAgent({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetAgentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">updateAgent</a>({ ...params }) -> Vectros.AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores the body as the agent's next version. Earlier versions never change. Every optional field you leave out takes its default; `model` is required. With `?restore=true` a retired agent becomes active again with this version. Requires the `agents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.updateAgent({
    id: "id",
    body: {
        model: "claude-sonnet-5-5"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateAgentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">deleteAgent</a>({ ...params }) -> Vectros.AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retires the agent: its versions stay readable, it leaves the default listing, and it can be restored. With `?purge=true` a retired agent's content (every version's prompt, description, tools, model, limits and budget) is erased, leaving its id, name, version numbers and timestamps; its change history keeps only a one-way hash of the prompt, description and tools. If the agent is restored while a purge is running, the purge stops (409) and versions it already erased stay erased; purge it again after retiring it. With `?purge=true&version=N` one version that is not the latest is erased. The name of a purged agent stays reserved. Requires the `agents:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.deleteAgent({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteAgentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">listAgentVersions</a>({ ...params }) -> Vectros.AgentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of the agent's versions, newest first: who wrote each and when, and whether it was purged. With `includeContent=true` each entry carries its full definition. Requires the `agents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.listAgentVersions({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListAgentVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">cancelRun</a>({ ...params }) -> Vectros.Run</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops a run. The answer is `202` with the run still `RUNNING`: read it with `GET /v1/runs/{id}` to see it end. A model call in progress is cut within a few seconds; a tool call in progress is first allowed to finish, for up to about 45 seconds, so its change is recorded and billed, and the run stops as soon as it has. The run then ends `CANCELLED` with `errorCode` `CANCELLED_BY_CALLER`, unless it had already completed, in which case it stays `COMPLETED`. Its reservation is settled once, like any run's: a model call in progress when it stopped is charged up to its maximum. A run that has ended (or that had not started, which this cancel ends) answers `200` with its final state, so a cancel can always be retried. A run can be cancelled by the credential that started it (for a token bound to a user, by that user) and by your root key. Requires the `runs:c` scope; with `runs:r` as well the answer is the whole run, otherwise only its `id`, `status`, `terminal`, `reason` and `errorCode`. A grant naming an agent (`runs:c:<agent>`, `runs:r:<agent>`) reaches only runs of that agent: any other run answers `404` to the cancel, and the whole run is returned only when `runs:r` names its agent too. Takes no body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.cancelRun({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CancelRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">getRun</a>({ ...params }) -> Vectros.Run</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status and metadata of one run: the agent version that ran, how it ended, its tool calls (never their arguments or results) and what it was charged. It never returns text: the answer is delivered only in the run's stream. A run is visible to the credential that started it (for a token bound to a user, to that user) and to your root key, and is kept for at least 30 days after it ends. Requires the `runs:r` scope. A grant naming an agent (`runs:r:<agent>`) reads only runs of that agent; any other run answers `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.getRun({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">listRuns</a>({ ...params }) -> Vectros.RunPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of runs, newest first. Each run is what `GET /v1/runs/{id}` returns without `usage` (read a run by its id for its charge). A credential lists the runs it started (for a token bound to a user, that user's runs) in its app context. Your root key lists every run, so it must name `contextId` (that context's runs), `userId` (the runs started by tokens bound to that user; across your app contexts, grouped by context and newest first within each, unless `contextId` is named too), or both. Requires the `runs:r` scope. A grant naming agents (`runs:r:<agent>`) lists only runs of those agents. Runs are kept for at least 30 days after they end. A page may hold fewer runs than `limit`, or none, while `nextCursor` is present: a request reads a bounded part of the runs it could list, so a filter that matches few of them returns a short page to go on from. Keep reading until `nextCursor` is absent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.agents.listRuns();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListRunsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="/src/api/resources/agents/client/Client.ts">createRun</a>({ ...params }) -> core.Stream&lt;Vectros.RunStreamEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a run of a stored agent and streams what it does as Server-Sent Events. The response is always `text/event-stream` once the run has started, whatever `Accept` you send (a request refused before the run starts is answered with JSON); its `X-Vectros-Run-Id` header names the run. The run's tool calls act as you, with your own permissions, and only through the tools the agent lists. On a prepaid account a run on a platform model reserves its budget from your inference balance when it starts and returns what its model calls did not use when it ends; a run of an agent with a `providerAlias` reserves nothing, and your provider bills you for its model calls. A fixed fee per run, tool calls and run time are billed separately, against your plan. Read each event's `type`; ignore types and fields you do not know; stop at the event with `terminal: true`. A stream that ends without one: read the run with `GET /v1/runs/{id}`. Closing the stream stops the run only on a best-effort basis. Requires the `runs:c` scope (a grant naming an agent, `runs:c:<agent>`, starts only that agent), and agent runs switched on for your tenant by an account owner.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.agents.createRun({
    agentId: "agentId",
    input: {
        text: "text"
    }
});
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AgentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Connectors
<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">listConnectors</a>({ ...params }) -> Vectros.ConnectorPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists your tenant's connectors, one page at a time. Requires a root API key or the provisioning capability. A credential confined to one app context lists only that context's connector.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.listConnectors();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListConnectorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">createConnector</a>({ ...params }) -> Vectros.ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the hosted MCP connector of one app context, through which an MCP client such as Claude reaches that context. Its users sign in through the context's active registered issuer, with the OAuth client you name in `idp`. An app context has at most one connector. Requires a root API key or the CLI bootstrap's provisioning capability; `posture: full`, or an allowlisted tool that writes data, requires a root API key. Available on the Pro plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.createConnector({
    contextId: "casework",
    name: "Acme casework",
    idp: {
        type: "oidc",
        oauthClientId: "0oa1b2c3d4e5f6g7h8i9",
        clientType: "confidential"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ConnectorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">getConnector</a>({ ...params }) -> Vectros.ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a connector by its ID. Requires a root API key or the provisioning capability. A credential confined to one app context sees only that context's connector; any other reads as not found. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.getConnector({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetConnectorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">updateConnector</a>({ ...params }) -> Vectros.ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes a connector's name, status, posture, tool allowlist or sign-in settings; an omitted field is unchanged. Requires a root API key or the provisioning capability; `posture: full`, or an allowlisted tool that writes data, requires a root API key, as does enabling a connector that exposes such a tool, or changing its sign-in settings. In `idp`, an omitted field is unchanged; the identity provider's `type`, `mode` and `oauthClientId` cannot be changed yet. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.updateConnector({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ConnectorUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">deleteConnector</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a connector. Its URL stops working within a minute and its ID is never used again, so an MCP client that still lists it reaches nothing. Requires a root API key or the provisioning capability. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.deleteConnector({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteConnectorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">listConnectorSessions</a>({ ...params }) -> Vectros.ConnectorSessionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the sessions a member has open through this connector: each is one sign-in from one MCP client, such as Claude. Newest first. A member can always list their own. Listing another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.listConnectorSessions({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    userId: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListConnectorSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">deleteConnectorSessions</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends every session a member has open through this connector. Calling it again is harmless. A member can always disconnect their own sessions. Disconnecting another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.deleteConnectorSessions({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    userId: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteConnectorSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">deleteConnectorSession</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends one session: the MCP client's access stops at once and it must sign in again. A member can always disconnect their own sessions. Disconnecting another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.deleteConnectorSession({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    sessionId: "5k2pXw9qLr7mNt3vB8yZcA",
    userId: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteConnectorSessionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">getConnectorSignIns</a>({ ...params }) -> Vectros.ConnectorSignInsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns when a sign-in through this connector was last sent to the identity provider, came back and completed, and when each kind of problem last happened, over the past 30 days. Use it to find out why members cannot sign in. It names no member. A time is recorded at most once a minute. Requires a root API key or the provisioning capability. A credential confined to one app context sees only that context's connector; any other reads as not found.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.getConnectorSignIns({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetConnectorSignInsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">setConnectorIdpClientSecret</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the client secret of the connector's OAuth client at your identity provider, for a connector whose `idp.clientType` is `confidential`. Vectros stores it encrypted, uses it when it calls your identity provider to sign your users in and to keep or end their sessions, and never returns it through the API. Setting it again replaces it. Requires a root API key or the provisioning capability; on a connector that exposes tools that write data, a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.setConnectorIdpClientSecret({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    clientSecret: "s3cr3t-from-your-idp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ConnectorIdpClientSecretRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="/src/api/resources/connectors/client/Client.ts">deleteConnectorIdpClientSecret</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the connector's client secret at once. Until a new one is set, its users cannot sign in. Removing a secret that is not set succeeds. Requires a root API key or the provisioning capability; on a connector that exposes tools that write data, a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.connectors.deleteConnectorIdpClientSecret({
    connectorId: "con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteConnectorIdpClientSecretRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Documents
<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">listDocuments</a>({ ...params }) -> Vectros.DocumentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your documents, optionally filtered by folder (`folderId`), owner (`userId` or `scope`) and/or type (`type`). The response is a `{data, nextCursor}` envelope; pass `nextCursor` back as `startFrom` to fetch the next page. A page can hold fewer documents than `limit`, or none, while `nextCursor` is still set: keep paging until `nextCursor` is null. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.listDocuments({
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: "group:eng-team",
    folderId: "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    type: "investigation_report",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListDocumentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">ingestDocument</a>({ ...params }) -> Vectros.DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a document from a raw text string and queues it for asynchronous indexing so it becomes searchable. Optionally supply an `externalId` to make the create idempotent — if a document of the same type with the same `externalId` already exists in your context, that existing document is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing document was returned) tells the two apart. To overwrite an existing document's content instead of returning it unchanged, set `?upsert=true` (this also requires the `documents:u` scope). Requires the `documents:c` scope to create. Being returned the existing document on a collision is a read of that document's data and additionally requires the `documents:r` scope — a credential holding `documents:c` alone receives a `400` ("already exists") on collision instead of the document. Supplying `externalId` WITHOUT `schemaId` is refused (`400`) unless you also pass `confirmUntyped=true` — externalId uniqueness is scoped per schema, so omitting `schemaId` by mistake would otherwise silently create a separate untyped document instead of targeting the typed one you likely meant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.ingestDocument({
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IngestDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">getDocument</a>({ ...params }) -> Vectros.DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single document by its ID, including its full structured payload. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.getDocument({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">updateDocument</a>({ ...params }) -> Vectros.DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the mutable fields of a document. This is a full replacement of the payload — to merge fields instead, use PATCH. If you supply new `text`, the document body is re-ingested and re-queued for indexing. Requires the `documents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.updateDocument({
    id: "id",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">deleteDocument</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes the document and removes it from the search index. While its version history and its stored text or file are still kept, `POST /v1/documents/{id}/restore` can bring it back as a new document, without the values of its sensitive fields. The text or file is kept only for the recovery window (`recoveryWindowDays`, 35 days by default); after that, or without version history, or for a public-media document, the deletion cannot be undone. Requires the `documents:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.deleteDocument({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteDocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">patchDocument</a>({ ...params }) -> Vectros.DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a document using an RFC 7386 JSON Merge Patch. The `payload` object is deep-merged: keys you send overwrite existing values (recursing into nested objects), a key set to `null` is deleted, and keys you omit are preserved — unlike PUT, which replaces the whole payload. Top-level fields (`title`, `folderId`, `schemaId`, `status`, `userId`, `scopes`) are set when present and left unchanged when omitted; sending a top-level field as `null` is rejected. Supplying `text` re-ingests the document body (same as PUT). Any other field except `expectedVersion` is rejected: `indexMode`, `externalId`, and `storeText` (text retention is fixed at ingest), which are immutable, and the fields only a response carries, such as `id` and `version`. The merged result is validated against the bound schema. Pass `expectedVersion` for optimistic concurrency (409 on conflict). Requires the `documents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.patchDocument({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DocumentPatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">lookupDocuments</a>({ ...params }) -> Vectros.DocumentLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds documents of a given type by field value. Supported fields: `externalId` (the document's first-class external identifier — no schema declaration required) and any field declared as a lookup field on the bound schema. A lookup on a sensitive field is rejected here because the value would appear in the URL query string; use POST /v1/documents/lookup (the request-body variant) for a sensitive field instead. `type`'s schema resolves with basedOn-aware shadowing: your own `userId`- or `scope`-owned variant if you have one, otherwise the shared base — for a scoped credential the owner is always your own token identity; `userId`/`scope` here only apply as an explicit owner selector for a root API key. Results are paginated: set `limit` for the page size and feed the returned `nextCursor` back as `startFrom` to fetch the next page. The response is a `{data, nextCursor}` envelope. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.lookupDocuments({
    type: "invoice",
    field: "po_number",
    value: "PO-1001",
    prefix: "PO-2024",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: "org:6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.LookupDocumentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">lookupDocumentsByBody</a>({ ...params }) -> Vectros.DocumentLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request-body equivalent of GET /v1/documents/lookup. Use this when looking up by a sensitive field: the value travels in the request body (and is blind-indexed server-side) instead of the URL query string, so it never lands in access, CDN, or proxy logs. The GET variant rejects `value` for a sensitive field and directs you here. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.lookupDocumentsByBody({
    type: "invoice",
    field: "mrn"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DocumentLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">getDocumentDownloadUrl</a>({ ...params }) -> Vectros.DocumentDownloadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a short-lived signed link to the original uploaded file. Each fetch of the link counts the bytes it serves toward your data-out usage. Only available for file-backed documents (created via POST /v1/documents/upload); text-only documents return 400. For a document of a type with `fileProfile: PUBLIC_MEDIA`, the link is to a private copy of the processed image, whether or not the image is public. For an image, the uploaded file is deleted once the image is processed, and the processed image carries no location data. A private copy of the processed image is kept with the document and deleted with it. A rejected image has no download. An image still being processed has no download yet. A taken-down image has no download. Each of these answers `409` with `errorCode` `NO_DOWNLOAD_FOR_MEDIA`. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.getDocumentDownloadUrl({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetDocumentDownloadUrlRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">getDocumentText</a>({ ...params }) -> Vectros.DocumentTextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the document's full text body when it is retained: always for text-ingested documents, and for file-uploaded documents unless they were uploaded with `storeText=false` (which discards the extracted text once indexing completes — the original file remains available via `GET /v1/documents/{id}/download`). Returns 404 when the document does not exist, its text was not retained, extraction has not yet completed, or no text could be extracted from its file (see the document's `extraction`). To read a long text in parts, pass `limit` (and `offset` from the second part on): offsets and lengths count Unicode characters (code points), `totalLength` is the length of the whole text, and `nextOffset` is where the next part starts, absent once the end is reached. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.getDocumentText({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetDocumentTextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">getDocumentVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (CREATE, UPDATE, DELETE) for a document. History is recorded only for documents bound to a schema that has audit history enabled (the default for typed documents); untyped documents have no version history. The response is a `{data, nextCursor}` envelope. Requires the `documents:r` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.getDocumentVersions({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetDocumentVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">listDocumentStoredCopies</a>({ ...params }) -> Vectros.StoredCopiesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the earlier copies of a document's text, or of its file, that storage still keeps, so that `POST /v1/documents/{id}/restore` can put one back: each with the `versionId` to restore it with, when it was stored, and until when it is kept (`availableUntil`: the time it was replaced plus the document's recovery window, `recoveryWindowDays`). A copy of data that was erased is never listed. Examines the document's newest 100 version-history entries (`truncated` says when there are more). Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.listDocumentStoredCopies({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListDocumentStoredCopiesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">restoreDocumentVersion</a>({ ...params }) -> Vectros.DocumentRestoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts a document back to an earlier state from its version history: the state it had immediately before the change recorded by the version-history entry you name (`versionId`, from `GET /v1/documents/{id}/versions`). The document's `title`, `payload`, text and file are put back. The restore is an ordinary update: it is validated against the schema, checks unique fields, runs triggers and webhooks, writes a normal version-history entry (an update whose change reason names the entry restored from) and is charged as one update. A restore never changes a document's ownership, scopes, folder, schema or `externalId`. Sensitive fields are kept redacted in version history, so they cannot be restored: each keeps its current value and is listed in `notRestored`.

The earlier text and file are kept in storage only for the document's recovery window (`recoveryWindowDays`, 35 days by default); `GET /v1/documents/{id}/stored-copies` lists those still kept. When one is no longer kept it is listed in `notRestored`, or the request answers `410` when nothing else would change. An earlier file is processed as an upload of it: stored, its text extracted and indexed, and charged as an upload (`fileRestorePending`); the document's file is replaced when that completes. A public-media document's file is never restored.

A document that has been deleted can be restored too, while its version history is kept: omit `versionId` to restore it as it was when it was deleted. It comes back as a NEW document (`201`, `restoredFromId`), created in the same app context through the normal create path (a text document) or the upload path (a file document), with the owner, scopes and `externalId` its version history records, not the folder it was in (an entry written before 0.34.0 records an organization and a client in place of scopes: they come back as its `org:` and `client:` scopes); an item that had no owner records none, and that is set as for any create. Creating it for that owner must be allowed to you. Restoring it again from the same version returns the document already restored when it has an `externalId` (`200`; from another version, `409 RESTORED_FROM_ANOTHER_VERSION`); without one, each restore creates another copy, so send an `Idempotency-Key` to make a retry safe (short of a fault on our side right after the restore: a retry can then create a second copy). It requires the `documents:c` scope as well, and access to all of that type's data (a grant limited to some of it is not enough). A deleted public-media document cannot be restored (`409`, `PUBLIC_MEDIA_IMMUTABLE`).

Data that was erased (a right-to-erasure request, or a deleted app context or account) cannot be restored. Requires the `documents:r` and `documents:u` scopes. Only documents of a type with audit history enabled have version history. Restore follows the item too: any entry of the item's history can be restored by a caller who may write the item now; restoring a deleted item needs what its creation would.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.restoreDocumentVersion({
    idempotencyKey: "restore-8412",
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RestoreDocumentVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="/src/api/resources/documents/client/Client.ts">uploadDocument</a>({ ...params }) -> Vectros.FileUploadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a file-based document by returning a short-lived presigned S3 PUT URL. Upload the file bytes directly to `uploadUrl`; the document is then automatically queued for text extraction and asynchronous indexing. Any type of file can be uploaded. Text is extracted only from document formats (plain text, CSV, TSV, Markdown, JSON, YAML, HTML, XML, PDF, RTF, Word, Excel, PowerPoint, Outlook messages, OpenDocument, EPUB, e-mail messages and mbox exports, WordPerfect, Visio, Publisher, OneNote and Apple iWork), and which format a file is in is decided from its content, not from `fileType`. Any other file (audio, video, images, archives such as zip) is stored and can be downloaded, but is not read: its `extraction.outcome` is `NOT_EXTRACTED`. The exception is a JPEG, PNG or TIFF image when `ocr` is `on`, which is read with OCR; each page read is charged on top of the upload. Nor is any other file over 51,000,000 bytes; above that size the request is refused unless the file's type, as given in `fileType` or inferred from the extension of `fileName`, is one text is never extracted from (see `size`). **Each upload is charged when its file arrives:** 0.1 credit for any file over 51,000,000 bytes, and for an image, audio or video file in a format the upload recognizes from its content (PNG, JPEG, GIF, TIFF, WebP, HEIC, HEIF, AVIF and Photoshop images; MP3 with an ID3 tag, WAV, FLAC, MIDI and M4A audio; MP4, QuickTime, M4V, 3GP, AVI, Matroska and WebM video, and other MP4-family containers). Any other file, including an image, audio or video file in another format (such as SVG or BMP), an archive, an executable or a file of unrecognized type, and an image for a document of a public-media type, costs 0.1 credit plus 0.02 credit for every started 1,000,000 bytes after the first (a 5,000,000-byte PDF or zip costs 0.18 credit). A re-upload is a new upload and is charged again. If the price of the declared `size` does not fit within your account's remaining credit limit for the month, this request is refused (`402`). If it no longer fits when the file arrives, the file is deleted without being processed and nothing is charged: the document's `indexFailure.code` is `SUBSCRIPTION_LIMIT_EXCEEDED`. Supplying an `externalId` makes this idempotent — re-initiating an upload with the same `externalId` re-issues a fresh presigned URL for the SAME existing document, targeting a newly-staged object rather than the document's current one — your PUT lands there first, and the document only adopts it once the upload is validated (so a re-upload inherently replaces the file body) rather than creating a duplicate. For a document of a public-media type the file is never replaced: while its upload is still pending, the same request issues a URL for the SAME object instead, and once the upload has arrived it is refused (`409`, errorCode `PUBLIC_MEDIA_IMMUTABLE`). An image uploaded as a document of a public-media type is re-encoded: to PNG when it has transparency, otherwise to JPEG, with its longest edge at most 2048 pixels; an animated GIF or WebP keeps only its first frame. The response's `created` field (and the HTTP status — 201 when a new document was minted, 200 when an existing one was matched) tells the two apart. With `?upsert=true`, the submitted `payload` and `fileName` (as the `title`) are also applied to the matched document (file-body divergence cannot be diffed at upload-init — the bytes have not arrived yet — so the re-upload itself replaces the body). Creating a NEW document requires the `documents:c` scope. Re-uploading over an EXISTING document overwrites (and re-indexes) its body, so it is an update: it requires the `documents:u` scope (as does `?upsert=true` for the metadata). **Your PUT to `uploadUrl` MUST send every header in the response's `requiredHeaders`, with its value unchanged** (`Content-Type` and `If-None-Match`; older clients read the latter from `requiredHeaderName` and `requiredHeaderValue`). Each is a signed part of the presigned request — the PUT never reaches this service either way, so neither failure uses this API's JSON error shape. Omitting one, or sending a different value, invalidates the request's signature and S3 rejects it with a 403 `SignatureDoesNotMatch`. Sending `If-None-Match: *` makes the URL single-use: `requiredHeaderName` is always `If-None-Match` and `requiredHeaderValue` is always `*` — a create, a recovery upload for a document whose earlier file is missing, and a re-upload ALL target a freshly-minted, never-written key (for a pending public-media document, its not-yet-written object), so the same S3 conditional-write precondition applies uniformly (S3's own documented conditional-write behavior): a replay after the object already exists (from your own completed PUT, or anyone else's) fails with `412 Precondition Failed`; a replay after the object was deleted and never re-created finds an absent key again and can succeed — single-use is a property of the object's existence, not a one-time token. **Either precondition can also fail with `409 Conflict` if your PUT genuinely races a concurrent delete on the same object.** Whichever of `412` or `409` you receive, the remedy is the same: call this endpoint again for a fresh URL rather than retrying the same PUT — a fresh call targets a new key (for a public-media document, see above), so it is never subject to whatever raced the previous one. Supplying `externalId` WITHOUT `schemaId` is refused (`400`) unless you also pass `confirmUntyped=true` — externalId uniqueness is scoped per schema, so omitting `schemaId` by mistake would otherwise silently create a separate untyped document instead of targeting the typed one you likely meant. **`size`, the exact length of the file in bytes, is required** (without it, `400` with errorCode `SIZE_REQUIRED`). The upload is bound: the file's media type and its length are part of `uploadUrl`'s signature, so a PUT with another `Content-Type` or another length is refused with `403 SignatureDoesNotMatch` before anything is stored. An empty file cannot be uploaded. For a public-media type, a `429` with errorCode `PUBLIC_MEDIA_BACKLOG_FULL` means too many images in this app context are waiting to be set on a record: set or delete some, then try again (no `Retry-After`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.documents.uploadDocument({
    fileName: "patient_intake_2024_01_15.pdf",
    size: 48213
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.FileUploadRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DocumentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Identity
<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">listEntities</a>({ ...params }) -> Vectros.EntityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of entities in a namespace. Filter by `userId` (entities owned by a user), by `externalId` (exact lookup by your own identifier), or by `scope` (`scope=<namespace>:<value>` — entities that have that value as a parent, e.g. `scope=org:6ba7...`). Naming this namespace's own name in `scope` resolves the entity itself (`scope=team:6ba7...` on `/v1/entities/team` returns that team), since an entity is always in its own scope. `userId` and `scope` can be combined to narrow on both dimensions at once; `externalId` identifies a single entity and cannot be combined with either. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.listEntities({
    namespace: "team",
    contextId: "myapp",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListEntitiesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">createEntity</a>({ ...params }) -> Vectros.EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new entity in the given namespace. This call is idempotent on `externalId` within the namespace: if an entity with the same `externalId` already exists, the existing record is returned instead of creating a duplicate (`created: false`, HTTP 200). To overwrite an existing entity's content instead of returning it unchanged, set `?upsert=true` (also requires the `entities:u:<namespace>` scope). The namespace must be entity-backed (`org`/`client`, or registered via `POST /v1/namespaces`). Requires the `entities:c:<namespace>` scope to create. Being returned the existing entity on a collision is a read of that entity's data and additionally requires the `entities:r:<namespace>` scope — a credential holding `entities:c:<namespace>` alone receives a `400` ("already in use") on collision instead of the entity.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.createEntity({
    namespace: "team",
    contextId: "myapp",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateEntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">getEntity</a>({ ...params }) -> Vectros.EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single entity by its namespace and Vectros-assigned ID. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.getEntity({
    namespace: "team",
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetEntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">updateEntity</a>({ ...params }) -> Vectros.EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of an entity. Omitted fields are preserved (a null value does not clear a field), and the `payload` object is replaced in full when supplied. Providing `scopes` replaces the entity's parent edges. Supplying a different `externalId` re-points the entity's identifier; it must still be unused in this namespace and app context. Requires the `entities:u:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.updateEntity({
    namespace: "team",
    id: "id",
    contextId: "myapp",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateEntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">deleteEntity</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an entity. This action cannot be undone. Requires the `entities:d:<namespace>` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.deleteEntity({
    namespace: "team",
    id: "id",
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteEntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">lookupEntities</a>({ ...params }) -> Vectros.EntityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up entities in a namespace by a schema-declared field value, with the criteria in the request body instead of the URL. Use this for a sensitive field: the value travels in the body and never appears in the URL. Body equivalent of the `type`/`field`/`value` lookup on `GET /v1/entities/{namespace}`, which rejects sensitive-field values and directs you here. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.lookupEntities({
    namespace: "team",
    contextId: "myapp",
    body: {
        type: "person_v1",
        field: "ssn"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.LookupEntitiesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">getEntityVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes made to an entity, newest first. Sensitive field values are redacted when an entry is written; an entry stored without that redaction (if the schema declared the field sensitive after the entry was written) has them masked when served, unless your credential may reveal them. Requires the `entities:r:<namespace>` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.getEntityVersions({
    namespace: "team",
    id: "id",
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetEntityVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">getNamespace</a>({ ...params }) -> Vectros.NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single scope-namespace registration by name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.getNamespace({
    namespace: "team"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetNamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">updateNamespace</a>({ ...params }) -> Vectros.NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of a registered namespace: `entityBacked`, `defaultSchemaId`, `specificityRank`, and its membership declaration (`membershipRecordType`, `membershipTargetField`, `membershipContextId`, `membershipLevelField`, `membershipLevels`). A field absent from the request is left unchanged. Validation runs on the resulting declaration, so a request that supplies only `membershipLevels` is accepted when the registration already declares the other membership fields, and one that would leave `membershipRecordType` or `membershipTargetField` set without the other, or, on a tenant-wide namespace, any of `membershipRecordType`, `membershipTargetField` and `membershipContextId` set without all three, is refused. The namespace name and its `contextId` (which row is selected) are both immutable. Requires a root API key, with one exception: a CLI bootstrap credential may add membership levels. Besides `namespace`, it may send only `membershipLevels`, on a namespace that already declares levels, keeping every existing level spelled exactly as it is; a list that adds nothing changes nothing. It cannot add back a level that a root API key removed. On a tenant-wide namespace this is allowed only when its membership records are kept in the credential's own app context. Removing or renaming a level, or changing any other field, needs a root API key. `org` and `client` are updatable like any other namespace, with no reserved-built-in exception.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.updateNamespace({
    namespace: "team",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateNamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">deleteNamespace</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a registered scope namespace. Requires a root API key. `org` and `client` are deletable like any other namespace — there is no reserved-built-in exception. A namespace that still has entities cannot be deleted (409) — delete its entities first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.deleteNamespace({
    namespace: "team"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteNamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">listNamespaces</a>({ ...params }) -> Vectros.NamespacePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the scope namespaces registered in your account. Returns a `{data, nextCursor}` envelope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.listNamespaces();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListNamespacesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">registerNamespace</a>({ ...params }) -> Vectros.NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a new scope namespace and declares whether its values resolve to identity entities (`entityBacked`). Also requires `specificityRank`, an explicit, account-unique position in the specificity order used to break recordType schema-resolution ties. Requires a root API key or one of the CLI bootstrap's two provisioning capabilities — never an ordinary grantable scope. A bootstrap credential's registration is confined to its own app context UNLESS it additionally holds the tenant-wide namespace-provisioning capability and `contextId` is omitted, in which case it may register a TENANT-WIDE namespace (visible to every context). `org` and `client` are reserved names, registered the same way as any other namespace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.registerNamespace({
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RegisterNamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">listUsers</a>({ ...params }) -> Vectros.UserPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the users in your account. Pass `externalId` to look up a single user by your own identifier. To filter on schema-declared lookup fields, supply `type` and `field` together with one lookup mode: `value` (exact match), `from`+`to` (range), or `prefix`. Requires the `users:r` scope. A context-confined credential only sees users who hold an access profile in the credential's own app context — others are silently absent from the page, not an error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.listUsers({
    externalId: "usr_12345",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
    type: "person_v1",
    field: "team",
    value: "engineering",
    prefix: "eng"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListUsersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">createUser</a>({ ...params }) -> Vectros.UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a user identity in your account. The operation is idempotent on `externalId`: if a user with the same `externalId` already exists, the existing record is returned instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing user was returned) tells the two apart. To overwrite an existing user's mutable fields (email, status, payload, schema binding) instead of returning it unchanged, set `?upsert=true` (this also requires the `users:u` scope). Requires the `users:c` scope to create. Being returned the existing user on a collision is a read of that user's data and additionally requires the `users:r` scope — a credential holding `users:c` alone receives a `400` ("already exists") on collision instead of the user. A context-confined credential additionally receives the collision echo (or, with `?upsert=true`, is allowed to overwrite) only when the colliding user holds an access profile in the credential's own app context — a cross-context collision otherwise gets the same uniform `400` instead of the other context's user data. One narrow exception on the plain (non-upsert) echo only: the CLI's no-code bootstrap credential can be echoed a colliding user across app contexts, needed for a blueprint to idempotently re-apply against a service principal it provisioned in a non-default context; this does not extend to `?upsert=true`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.createUser({
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">getUser</a>({ ...params }) -> Vectros.UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single user by its Vectros-assigned ID. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.getUser({
    id: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">updateUser</a>({ ...params }) -> Vectros.UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates mutable fields on an existing user (such as email, status, payload, or schema binding). The `type` field is immutable after creation, and `email` cannot be changed while an invitation to that user is still outstanding — revoke the invitation, or invite the new address instead. This endpoint also activates an invited user: a PUT that moves a PENDING user to ACTIVE and carries `inviteToken`, `externalSubject`, and `emailVerifiedAttestation=true` completes the invitation. **`externalSubject` set this way is NOT an authentication binding and does not enable sign-in anywhere** — not the Vectros developer portal, not any other Vectros app, and not `/v1/auth/token/exchange` either; both are granted only by the invitee authenticating themselves. A subject stored through `PUT /v1/users/{id}` does not make the person a member of your account: it is ignored for the tenant claims in sign-in tokens, the developer portal's memberships list and tenant switching, and an ownership transfer. To give such a person access, delete the user and invite them again; accepting the invitation binds the subject and counts it. If the invitee needs access to the developer portal or another Vectros app, send them the invitation link and let them accept it directly. If the invitee needs to sign in via token exchange, have them redeem `inviteToken` themselves at `/v1/auth/token/exchange` with their own credential — Vectros verifies it there and computes its own value for this field from the verified credential. The value you send here is stored exactly as-is, with no normalization, and does NOT automatically match or deduplicate against what a later token-exchange sign-in computes for the same real-world identity. Call this endpoint directly only if you run your own backend and want Vectros to record which of your own users a given account corresponds to — treat this field as informational for that purpose, not as a way to pre-authorize sign-in. Requires the `users:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.updateUser({
    id: "550e8400-e29b-41d4-a716-446655440000",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">deleteUser</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a user identity. This cannot be undone. If the user is a pending invitation, the associated access profile created for that invitation is also removed. Requires the `users:d` scope. Deleting your account's last OWNER is refused (409) — an account must always retain at least one owner. Called by a context-confined credential, deletion is also refused (409) when the user holds access in an app context other than the caller's own — remove the user from the caller's own context first, or use a credential with cross-context reach.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.deleteUser({
    id: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">lookupUsers</a>({ ...params }) -> Vectros.UserPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up users by a schema lookup field, with the query criteria carried in the request body rather than the URL. Use this when looking up by a sensitive (blind-indexed) field: the value is blind-indexed server-side and never appears in the URL, request logs, or proxies. The query semantics are identical to the GET /v1/users lookup, which rejects sensitive-field values and directs you here. Returns a page in the `{data, nextCursor}` envelope. Requires the `users:r` scope. A context-confined credential only sees users who hold an access profile in the credential's own app context — others are silently absent from the page, not an error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.lookupUsers({
    type: "person_v1",
    field: "ssn"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.IdentityLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">userExistsByEmail</a>({ ...params }) -> Vectros.UserExistsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers "does a user with this email hold an ACTIVE access profile in this app context" — a narrow existence check, not a general lookup. `exists` is false for a member whose access to this context has been suspended, not only for a member who was never granted it. The answer is scoped to the `contextId` you supply: it does not reveal whether the email exists elsewhere in your tenant or account, only whether it belongs to an active member of the named context. Returns `{exists, userId, status}` — never the full user record — so a caller asking "does X exist" cannot receive that user's payload/schema binding/etc. as a side effect. Useful for resolving an email you were handed (for example, by an org-admin adding an existing member to another org) to a `userId`, without paging through the full context membership. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.userExistsByEmail({
    email: "user@example.com",
    contextId: "myapp"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UserExistsByEmailRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="/src/api/resources/identity/client/Client.ts">getUserVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes to a user, most recent first, including after the user has been deleted. Identity history is always recorded. Post-delete, this is readable by an account-level (root) API key only — a context-confined credential 404s after the delete, the same response it would get for a nonexistent id. Sensitive field values are redacted when an entry is written; an entry stored without that redaction (if the schema declared the field sensitive after the entry was written) has them masked when served, unless your credential may reveal them. A credential that may update users and has no reveal scope is not shown entries that changed only sensitive values. Returns a page in the `{data, nextCursor}` envelope. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.identity.getUserVersions({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetUserVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `IdentityClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance
<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">createErasureRequest</a>({ ...params }) -> Vectros.ErasureRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submits an erasure request for a single end-subject (a user, or an identity entity in any namespace). Erasure deletes the records, documents, folders and record schemas the subject solely owns across the declared contexts (and, for a user, its access profiles there), plus its identity and lookup rows when all contexts are covered. A folder that still holds, or a schema that is still used by, something the erasure does not delete is kept and still names the subject. Rows co-owned with another owner scope or principal are kept, except a record or document whose schema's `erasedWith` lists the subject's dimension (`userId` or `scope:<namespace>`), which is deleted; read-access log entries are not erased. Each record or document the erasure deletes, and the user or entity itself when it is deleted, is charged like any other delete. Deleting a folder or schema this way is not charged. The request is asynchronous: it returns 202 with a `requestId`; poll `GET /v1/erasure-requests/{id}` until the job completes to obtain the result summary. Requires a root API key — a scoped credential is rejected with 403.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.createErasureRequest({
    idempotencyKey: "erase-8412",
    subjectType: "user"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getErasureRequest</a>({ ...params }) -> Vectros.ErasureRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Polls an erasure request by id. While the job is still running this returns its status only; once it completes, the response also includes the result summary (which contexts were swept, per-context deletion counts, whether the identity was kept, and reports of dangling references and of the shared rows that were kept). Requires a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getErasureRequest({
    id: "er_550e8400e29b41d4a716446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetErasureRequestRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">createExport</a>({ ...params }) -> Vectros.ExportRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts an asynchronous export of one environment's data, that of the API key's tenant (live or test; export each separately): every app context in it and its tenant-wide data (users, identity namespaces and entities, identity providers), or only the contexts you list in `contextScope`. Rows are written as gzipped NDJSON in the shape the API returns them, with your uploaded files and the text of documents created from text, in tar volumes, plus a `manifest.json` listing every file with its SHA-256. Version history is not exported. Sensitive field values are masked unless you set `revealSensitive`; an export that reveals them is recorded in the read-access log. Poll `GET /v1/admin/export/{id}` for the result. An export is not a point-in-time copy: rows written while it runs may or may not be in it. Exports are charged by size when they complete, and each download of a volume or the manifest as data-out, by the bytes it served. One tenant or context export runs at a time in each environment, and one subject export at a time per person; each kind has its own daily number for each environment, and every export a size limit, set by your plan; an export still running 2 days after it was accepted fails. With `scope: subject` it exports one person's data: every record, document and folder whose `userId` or `scopes` name the person, including rows they share with others, in every context or the ones you list, plus their identity row, a user's access profiles, and the ids of the rows that reference them. Configuration is not in a subject export. A person named only inside a field's value, not in `userId` or `scopes`, is not found. Optionally, `includeTypes` limits an export to the records and documents of the named record types; leave it out to export every type. Requires a root API key; a scoped credential is rejected with 403.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.createExport();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getExport</a>({ ...params }) -> Vectros.ExportRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reports an export job. Once it has completed, and for 7 days after, the response carries short-lived download URLs (valid for up to 15 minutes) for `manifest.json` and for every volume, and a summary of the manifest; poll again for fresh URLs. `manifest.complete` is false, with `incompleteReasons`, when the export may be missing data; `manifest.completenessVerified` says whether an independent check confirmed it. A failed job carries `failureReason`. Requires a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getExport({
    id: "exp_550e8400e29b41d4a716446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">cancelSelfErasure</a>({ ...params }) -> Vectros.SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels the signed-in user's own scheduled account deletion in this app while its waiting period runs; nothing is deleted. Once the deletion has started it can no longer be cancelled. Like requesting it, cancelling needs a fresh ID token proving the user just signed in (not the one that requested the deletion), so a deletion the user asked for cannot be cancelled with an API key alone. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.cancelSelfErasure({
    id: "er_550e8400e29b41d4a716446655440000",
    body: {
        idToken: "eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CancelSelfErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getPendingSelfErasure</a>() -> Vectros.SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the signed-in user's account deletion in this app that is still scheduled or running, so the app can show when it will happen and offer to cancel it. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getPendingSelfErasure();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">requestSelfErasure</a>({ ...params }) -> Vectros.SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Schedules the deletion of the signed-in user's own account in this app: their data in this app context and their access to it. Data in your other app contexts is not touched. The user's identity record is deleted too, unless the user still has access or data in another app context of your account, is an owner of the account, or Vectros could not check this. The deletion starts after the app's waiting period (`selfErasureGraceDays`, default 7 days), during which the user can cancel it, and the user is emailed when it is scheduled and when it completes (to the verified email in the ID token). Each record or document it deletes, and the user's identity record when it is deleted, is charged to your Vectros account like any other delete. Requires the user's own scoped token, a fresh ID token proving they just signed in, and account deletion turned on for this app (`allowSelfErasure` on the app context). Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token. The account owner cannot use it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.requestSelfErasure({
    idToken: "eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.SelfErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getSelfErasure</a>({ ...params }) -> Vectros.SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one of the signed-in user's own account deletions in this app, in any status; once it has completed, with the certificate of what was removed. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getSelfErasure({
    id: "er_550e8400e29b41d4a716446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetSelfErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">downloadSelfExport</a>({ ...params }) -> Vectros.SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns links to the signed-in user's completed data export in this app: the manifest and each archive volume, valid for 5 minutes. Like starting the export, downloading it needs a fresh ID token proving the user just signed in (not the one that started the export), so an export cannot be collected with an API key alone; each download request needs its own. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.downloadSelfExport({
    id: "exp_550e8400e29b41d4a716446655440000",
    body: {
        idToken: "eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DownloadSelfExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getLatestSelfExport</a>() -> Vectros.SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the signed-in user's most recent data export in this app, in any status, so the app can show its progress and offer the download. Carries no download links. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getLatestSelfExport();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">requestSelfExport</a>({ ...params }) -> Vectros.SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts an export of the signed-in user's own data in this app: the records, documents and folders that deleting their account would remove from this app context, their profile and their access to this app. Data that account deletion would keep because it also belongs to someone else, and data the app leaves out of a person's export, is not included; the export then says that some data was withheld. Sensitive fields are included unless the app masks them (`selfExportMasksSensitive`). When the export is ready, the user is emailed at the verified email in the ID token, unless the app turned the email off (`selfExportReadyEmail: false` on the app context, or `readyEmail: false` in this request where the app context allows it; `readyNotice` `turned_off`); when the token carries no email, none is sent (`readyNotice` `no_address`). Without an email the app polls `GET /v1/me/export`. The user downloads it with `POST /v1/me/export/{id}/download` within 24 hours. One export per user per app every 24 hours. Requires the user's own scoped token, a fresh ID token proving they just signed in, and exporting turned on for this app (`allowSelfExport` on the app context). Optionally, `includeTypes` limits the export to the user's records and documents of the named types; folders and documents without a type are then left out. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token. The account owner cannot use it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.requestSelfExport({
    idToken: "eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.SelfExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="/src/api/resources/compliance/client/Client.ts">getSelfExport</a>({ ...params }) -> Vectros.SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one of the signed-in user's own data exports in this app, in any status. Carries no download links. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.compliance.getSelfExport({
    id: "exp_550e8400e29b41d4a716446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetSelfExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ComplianceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Folders
<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">listFolders</a>({ ...params }) -> Vectros.FolderPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your folders. Pass `parentFolderId` to list the direct children of a specific folder (tree navigation); omit it for a flat list across your account. You can also filter by owner using `userId` or `scope`. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `folders:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.listFolders({
    parentFolderId: "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: "group:eng-team",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListFoldersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">createFolder</a>({ ...params }) -> Vectros.FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a folder to organize your documents and records. If `parentFolderId` is omitted, the folder is created under your context's default root folder. Folder creation is idempotent by (slug + parent): if a folder with the same slug already exists under the same parent, that existing folder is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing folder was returned) tells the two apart. To overwrite an existing folder's mutable fields instead of returning it unchanged, set `?upsert=true` (this also requires the `folders:u` scope). Requires the `folders:c` scope to create. Being returned the existing folder on a collision is a read of that folder's data and additionally requires the `folders:r` scope — a credential holding `folders:c` alone receives a `400` ("already exists") on collision instead of the folder.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.createFolder({
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateFolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">getFolder</a>({ ...params }) -> Vectros.FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single folder by its ID. Requires the `folders:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.getFolder({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetFolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">updateFolder</a>({ ...params }) -> Vectros.FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a folder's name and description. Omitted fields are preserved (a null does not clear a field). The slug and parent folder are immutable and cannot be changed here. Requires the `folders:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.updateFolder({
    id: "id",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateFolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">deleteFolder</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a folder. The folder must be empty — it must contain no documents, no records, and no sub-folders — and must not be protected. Your context's root folder is protected and cannot be deleted. Requires the `folders:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.deleteFolder({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteFolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">patchFolder</a>({ ...params }) -> Vectros.FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a folder using an RFC 7386 JSON Merge Patch. The `name`, `description`, and ownership fields (`userId`, `scopes`) are applied when present and left unchanged when omitted; sending any of these as null is rejected, because clearing a field is not supported (omit it instead). Any other field except `expectedVersion` is rejected: `slug` and `parentFolderId`, which are immutable (a folder cannot be re-slugged or moved via the API), and the fields only a response carries, such as `id` and `version`. Pass `expectedVersion` for optimistic concurrency (you get a 409 if the folder changed since you last read it). Requires the `folders:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.patchFolder({
    id: "id",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.PatchFolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="/src/api/resources/folders/client/Client.ts">getFolderVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for a folder, newest first. Folder version history is always recorded; there is no setting to turn it off. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `folders:r` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.folders.getFolderVersions({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetFolderVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FoldersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Inference
<details><summary><code>client.inference.<a href="/src/api/resources/inference/client/Client.ts">listInferenceModels</a>() -> Vectros.ModelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every model that at least one plan includes, whatever your plan: `availableOn` names each model's plan tiers. Each entry also carries the context window and the credit rates per 1K input and output tokens: `regionPricing.base` for global-region requests, `regionPricing.us` for default requests, `longContext` for prompts over its threshold, and `cachePricing` for prompt-cache tokens on a model that has cache prices. A model reached through a `providerAlias` is not listed. Use this to populate model pickers and to validate a request before calling `/v1/chat`, `/v1/rag`, or `/v1/documents/{id}/ask`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.inference.listInferenceModels();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `InferenceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="/src/api/resources/inference/client/Client.ts">chatInference</a>({ ...params }) -> core.Stream&lt;Vectros.ChatStreamEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Streams a model response as Server-Sent Events (SSE). Send the full conversation history in the `messages` array; a message with role `system` is extracted and used as the system prompt. On a pre-paid account, token cost is debited from your inference balance; usage-billed accounts accrue it for post-billing. A request routed through your own `providerAlias` incurs no Vectros token cost. A per-call platform fee is charged to your monthly credit allowance, except when the call fails before any output is streamed: 0.2 credits for a call of up to 30 seconds, then 2 credits per 5 minutes of the call's duration. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.inference.chatInference({
    messages: [{
            role: "system",
            content: "content"
        }]
});
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ChatRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InferenceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="/src/api/resources/inference/client/Client.ts">documentAsk</a>({ ...params }) -> core.Stream&lt;Vectros.DocumentAskStreamEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Loads a single document's extracted text, supplies it as context, and streams a model answer about it. The document must have finished processing and have text. If the document exceeds the 32,000-token input cap (estimated as the stored text's bytes divided by 4, about 128,000 bytes), the call returns 413 with no credits charged — use `POST /v1/rag` instead to answer over larger or multi-document collections. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.inference.documentAsk({
    id: "id",
    prompt: "prompt"
});
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DocumentAskRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InferenceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="/src/api/resources/inference/client/Client.ts">ragInference</a>({ ...params }) -> core.Stream&lt;Vectros.RagStreamEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs hybrid search over your indexed content, then streams a model answer grounded in the top results. The SSE stream emits a `search_results` event first (carrying the matched results and their metadata), an optional `truncation_warning` if some retrieved results were dropped before the prompt was built — either because they didn't fit the model's context window or because a result had no groundable text to include — then `content_delta` chunks, and finally a terminal `done` event. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.inference.ragInference({
    query: "query"
});
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RagRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InferenceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Records
<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">batchGetRecords</a>({ ...params }) -> Vectros.BatchGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches multiple records by ID in one call (`ids`, maximum 100). The response contains only the records you can access — any id that does not exist, belongs to another account/AppContext, or is outside your token's scope is silently omitted, with no per-id existence signal, matching the not-found behavior of the single-record GET. Payloads are hydrated the same way a by-id GET hydrates them (payloads externalized to object storage are rehydrated for this response). Requires the `records:r` scope (and, for a scoped token, `records:r:<type>` per record type).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.batchGetRecords({
    ids: ["550e8400-e29b-41d4-a716-446655440000"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.BatchGetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">batchLookupRecords</a>({ ...params }) -> Vectros.BatchLookupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reserved endpoint for batch lookup and reference resolution. With the `records:r` scope it answers 501 (not implemented). The published response shape correlates results to each input and carries a per-item status envelope. Requires the `records:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.batchLookupRecords();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.BatchLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">batchWriteRecords</a>({ ...params }) -> Vectros.BatchWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Writes up to 50 records per request in `best_effort` mode and up to 50 with `atomicity: all_or_nothing`, in a single request. Each item in `items` has exactly the same shape, and goes through exactly the same validation, authorization and idempotency rules, as the body of a single `POST /v1/records` — including schema validation, `externalId` idempotency, unique-field enforcement, and the `records:c:<type>` scope check, which is applied per item against that item's own record type. A batch is not a way to write a type your credential could not write one at a time.

`atomicity` selects how the batch commits. `best_effort` (the default) writes each item independently: some can succeed while others fail, and each item's own outcome is reported. When the request runs out of time, the items it did not start report `not_attempted`: nothing was written or charged for them, so send them again. `all_or_nothing` commits every item in one transaction — if any item fails, no record is created or updated at all, and every item that was itself fine reports `not_committed` while the ones that failed report why. Because the transaction is bounded by the number of stored entries rather than by the number of records, a large `all_or_nothing` batch can be refused as too large to commit atomically even when it is within the item limit; the error says so, and nothing is written when it happens. Each `externalId` and each value of a `unique` lookup field counts as one more entry per record: up to 48 records that each carry an `externalId` fit in one `all_or_nothing` batch, and about 32 when each also carries one `unique` value.

Within one `all_or_nothing` batch a unique value cannot move from one record to another: an item that takes an `externalId` or `unique` value another item in the same batch releases is refused with the whole batch. Send the two writes in separate requests.

The response is HTTP 200 whenever the batch was processed at all — including when every item failed — so always inspect `results` rather than relying on the status code. Match each result to the item you sent using its `index`. Give every item an `externalId`: after a `504`, or when no answer arrives, some or all of the items may have been written. Send the same batch again: an item whose `externalId` was already written is not created a second time (it reports `conflict` when your credential cannot read the record), and an item without one is created again, unless a unique field refuses it. Requires the `records:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.batchWriteRecords({
    items: [{}]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.BatchWriteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">listRecords</a>({ ...params }) -> Vectros.RecordPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of records in your account as a `{data, nextCursor}` page. Supply exactly one of `type`, `folderId`, or `recent=true` to choose the mode: `type` lists all records of a single type; `folderId` lists all records in a folder (any type); and `recent=true` returns the account-wide recently-updated feed across all types, newest first. You may combine `type` with `folderId` to list a single type within a folder. The owner filters (`userId`, `scope`) further narrow the type and folder modes; the `recent` feed is standalone and ignores all filters. Each token only sees the record types it is scoped to read. Requires the `records:r` scope. By default the response returns the indexed projection of each record; set `includePayload=true` to include full payloads. A page can hold fewer than `limit` records (or none) while `nextCursor` is set: page until it is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.listRecords({
    type: "intake_form",
    folderId: "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: "group:eng-team",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListRecordsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">createRecord</a>({ ...params }) -> Vectros.RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new record of a given type. The `payload` is validated against that type's schema before the record is stored. Identify the type by sending `typeName`, `schemaId`, or both (they must agree); if you send only `schemaId`, the type is taken from that schema. Optionally supply an `externalId` to make the create idempotent — if a record of the same type with the same `externalId` already exists in your context, that existing record is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing record was returned) tells the two apart. To overwrite an existing record's content instead of returning it unchanged, set `?upsert=true` (this also requires the `records:u:<type>` scope). Requires the `records:c:<type>` scope to create. Being returned the existing record on a collision is a read of that record's data and additionally requires the `records:r:<type>` scope — a credential holding `records:c:<type>` alone receives a `400` ("already exists") on collision instead of the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.createRecord({
    body: {
        typeName: "intake_form",
        schemaId: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
        payload: {
            "first_name": "Jane",
            "email": "jane@example.com"
        },
        folderId: "f47ac10b-58cc-4372-a567-0e02b2c3d479"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">getRecord</a>({ ...params }) -> Vectros.RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single record by its Vectros-assigned ID, including its full payload (payloads that were externalized to object storage are rehydrated for this response). Sensitive fields are masked according to the record's schema. Requires the `records:r:<type>` scope. A record outside your account or scope returns 404 (not found) rather than revealing its existence. By default the read is eventually consistent: a write that completed moments ago may not be visible yet. Pass `consistent=true` for a strongly consistent read that always reflects every write completed before the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.getRecord({
    id: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">updateRecord</a>({ ...params }) -> Vectros.RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a record's payload and mutable fields. This is a full replacement: the `payload` you send overwrites the existing payload entirely, so include every field you want to keep (use the PATCH endpoint to change only specific fields). `typeName` and `schemaId` are immutable and cannot be changed. The new payload is validated against the record's schema. Pass `expectedVersion` to make the update conditional on the record not having changed since you last read it (optimistic concurrency). Requires the `records:u:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.updateRecord({
    id: "550e8400-e29b-41d4-a716-446655440000",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">deleteRecord</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a record. This is a hard delete: the record is removed and a tombstone is recorded (you can later retrieve it via `GET /v1/records/{id}/tombstone`), plus an audit-trail entry when the record's type keeps version history (`capabilities.auditHistory`, on by default). While that history is kept, `POST /v1/records/{id}/restore` can bring the record back as a new record, without the values of its sensitive fields. Requires the `records:d:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.deleteRecord({
    id: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">patchRecord</a>({ ...params }) -> Vectros.RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a record using an RFC 7386 JSON Merge Patch. The `payload` object is deep-merged into the existing payload: keys you send overwrite (recursing into nested objects), a key set to null is deleted, and keys you omit are left unchanged — so you can change a single field without re-sending the rest (unlike the full-replacement PUT). Top-level fields (`status`, `folderId`, `userId`, `scopes`) are set when present and left unchanged when omitted; sending a top-level field as null is rejected (clearing a top-level field is not supported — omit it instead). Any other field except `expectedVersion` is rejected: `typeName`, `schemaId`, `externalId`, and `indexMode`, which are immutable; `expiresAt`, which you change with `PUT /v1/records/{id}`; and the fields only a response carries, such as `id` and `version`. The merged result is validated against the schema. Pass `expectedVersion` to make the patch conditional (optimistic concurrency, 409 on conflict). Requires the `records:u:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.patchRecord({
    id: "550e8400-e29b-41d4-a716-446655440000",
    body: {
        payload: {
            "status": "done"
        },
        expectedVersion: 5
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.PatchRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">deleteRecordIf</a>({ ...params }) -> Vectros.RecordDeleteIfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a record only if every condition in `where` holds for the values it holds at the moment it is deleted: use it to discard a draft nobody has submitted, or to clean up a claim that has not been renewed, when another request may be changing the record at the same time. If a condition does not hold, nothing is deleted and the request is refused with `DELETE_IF_CONDITION_NOT_MET`; do not repeat it unchanged, read the record. A change to a field you do not test does not refuse it. Apart from the conditions it deletes as `DELETE /v1/records/{id}` does, with the same version-history entry and delete triggers, except that a record another request deletes first, while this one runs, is `404`. A string, number, boolean, date, instant, enum or reference field can be tested unless it is sensitive (otherwise `400` `DELETE_IF_FIELD_NOT_ELIGIBLE`). When the record's payload is stored externally (see `payloadExternalized` on the record), only fields declared `inline: true` can be tested; any other is `400` `DELETE_IF_PAYLOAD_EXTERNALIZED`. Send an `Idempotency-Key` to make a retry safe. Requires both the `records:d:<type>` and the `records:r:<type>` scope, because the answer tells you something about the values you test, with ownership checked as for deleting and reading the record. Charged as a record delete.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.deleteRecordIf({
    idempotencyKey: "discard-draft-8412",
    id: "id",
    where: {
        "status": {
            "eq": "draft"
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RecordDeleteIfRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">aggregateRecords</a>({ ...params }) -> Vectros.RecordAggregateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Counts the records of a type, optionally narrowed by a lookup match (the same fields and rules as `POST /v1/records/lookup`) or by owner (`userId`, `scope`, as on `GET /v1/records`), and can compute `sum`, `min`, `max` and `avg` of a field and a count grouped by a field in the same call. Only records you can read are counted, exactly the records paging the equivalent lookup or list would return.

One call examines at most 10,000 records, 20 MB of data or 10 seconds, whichever comes first. When it stops before the end, `complete` is false, `count` is a lower bound, and `nextCursor` continues the aggregate: pass it back as `startFrom` with the rest of the request unchanged, and combine the results (counts and sums add, take the smallest `min` and the largest `max`, recompute `avg` from `sum` and `valueCount`; group counts add exactly while every call's `groups.complete` is true). The result is exact or a stated lower bound, never an estimate. It is not a snapshot: a record written while an aggregate is being continued can be counted twice or not at all, since each call counts the records as it reads them.

A field you aggregate or group by must be kept inline by the type's schema (a lookup field, a `sortBy` target, or a field marked `filterable` or `inline`), and must not be sensitive. Each call is billed as one read for each started 1,000 records it examines or each started 1 MB of data it processes, whichever is larger, and at least one. With an `owner` filter, the records examined include the owner's records of other types. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.aggregateRecords({
    type: "invoice"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RecordAggregateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">lookupRecords</a>({ ...params }) -> Vectros.RecordLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds records by the value of a lookup field declared on the type's schema. Provide exactly one lookup mode: `value` (exact match), `from`+`to` (inclusive range) or `prefix` (string fields only); range and prefix lookups need a field declared with `rangeEnabled`. Range and prefix results are ordered by the field's value, exact-match results by the lookup's sort key (on a `rangeEnabled` field, by record key instead), ascending unless `order=desc`. Range and prefix lookups are not supported on a sensitive field, because its value is stored as a blind index and has no sortable order. An exact-`value` lookup on a sensitive field is also rejected on this GET endpoint — the value must not appear in the URL — so use the `POST /v1/records/lookup` body variant for sensitive fields.

A `value` lookup can additionally be narrowed to a window of the lookup field's **sort key** using `sortFrom` and/or `sortTo` (inclusive) — for example, one session's records created since a timestamp. The sort key is whatever the schema declares as that lookup's `sortBy` (`createdAt` by default, `lastUpdated`, or another field), and bounds are given in that field's own units — epoch milliseconds for the two timestamp options. **Records that have no value for the sorted field are never included in a bounded window** — they are ordered ahead of every record that does have one, and a `sortFrom`/`sortTo` window only ever selects from records carrying a value. The sorted field does not have to be `required`.

Narrowing is available on any equality lookup your schema declares, including one beyond the fast-lookup budget, and on `externalId` — which is always ordered by creation time, so its bounds are epoch milliseconds whatever the schema says. It is rejected (`400`) for a field declared with `rangeEnabled`, for a lookup whose `sortBy` names a sensitive field (a sensitive value is stored as a blind index and has no order), and for a window whose start is after its end. Ownership fields are not lookup fields on this endpoint at all — see the `field` parameter.

While paging a narrowed lookup, keep every other parameter identical. The cursor is valid only for the exact query that returned it — changing `order`, `sortFrom`, `sortTo`, or dropping them altogether, is rejected rather than silently resumed at a position that means something different in the new query.

Results are paginated: set `limit` for the page size and pass the returned `nextCursor` back as `startFrom` for the next page. **Keep paging until `nextCursor` is null** — a page can come back empty or shorter than `limit` while more results remain, so an empty page is not the end of the results. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.lookupRecords({
    type: "intake_form",
    field: "email",
    value: "jane@example.com",
    values: ["open"],
    prefix: "jane",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.LookupRecordsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">lookupRecordsByBody</a>({ ...params }) -> Vectros.RecordLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Body-based equivalent of `GET /v1/records/lookup`. Use this when looking up by a sensitive field: the value travels in the request body (and is blind-indexed server-side) instead of in the URL query string, so it never lands in access, CDN, or proxy logs. The GET variant rejects an exact-value lookup on a sensitive field and directs you here. Non-sensitive exact-value, range (`from`+`to`), and prefix lookups also work here, as does narrowing a `value` lookup by the field's sort key with `sortFrom`/`sortTo` — see the GET variant for what the sort key is and when narrowing by it is available. Returns the same `{data, nextCursor}` envelope and uses the same pagination as the GET variant; keep paging until `nextCursor` is null rather than stopping on an empty page. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.lookupRecordsByBody({
    type: "intake_form",
    field: "ssn"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RecordLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">geocodeRecord</a>({ ...params }) -> Vectros.GeocodeQueuedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up the address of one `geo` field filled from an address (`geocode.from`) again, even though the address has not changed. The field becomes PENDING and its coordinates are removed at once, on the record and on any public copy; they are filled again only if the new lookup finds the address (status OK). Follow it with `geocodeStatus` on a read of the record. Charged 1 credit when the new result is saved on the record, like any address lookup, and counted toward the tenant's daily geocoding limit. If the record has a public view, the re-check also updates its public copy up to twice (when the old location is cleared and when the new result is saved); each of those updates is charged at the normal write rate, in addition to the 1 credit. Note that each request after the field settles starts a new, charged lookup. It is refused for a field whose coordinates you supplied, a field with no address, and a field already `PENDING`. Requires the `records:u:<type>` scope, with ownership checked as for updating the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.geocodeRecord({
    id: "id",
    field: "location"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GeocodeRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">getRecordPublicView</a>({ ...params }) -> Vectros.PublicViewCopyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a record whose type has a `publicView` in `projection` mode: what the public sees of it, which is the fields the type lists, as last copied from the record. `published` is false when the record is not public now. Requires the `records:r:<type>` scope, with ownership checked as for reading the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.getRecordPublicView({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRecordPublicViewRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">getRecordTombstone</a>({ ...params }) -> Vectros.TombstoneResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the tombstone left behind when a record was hard-deleted, confirming the deletion and recording when it happened. Look it up using the deleted record's original ID. Requires the `records:r:<type>` scope, granted without a `data_scope` restriction: the owner of a deleted record cannot be checked, so a credential confined to an ownership compartment (e.g. `data_scope: {scope:org: [org_A]}`) cannot read tombstones, including for records it owned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.getRecordTombstone({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRecordTombstoneRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">getRecordVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of past versions for a record, as a paginated `{data, nextCursor}` page. This is available only when the record type's schema has audit history enabled (the default); if it is disabled, the endpoint returns 409. Requires the `records:r:<type>` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.getRecordVersions({
    id: "550e8400-e29b-41d4-a716-446655440000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetRecordVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">incrementRecord</a>({ ...params }) -> Vectros.RecordIncrementResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Keep a counter on its own lean record type: `indexMode` `NONE`, small, the counted field `inline: true`, no `rangeEnabled`/`allowOverflow` lookups. On a searchable type an increment does not re-index the record, because the counted field cannot be searchable or filterable, except once, on the first increment after the type's schema changes. Lookups that copy the record are each updated too; whoever keeps a counter there accepts that cost. Adds `by` to one `number` field of a record as a single database operation, so concurrent requests never overwrite each other's change: each one is applied to the value as it is at that moment, with no version to match. Under heavy contention a request can still be answered `409` without an error code; retry it. Send an `Idempotency-Key` to make a retry safe: retry a `5xx` or a lost response with the same key and it is not added again (short of a fault in the platform's own key store right after the increment). The result must stay within plus or minus 9007199254740991. Optional limits in `where` are checked against the NEW value in the same operation; if one does not hold, nothing changes and the request is refused with `INCREMENT_CONDITION_NOT_MET`. The field's own schema `validation.min`/`max` always apply too. A field with no value counts as 0. The record's `version` and update time change as for any update, and it records a version-history entry and fires the type's update triggers. On a type whose `indexMode` is not `NONE` it re-indexes the record for search (and may embed it again) only on the first increment after the type's schema changes; keep a busy counter on a type with `indexMode` `NONE`. Allowed only for a `number` field that is not sensitive, searchable or filterable, not a lookup field or a lookup's `sortBy`, not an address source of a `geo` field and not copied into a public view (otherwise `400` `INCREMENT_FIELD_NOT_ELIGIBLE`). A lookup that keeps a copy of the record (`rangeEnabled`, `allowOverflow`) is updated in the same operation. When the record's payload is stored externally (under storageProfile STANDARD, at 4096 bytes or more: see `payloadExternalized` on the record), only a field declared `inline: true` can be incremented; any other is `400` `INCREMENT_PAYLOAD_EXTERNALIZED`. Requires the `records:u:<type>` scope, with ownership checked as for updating the record. Charged as a record update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.incrementRecord({
    idempotencyKey: "booking-8412",
    id: "id",
    field: "booked",
    by: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RecordIncrementRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">restoreRecordVersion</a>({ ...params }) -> Vectros.RecordRestoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts a record back to an earlier state from its version history: the state it had immediately before the change recorded by the version-history entry you name (`versionId`, from `GET /v1/records/{id}/versions`). The restore is an ordinary update of the record's `payload`: it is validated against the schema, checks unique fields, runs triggers and webhooks, writes a normal version-history entry (an update whose change reason names the entry restored from) and is charged as one update. A restore never changes a record's ownership, scopes, folder, type or `externalId`. Sensitive fields are kept redacted in version history, so they cannot be restored: each keeps its current value and is listed in `notRestored`.

A record that has been deleted can be restored too, while its version history is kept: omit `versionId` to restore it as it was when it was deleted. It comes back as a NEW record, with a new `id`, created in the same app context through the normal create path (charged as one create), with the owner, scopes and `externalId` its version history records, not the folder it was in (an entry written before 0.34.0 records an organization and a client in place of scopes: they come back as its `org:` and `client:` scopes); an item that had no owner records none, and that is set as for any create. Creating it for that owner must be allowed to you, as for any create. Restoring it again from the same version returns the record already restored when it has an `externalId` (`200`; from another version, `409 RESTORED_FROM_ANOTHER_VERSION`); without one, each restore creates another copy, so send an `Idempotency-Key` to make a retry safe (short of a fault on our side right after the restore: a retry can then create a second copy). References to the old `id` are not updated. Restoring a deleted record requires the `records:c:<type>` scope as well, and access to all of that type's data (a grant limited to some of it is not enough).

Data that was erased (a right-to-erasure request, or a deleted app context or account) cannot be restored. Requires the `records:r:<type>` and `records:u:<type>` scopes. The record type's schema must have audit history enabled (the default). Restore follows the item too: any entry of the item's history can be restored by a caller who may write the item now; restoring a deleted item needs what its creation would.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.restoreRecordVersion({
    idempotencyKey: "restore-8412",
    id: "550e8400-e29b-41d4-a716-446655440000",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RestoreRecordVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="/src/api/resources/records/client/Client.ts">setRecordIf</a>({ ...params }) -> Vectros.RecordSetIfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets one or more fields of a record only if every condition in `where` holds, as a single database operation. The conditions are checked against the values the record holds at that moment. When the change itself makes a condition false, only one of several racing requests succeeds: use it to claim a job, move a record from one status to the next, or take a lease. Unlike an update with `expectedVersion`, a change to an unrelated field does not refuse it. If a condition does not hold, nothing changes and the request is refused with `SET_IF_CONDITION_NOT_MET`; do not repeat it unchanged, read the record. New values are validated as an update validates them. The record's `version` and update time change as for any update, and it records a version-history entry and fires the type's update triggers. A field can be set when it is a string, number, boolean, date, instant or enum that is not sensitive, not listed in the `fields` of the type's public view, not that view's `publishWhen` field, not an address source of a `geo` field and not the field that names the person of a membership; a searchable or filterable field only on a record whose `indexMode` is `NONE`; a lookup field, or a lookup's `sortBy`, unless the lookup is `unique`, `rangeEnabled` or beyond the type's fast-lookup budget (an `allowOverflow` or composite lookup) (otherwise `400` `SET_IF_FIELD_NOT_ELIGIBLE`). Any of those types, and a reference (`eq`, `in` and `exists`), can be tested in `where` unless it is sensitive. When the record's payload is stored externally (see `payloadExternalized` on the record), only fields declared `inline: true` can be set or tested; any other is `400` `SET_IF_PAYLOAD_EXTERNALIZED`. Send an `Idempotency-Key` to make a retry safe. Requires both the `records:u:<type>` and the `records:r:<type>` scope, because the answer tells you something about the values you test, with ownership checked as for updating and reading the record. Charged as a record update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.records.setRecordIf({
    idempotencyKey: "claim-8412",
    id: "id",
    set: {
        "status": "claimed",
        "claimedBy": "worker-7"
    },
    where: {
        "status": {
            "eq": "ready"
        },
        "leaseUntil": {
            "lt": {},
            "orAbsent": true
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RecordSetIfRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RecordsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Schemas
<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">listSchemas</a>({ ...params }) -> Vectros.SchemaPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the record schemas defined in your account. Filter by `userId` or `scope` to scope to an owner, by `surface` to list the types bindable to one surface, or by `recordType` to resolve the single schema for a type directly. Filtering by `surface=user` lists your account-wide identity schemas regardless of the calling context (a `user`-surfaced schema always has one tenant-wide home). Filtering by `surface=entity` returns your own app context's entity schemas first, then the tenant-wide home's, through a single cursor — an entity schema may live in either home depending on where its namespace is placed (see `POST /v1/namespaces`). Every other listing covers the calling context only. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.listSchemas({
    userId: "550e8400-e29b-41d4-a716-446655440000",
    scope: "org:6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    surface: "document",
    recordType: "intake_form",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListSchemasRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">createSchema</a>({ ...params }) -> Vectros.SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Defines a new record type with optional field definitions, validation rules, and lookup indexes. Idempotent by `typeName` within the same ownership scope: re-creating an existing `typeName` returns the existing schema rather than failing. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing schema was returned) tells the two apart. To reconcile an existing schema to the submitted shape instead of returning it unchanged, set `?upsert=true` (this also requires the `schemas:u` scope; only legal schema changes are applied — migration-locked changes are rejected). Requires the `schemas:c` scope to create. Being returned the existing schema on a collision is a read of that schema's data and additionally requires the `schemas:r` scope — a credential holding `schemas:c` alone receives a `400` ("already in use") on collision instead of the schema. A `basedOn` variant that applies to a scope (one that declares `scopes`, or that takes a scope from your credential when you leave `scopes` out) governs every caller in that scope who has no variant of their own, so creating one requires `schemas:u` as well as `schemas:c`; a variant owned only by a `userId` requires only `schemas:c`. A variant of a public record type also requires the public-publish capability, because it publishes its records.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.createSchema({
    body: {
        typeName: "intake_form",
        displayName: "Client Intake Form",
        description: "Captures initial client information",
        fields: [{
                fieldId: "first_name",
                fieldType: "string",
                required: true,
                searchable: true
            }, {
                fieldId: "email",
                fieldType: "string",
                required: true
            }],
        lookupFields: [{
                fieldName: "email",
                unique: true
            }],
        capabilities: {
            "auditHistory": true
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.CreateSchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">getSchema</a>({ ...params }) -> Vectros.SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single record schema by its id. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.getSchema({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetSchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">updateSchema</a>({ ...params }) -> Vectros.SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a record schema. Fields you omit are preserved; `typeName` is immutable and cannot be changed. Collection fields (`fields`, `lookupFields`, `renderHints`, `capabilities`) are replaced in full when supplied. Because `capabilities` is replaced in full, omitting `triggersEnabled` clears it — the request is refused with 409 if that would disable triggers while trigger rules still fire off this schema, so delete those rules first. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.updateSchema({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateSchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">deleteSchema</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a record schema. The request is refused with 409 if records of this type still exist — delete those records first, since every record must reference a live schema. A customization (`basedOn` with an owner) is refused only while records bound to it exist; in a type with more than 10,000 records the check cannot finish, and it then counts as in use. The same applies to documents bound to this schema (for a schema declaring the `document` surface) — delete those documents first. A lineage base (a schema other schemas declare `basedOn`) also cannot be deleted while any such variant still exists — delete the variant schema(s) first. It is likewise refused while any trigger rule fires off this schema — delete those trigger rules first — and, for a schema declaring the `user` or `entity` surface, while any user or entity bound to it still exists. Requires the `schemas:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.deleteSchema({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteSchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">getBackfill</a>({ ...params }) -> Vectros.SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The latest backfill or dry run of this schema, and its progress. `status` is absent when none has run. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.getBackfill({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetBackfillRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">backfill</a>({ ...params }) -> Vectros.SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a schema's lookup and search settings to records that already exist, in the background. Changing a schema does not do this on its own: until you run a backfill, a new lookup or searchable field reaches an older record only when that record is next written, and a new search mode reaches an existing record only when that record is next written. Use `dryRun` first to see how many records would change and what it would cost. A backfill and a dry run are charged for the records they check, and each record a backfill changes is charged once (see Pricing), within your monthly credit limit. A backfill starts about 90 seconds after the request, when the schema's latest change is in use everywhere; a dry run starts at once. A backfill covers records only; typed documents are not changed. If a run with the same options is already in progress, that one is returned. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.backfill({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.SchemaBackfillRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">stopBackfill</a>({ ...params }) -> Vectros.SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops the backfill or dry run in progress. Records already changed stay changed and stay charged; the rest are left as they were. Records already checked stay charged. Run a new backfill to continue: it checks every record again, and records already done are not changed again. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.stopBackfill({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.StopBackfillRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">getSchemaRepublish</a>({ ...params }) -> Vectros.PublicViewRepublishResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The progress of the latest republish of a `projection` schema's public copies. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.getSchemaRepublish({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetSchemaRepublishRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">republishSchemaPublicView</a>({ ...params }) -> Vectros.PublicViewRepublishResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a schema whose `publicView` is in `projection` mode: rewrites every record's public copy from the record as it is now, in the background. A republish also starts on its own whenever the public view changes or a variant (`basedOn`) gains or loses one of the view's `fields`, so you need this only to repair copies. Each copy written is billed as a record write. A republish may also write a published record itself, once, when its payload is in secondary storage (`payloadExternalized` is true) and it was last written before the view listed one of its `fields`. A list or lookup then returns the view's `fields` for that record. That write raises the record's `version` by one and is not billed. A record that is not published is usually left as it is. If a published record's public fields are too large for its public copy (at most 256 KB), or do not fit in the record's primary storage beside its other inline fields (lookup, filterable and `inline: true` fields), the record is not public until you save it with fields that fit. The republish counts it in `oversize`. If one is already running for the current public view and making progress, that one is returned. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.republishSchemaPublicView({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RepublishSchemaPublicViewRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="/src/api/resources/schemas/client/Client.ts">getSchemaVersions</a>({ ...params }) -> Vectros.ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes to a record schema, newest first (create, update, and delete). Schema version history is always recorded — there is no per-schema toggle to disable it. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.schemas.getSchemaVersions({
    id: "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetSchemaVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SchemasClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scripts
<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">executeScript</a>({ ...params }) -> Vectros.ScriptExecuteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs a script you previously pushed to `POST /v1/scripts`, under your own credential, and returns what it returned. Every write the script makes is buffered and committed as ONE transaction after the script finishes: either all of them land or none do, and the response is sent only after they have committed — so everything in `result` is committed state or the script's own computation over it. On any failure the body is the standard error envelope and, except for `EXECUTION_OUTCOME_UNKNOWN`, nothing the script staged is committed. A document's text is stored before the commit, so a `200` also means that the text of every document the script wrote is stored. If a text cannot be stored, the execution fails with a `500` (`errorCode` `INTERNAL_ERROR`) and nothing is committed; you can send it again, also with the same `Idempotency-Key`. Because the writes are one transaction, an entity's `externalId` cannot be freed (by a delete or by changing it) and given to another entity in the same run; the run fails with a `400` saying so. Free it in one run and reuse it in the next.

**Permission.** Requires the `scripts:x` scope — the permission to *execute* — separate from the `scripts:c` permission to push scripts. Bare `scripts:x` grants every script in the context; `scripts:x:<name>` grants exactly that script name, every version of it. Execution discloses no source, so `scripts:r` is not needed. Inside the script, every read and write is enforced by your credential's data scopes exactly as the equivalent REST call would be — `scripts:x` alone can read and write nothing.

**Input.** Your script sees `input.event` (the literal `"execute"`), `input.userId` (your credential's user id, or null), and `input.params` (the `input` object you sent, verbatim). That is the same `input` grammar a trigger rule uses, so one script can serve both by branching on `input.event`. When the script version declares an `inputSchema`, your `input` is checked against it before anything runs (a `400` naming every problem, the same words a script tool's call gets) and an optional member sent as null is removed; a version without one gets `params` unvalidated, and a script that needs a shape checks for it and throws. The script's `declaredInputContract` is documentation for readers and is not enforced.

**Budget.** Seconds of useful work: the script has up to 25 s of wall clock and a bounded number of statements and host calls; a runaway script is stopped early with `RESOURCE_LIMIT_EXCEEDED`. The transaction is bounded by the number of stored entries it writes — 100 entries after merging — rather than by the number of entities: creating a folder costs 4 entries; creating a plain text document or a record costs 1 entry plus one per range-indexed lookup field and per lookup past the first 7 (`allowOverflow`), plus one for an `externalId` and one per value of a `unique` lookup field. So "create a folder and file N documents" holds about 92 plain documents, 46 with one range field, 30 with two, and 46 plain documents that each carry an `externalId`; deleting a record or document costs 3 entries (2 if it keeps no history) plus the same extras, a folder 6; each `records.check` counts as 1 entry; if a script exceeds the limit the error says so (`WRITE_BUFFER_CAP_EXCEEDED`, with `total` and `limit`) and nothing is committed. This request takes the write-path limits (burst, credit ceiling, principal quota) once, before the script runs — there is no free-read allowance here, so an account over its credit ceiling is refused even for a read-only script. Reads the script performs are metered as reads, writes as writes, and execution time beyond what those operations include is charged as script execution time (see `GET /v1/usage`).

**Reads inside the script.** A `get` sees the script's own staged writes. A list, query or lookup never shows a row the script has deleted, shows a row it re-saved with the updated content, and does not show a row it created — you hold that row's id from `create()`. A `get`, list, query or lookup can trail a write another request just committed by a moment, unless it is a `records.get(id, { consistent: true })`; an `update` reads the item it changes with a consistent read (or this execution's own pending write to it).

**Retries.** Send an optional `Idempotency-Key` header (1–128 characters of letters, digits, `.`, `_`, `:` or `-`) to make a retry safe: a request repeated under the same key within 24 hours receives the same response as the first attempt without executing again — when that first attempt SUCCEEDED (a duplicate still in flight is refused with `409 IDEMPOTENCY_IN_PROGRESS`; the same key on a different request is refused with `422 IDEMPOTENCY_KEY_REUSED`). A first attempt that FAILED with any other status is not remembered: the same key is free to try again, so a retry after a `400` or a `429` executes. In the rare case the platform cannot record the response (a fault on our side right after the execution), a retry executes again. If an execution's outcome cannot be determined — the script did not finish inside the budget, or a fault occurred during or after the commit, while its writes may have committed — the response is `500 EXECUTION_OUTCOME_UNKNOWN` carrying `execution.id`, and a keyed retry receives that same answer: inspect what the script would have written, then use a NEW key for a new attempt. When a key is present the serialised `result` is capped at 16 KB instead of 256 KB. Without a key, a lost response cannot be distinguished from a failed one; re-read before retrying.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.executeScript({
    idempotencyKey: "order-8412-attempt",
    scriptRef: {
        name: "notify-assignee",
        version: "3"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ScriptExecuteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">listScripts</a>({ ...params }) -> Vectros.ScriptPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your scripts. Pass `name` to list every version of one script name (oldest first); omit it for a flat list across every name in your account (newest first). Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `scripts:r` scope. **Each row's `source` is omitted by default** (`sourceOmitted: true`) — scripts are immutable per version, so a name's version history can otherwise carry every version's complete source in one response. Pass `?includeSource=true` to get it back inline, or fetch one version's full source with a by-id GET. To get only the newest version of a name, use `GET /v1/scripts/latest`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.listScripts({
    name: "notify-assignee",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListScriptsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">createScript</a>({ ...params }) -> Vectros.ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a new version of a script object. Every POST creates a genuinely new version — this is NOT idempotent-by-name: pushing `name` again always creates a new row with `scriptVersion` auto-incremented (the first version pushed for a name is 1). `source` is stored as-is: nothing parses or validates it at push time. A version runs when a trigger rule references it (`POST /v1/triggers`) or when `POST /v1/scripts/execute` names it. `provisionedBy` MAY BE SET ON ABSENT, NEVER CHANGED, evaluated against the CURRENT LATEST version of this `name` at push time: if the latest version has no marker recorded, this push may set any value; if the latest version already has one, an omitted value inherits it forward and a DIFFERENT value is refused — a live comparison against whichever version is newest at push time, not a value fixed for the name's whole history. Pushing onto an EXISTING name with no `provisionedBy` recorded on its current latest version additionally requires that you were the caller who pushed that latest version: the same user for a key or token bound to a user, otherwise the same API key (a token bound to no user counts as the key it was minted with). Your account's root key may push onto any name. A latest version that recorded no caller may be pushed onto by any caller holding `scripts:c`. A name carrying a `provisionedBy` marker is exempt from this check (proving you can supply or inherit the matching marker is itself the ownership proof there). Requires the `scripts:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.createScript({
    name: "notify-assignee",
    source: "({ ok: true });"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">getScript</a>({ ...params }) -> Vectros.ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single script version by its ID. Requires the `scripts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.getScript({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">updateScript</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Scripts are immutable per version; this endpoint always returns a 400 regardless of scope or credential — push a new version via `POST /v1/scripts` instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.updateScript({
    id: "id",
    body: {
        name: "notify-assignee",
        source: "({ ok: true });"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.UpdateScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">deleteScript</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes one script version by ID. Deleting one version does not affect any other version of the same name. Requires the `scripts:d` scope. Refused with 409 if a live trigger rule still references this version — either directly (a pinned `scriptRef`), or via `"latest"` when this IS the newest version of its name. Delete or re-point those rules first. Refused with 409 too while a migration is running this version: stop it first. Also refused with a retryable 409, deleting nothing, when it cannot be told yet whether this is the newest version (for example just after several of this name's newest versions were deleted, or while its first version is gone and the listing has not caught up) and a `"latest"` rule depends on the script: try again shortly.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.deleteScript({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="/src/api/resources/scripts/client/Client.ts">getLatestScript</a>({ ...params }) -> Vectros.ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the newest version of the script named `name`. `source` is omitted by default (`sourceOmitted: true`), as in the list; pass `?includeSource=true` to include it. Requires the `scripts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scripts.getLatestScript({
    name: "notify-assignee"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetLatestScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScriptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Search
<details><summary><code>client.search.<a href="/src/api/resources/search/client/Client.ts">content</a>({ ...params }) -> Vectros.SearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs a hybrid, semantic, or text search across the content you have indexed. By default it returns both documents and records in a single unified result set; pass `contentTypes` to narrow the results (for example `["documents"]`). Each result carries a `sourceType` discriminator (`Document` or `GenericRecord`) so you can branch on the type. Requires the `search:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.search.content();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.SearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SearchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Public
<details><summary><code>client.public.<a href="/src/api/resources/public/client/Client.ts">getPublicRecord</a>({ ...params }) -> Vectros.PublicRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one public record of an app context, anonymously, by its public identifier. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. No other credential is accepted. Only the record's public fields are returned. A record that does not exist, is not published, or belongs to another app context returns the same 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.public.getPublicRecord({
    type: "type",
    publicId: "publicId",
    k: "k"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetPublicRecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public.<a href="/src/api/resources/public/client/Client.ts">listPublicRecords</a>({ ...params }) -> Vectros.PublicRecordPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the public records of a type, anonymously, by one lookup field: send the field's name as a query parameter and the value to list by as its value (for example `city=Lisbon`). The field must be a lookup field the type declares; its name is not a fixed parameter of this operation. Parameters added in later releases will have names that start with `vectros`, which a new field cannot have. For a type published by a field's value, list by that field and a published value. A type published as a projection can also be listed by another lookup field it publishes, and lists only its published records; a field it does not publish returns the same 404 as a type with no public records. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. A page can be shorter than `limit` while `nextCursor` is not null: keep paging, passing `nextCursor` as `cursor`, until it is null. On a `projection` type listed by a lookup field, a page can come back shorter than `limit` only because of a record that is no longer public, never because of one that was not published. With a key that requires tokens, a page can also be shorter when the token's filters leave out most of the records read for it: one request reads at most 200 records.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.public.listPublicRecords({
    type: "type",
    k: "k"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListPublicRecordsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public.<a href="/src/api/resources/public/client/Client.ts">searchPublicRecords</a>({ ...params }) -> Vectros.PublicSearchPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches the public records of one type, anonymously. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. No other credential is accepted. The type must offer public search in the requested `mode`, and only published records are returned, with their public fields only. A `q` matches any of its words by default; to match every word or the words as a phrase, send `textMode=and` or `textMode=phrase`. Common English words such as `and` and `the` are left out of an `or` or `and` match unless `stopwords=none`. In a `text` search the words also match other forms (`invoice` finds `invoices`, `cafe` finds `café`) unless the type indexes without stemming or `stemming=false`; a `hybrid` search matches them as written unless `stemming=true`. To filter by a field the type marks filterable, send it as `filter.<field>` (for example `filter.city=Lisbon`), once per field, with a value of at most 128 characters; on a `date` field the value is a calendar day `YYYY-MM-DD` in UTC and matches that whole day. On an `instant` field the value is a moment in UTC to the millisecond, `YYYY-MM-DDTHH:MM:SS.sssZ` (for example `2026-11-20T09:30:00.000Z`), and matches that exact moment. On an `array` field an exact filter matches a record when any element matches, an element of a `date` array as a calendar day; a set matches the same way on an array of `string`, `number` or `instant` elements; a range on an `array` field is refused. To filter a filterable `number`, `date` or `instant` field by a range, send `filter.<field>.from` and/or `filter.<field>.to` instead (both inclusive; either alone is open on the other side): a number as a plain decimal in its shortest form (no leading or trailing zero, no plus sign, no `-0`, no exponent), at most 15 digits before and after the point (for example `filter.price.from=10&filter.price.to=20.5`), a date as a calendar day `YYYY-MM-DD` in UTC (for example `filter.day.from=2026-01-01&filter.day.to=2026-01-31`, which includes the whole of January 31), an instant as a moment in that one spelling (for example `filter.startsAt.from=2026-11-20T00:00:00.000Z&filter.startsAt.to=2026-11-20T23:59:59.999Z`, which matches the whole of 20 November: both bounds are inclusive, and a moment cannot be finer than a millisecond). For a bound that leaves its own value out, send `filter.<field>.gt` in place of `.from` or `filter.<field>.lt` in place of `.to`, in the same spelling (for example `filter.price.gt=10&filter.price.lt=20`); on a `date` field `.gt` starts the day after its day and `.lt` ends the day before. A field takes one lower and one upper bound, and a range with no value between its bounds is refused. A filterable `string` or `enum` field takes a range too, in `text` search only (`mode=text`, or left out on a type whose first offered mode is `text`; refused in `semantic` and `hybrid` search): its values are compared character by character, by Unicode code point, so upper case comes before lower case (for example `filter.postcode.from=LS1&filter.postcode.lt=LS3`). A string-range bound is 1 to 128 characters and may contain letters and digits of any alphabet, `_`, `.` and `-` (not first), and is not `AND`, `OR`, `NOT` or `TO` (`to` in any case); a value with spaces or other characters cannot be used as a bound, and nor can one that reads as a number (`10000`, a zero-padded code such as `02134`, `1e5`, `inf`, `infinity` or `nan` in any case), a date (`YYYY-MM-DD`), an IPv4 address (`10.0.0.1`) or `true`/`false`, since a string range compares text only. Bounds are compared in their composed Unicode form (NFC). To match any of several values of a filterable string, enum, number or instant field, send `filter.<field>.in` with 1 to 25 comma-separated values, each at most 128 characters and without a comma, unique and in ascending order (by value when every value is a plain decimal in that shortest form, otherwise in character-code order: `9,010` is in character order, so it is sent `010,9`; for example `filter.city.in=Leeds,York` or `filter.zip.in=9,10`). To leave out the records with a value, send `filter.<field>.ne` with one value, written as for `filter.<field>` (a number in the shortest form a range bound takes), on a filterable string, enum, number, instant or boolean field (for example `filter.city.ne=Leeds`); to leave out the records with any of several values, send `filter.<field>.nin`, written as `filter.<field>.in` is, on a filterable string, enum, number or instant field (for example `filter.city.nin=Leeds,York`); one value may be sent either way. A record with no value for the field is kept by both. Neither applies to a `date` field (a day is a range: use `filter.<field>.from` and `filter.<field>.to`) or an `array` field. At most five fields can have a range, a set or an exclusion, and a field takes only one of `filter.<field>`, a range, `.in`, `.ne` or `.nin`, except a range with `.ne` (for example `filter.price.from=10&filter.price.to=20&filter.price.ne=15`). A search sends at most 100 filter values in all: each exact filter, range bound and `.ne` counts as one, and so does each value of a `.in` or `.nin` set. In a `semantic` or `hybrid` search fewer may fit, because some filters take more than one condition there (a `400` says so); none of them except `filter.<field>` applies to the field a `record`-mode public view publishes by (`publishWhen.field`). There is no total count: while `hasMore` is true, get the next page by adding the number of results you received to `offset` (at most 200). Stop when `hasMore` is false or a page has no results. Any search can carry `incompleteResults: true`: some matches may be missing from the page. A flagged page that has no results is not billed. A search over many large inline payloads can also use reads and extra tokens; see the pricing guide. To list the records that match your filters without searching for text, leave out `q` and send at least one filter or a `publishedAfter`/`publishedBefore` bound. While at most 2,000 index entries match, the results come in a fixed order, the same on every page. If more match, or a search limit stops it, the page carries `incompleteResults: true`. It is billed as one text search and uses 12 tokens of the key's rate limit, plus 1 for each 40 of `offset`. `mode` must be left out or be `text`, and the type must offer `text`. Search, with or without `q`, reaches at most the first 240 results of a request; to read every published record of a type, use its public list (by a lookup field; on a type that publishes by a field, by that field, once per published value), which pages with a cursor. To put the results in the order of a field, send `sortBy` with the id of a filterable `number`, `date` or `instant` field of the type, one of the fields its public view publishes, and optionally `order`: `asc` (the default) or `desc`. Records without a value for the field come last in either direction. With no `q`, records with the same value come in the same order on every page. With a `q`, they are ordered by relevance. For example, `filter.startsAt.from=2026-11-20T09:00:00.000Z&sortBy=startsAt` lists the records that start from that moment, soonest first. `q` is optional with `sortBy`. With `sortBy`, `mode` must be left out or be `text`, and the type must offer `text`. An ordered search is billed as one text search. It uses 12 tokens of the key's rate limit, plus 1 for each 40 of `offset`. It puts at most 2,000 matching index entries in order. With a `q`, these are the most relevant. If more match, or a search limit stops it, the page carries `incompleteResults: true`. Records that belong on the page may then be missing. `sortBy` cannot be sent with `near.lat`, `near.lon` and `near.radius`. In JavaScript, `new Date().toISOString()` gives a moment in this spelling, and `new Date('2026-11-20T00:00:00.000Z').toISOString()` is the first moment of 20 November UTC; the last is `2026-11-20T23:59:59.999Z`. If the type sets `publicView.cacheSeconds` above 0, the edge cache keeps the answer to an identical search for up to that long. An answer to a key that requires tokens is never cached. A page flagged `incompleteResults` is cached only if it has results and is flagged because more than 2,000 index entries match. A bound that changes on every request, such as the current millisecond, makes every search different, so it never hits the cache. Round such a bound, for example to the start of the hour. To search near a place, send `near.lat`, `near.lon` and `near.radius` together, on a type that publishes one location field: with no `q`, the type's published records within the radius are returned nearest first. It is billed as one text search. The type must offer `text`. With a `q`, the radius filters the results, which keep their usual order. Each result then carries `distanceMeters`. To also keep the records that have no location, send `unlocated=include` with a `q`: they keep their place in the usual order and carry no `distanceMeters`. The center is rounded to 3 decimal places (about 110 m) and the radius up to the next of 1, 2, 5, 10, 25, 50, 100 or 200 km. Location search is not available on the Free plan, and needs the Geocoding waiver, signed for the tenant by an owner of the account in the developer portal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.public.searchPublicRecords({
    k: "k",
    type: "type",
    slop: 2,
    minSimilarity: "0.5",
    minTextRelevance: "0.5",
    "near.lat": "38.7223",
    "near.lon": "-9.1393",
    "near.radius": 5000,
    stemming: true,
    highlight: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.SearchPublicRecordsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PublicClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triggers
<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">listTriggerFailures</a>({ ...params }) -> Vectros.TriggerFailurePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of trigger executions that failed — what went wrong, whether the platform will retry it, and which of your records and rules were involved. Use this to find automation that has stopped running.

A record appears once per FIRING, not once per attempt: if the platform retries a retryable failure, the same record's `attempts` count rises rather than a new record appearing. **If a retry later succeeds, the record is removed** — so this endpoint describes what is currently broken, not a permanent history. Records also expire 30 days after the firing first failed.

`detail` is safe to surface to your own users: it carries only your own content (a script's own thrown message) or public API vocabulary, never platform internals. For `INTERNAL_ERROR` it is absent and a `correlationId` is returned instead — quote that to support.

Scoped to your account and app context, derived from your token — never from input. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.listTriggerFailures({
    ruleId: "3b1c9f2e7a5d8410f6c2e9a1b7d4038f5e6a91c2d7f0b3a4586c9e2f1d0a7b3c",
    category: "SCRIPT_ERROR",
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListTriggerFailuresRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">rerunTriggerFailure</a>({ ...params }) -> Vectros.TriggerFailureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts one failed run of a `CREATE` rule again, once its cause is fixed. The script gets the record as it is now, with the rule, the script version and the permissions that are in force now. The answer comes before the run: if the run succeeds, the failure entry is removed; if it fails, the entry shows the new reason and `rerunRequestedAt` is gone. If by then the rule no longer fires on `CREATE` for this type, the record is gone or triggers are turned off, nothing runs: `rerunRequestedAt` is gone and the old reason stays.

**A start is tried once.** The platform does not wait at a rate or concurrency limit and does not retry a failure; start it again yourself. If the platform itself is interrupted during the run, the script can run twice.

**A call the first run already made can be made again.** It carries the same `Idempotency-Key` while its destination, method, path, query, body and position among the run's calls are unchanged. After an `INTERNAL_ERROR`, first check whether the first run's writes are there.

Costs 0.06 credits for each accepted request, plus the run at the usual price.

Requires the `triggers:u` scope, and permissions that cover the rule's own.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.rerunTriggerFailure({
    id: "9f3c1e7b2a5d8460c1e9a7b4d20f8365e4a1c9d2b7f03a4e586c9e2f1d0a7b3c"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.RerunTriggerFailureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">listTriggers</a>({ ...params }) -> Vectros.TriggerRulePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your trigger rules, newest first. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.listTriggers({
    startFrom: "b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.ListTriggersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">createTrigger</a>({ ...params }) -> Vectros.TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Declares a new trigger rule, or (with `?upsert=true`) reconciles an existing one of the same name to the submitted shape. Once declared, the rule fires: a record write on the named schema, or the rule's schedule, dispatches the referenced script, which runs asynchronously under this rule's own grant. Because that grant is executed, a scoped credential may not declare a trigger whose grant exceeds its own — such a request is rejected with a `403`, and a `roleIds` entry that does not resolve in this context with a `400`. Requires the `triggers:c` scope (also `triggers:u` when `?upsert=true` matches an existing row). `name`, `scriptRef`, `fields`, exactly one of `firingSource` or `schedule`, and exactly one of `scopes` or `roleIds` are required when declaring a rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.createTrigger({
    name: "on-intake-create",
    scriptRef: {
        name: "notify-assignee",
        version: "3"
    },
    fields: ["status", "assignee"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.TriggerRuleCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">getTrigger</a>({ ...params }) -> Vectros.TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single trigger rule by its ID. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.getTrigger({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.GetTriggerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">updateTrigger</a>({ ...params }) -> Vectros.TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing trigger rule in place. The rule's resulting grant must be within your own granted scope — including a grant you did not change, because a trigger's other fields (its `scriptRef`, its `principalId`) determine what that grant executes. `name`, `principalId` and `provisionedBy` are immutable once set. Requires the `triggers:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.updateTrigger({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.TriggerRuleUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="/src/api/resources/triggers/client/Client.ts">deleteTrigger</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes one trigger rule by ID. Requires the `triggers:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.triggers.deleteTrigger({
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Vectros.DeleteTriggerRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TriggersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

