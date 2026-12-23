# Update a Fabric Port

Detailed steps for updating a **single attribute** of an existing Fabric port.
Follow these steps when the user wants to rename a port, change its encapsulation, or toggle LAG.

## Objective
Update one of `name`, `encapsulation`, or `lagEnabled` on an existing Fabric port using the `update_port` tool.

## Prerequisites
- User has IAM PORT WRITE permissions on the target port/project.
- Port UUID is known or can be discovered via `search_ports`.
- Only **one** attribute may be updated per request — never combine.

## Definition of Done
- Port attribute updated successfully (202 Accepted).
- Response returns the updated port details reflecting the new value.

---

## Steps

### 1. Identify and Read the Target Port

**Always read the port before updating it — including when the user supplies the UUID.**
Call `search_ports` with `uuid = '<value>'` and keep the current `name`,
`encapsulation.type`, `encapsulation.tagProtocolId`, `lagEnabled`, `state`,
`package.code`, and `operation.connectionCount`. A supplied UUID identifies the port; it does not tell you the
port's current state, and every check in Steps 2 and 3 needs that state: the no-op check
compares against the current value, the UNTAGGED rule depends on `lagEnabled`, and the
encapsulation rule depends on the connection count. Skipping the read means submitting a
change you cannot know is valid, and the first thing you learn is an error the lookup would
have predicted.

If the user did not give a UUID, call `search_ports` filtered by name, metro, or project
(e.g. `name = '<value>'` or `location/metroCode = '<value>'`) and add
`state IN ['ACTIVE', 'PROVISIONED']`. Encapsulation and LAG updates are accepted only
on ports in those two states, and filtering on `ACTIVE` alone would hide `PROVISIONED`
ports. Present matching ports and ask the user to confirm which one to update.

### 2. Determine the Update Type

> ⚠️ **Only one attribute per request.** If the user asks for two changes at once (e.g. rename + change encapsulation), **stop** and tell them updates must be sequential. Offer to do them one at a time and ask which to start with. Do not call `update_port` twice in the same turn without explicit user confirmation for each.

Supported update types:
- `name` — Update the port's display name
- `encapsulation` — Change encapsulation type and tag protocol
- `lagEnabled` — Enable or disable LAG

> **If the port is already in the requested state, there is nothing to update.** When the
> Step 1 lookup shows the current value already equals what the user asked for (LAG already
> enabled, name already set, encapsulation already that type), say so plainly and stop
> — do not run the confirmation workflow and do not call `update_port`. The API rejects
> no-op updates anyway (`PORT_NAME_IS_SAME`, `PORT_ENCAPSULATION_IS_SAME`, and
> `EQ-3143263` for a same-value LAG toggle), so asking the user to confirm a change that
> cannot happen just wastes a turn.
>
> **This is not a failure, so do not report it as one.** Do not head the reply "Update
> Failed" or "Update Blocked" and do not show an error table: nothing was attempted and
> nothing is wrong. Lead with the current state, in these words or close to them:
>
> *"LAG is already disabled on port `<uuid>` (`lagEnabled: false`), so there's nothing to
> change. Want me to enable it instead, or check a different port?"*
>
> The user asked for an outcome that already holds. Telling them it "failed" describes your
> tool call, not their port, and leaves them thinking something is broken.

### 3. Gather and Validate the New Value

Apply the type-specific rules below **before** presenting a confirmation summary.

---

#### 3a. Name Update

Constraints:
- 3–50 characters
- Allowed characters: letters (a–z, A–Z), digits (0–9), spaces, hyphens (`-`), underscores (`_`)
- Cannot start or end with a hyphen or space
- Must be unique within the account
- Must differ from the current name

> ⚠️ **Pre-flight name check** — validate against all five rules above **before** presenting the confirmation summary. If the name fails any rule, explain the specific failure and ask the user for a corrected name.

> **Validate the name even when the port UUID is missing.** A bad name is knowable from
> the request alone — it needs no lookup. If the user supplies an invalid name and no UUID
> (e.g. *"rename my port to AB"*), reject the name *and* ask for the UUID in the same reply.
> Asking only for the UUID sends the user away to fetch it, then rejects their name on the
> next turn — two round trips for one problem you could already see.

---

#### 3b. Encapsulation Update

Valid combinations on the **update** path:

| New encapsulation | Accepted `tagProtocolId` | LAG constraint |
|---|---|---|
| `DOT1Q` | `'0x8100'` only | ✅ works on LAG or non-LAG |
| `QINQ` | `'0x8100'` or `'0x88a8'` | ✅ works on LAG or non-LAG |
| `UNTAGGED` | `'NONE'` | ❌ **cannot** be set on a LAG-enabled port |

**`tagProtocolId` is a quoted hex string, never a number.** Send `'0x8100'` or `'0x88a8'`.
A decimal such as `33024` or `34984` is not a valid value.

**There is no default**, because the value changes how the port tags frames on the wire.
Always send it for `DOT1Q` (`'0x8100'`) and `QINQ` (you must have the user's choice before
submitting). For `UNTAGGED` it is always `NONE` and may be omitted.

**`'0x9100'` is create-only.** Create accepts a wider set of values than update. On an
update only `'0x8100'`, `'0x88a8'` and `NONE` are accepted, so offering `'0x9100'` gets it
rejected; do not present it as an option here.

> ⚠️ **Pre-flight encapsulation checks:**
> 1. Port must be in `PROVISIONED` or `ACTIVE` state — the API rejects any other state
>    (`INVALID_PORT_STATE`), so a port still `PROVISIONING` is not yet updatable.
> 2. New encapsulation must **differ** from the current one (otherwise `PORT_ENCAPSULATION_IS_SAME` error). The pair `(type, tagProtocolId)` must differ — changing neither is the same-value rejection.
> 3. If target is `UNTAGGED`, the port must **not** be LAG-enabled — inspect the port first with `search_ports` and reject the update if `lagEnabled=true`, suggesting the user disable LAG first or choose `DOT1Q`/`QINQ` instead.
> 4. If target is `UNTAGGED`, `package.code` must be `STANDARD` — the API rejects UNTAGGED on `UNLIMITED`/`UNLIMITED_PLUS` (same combination table as create-port.md). Reject and say the package rules it out.
> 5. The port must have **no active connections, service tokens, or subscriptions** (for non-IX ports) or the API will reject.

> **When the user names an encapsulation type but no `tagProtocolId`, always ask which one
> to use — don't silently pick one, and don't skip the question to discuss constraints.**
> Present only the values the update path accepts for that type: for `QINQ`, *"`0x88a8` is
> the usual QinQ S-tag; `0x8100` is also accepted — which do you want?"*. `tagProtocolId`
> changes how the port tags frames on the wire, so a silently-chosen value is a live traffic
> setting the user never agreed to. `DOT1Q` accepts only `0x8100`, so state it rather than
> asking.
>
> **Send the hex string exactly as listed above. If the tool rejects it, stop and report the
> error — do not retry with a converted value** (a decimal or any other encoding). A retry is
> a second live write attempt, and a rejection of a correct value is not something a
> different encoding fixes.

If the user says "change tagProtocolId only" but keeps the type the same, warn that the API rejects same-type same-protocol updates with `PORT_ENCAPSULATION_IS_SAME` unless the tagProtocolId itself is different. Ask for the specific target value before proceeding — do not submit a guess.

---

#### 3c. LAG Enabled Update

Constraints:
- Value must be a boolean (`true` / `false`)
- Cannot disable LAG if physical ports are already attached — must detach first
- Cannot enable LAG on an `UNTAGGED` port

> ⚠️ **Pre-flight LAG toggle check** — before submitting, warn the user about implications:
> - Enabling LAG affects future physical-port attachments and can restrict encapsulation choices (blocks UNTAGGED).
> - Disabling LAG requires no physical ports to be attached.

---

### 4. Confirm Before Updating

Always present a summary before calling `update_port`, and require explicit user confirmation in a reply:
- Port UUID (and current name if known)
- Update type (`name` | `encapsulation` | `lagEnabled`)
- **Current value → New value**
- Any warnings from the pre-flight checks in Step 3

Do **not** submit on ambiguous or partial confirmation.

### 5. Submit Update
Call `update_port` with the confirmed parameters.

### 6. Present Result
Show the updated port details from the response:
- Port UUID
- Port name
- Updated attribute value
- Port state

---

## Error Handling

| Error code / message | Meaning | Resolution |
|---|---|---|
| `PORT_NAME_IS_SAME` | New name matches current | Choose a different name |
| `PORT_NAME_ALREADY_USED` | Duplicate name in account | Choose a unique name |
| `INVALID_PORT_ENCAPSULATION_TYPE` | Bad encapsulation | Use `DOT1Q`, `QINQ`, or `UNTAGGED` |
| `INVALID_PORT_TAG_PROTOCOL` | Bad `tagProtocolId` | Use a valid ID for the encapsulation type |
| `INVALID_COMBINATION` | Type / protocol mismatch | See combination table in Step 3b |
| `PORT_ENCAPSULATION_IS_SAME` | Same encapsulation | Must change to a different type or tagProtocolId |
| `INVALID_PORT_STATE` | Port not `PROVISIONED` or `ACTIVE` | Wait for the port to finish provisioning |
| `EQ-3143263` | Same-value LAG toggle (no-op) | Port is already in the requested state — see the no-op rule in Step 2 |
| `UPDATE_PORT_ASSOCIATED_RESOURCE_FAILURE` | Port has connections | Remove associated connections first |
| `DELETE_PORT_SERVICE_PROFILES` | Port has service profiles | Remove service profiles first |
| 400 (generic) | Invalid value / path | Re-check constraints for the update type |
| 401 | Unauthorized | User lacks authentication |
| 403 | Forbidden | User lacks PORT WRITE permissions |
| 404 | Port UUID not found | Verify the UUID or search by name |
