# Search / View Service Profiles

> **Persona:** Equinix service provider (seller) — searching service profiles in either the seller view (their own profiles) or the buyer view (what buyers see). The user chooses the view.
> **Scope:** Read-only. Creating, updating, or replacing profiles → other reference files.

> **FIRST — before any tool call:** unless the request explicitly says "seller view" or "buyer view", your first reply must be the view question in Step 1, and nothing else. A request with filters (e.g. "active public profiles in Chicago") still needs it.

## Response Rules

- Respond in the chat only. Never create files, run scripts, or execute commands.
- Call MCP tools directly. Do not write code to process results.
- Once the view is known (see Step 1), call the tool immediately — no further confirmation.
- Do not describe what you are about to do. Execute the tool and show results. The only question before searching is the view choice.
- Show `—` for any null/missing field.
- No preamble or closing commentary.

---

## Step 1 — Choose the View

> **The user always chooses the view. Never default to one, and never omit `view_point`.**
> This applies to every search or lookup, including one you only run to find a profile (for example, "my most recently updated profile") before showing its details.

1. Check whether the user's request **explicitly** names a view:
   - Seller view → `view_point="zSide"` — only for wording like "seller view" or "as a seller".
   - Buyer view → `view_point="aSide"` — only for wording like "buyer view" or "what buyers see".
   - Words like "my profiles" or "my service profiles" do **not** name a view. Don't infer the view from the user's role, the persona, or the word "my".
2. If a view is explicitly named, use it and go to Step 2 — don't ask.
3. If not, ask the question below and **stop**. Do not call any tool until the user answers:

   "Which view would you like?
   - **Seller view** — your profiles in any state, with full details (ports, project, notifications).
   - **Buyer view** — what buyers see: only ACTIVE profiles, without ports, project, or notification details."

4. Reuse the chosen view for follow-ups in the same conversation (next page, further filters, profile details) until the user asks to switch.
5. If the user switches, repeat the same filter, sort, and page with the other `view_point`, and add the View note (Step 4B, item 8).
6. In replies, say "seller view" and "buyer view", never `zSide` / `aSide`.

| | **Seller view** | **Buyer view** |
|---|---|---|
| Profiles shown | Profiles in your accessible projects, in any state | PUBLIC profiles from any organization, plus PRIVATE profiles that list your email in `allowedEmails` |
| States | All states; `/state` filter works | `ACTIVE` only; any `/state` filter is ignored |
| Fields shown | Everything | Hides `ports`, `project`, notification emails, account org IDs, and some internal COLO settings (bandwidth alert threshold, API config internals) |

---

## Step 2 — Pick the Tool

1. **UUID given** → use ToolSearch query `"get_service_profile"` to load the tool. Continue with Step 3A and Step 4A.
2. **Anything else** (listing, filter, "show my profiles", "list all", name search, etc.) → use ToolSearch query `"search_service_profiles"` to load the tool. Continue with Step 3B and Step 4B.

---

## Step 3A — Get One Profile (UUID given)

1. Call `get_service_profile(service_profile_uuid=<uuid>, view_point=<view>)`.
2. `<view>` is `"zSide"` (seller) or `"aSide"` (buyer), as chosen in Step 1.

---

## Step 3B — Search Profiles

1. Call `search_service_profiles(query=<query>, view_point=<view>)`. `<view>` is `"zSide"` (seller) or `"aSide"` (buyer), as chosen in Step 1.
2. A filter is **required**: use the user's filter, or `/state = ACTIVE` if none was given.
3. Take the property names, valid values, and sort properties from the tool's own schema. Don't invent others.
4. Filter rules:
   1. Combine multiple filters with AND.
   2. `<`, `<=`, `>`, `>=`, `BETWEEN` work only on date properties (`/changeLog/...`). Every other property accepts only `=`, `!=`, `IN`, `NOT IN`, `LIKE`, `ILIKE`.
   3. `BETWEEN` takes exactly 2 values. `LIKE` and `ILIKE` take exactly 1.
   4. `LIKE` and `ILIKE` already match "contains". Don't add `%` wildcards. `ILIKE` ignores case.
   5. Dates are ISO-8601 with a trailing `Z`, e.g. `2025-05-29T19:52:23.755Z`.
   6. Metro codes are case-insensitive (`sv` works). Results can include connected metros (see Step 4B, item 5).
   7. Buyer view ignores any `/state` filter and always returns `ACTIVE` profiles. If the user asks for a state other than `ACTIVE` in the buyer view, don't search: explain that the buyer view never includes those profiles and offer the seller view instead.
5. Pagination: default `limit=10`, `offset=0`. Never auto-paginate — offer "show more" on request.
6. Sort (optional **array** of sort objects): default `/changeLog/updatedDateTime DESC`.

---

## Step 4A — Present One Profile

1. **Seller view** — show all fields: name, state, type, visibility, description, metros, bandwidth tiers, allowed emails, tags, custom fields, marketing info, notification emails, project, ports, changeLog.
2. **Buyer view** — show the same fields, except omit ports, project, and notifications (not returned).
3. For notifications, show only the email addresses (each email once) — never the notification types.
4. If the view changed, add the View note (Step 4B, item 8).

---

## Step 4B — Present Search Results

1. Show: "Showing X of Y ([seller|buyer] view)."
2. Show one row per profile with these fields:

| Field | Source |
|---|---|
| Name | `name` |
| State | `state` |
| Type | `type` |
| Visibility | `visibility` |
| Description | `description` (first ~100 chars) |
| Metros | `metros[].code` |
| Bandwidth tiers | `accessPointTypeConfigs[].supportedBandwidths` |
| Tags | `tags[]` |

3. For PRIVATE profiles, also show `allowedEmails` (if present).
4. **Buyer view:** don't show ports, project, or notifications — they aren't returned. Never present buyer-view results as profiles in a state other than `ACTIVE`.
5. **Metro filter:** when filtering by `/metros/code`, some profiles won't list the requested metro in their own `metros` field — they're included because they're available in a geographically connected metro that supports cross-metro connectivity. Compare each result's `metros` against the requested code(s) and show two separate groups, each a table with the same columns:
   1. **"Exact matches in [metro] (N)"** — profiles whose own `metros` include the requested code(s).
   2. **"Available through a connected metro (N)"** — all other results. Put one line above this table: "These profiles aren't in [metro] themselves, but support cross-metro connectivity to it."
   3. Leave out a group if it is empty. Don't mark connected-metro profiles with a suffix inside the Metros cell.
6. **Change log:** if the user asks, read it from the already-returned result (`changeLog.updatedDateTime`, `createdDateTime`, `createdBy`, `updatedBy`). No extra API call.
7. **Zero results:** "No service profiles found." Suggest removing filters or checking spelling.
8. **View note** — when the user has switched views, add one line stating the new view and what differs, e.g. "This is the buyer view — only ACTIVE profiles, without ports, project, or notification details." / "This is the seller view — all states, with full details."
9. **Always** end the reply with this question, as the last line — never omit it: "Would you like to filter further, see the next page, get full details on a specific profile, or switch to the [buyer|seller] view?" (name the other view)

---

# Error Handling

| Error | Action |
|---|---|
| HTTP 400 — missing filter | Filter is required. Use at least `/state = ACTIVE`. |
| HTTP 400 — invalid operator or value | Check the filter rules in Step 3B: operator valid for the property type, `LIKE`/`ILIKE` exactly 1 value (no `%`), `BETWEEN` exactly 2 values, dates in ISO-8601 with `Z`. |
| HTTP 400 — invalid sort | Use only the sort properties in the tool's schema. |
| UUID 400/404 | Invalid format or not found — ask user to verify. |
| HTTP 401 | Authentication failed. |
| HTTP 403 | Insufficient permissions. Search requires Viewer role or above. |
| HTTP 5xx | Retry once silently. If still failing: "Service profile data could not be retrieved — please try again in a moment." |
