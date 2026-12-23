# Attach Physical Ports to LAG

Detailed steps for expanding a LAG group by attaching physical ports to an existing LAG-enabled Fabric port.
Follow these steps when the user wants to **add, attach, or expand** physical ports on an existing LAG.

## Objective
Add one or more physical ports to an existing LAG-enabled Fabric port using `attach_physical_ports_to_lag`, with validated demarcation-point details.

## Prerequisites
- User has IAM PORT WRITE permissions on the target port/project.
- Target port must be **LAG-enabled** and in `ACTIVE` or `PROVISIONED` state.
- Physical port speed must **match** the existing LAG port speed.
- Valid demarcation point details available: IBX, cage, cabinet, patch panel, connector type.

## Definition of Done
- Physical ports successfully added to the LAG (202 Accepted).
- Response returns order details for the added physical port(s).
- Configuration validated against existing LAG port settings.

---

## Steps

### 1. Identify Target LAG Port

If the user provides a LAG port UUID, use it. If not:
- Use `search_ports` with `lagEnabled = 'true'` (filter values are strings, even booleans) and the user's specified `location/ibx` or `location/metroCode`.
- Present matching candidates with `name`, `uuid`, `physicalPortsSpeed`, and `bandwidth`.
- Ask the user to confirm which LAG to expand.

### 2. Gather Physical Port Details

For each physical port to add, collect:

| Field | Notes |
|---|---|
| **`ibx`** | Always required. Must match the target LAG port's IBX |
| **`cageUniqueSpaceId`** | Cage identifier at that IBX. Required for `MY_CAGE` orders |
| **`cabinetUniqueSpaceId`** | Cabinet identifier. Required for `MY_CAGE` orders |
| **`patchPanel`** | Patch panel identifier. Required for `MY_CAGE` orders |
| **`connectorType`** | `LC`, `SC`, or other type valid at that IBX. Required for `MY_CAGE` orders |
| **LOA UUID** (optional) | Letter-of-Authorization UUID, if the user has one |

### 3. Validate Configuration — Pre-flight checks

> ⚠️ **Pre-flight compatibility checks** — do these before building the request body. Surface any violation and stop; do not submit until resolved.
> 1. **Target port is LAG-enabled** — inspect via `search_ports` and confirm `lagEnabled=true`.
> 2. **IBX match** — every new physical port's IBX must equal the existing LAG port's IBX.
> 3. **All four demarcation fields provided** — `cageUniqueSpaceId`, `cabinetUniqueSpaceId`, `patchPanel`, `connectorType`. They are required for `MY_CAGE` orders (the normal case for a customer cage) and the API rejects the order without them, so ask for all four. Only `ibx` is required by the tool schema itself.
> 4. **Physical port type = `XF_PHYSICAL_PORT`** — this is a fixed value, not user-supplied.
> 5. **Speed match** — the request has no speed field; the API checks the new physical port against the LAG port's `physicalPortsSpeed`. Read that value with `search_ports` and show it in the confirmation summary so the user can catch a mismatch before submitting.
> 6. **No `dryRun`** — this endpoint returns `400` if `dryRun=true`. If the user asks for a dry run, say it is not supported and give **both** substitutes, not just the first: (1) read the details back for confirmation — target LAG UUID, IBX, and all four demarcation fields; and (2) call `search_ports` on the target LAG first to confirm `lagEnabled=true` and that its IBX and speed match what you are about to attach. Naming only the limitation, or only one of the two, leaves the user with a "no" and no way to de-risk a write that has no undo.

### 4. Build Request

The tool takes the LAG port UUID and a `bulk_request` whose `data` array holds the physical ports. Fields the tool does not define are rejected, so send exactly this shape:

```json
{
  "port_uuid": "<lag-port-uuid>",
  "bulk_request": {
    "data": [
      {
        "type": "XF_PHYSICAL_PORT",
        "demarcationPoint": {
          "ibx": "<IBX>",
          "cageUniqueSpaceId": "<...>",
          "cabinetUniqueSpaceId": "<...>",
          "patchPanel": "<...>",
          "connectorType": "<LC|SC|...>"
        },
        "loas": [ { "uuid": "<optional-loa-uuid>" } ]
      }
    ]
  }
}
```

### 5. Confirm Before Submitting

Present a full summary and require explicit user confirmation in a reply:
- Target LAG port UUID (and name if known)
- IBX
- LAG port speed (`physicalPortsSpeed` from `search_ports`) the new ports must match
- Number of physical ports being added
- For each: `cageUniqueSpaceId`, `cabinetUniqueSpaceId`, `patchPanel`, `connectorType`, and LOA UUID (if provided)

Do **not** submit until the user confirms.

### 6. Submit Request

Call `attach_physical_ports_to_lag` with the confirmed port UUID and physical-port definitions.
Capture order details from the response.

### 7. Confirm Submission

Present: order details, updated LAG configuration, next steps.

---

## Error Handling

| Error / condition | Resolution |
|---|---|
| Port not LAG-enabled | Inform user the target port must have LAG enabled; suggest enabling LAG first via `update_port` |
| Speed mismatch on LAG | New physical port speed must match the existing LAG speed |
| `dryRun` attempted | Explain that dry run is not supported for this endpoint (returns 400) |
| Invalid demarcation | Verify cage, cabinet, patch panel, and connector details at the IBX |
| Invalid LOA UUID | Verify LOA UUID is correct and accessible |
| Permission denied (401 / 403) | Verify user has PORT WRITE permissions on the target project/account |
| Port not found (404) | Verify port UUID is correct and accessible |
| IBX mismatch | Physical port IBX must equal the LAG port IBX |
