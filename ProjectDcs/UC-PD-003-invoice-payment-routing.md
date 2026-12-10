# UC-PD-003 — Route invoice payment to the mapped destination account

@BABOK Related: UC-PD-003, BR-PD-001, BR-PD-002, BR-PD-003, FR-PD-001-003, FR-PD-002-002, FR-PD-002-003

Status: Active — design
Module: ksf_payment_destinations

## Summary
When a direct or POS invoice is posted with a payment term, the module resolves
the term's mapped destination bank account and redirects the payment there; a
mapped non-cash term behaves as a cash sale. Square-invoice terms are left alone.

## Actors
- AR clerk / POS operator
- System (`db_prewrite` hook)

## Preconditions
- The module is active; payment terms and bank accounts exist.

## Main Flow
1. Invoice is submitted and `db_prewrite` fires.
2. System resolves the payment term's bank account from the mapping
   (`getBankAccountFromTerm`).
3. If mapped, the payment is redirected to that bank account instead of the
   default POS account.
4. If the mapped term is non-cash, `cash_sale = 1` is forced so a payment is
   generated at posting.
5. Square-invoice terms are not special-cased or altered.

## Alternative Flows
- **2a. No mapping:** falls through to the default POS account.
- **3a. Zero-amount invoice:** no GL entry is produced.
- **4a. Cash term:** `cash_sale` is left as FA set it.

## Postconditions
- The invoice payment posts to the correct destination account with an audit
  trail; Square-invoice flows are untouched.

## Acceptance
- Routing, fall-through, cash_sale and Square decoupling per UAT-PD-002.

## Relationships

**Parent:** `ksf_payment_destinations/ProjectDcs/BR-PD-001-payment-routing.md`
**Children:** _none_
**Requirements covered:** BR-PD-001, BR-PD-002, BR-PD-003, FR-PD-001-003, FR-PD-002-002, FR-PD-002-003
**Tests:** UAT-PD-002, UT-PD-001-003-001
