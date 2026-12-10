# UAT-PD-004 — Admin configures module settings

@BABOK Related: UAT-PD-004, UC-PD-001, BR-PD-001, FR-PD-001-001

| | |
|---|---|
| ID | UAT-PD-004 |
| Status | Draft — not executed |
| Module | ksf_payment_destinations |
| Environment | FA 2.4.19 + ksf_payment_destinations, MySQL |

## Use Cases

- `ksf_payment_destinations/ProjectDcs/UC-PD-001-configure-destinations.md`

## Test Cases

### UAT-PD-004-001-open-config

**Given** an admin with `SA_ksf_payment_destinations`,
**When** they open the Configuration tab,
**Then** the debug setting is shown.

### UAT-PD-004-002-persist-debug

**Given** the Configuration tab,
**When** the admin saves the debug level,
**Then** it is persisted in FA preferences and takes effect without reinstall.

## Relationships

**Parent:** `ksf_payment_destinations/ProjectDcs/UC-PD-001-configure-destinations.md`
**Requirements covered:** BR-PD-001, FR-PD-001-001
**Tests:** _none_
