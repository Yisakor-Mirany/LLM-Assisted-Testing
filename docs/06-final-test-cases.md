# Step 6: Final Test Cases

These test cases combine the reviewed Step 1 ideas with the accepted and revised ideas from the contextual response. Assume all other booking information is valid unless stated otherwise.

> **Status:** Reviewed and approved by the student. These test cases have been reviewed for correctness but **have not been executed** against the application.

**Pricing formula:** Total = (Nights × $200) + $50 + (max(0, Guests − 5) × $25 × Nights)

**Night counting:** The checkout date is not counted. For example, check-in Jan 10 and checkout Jan 11 is 1 night.

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
| ------------ | ----------- | ------------- | ----------------- | --------------- | ------ |
| TC-01 | 1 to 31 nights (minimum); pricing; checkout excluded | Night of Jan 10, 2027, is available | Check-in Jan 10, 2027; checkout Jan 11, 2027; 2 guests (1 night) | Booking accepted. Total = 1 × $200 + $50 + $0 = **$250** | AI-generated and verified |
| TC-02 | 1 to 31 nights; check-in before checkout | Night of Jan 10, 2027, is available | Check-in Jan 10, 2027; checkout Jan 10, 2027; 2 guests (0 nights) | Booking rejected with an error (invalid booking information) | AI-generated and verified |
| TC-03 | 1 to 31 nights (maximum); pricing; checkout excluded | Nights of Jan 1–31, 2027, are available | Check-in Jan 1, 2027; checkout Feb 1, 2027; 3 guests (31 nights) | Booking accepted. Total = 31 × $200 + $50 + $0 = **$6,250** | AI-generated and verified |
| TC-04 | 1 to 31 nights (above maximum) | Nights of Jan 1 – Feb 1, 2027, are available | Check-in Jan 1, 2027; checkout Feb 2, 2027; 3 guests (32 nights) | Booking rejected with an error (invalid booking information) | AI-generated and verified |
| TC-05 | 1 to 12 guests (minimum); pricing | Nights of Jan 15–16, 2027, are available | Check-in Jan 15, 2027; checkout Jan 17, 2027; 1 guest (2 nights) | Booking accepted. Total = 2 × $200 + $50 + $0 = **$450** | AI-generated and verified |
| TC-06 | 1 to 12 guests (below minimum) | Nights of Jan 15–16, 2027, are available | Check-in Jan 15, 2027; checkout Jan 17, 2027; 0 guests | Booking rejected with an error (invalid booking information) | AI-generated and verified |
| TC-07 | 1 to 12 guests (maximum); extra guest charge | Nights of Jan 20–21, 2027, are available | Check-in Jan 20, 2027; checkout Jan 22, 2027; 12 guests (2 nights) | Booking accepted. Total = 2 × $200 + $50 + (7 × $25 × 2) = **$800** | AI-generated and verified |
| TC-08 | 1 to 12 guests (above maximum) | Nights of Jan 20–21, 2027, are available | Check-in Jan 20, 2027; checkout Jan 22, 2027; 13 guests | Booking rejected with an error (invalid booking information) | AI-generated and verified |
| TC-09 | Extra guest charge (5 guests, no charge) | Nights of Feb 5–7, 2027, are available | Check-in Feb 5, 2027; checkout Feb 8, 2027; 5 guests (3 nights) | Booking accepted. Total = 3 × $200 + $50 + $0 = **$650** | AI-generated and verified |
| TC-10 | Extra guest charge (6 guests, first extra guest) | Nights of Feb 5–7, 2027, are available | Check-in Feb 5, 2027; checkout Feb 8, 2027; 6 guests (3 nights) | Booking accepted. Total = 3 × $200 + $50 + (1 × $25 × 3) = **$725** | AI-generated and verified |
| TC-11 | Check-in before checkout | Nights of Feb 10–15, 2027, are available | Check-in Feb 15, 2027; checkout Feb 10, 2027; 4 guests | Booking rejected with an error (invalid booking information) | AI-generated and verified |
| TC-12 | Valid booking with typical values; all pricing rules | Nights of Feb 15–21, 2027, are available | Check-in Feb 15, 2027; checkout Feb 22, 2027; 8 guests (7 nights) | Booking accepted. Total = 7 × $200 + $50 + (3 × $25 × 7) = **$1,975** | AI-generated and verified |
| TC-13 | Checkout date not counted; all nights available | Nights of Mar 10–12, 2027, are available; the night of Mar 13, 2027, is already reserved (unavailable) | Check-in Mar 10, 2027; checkout Mar 13, 2027; 4 guests (3 nights) | Booking accepted, because Mar 13 is not a requested night. Total = 3 × $200 + $50 + $0 = **$650** | AI-generated and revised |
| TC-14 | All nights available; unavailable error (middle night) | Nights of Mar 20 and Mar 22, 2027, are available; Mar 21, 2027, is unavailable | Check-in Mar 20, 2027; checkout Mar 23, 2027; 4 guests (3 nights) | Booking rejected with an **unavailable** error | AI-generated and verified |
| TC-15 | All nights available; unavailable error (first night) | The night of Apr 10, 2027, is unavailable; Apr 11–13, 2027, are available | Check-in Apr 10, 2027; checkout Apr 14, 2027; 6 guests (4 nights) | Booking rejected with an **unavailable** error | AI-generated and revised |

## Where Each Test Case Came From

| Final Test Case | Contextual Response Idea | Matching Step 1 Idea (ChatGPT-assisted) | Change Made |
| --------------- | ------------------------ | --------------------------------------- | ----------- |
| TC-01 to TC-03 | TC-001 to TC-003 | None | None |
| TC-04 | TC-004 | Idea 1 (32 nights) | None |
| TC-05 to TC-07 | TC-005 to TC-007 | None | None |
| TC-08 | TC-008 | Idea 2 (13 guests) | None |
| TC-09, TC-10 | TC-009, TC-010 | None | None |
| TC-11 | TC-011 | Idea 4 (checkout before check-in) | None |
| TC-12 | TC-012 | None | None |
| TC-13 | TC-013 | Idea 3 (3 nights, 4 guests, $650) | Clarified the wording of the unavailable night precondition |
| TC-14 | TC-014 | Idea 5 (one unavailable night in the middle) | None |
| TC-15 | TC-015 | None | Changed the unavailable nights from Apr 11–12 to the check-in night (Apr 10) |

No test case is labeled "Human-generated," because the Step 1 ideas were generated with ChatGPT assistance.

## Requirement Coverage

| Requirement | Test Cases |
| ----------- | ---------- |
| 1. 1 to 31 nights | TC-01, TC-02, TC-03, TC-04 |
| 2. 1 to 12 guests | TC-05, TC-06, TC-07, TC-08 |
| 3. $200 per night | All accepted bookings (TC-01, 03, 05, 07, 09, 10, 12, 13) |
| 4. One-time $50 cleaning fee | All accepted bookings. TC-03 shows that the fee is charged once on a 31-night stay. |
| 5. $25 per night for each guest over five | TC-07, TC-09, TC-10, TC-12 |
| 6. Check-in before checkout | TC-02, TC-11 |
| 7. Checkout date not counted | TC-01, TC-03, TC-13 |
| 8. All requested nights available | TC-13, TC-14, TC-15 |
| 9. Invalid information produces an error | TC-02, TC-04, TC-06, TC-08, TC-11 |
| 10. Unavailable dates produce an unavailable error | TC-14, TC-15 |

## Execution Status

**Not executed.** The expected results come from the requirements. A source code review (not a test run) suggests that the starter application does not yet have a checkout date, price calculation, or availability check. Many of these test cases may therefore not be performable in its current version.
