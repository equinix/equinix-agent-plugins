# Create a Fabric Port

Detailed steps for ordering a new Equinix Fabric Port.
Follow these steps when the user's intent is to **create, order, or deploy** a new Fabric port.

## Objective
Submit a new Fabric port order with user-confirmed metro, IBX, speed, encapsulation, package, account, project, and demarcation-point details.

## Prerequisites
- User has IAM PORT WRITE permissions on the target project/account.
- Project ID and account number are known or can be gathered from the user.
- **Only COLO connectivity source type is supported for port creation.** BMMR / REMOTE port creation is not supported by this skill.

## Definition of Done
- Port order submitted successfully (202 Accepted).
- Port UUID returned from the creation call.
- Port state is `PENDING` (order submitted for provisioning).
- Configuration matches user-confirmed requirements.

---

## Steps

### 1. Gather Requirements

Collect and confirm the following from the user. If any are missing, ask for them — **do not guess**.

| Field | Notes / valid values |
|---|---|
| **Metro** | e.g. `DA`, `DC`, `CH`, `MX`, `SV`, `NY`, `AM` |
| **IBX** | Specific IBX within metro (e.g. `DA1`, `DC5`, `CH1`, `MX1`) |
| **Speed (Mbps)** | `1000` (1G), `10000` (10G), `100000` (100G), `400000` (400G) |
| **Encapsulation type** | `DOT1Q`, `QINQ`, or `UNTAGGED` |
| **Package code** | `STANDARD`, `UNLIMITED`, or `UNLIMITED_PLUS` |
| **Account number** | Required — numeric string |
| **Project ID** | Required — UUID |
| **LAG preference** | `true` or `false` |
| **Redundancy** | `PRIMARY` or `SECONDARY` |
| **Demarcation point** | `cageUniqueSpaceId`, `cabinetUniqueSpaceId`, `patchPanel`, `connectorType` (LC, SC, etc.) |
| **Notification contacts** | ≥1 TECHNICAL and ≥1 NOTIFICATION entry, each with **registered usernames** (not email addresses) |

**Physical port type is auto-derived from speed** — do not ask the user:
- `1000` → `1000BASE_LX`
- `10000` → `10GBASE_LR`
- `100000` → `100GBASE_LR4`
- `400000` → `400GBASE_LR4`

**When the user says "typical", "standard deployment", or "not sure":** list the full set
of valid options before recommending one — all four speeds (`1000`, `10000`, `100000`,
`400000` Mbps) and all three encapsulation types (`DOT1Q`, `QINQ`, `UNTAGGED`) — then
recommend `DOT1Q` + `STANDARD` as the typical default. Present it as a recommendation the
user confirms, not a value you have chosen for them: an unconfirmed speed silently becomes
a billable port at the wrong capacity. Still ask for metro, IBX, account, project, and
demarcation details.

---

### 2. Validate Configuration — Pre-flight combination check

> ⚠️ **Pre-flight compatibility check — do this before building the request body.**
> If any of the rules below are violated, **stop and surface the conflict** to the user. Do not submit and do not try to work around it — the API will reject the request. Where multiple violations exist, surface all of them at once and suggest a valid alternative.

Valid combinations by encapsulation:

| Encapsulation | Allowed package | LAG allowed? | Default `tagProtocolId` |
|---|---|---|---|
| `DOT1Q` | STANDARD, UNLIMITED, UNLIMITED_PLUS | ✅ true / false | `'0x8100'` |
| `QINQ` | STANDARD, UNLIMITED, UNLIMITED_PLUS | ✅ true / false | `'0x88a8'` (default), `'0x8100'`, `'0x9100'` or `'0x9200'` |
| `UNTAGGED` | **STANDARD only** | ❌ must be `false` | `NONE` (not applicable) |

LAG count rules:

| `lagEnabled` | `physicalPortsCount` | `physicalPorts` array length |
|---|---|---|
| `true` | ≥ 2 | must equal `physicalPortsCount` |
| `false` | **must equal 1** | **must contain exactly 1 entry** |

Notification rules:
- At least one contact with `type=TECHNICAL` and one with `type=NOTIFICATION`.
- Each contact's `registeredUsers` must contain registered usernames — **not** email addresses.

---

### 3. Build Port Request

Construct the request body with:

```json
{
  "type": "XF_PORT",
  "connectivitySourceType": "COLO",
  "name": "<optional user-supplied name>",
  "physicalPortsSpeed": <speed_in_mbps>,
  "physicalPortsCount": <n>,
  "physicalPortsType": "<auto-derived from speed>",
  "encapsulation": { "type": "<DOT1Q|QINQ|UNTAGGED>", "tagProtocolId": "<quoted hex, e.g. 0x8100 — never a number>" },
  "lagEnabled": <true|false>,
  "package": { "code": "<STANDARD|UNLIMITED|UNLIMITED_PLUS>" },
  "location": { "metroCode": "<metro>", "ibx": "<ibx>" },
  "account": { "accountNumber": "<account>" },
  "project": { "projectId": "<uuid>" },
  "redundancy": { "priority": "<PRIMARY|SECONDARY>" },
  "physicalPorts": [
    {
      "type": "XF_PHYSICAL_PORT",
      "demarcationPoint": {
        "cageUniqueSpaceId": "<...>",
        "cabinetUniqueSpaceId": "<...>",
        "patchPanel": "<...>",
        "connectorType": "<LC|SC|...>"
      }
    }
  ],
  "notifications": [
    { "type": "TECHNICAL",    "registeredUsers": ["<username>"] },
    { "type": "NOTIFICATION", "registeredUsers": ["<username>"] }
  ]
}
```

---

### 4. Confirm Before Creating

Creating a port is a **billable provisioning action with no dry-run**. Never call `create_port` until every required field is present and the user has **explicitly confirmed** a full summary of the configuration in a reply.

Present a summary containing:
- Port name (if provided)
- Metro / IBX
- Speed / physical port type
- Encapsulation type + tagProtocolId
- Package code
- Account number
- Project ID
- LAG configuration (`lagEnabled`, `physicalPortsCount`)
- Redundancy
- Demarcation point details (all four fields)
- Notification contacts

Ask for a yes/no reply. Do **not** submit on ambiguous or partial confirmation.

---

### 5. Submit Port Order

Call `create_port` with the confirmed configuration.
Capture from the response: `uuid` (port UUID), `order.uuid`, initial `state` (should be `PENDING`).

---

### 6. Confirm Submission

Present:
- Port UUID
- Order UUID
- State (`PENDING`)
- Metro / IBX
- Package
- Encapsulation
- Speed
- LAG configuration
- Next steps (typical provisioning time, how to check status via search)

---

## Error Handling (hard 400s and API errors)

| Error / message | Likely cause | Resolution |
|---|---|---|
| Invalid metro / IBX | Wrong code | Ask user to verify metro code and IBX identifier |
| `INVALID_PORT_ENCAPSULATION_TYPE` | Not DOT1Q / QINQ / UNTAGGED | Use one of the three supported types |
| Encapsulation mismatch | UNTAGGED with LAG or non-STANDARD package | Explain UNTAGGED constraints (STANDARD + no LAG) and offer DOT1Q or QINQ |
| LAG count mismatch | `physicalPortsCount` ≠ array length | Ensure they match exactly |
| Non-LAG count > 1 | `lagEnabled=false` with more than one physical port | Set count to 1 and pass exactly one physical port entry |
| Account / Project not found | Wrong ID | Ask user to verify account number and project ID |
| Permission denied (401 / 403) | Missing PORT WRITE role | Verify user has PORT WRITE permissions on the target project/account |
| Speed not supported | Value not in {1000, 10000, 100000, 400000} | List the four valid speeds |
| Notification uses email instead of username | `registeredUsers` contains an email | Use a registered username, not an email address |
| `UNLIMITED_PLUS` not available at IBX | Metro/IBX doesn't support UPP | Use `STANDARD` or `UNLIMITED`, or try a different IBX |
