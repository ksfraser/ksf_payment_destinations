# UC-PD-004 — Advisory GL-account mismatch in import review

@BABOK Related: UC-PD-004, BR-PD-004, FR-PD-004-001

Status: Active — design
Module: ksf_payment_destinations

## Summary
During the ISU review/match phase, staged transactions (Square, WooCommerce,
other importers) are compared with existing FA transactions; if their GL
accounts differ, the reviewer sees an advisory warning.

## Actors
- Import reviewer
- ISU / inter-module service

## Preconditions
- Staged transactions are being matched to existing FA transactions.

## Main Flow
1. Reviewer opens the match view.
2. System compares the staged transaction's GL account (importer config) with
   the existing FA transaction's GL account (possibly routed by this module).
3. If they differ, an advisory warning is displayed on the match.
4. The reviewer decides whether to proceed.

## Alternative Flows
- **3a. Accounts match:** no warning.
- **3b. Account data missing:** warning notes the missing value instead of erroring.

## Postconditions
- Mismatches are visible; no automatic blocking or rewriting occurs.

## Acceptance
- Advisory shown only on mismatch per UAT-PD-003.

## Relationships

**Parent:** `ksf_payment_destinations/ProjectDcs/BR-PD-004-gl-mismatch-visibility.md`
**Children:** _none_
**Requirements covered:** BR-PD-004, FR-PD-004-001
**Tests:** UAT-PD-003
