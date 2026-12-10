# UAT-PD-003 — GL account mismatch advisory

@BABOK Related: UAT-PD-003, UC-PD-004, BR-PD-004, FR-PD-004-001

| | |
|---|---|
| ID | UAT-PD-003 |
| Status | Draft — not executed |
| Module | ksf_payment_destinations |
| Environment | FA 2.4.19 + ksf_payment_destinations, MySQL |

## Use Cases

- `ksf_payment_destinations/ProjectDcs/UC-PD-004-gl-mismatch-advisory.md`

## Test Cases

### UAT-PD-003-001-mismatch-warned

**Given** a staged transaction whose GL account differs from the matched FA transaction,
**When** the reviewer opens the match,
**Then** an advisory warning is shown.

### UAT-PD-003-002-match-no-warning

**Given** staged and FA GL accounts agree,
**When** the reviewer opens the match,
**Then** no warning is shown.

### UAT-PD-003-003-missing-account

**Given** an account value is missing,
**When** the comparison runs,
**Then** the warning is advisory and no error blocks the review.

## Relationships

**Parent:** `ksf_payment_destinations/ProjectDcs/UC-PD-004-gl-mismatch-advisory.md`
**Requirements covered:** BR-PD-004, FR-PD-004-001
**Tests:** _none_
