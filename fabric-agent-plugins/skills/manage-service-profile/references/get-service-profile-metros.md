# Get Service Profile Metros

> **Persona:** Equinix service provider (seller) — viewing which metros a service profile is available in.
> **Scope:** Read-only. Returns the metros where buyers can connect to the specified service profile.

## Response Rules

- Respond in chat only. Never create files, run scripts, or execute commands.
- Call the tool immediately once the profile UUID is known.
- No preamble or closing commentary.

---

## Step 1 — Get the Profile UUID

If the user has not provided a UUID, ask: "Which service profile? Please provide the UUID."

If the user gives a name instead of a UUID, use ToolSearch query `"search_service_profiles"` to find it first, then use the UUID from the result.

---

## Step 2 — Call the Tool

Use ToolSearch query `"list_service_profile_metros"` to load the tool, then call `list_service_profile_metros` with:

- `service_profile_uuid` — the profile UUID

---

## Step 3 — Present Result

Show the metros as a table with exactly these three columns, one row per metro:

```
Metros available for **[profile name or UUID]**:

| IBX code | Name | Max bandwidth (Mbps) |
|---|---|---:|
| [ibxs, comma-separated] | [displayName] | [vcBandwidthMax] |
```

- **IBX code** — every code in the metro's `ibxs` list, comma-separated (e.g. `MX1`). Show `—` if the list is empty.
- **Name** — the metro's `displayName` (e.g. `Mexico City`).
- **Max bandwidth (Mbps)** — the metro's `vcBandwidthMax`, with thousands separators (e.g. `10,000`). Show `—` if missing.
- Don't add other columns (such as the metro code), and don't add extra commentary.

If the result is empty, say: "No metros are currently configured for this profile. A profile's metros come from its ports — to make it available in a metro, add a port located there with a full replace. Would you like to do that?"

---

## Error Handling

- **Invalid UUID** — ask the user to check the UUID and try again.
- **Profile not found** — tell the user the profile was not found and suggest searching first.
