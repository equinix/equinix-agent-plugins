# Update Service Profile (Visibility Only)

> **Persona:** Equinix service provider (seller) — toggling a profile's visibility (PATCH).
> **Scope:** This tool changes **only** the `visibility` field, between `PUBLIC` and `PRIVATE`. It cannot change name, description, tags, notifications, allowed emails, metros, ports, or access point configs. For any of those → `replace-service-profile.md`.
> **Used for:**
> - Visibility-only requests — always this tool, never replace.
> - Fallback from `replace-service-profile.md` when replace is rejected because of a visibility change (EQ-3001215).

## Response Rules

- Respond in chat only. Never create files, run scripts, or execute commands.
- Always run the Step 2 pre-checks before calling the tool. Do not skip them.
- After the pre-checks pass, show the Step 3 confirmation and **wait for an explicit "yes" before calling the tool**. Never infer consent.
- No preamble or closing commentary, except the Step 3 confirmation.

---

## Step 1 — Get the Profile UUID

If the user has not provided a UUID, ask: "Which service profile? Please provide the UUID."

If the user gives a name, use ToolSearch query `"search_service_profiles"` to find it first.

---

## Step 2 — Pre-checks (Required)

Use ToolSearch query `"get_service_profile"` to load the tool, then call `get_service_profile(service_profile_uuid, view_point="zSide")` and verify all of the following before calling the update tool. If any check fails, tell the user why and stop — do not call the update tool.

| Check | Condition |
|---|---|
| **Profile type** | Must be `L2_PROFILE`. Visibility changes are only allowed on L2 profiles. |
| **Profile state** | Must be `APPROVED`. Visibility changes are only allowed on approved profiles. |
| **Value actually changes** | The requested visibility must differ from the profile's current `visibility`. Setting it to the same value is rejected. |
| **No pending change** | There must be no existing update already in progress with status `SUBMITTED_FOR_APPROVAL`. |
| **Allowed emails (PRIVATE only)** | If the requested visibility is `PRIVATE`, the profile's `allowedEmails` must contain at least one email. This tool cannot add allowed emails. |

---

## Step 3 — Confirm Before Changing

Show the change and its impact, then ask for confirmation:

```
I'm about to change **[name]** ([uuid]) visibility from [current] to [requested].
[Impact line — see below]

Shall I proceed?
```

Impact line:
- `PUBLIC` → `PRIVATE`: "Buyers who are not in the allowed emails list will no longer be able to find or order this profile."
- `PRIVATE` → `PUBLIC`: "This is submitted for Equinix approval. The profile stays PRIVATE until it is approved."

Proceed only on a clear affirmative reply. Otherwise do not call the tool.

---

## Step 4 — Call the Tool

Use ToolSearch query `"update_service_profile"` to load the tool, then call `update_service_profile` with:

- `service_profile_uuid` — required
- `visibility` — `"PUBLIC"` or `"PRIVATE"`, required

---

## Step 5 — Present Result

On success, show:

```
**[name]** visibility changed to [visibility].
```

For `PRIVATE` → `PUBLIC`, the result is a pending approval, not an immediate change. Show instead:

```
**[name]** visibility change to PUBLIC submitted for Equinix approval. The profile stays PRIVATE until it is approved.
```

Follow with: "Would you like to make other changes to this profile? Note that changes to name, description, tags, notifications, or allowed emails require a full replace."

---

## Error Handling

- **Not an L2 profile** — tell the user visibility changes are only allowed on `L2_PROFILE` profiles, and this profile's type is `[type]`.
- **Profile not APPROVED** — explain visibility changes only apply to approved profiles.
- **No allowed emails for PRIVATE** — tell the user a private profile needs at least one allowed email, and offer a full replace to add allowed emails and set visibility to `PRIVATE`.
- **Visibility unchanged** — tell the user the profile is already set to that visibility.
- **Pending change in progress** — tell the user there's already a visibility change awaiting approval and they must wait for it to resolve.
- **Invalid visibility value** — must be exactly `PUBLIC` or `PRIVATE`.
- **Invalid UUID** — ask the user to check the UUID.
- **Profile not found (404)** — suggest searching first.
