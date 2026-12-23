# Replace Service Profile

> **Persona:** Equinix service provider (seller) — full replacement of an existing service profile (PUT).
> **Scope:** Replaces the entire profile. All fields must be provided (existing values carried over for anything not being changed). This is how you edit name, description, tags, notifications, allowed emails, ports (which also sets the profile's metros), or access point configs. The profile type can never be changed. Visibility rules:
> - Visibility-only change → never use replace; use `update-service-profile.md` (PATCH).
> - Visibility plus other changes → use replace (PUT) with the new visibility included.
> - If replace is rejected because of the visibility change (EQ-3001215) → fall back to PATCH (see Error Handling).

## Response Rules

- Respond in chat only. Never create files, run scripts, or execute commands.
- Do not skip Step 2 (fetch the current profile and run the pre-checks).
- Before calling the tool, show the Step 3 change summary and **wait for an explicit "yes"**. Never infer consent.
- No preamble or closing commentary, except the Step 3 confirmation.

---

## Step 1 — Get the Profile UUID

If the user has not provided a UUID, ask: "Which service profile? Please provide the UUID."

If the user gives a name, use ToolSearch query `"search_service_profiles"` to find it first.

---

## Step 2 — Fetch the Current Profile (Required for ETag)

Before replacing, fetch the current profile to get the ETag value needed for the replace call.

Use ToolSearch query `"get_service_profile"` to load the tool, then call `get_service_profile` with:
- `service_profile_uuid` — the profile UUID
- `view_point` — `"zSide"`

From the response:
- Note the current profile fields — this is the base you will carry forward into the replace payload.
- Look for an `etag` field in the response to use as the `if_match` value. (The API returns the ETag as a response header; the tool surfaces it as `etag`.)

> **Note:** If the `etag` value is not present, call `get_service_profile` once more. If it is still missing, ask the user:
> "To replace this profile I need the ETag value. Please provide it from a prior API response header, or ask your system administrator."

> **`if_match` format:** pass the ETag as a plain number string, without surrounding quotes — e.g. `3`, not `"3"`. Always use the freshest ETag; never reuse a cached one from an earlier turn.

### Pre-checks (Required)

Verify all of the following on the fetched profile before continuing. If any check fails, tell the user why and stop — do not call the replace tool.

| Check | Condition |
|---|---|
| **Profile type** | Must be `L2_PROFILE`. Only L2 profiles can be replaced. |
| **Profile state** | Must be `ACTIVE` (approved) or `PENDING_APPROVAL`. Profiles in any other state cannot be replaced. |
| **No type change** | The user must not be asking to change the type. A profile's type can never be changed. |

---

## Step 3 — Confirm the New Configuration

Show the user the current profile fields and confirm what should change. **Use the existing profile fetched in Step 2 as the base payload** — carry over every field unchanged except the ones the user explicitly asked to change. Do not drop fields just because the user didn't mention them.

A replace overwrites everything, so all of the following must always be present in the payload (carried over from the existing profile if not being changed):

| Field | Required | Values |
|---|---|---|
| **Name** | Yes | Max 50 chars. Only letters, numbers, dashes, underscores, spaces. Cannot start or end with `-`. |
| **Type** | Yes | Always `L2_PROFILE`, carried over unchanged from the existing profile. Never change it. |
| **Description** | Yes | Max 375 chars |
| **Visibility** | Yes | `PUBLIC` or `PRIVATE`. Carry over the existing value unless the user also asked to change it. A `PRIVATE` → `PUBLIC` change is rejected for non-admin users (see Error Handling). |
| **Access point type config** | Yes — exactly one entry | `type`: `COLO` (carry over the existing type unchanged); plus `supportedBandwidths` (Mbps) and any of `connectionRedundancyRequired`, `allowBandwidthAutoApproval`, `allowRemoteConnections`, `enableAutoGenerateServiceKey`, `bandwidthAlertThreshold`, `apiConfig`, `authenticationKey`, `linkProtocolConfig` carried over from the existing profile |
| **Ports** | Yes — at least one entry | Carry over each existing port's `uuid`, `type`, and `location` unchanged. See the rules below for adding or removing metros. |
| **Notifications** | Yes — at least one email | Carry over the existing entries and their types unchanged. Only change a notification type if the user explicitly asks. See the rules below for adding, replacing, or removing emails. |
| **Project** | Yes | Project ID |
| **Allowed emails** | If PRIVATE | Emails permitted to use the profile. If the resulting profile is `PRIVATE`, at least one is required — do not call the tool without one. |
| **Tags** | No | Free-text labels |
| **Custom fields / marketing info** | No | Advanced — carry over from existing profile if present |

**Metro changes** — A profile's metros come from its ports — the API ignores any `metros` sent in the request. To make the profile available in a metro, it must include at least one port located in that metro.

- **Add a metro** — use ToolSearch query `"search_ports"` to load the tool and call `search_ports` filtered by `/project/projectId` (the profile's project) and `/location/metroCode IN [<metro codes>]`. Show Name · UUID · Metro · State and ask the user to choose ports, then add them to `ports`. New ports must use the same encapsulation as the existing ports. If the profile requires redundant connections, each new metro needs a primary and a secondary port. If a metro has no port in the project, tell the user the profile can't be offered there.
- **Remove a metro** — remove every port located in that metro from `ports`. At least one port must remain.

**Notification email changes** — never rewrite existing entries or their types unless the user asks:

- **Add an email** — add it to `BANDWIDTH_ALERT`, `CONNECTION_APPROVAL`, and `PROFILE_LIFECYCLE`: append it to the existing entry of that type, or create the entry if it doesn't exist. Don't ask the user for notification types. Leave all other entries (including `ALL` or `NOTIFICATION`) as they are.
- **Replace an email** — swap the old address for the new one in every entry where it appears, keeping each entry's type. If the user doesn't say which email to replace and the profile has more than one notification email, list the current emails and ask which one to replace before calling the tool.
- **Remove an email** — remove it from every entry, and drop any entry left with no emails. At least one notification email must remain.

Copy only the fields listed above into the payload: `type`, `name`, `description`, `visibility`, `accessPointTypeConfigs`, `ports`, `project`, `notifications`, `allowedEmails`, `tags`, `customFields`, `marketingInfo`. Drop every other field from the fetched profile (e.g. `uuid`, `href`, `state`, `changeLog`, `account`) — the API rejects unknown fields. Don't send `metros`; the API ignores it.

**Confirm before replacing.** Once the payload is ready, show only what changes, then ask for confirmation:

```
I'm about to update **[name]** ([uuid]):
- [field]: [current value] → [new value]
- [one line per changed field; list ports/metros added or removed]
[Impact lines — only those that apply, see below]

Shall I proceed?
```

Impact lines:
- Metro removed: "Buyers will no longer be able to connect to this profile in [metro]."
- Visibility `PUBLIC` → `PRIVATE`: "Buyers who are not in the allowed emails list will no longer be able to find or order this profile."
- Visibility `PRIVATE` → `PUBLIC`: "This needs Equinix approval. Other changes are applied now; the profile stays PRIVATE until approved."
- Bandwidth tiers reduced: "Buyers can no longer order the removed tiers."

Proceed only on a clear affirmative reply. If the user changes anything, update the summary and ask again. A retry with a fresh ETag (412) or the visibility fallback in Error Handling is covered by this confirmation, provided the payload's changes are unchanged.

---

## Step 4 — Call the Tool

Use ToolSearch query `"replace_service_profile"` to load the tool, then call `replace_service_profile` with:

- `service_profile_uuid` — the profile UUID
- `if_match` — the ETag from Step 2, as a plain unquoted number string
- `service_profile_request` — the full profile configuration: the existing profile's fields, with only the user's requested changes applied (same schema as create)

---

## Step 5 — Present Result

On success, always start with the confirmation line below, then the summary lines. Don't replace this format with a table:

```
**[name]** replaced successfully.
UUID: [uuid]
Type: [type] | State: [state] | Visibility: [visibility]
Metros: [metros[].code, comma-separated, or —]
Bandwidths: [accessPointTypeConfigs[0].supportedBandwidths, comma-separated] Mbps
Notifications: [notification emails, comma-separated]
```

Follow with: "Would you like to update more fields, search your profiles, or list metros for this profile?"

---

## Error Handling

- **412 Precondition Failed (EQ-3001205)** — the profile was modified by someone else since your GET. Fetch it again (Step 2) to get a fresh ETag and retry.
- **Invalid If-Match (EQ-3001201)** — the ETag was sent in the wrong format. Resend it as a plain unquoted number.
- **Not found (404, EQ-3001011)** — the UUID is wrong, or the profile is not in `ACTIVE` or `PENDING_APPROVAL` state. Ask the user to check the UUID, and suggest searching their profiles.
- **Permission denied (403, EQ-3001035)** — tell the user they don't have permission to change this profile.
- **Not an L2 profile** — tell the user only `L2_PROFILE` profiles can be replaced, and this profile's type is `[type]`.
- **Type change requested (EQ-3001028)** — tell the user a service profile's type can't be changed.
- **Visibility change rejected (EQ-3001215, "Cannot change visibility if not admin user")**
  - **Cause:** a non-admin user tried to change a profile from `PRIVATE` to `PUBLIC` using replace. Nothing was saved.
  - **Not affected:** `PUBLIC` → `PRIVATE` is allowed for any user with permission on the profile.
  - **Fallback — do these in order:**
    1. Tell the user: "Only Equinix admins can change visibility to `PUBLIC` directly. I'll apply your other changes first, then submit the visibility change for Equinix approval."
    2. Call `replace_service_profile` again with the same payload, but with visibility left as `PRIVATE`. Use a fresh ETag (repeat Step 2).
    3. Then follow `update-service-profile.md` from Step 2 to submit the `PUBLIC` change (PATCH). Skip its Step 3 confirmation — the user already approved this change in the replace confirmation.
  - **Tell the user the outcome:** the other changes are applied now, and the visibility change is pending approval.
  - **If step 2 fails:** handle that error as usual and do not continue to step 3.
- **Invalid name** — if the new name starts or ends with `-`, or contains characters other than letters, numbers, dashes, underscores, and spaces, explain the rule and ask for a new name before calling the tool.
- **Unknown access point type** — if the user asks for an access point type other than `COLO`, tell the user only `COLO` is supported.
- **Invalid or missing notification email** — if the change would leave no notification email, or an email isn't a valid address, say which one and ask for a valid email before calling the tool.
- **No allowed emails for PRIVATE** — if the resulting profile is `PRIVATE` with no allowed emails, ask the user for at least one before calling the tool.
- **Name conflict (EQ-3001103)** — tell the user another active profile already uses that name and ask for a different one.
- **Port not in your projects (EQ-3001015)** — tell the user which port doesn't belong to their projects and ask them to choose another.
- **Mixed port encapsulation (EQ-3001012)** — tell the user all ports must use the same encapsulation (Dot1Q or QinQ).
- **Redundancy needs primary and secondary ports (EQ-3001014)** — tell the user which metro is missing a primary or secondary port.
- **Bandwidth too high (EQ-3001121)** — tell the user the maximum supported bandwidth is 50 Gbps.
- **Port speed too low (EQ-3001120, "supported Bandwidths exceeds the port Bandwidths")** — at least one port on the profile must be at least as fast as the highest supported bandwidth. Tell the user, and ask them to add a faster port or lower the highest bandwidth tier.
- **Other validation error (EQ-3001022 and others)** — show which field failed and ask the user to correct it.
