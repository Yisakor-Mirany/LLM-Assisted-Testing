# Step 4: Contextual Response Evaluation

This is a review of each of the 15 test ideas in the contextual response ([Step 3](03-contextual-prompt.md)), checked against the ten official requirements.

> **Status:** Reviewed and approved by the student.

## Pricing Formula Used for Verification

```text
Total = (Nights × $200) + $50 + (max(0, Guests − 5) × $25 × Nights)
```

The AI's formula uses "Guests over five." This matches `max(0, Guests − 5)`, and the AI correctly used $0 for 5 or fewer guests.

## Review Table

| AI-Generated Idea | Accept, Revise, or Reject | Reason | Required Correction |
| ----------------- | ------------------------- | ------ | ------------------- |
| TC-001 Minimum length: Jan 10 → Jan 11, 2027, 2 guests, $250 | Accept | 1 night is the lower boundary. Nights and total are correct: 1 × $200 + $50 = $250. | None |
| TC-002 Zero nights: Jan 10 → Jan 10, 2027, 2 guests, error | Accept | Just below the 1-night minimum. Equal dates also break the check-in-before-checkout rule. An error is expected. | None |
| TC-003 Maximum length: Jan 1 → Feb 1, 2027, 3 guests, $6,250 | Accept | Jan 1–31 is 31 nights, the upper boundary. 31 × $200 + $50 = $6,250. | None |
| TC-004 Over maximum: Jan 1 → Feb 2, 2027, 3 guests, error | Accept | 32 nights is just above the boundary. All nights are available, so the only reason for the error is the length. | None |
| TC-005 Minimum guests: Jan 15 → Jan 17, 2027, 1 guest, $450 | Accept | 1 guest is the lower boundary. 2 × $200 + $50 = $450. | None |
| TC-006 Zero guests: Jan 15 → Jan 17, 2027, 0 guests, error | Accept | Just below the 1-guest minimum. An error is expected. | None |
| TC-007 Maximum guests: Jan 20 → Jan 22, 2027, 12 guests, $800 | Accept | 12 is the upper boundary. 2 × $200 + $50 + (7 × $25 × 2 = $350) = $800. | None |
| TC-008 Over maximum guests: Jan 20 → Jan 22, 2027, 13 guests, error | Accept | Just above the 12-guest maximum. An error is expected. | None |
| TC-009 Five guests: Feb 5 → Feb 8, 2027, $650 | Accept | Lower side of the extra-guest pricing boundary. 3 × $200 + $50 + $0 = $650. | None |
| TC-010 Six guests: Feb 5 → Feb 8, 2027, $725 | Accept | Upper side of the pricing boundary. 3 × $200 + $50 + (1 × $25 × 3 = $75) = $725. | None |
| TC-011 Checkout before check-in: Feb 15 → Feb 10, 2027, error | Accept | Breaks the check-in-before-checkout rule. Specific dates are given and an error is expected. | None |
| TC-012 Typical valid booking: Feb 15 → Feb 22, 2027, 8 guests, $1,975 | Accept | Valid middle values for both nights and guests. 7 × $200 + $50 + (3 × $25 × 7 = $525) = $1,975. | None |
| TC-013 Unavailable checkout date: Mar 10 → Mar 13, 2027, 4 guests, $650 | Revise | The idea and the total ($650) are correct. Because the checkout date is not a reserved night, March 13 does not need to be available. However, "Unavailable for an overnight reservation" is unclear wording for a precondition. | Change the precondition to: "The night of March 13, 2027, is already reserved (unavailable)." |
| TC-014 One night unavailable: Mar 20 → Mar 23, 2027, Mar 21 unavailable, unavailable error | Accept | Shows that one unavailable night is enough to reject the booking, and expects the specific unavailable error. | None |
| TC-015 Two nights unavailable: Apr 10 → Apr 14, 2027, Apr 11–12 unavailable, unavailable error | Revise | Correct, but it is in the same partition as TC-014 (at least one night unavailable). It adds little new coverage. | Change the unavailable night to the **check-in night** (April 10 unavailable, April 11–13 available). This tests the first requested night, which TC-014 does not. |

**Summary:** 13 Accept, 2 Revise, 0 Reject.

## Verification Checklist

| Check | Result |
| ----- | ------ |
| Inputs follow the requirements | Yes. Valid tests use 1–31 nights and 1–12 guests. Invalid tests use 0 or 32 nights, 0 or 13 guests, or reversed or equal dates. |
| Expected results are specific | Yes. Every valid test states the exact total. Every invalid test states the type of error (invalid booking information or unavailable). |
| Pricing calculations are correct | Yes. All eight totals were recalculated with the formula above: TC-001 $250, TC-003 $6,250, TC-005 $450, TC-007 $800, TC-009 $650, TC-010 $725, TC-012 $1,975, and TC-013 $650. |
| Boundary values are correct | Yes. Nights 0, 1, 31, and 32; guests 0, 1, 12, and 13; and the 5-guest and 6-guest pricing boundary are all included. |
| Night counts follow checkout exclusion | Yes. Every night count excludes the checkout date, for example Jan 1 → Feb 1 = 31 nights. |
| Unsupported assumptions | None found. No taxes, payments, accounts, or cancellations. The only unclear wording is the TC-013 precondition, which is corrected above. |
| Test feasibility | See below. The tests can be performed against the requirements, but not against the current starter application as written. |

## Missing Requirement Coverage and Weaknesses

- **Possible missed opportunity: no clarifying questions.** The prompt asked for questions only if a requirement was unclear, so not listing any is not automatically a failure. However, at least one situation is not addressed by the requirements and could have been raised: if a booking is both invalid (for example, 13 guests) and unavailable, which error should appear?
- **Redundant availability test.** TC-014 and TC-015 cover the same partition (see the TC-015 revision).
- **First and last requested nights.** No test makes only the first or only the last requested night unavailable. The TC-015 revision adds the first-night case.
- All ten requirements are covered by at least one test.

## Expected Behavior vs. Observed Behavior

The expected results above come from the **requirements**. None of these tests were executed, so **no application behavior has been observed**.

A review of the starter application's source code (not a test run) shows that the booking form in `airbnb-clone-ts/src/pages/AddBooking.tsx` has a rental, a **single date**, and a guest count only. It has no checkout date, no price calculation, and no availability check. The only validation is the browser's `min="1"` setting on the guest field. This suggests most of these tests cannot be performed as written in the current version. This would need to be confirmed by actually running the tests.
