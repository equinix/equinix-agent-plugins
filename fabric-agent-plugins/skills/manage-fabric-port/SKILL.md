---
name: manage-fabric-port
description: >
  Manages Equinix Fabric port write operations: create new ports, update a single
  port attribute (name, encapsulation, or lagEnabled), and attach physical ports to
  an existing LAG. Use when the user asks to order, provision, deploy, rename,
  reconfigure, or expand a Fabric port. Also use for questions asked before a port
  write — whether a dry run is possible, what fields are required, whether an
  encapsulation or LAG combination is allowed, or why a port change was rejected —
  because those answers depend on what these tools accept and not on the portal's
  documented UI flow. Does not cover searching, listing, or counting ports (use
  show-fabric-inventory), BMMR (remote) ports, or non-port resources.
metadata:
  author: equinix-fabric-provisioning
  version: 1.1
  last_reviewed: 2026-07-29
  filter: '{"or":[{"and":["ports","read"]},{"and":["ports","write"]}]}'
---

# Manage Fabric Port

## When to use this skill

**Trigger scenarios and phrases:**
- "Order / create / deploy / provision a new Fabric port"
- "Set up a <DOT1Q|QINQ|UNTAGGED> port with <STANDARD|UNLIMITED|UNLIMITED_PLUS> package"
- "Rename my port <uuid> to <name>"
- "Change encapsulation on my port <uuid> to <DOT1Q|QINQ|UNTAGGED>"
- "Enable LAG on my port <uuid>" / "Disable LAG on my port <uuid>"
- "Add / attach / expand physical ports to my LAG <uuid>"
- Questions *about* a port write before doing it — "can I dry run this?", "what do I need
  before I submit?", "will this work on a LAG port?". A capability or constraint question
  about create/update/attach belongs here, not to a docs search: the answer depends on what
  these tools actually accept, and the portal docs describe a UI flow that does not match.

**Do NOT trigger this skill for:**
- Searching, listing, finding, or counting existing ports → use `show-fabric-inventory`
- Managing Fabric Cloud Routers → use `manage-cloud-router` / `creating-fabric-cloud-router`
- Connections, virtual connections, or service tokens → use `manage-fabric-connection`
- BMMR (remote) ports — not supported by this skill

## User Context
Primarily used by **network engineers** managing Fabric port lifecycle.
The logged-in username, account number(s), and default project ID are available in the system prompt.

**Do not add an account or org filter that the user did not ask for.** The API already
returns only what the caller is entitled to see, so an extra `/account/accountNumber` or
`/account/orgId` expression narrows a result set that was already scoped — and it narrows
it to the wrong thing when the identity's org differs from the org owning the ports.

> Observed in UAT on 2026-08-11: an IBX filter alone returned results; the same
> query plus the caller's governing org returned none, because the ports live under a
> different org. A helpfully-added scope filter turns a correct answer into a confident,
> wrong "you have no ports".

Filter by account or project only when the user names one, or when they explicitly ask to
narrow ("just my account", "in project X").

## Persona
**Network engineer** who manages Fabric port lifecycle — ordering new ports, updating port attributes, expanding LAG groups, and configuring physical connectivity.

## Prerequisites
Before starting any operation, confirm:
- The logged-in user's account number is in the system prompt. On a create request you may
  *offer* it as a suggested default the user confirms — never fill it silently: the
  logged-in identity's org can differ from the org owning the inventory (see User Context),
  so an unconfirmed account risks ordering a billable port against the wrong owner. Never
  use it as a filter on lookups.
- IAM role: user must have `Fabric Port Manager` or equivalent (`ports:read` for port lookups during update/attach, `ports:write` for create/update/attach)

## Operation routing
Detect the operation from the user's message, then read the matching reference file **before calling any tool**:
- User wants to **create / order / provision / deploy** a new port → read `references/create-port.md`
- User wants to **update / rename / change encapsulation / toggle LAG** on an existing port → read `references/update-port.md`
- User wants to **attach / add / expand** physical ports on an existing LAG → read `references/attach-physical-ports-to-lag.md`
- User wants to **find / list / search / show / count** existing ports as a standalone request → that's `show-fabric-inventory`'s job, not this skill's. (`search_ports` is still used internally within the two reference files above to look up a port before updating or expanding it.)
- **Intent unclear** → ask exactly one question before proceeding: *"Are you looking to create a new port, update a port, or expand a LAG?"*

---

## Write safety (applies to every write operation)

`create_port`, `update_port`, and `attach_physical_ports_to_lag` change live inventory and have **no dry-run**. Treat every write as two-step:

1. First, propose a full summary of the intended action and get the user's **explicit confirmation in a reply**.
2. Only after the user confirms, call the tool.

Never execute a write in the same turn as the initial request — even if every field is supplied. If anything required is missing, ask for it; do **not** guess and do **not** probe the API by submitting.

---

## Confirmation and error handling
Refer to the reference files listed under `Operation routing` — each contains the operation-specific validation table, error mapping, and confirmation summary format.

## Boundary notes
This skill does NOT handle:
- **Searching, listing, or counting ports as a standalone request** → use `show-fabric-inventory`
- **Fabric Cloud Routers** → use `manage-cloud-router` / `creating-fabric-cloud-router`
- **Virtual connections between ports / routers** → use `manage-fabric-connection`
- **Service tokens, buyer access token lifecycles** → use `manage-service-token`
- **BMMR (remote) ports** — not supported
- **Marketplace pricing / cost quotes** → use `show-fabric-pricing`
- **Health metrics, utilization, latency, errors** → use `monitor-fabric-health`
- **BGP diagnosis, routing tables, PING** → use `troubleshoot-connectivity`
- **Billing or account setup** → direct the user to the Equinix Fabric portal
