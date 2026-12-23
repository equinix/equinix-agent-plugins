# Create Service Profile

> **Persona:** Equinix service provider (seller) — publishing a new service on the Fabric marketplace.
> **Scope:** Create a new service profile. To edit an existing profile → `update-service-profile.md` or `replace-service-profile.md`.

## Response Rules

- Respond in chat only. Never create files, run scripts, or execute commands.
- Collect the basics (Step 1) and the project and ports (Step 2) first; you may ask for them together in one message.
- **Ask for supported bandwidths (Step 3) only after the user has provided the ports.** Never ask for bandwidths in the same message as the port question, or before the ports are known.
- Skip any step whose fields the user already gave. When all required fields are collected, show the summary in Step 5 and **wait for an explicit "yes" before calling the tool**. Never infer consent.
- Do not ask for optional fields the user has not mentioned.
- No preamble or closing commentary, except the one-line note that the profile will be created as an `L2_PROFILE`, the confirmation summary in Step 5, and the follow-up question required by Error Handling.

---

## Step 1 — Profile Basics

- **Type is always `L2_PROFILE`.** Say so in your first message (e.g. "I'll create this as an L2_PROFILE."). Never ask for a type or offer other types. For any other requested type, see Error Handling.
- Ask only for what the user hasn't already given:

| Field | Values |
|---|---|
| **Name** | Max 50 chars. Only letters, numbers, dashes, underscores, and spaces. Cannot start or end with `-`. |
| **Description** | Shown to buyers. Max 375 chars. |
| **Visibility** | `PUBLIC` (anyone on Fabric) or `PRIVATE` (allowed emails only) |
| **Notification email(s)** | At least one. Don't ask for notification types (see Step 6). |

---

## Step 2 — Project and Ports

- Ask for the **project ID** and **at least one port** in it. Offer to list them.
- If the user accepts:
  1. **Projects** (only if no project ID was given) — use ToolSearch query `"list_projects"`, call `list_projects`, show Project ID · Name · Status.
  2. **Ports** — use ToolSearch query `"search_ports"`, call `search_ports` filtered by `/project/projectId IN [<project IDs>]` (the given ID, or every ID from step 1). If the user named metros, also filter by `/location/metroCode IN [<metro codes>]`. Show Name · UUID · Metro · Project ID · State. If `pagination.total` is more than the rows shown, say so and offer more.
  3. Ask the user to choose a project and one or more ports in it.
- A profile's metros come from its ports (the API ignores `metros`). Each metro the profile should be available in needs at least one selected port.
- If the user named metros (e.g. "in London and Frankfurt"), use them to filter ports, and check every named metro has a selected port. If a metro has no port in the user's projects, say the profile can't be offered there.

---

## Step 3 — Supported Bandwidths

- Ask for this **after** the ports are chosen: the largest bandwidth can't exceed the speed of the fastest selected port (and never above 50 Gbps).
- Format: Mbps, e.g. `100, 500, 1000`. Access point type is always `COLO`.
- If the user gave bandwidths earlier, keep them — but still finish Step 2 first, then check them against the ports.
- If the largest bandwidth is above the fastest port, say so and ask for a faster port or lower bandwidths.

---

## Step 4 — Optional Fields (only if the user mentions them)

| Field | Values |
|---|---|
| **Allowed emails** | Required if visibility is `PRIVATE` — emails permitted to use this profile |
| **Tags** | Free-text labels |
| **Custom fields** | Advanced — label, type, required, options. Labels must be unique. |
| **Marketing info** | Advanced — logo, promotion flag |

---

## Step 5 — Confirm Before Creating

Show a summary of exactly what will be created, then ask for confirmation:

```
I'm about to create this service profile:
Name: [name] | Type: L2_PROFILE | Visibility: [visibility]
Description: [description]
Project: [project ID]
Ports: [port names/UUIDs] → Metros: [metro codes]
Bandwidths: [supported bandwidths, comma-separated] Mbps
Notifications: [emails, comma-separated]
[Allowed emails / tags / custom fields / marketing info — only if provided]

Shall I create it?
```

- Proceed only on a clear affirmative reply. If the user changes anything, update the summary and ask again.
- If the reply is anything other than a clear yes (a question, silence on the point, a partial answer), do not call the tool.

---

## Step 6 — Call the Tool

- Use ToolSearch query `"create_service_profile"`, then call `create_service_profile` with all collected fields.
- Required — don't call until all are collected: `type`, `name`, `description`, `visibility`, `accessPointTypeConfigs` (exactly one entry), `ports` (at least one), `project`, `notifications`.
- Always set `type` to `L2_PROFILE`. Pass optional fields the user gave; omit the rest. Never send `metros`.
- Set `notifications` to three entries — `BANDWIDTH_ALERT`, `CONNECTION_APPROVAL`, `PROFILE_LIFECYCLE` — each listing every email the user provided. Never use `ALL` or `NOTIFICATION`.

---

## Step 7 — Present Result

On success, show:

```
**[name]** created successfully.
UUID: [uuid]
Type: [type] | State: [state] | Visibility: [visibility]
Metros: [metros[].code, comma-separated, or —]
Bandwidths: [accessPointTypeConfigs[0].supportedBandwidths, comma-separated] Mbps
Notifications: [notification emails, comma-separated]
```

Follow with: "Would you like to update details, add ports in more metros, or view all your profiles? Note that a public profile's visibility can only be changed once Equinix approves it."

---

## Error Handling

- **Validation error** — show which field failed and ask the user to correct it.
- **Name conflict** — tell the user the name is taken and ask for a different one.
- **Invalid name** — if the name starts or ends with `-`, or contains characters other than letters, numbers, dashes, underscores, and spaces, explain the rule and ask for a new name before calling the tool.
- **Unknown access point type** — only `COLO` is supported; tell the user and use `COLO`.
- **Invalid or missing notification email** — if no email is given or one isn't a valid address, say which one and ask for a valid email before calling the tool.
- **Other profile type requested** — if the user asks for `L3_PROFILE`, `IA_PROFILE`, `IX_PROFILE`, or describes one (e.g. Layer 3 / routed, Internet Access, Internet Exchange), reply with exactly these two sentences and nothing else: "[Requested type] service profiles are not allowed — only `L2_PROFILE` service profiles can be created. Would you like to continue with an L2 profile instead?" Do not call the tool.
