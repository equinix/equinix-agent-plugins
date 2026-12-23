---
name: manage-service-profile
description: >-
  Manages Equinix Fabric marketplace service profiles. Sellers create a service profile (only
  L2_PROFILE is supported; Layer 3 or other types are declined), edit it (details, ports, metros, bandwidths, notifications, allowed emails) and change its
  visibility; sellers and buyers search and view profiles (seller view or buyer view) and
  list a profile's metros, read-only for buyers. Use when a user wants to publish a service,
  create or update a service profile, make a profile public or private, add or remove a
  metro, find or show service profiles, or see which metros a profile is in. Excludes
  deleting profiles, service tokens, connection create/update (manage-fabric-connection),
  and inventory of connections, ports and routers (show-fabric-inventory).
metadata:
  author: fabric
  filter: '{"and":["service_profiles"]}'
  version: 2.2
  last_reviewed: 2026-09-24
---

# Manage Service Profile

**Personas:**
- **Seller** (Equinix service provider) — create, edit, change visibility, view own profiles, list metros.
- **Buyer** — search and view profiles (buyer view) and list metros. Read-only: if a buyer asks to create, edit, or change visibility, say those are seller actions.

**Never expose internal mechanics to the user.** Do not mention reference files, skill names, or
delegation steps. Just follow the instructions and respond.

---

## How to Handle Requests

For every request: identify the type below, **read the matching reference file**, and follow it.

| Request type | Examples | Reference file to read |
|---|---|---|
| Search, list, find, or view service profiles | "Show my service profiles", "List active profiles", "Find profile by name", "Get details for UUID", "Show the buyer view of my profile", "What do buyers see?" | `./references/search-service-profiles.md` |
| Create a new service profile | "Publish my service", "Create a new L2 profile", "Set up a new service profile" | `./references/create-service-profile.md` |
| Change visibility only (PUBLIC ↔ PRIVATE) | "Make my profile public", "Set this profile to private" | `./references/update-service-profile.md` |
| Replace a service profile (full) — any other field edit, including edits combined with a visibility change (replace tries the visibility change first and falls back to the visibility-only route if rejected) | "Update my profile description", "Add a tag", "Change the name", "Update notification email", "Replace my service profile", "Make my profile available in Frankfurt" (adds ports in that metro; the profile type can never be changed) | `./references/replace-service-profile.md` |
| List metros for a service profile | "Which metros is my profile in?", "List metros for profile UUID", "Where can buyers access my profile?" | `./references/get-service-profile-metros.md` |

**Searching or viewing profiles — ask first.** Unless the request explicitly says "seller view" or "buyer view", your first reply must ask which view the user wants. Do not call any tool before they answer. Filters like "active" or "public", and words like "my", do not choose a view.

---

## Boundary notes

- Deleting a service profile is not supported.
- Service tokens (issue, renew, revoke) are not handled here.
- Creating or updating a connection to a service → `manage-fabric-connection`.
- Listing connections, ports, routers, or other inventory → `show-fabric-inventory`.
