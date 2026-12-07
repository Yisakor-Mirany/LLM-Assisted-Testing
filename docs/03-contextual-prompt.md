# Step 3: Contextual Prompt

## Prompt

```text
You are assisting a software quality assurance tester. I am the tester, and I remain
responsible for reviewing, correcting, and approving every test you suggest. Treat your
output as draft test ideas for my review, not as final test cases.

Task:
Design 15 test ideas for the reservation feature of an application called
North Vacation Booking. Base every test only on the requirements listed below.

Requirements:
1. A reservation must be between 1 and 31 nights.
2. A reservation must include between 1 and 12 guests.
3. The price is $200 per night.
4. Each valid reservation includes a one-time $50 cleaning fee.
5. Each guest over five costs an additional $25 per night.
6. The check-in date must occur before the checkout date.
7. The checkout date is not counted as a reserved night.
8. All requested nights must be available.
9. Invalid booking information produces an error.
10. Unavailable dates produce an unavailable error.

Testing techniques and risks to cover:
- Equivalence partitioning: include valid and invalid classes for reservation length
  and guest count.
- Boundary value analysis: test values at and just outside each boundary
  (nights: 0, 1, 31, 32; guests: 0, 1, 12, 13) and the pricing boundary between
  5 and 6 guests.
- Pricing calculations: for every valid reservation, state the exact expected total
  and show the calculation (nightly charge, cleaning fee, and extra guest charge).
- Date validation: check-in before checkout, check-in equal to checkout, and
  checkout before check-in.
- Checkout date exclusion: show how the number of nights is counted from the dates.
- Availability: all nights available, one or more requested nights unavailable.

Output format:
Return a numbered list of exactly 15 test ideas. For each test idea, include:
- Test ID
- Requirement number(s) tested
- Technique used
- Preconditions (including which dates are available or unavailable)
- Specific inputs (check-in date, checkout date, and number of guests)
- Expected result (the exact total for valid bookings, or the type of error
  for invalid or unavailable bookings)

Rules:
- Use specific dates and numbers, not general descriptions.
- Do not invent requirements, features, or rules that are not listed above
  (for example, taxes, payments, user accounts, discounts, or cancellation
  policies).
- If a requirement is unclear, list it as a question at the end instead of
  making an assumption.
```

## How the Prompt Demonstrates the Required Concepts

| Concept | How it is shown in the prompt |
| ------- | ----------------------------- |
| **Mindset** | The prompt says the tester remains responsible for reviewing, correcting, and approving every test, and that the output is a draft. |
| **Technique** | The prompt gives a clear task (15 test ideas), names the techniques to use (equivalence partitioning and boundary value analysis), lists the boundary values, and defines the exact output fields. |
| **Context** | The prompt includes all ten North Vacation Booking requirements and tells the LLM not to invent rules beyond them. |

## Complete AI Response

The prompt above was entered, exactly as written, in a new ChatGPT conversation. The response is reproduced below without changes to its content. Only the list indentation was adjusted so the Markdown renders correctly.

---

### North Vacation Booking – 15 Draft Test Ideas

**Status:** Draft – Pending tester review and approval.

These test ideas are based exclusively on the ten provided requirements. They cover equivalence partitioning, boundary value analysis, pricing calculations, date validation, checkout date exclusion, and availability.

**Pricing formula:**

Total = (Nights × $200) + $50 + (Guests over five × $25 × Nights)

#### 1. Minimum valid reservation length

- Test ID: TC-001
- Requirements tested: 1, 3, 4, 6, 7, 8
- Technique: Boundary value analysis
- Preconditions: January 10, 2027, is available.
- Specific inputs:
  - Check-in: January 10, 2027
  - Checkout: January 11, 2027
  - Guests: 2
  - Nights: 1 (January 10 only)
- Expected result: Reservation accepted.
  - Nightly charge: 1 × $200 = $200
  - Cleaning fee: $50
  - Extra guest charge: $0
  - Total: $250

#### 2. Reservation with zero nights

- Test ID: TC-002
- Requirements tested: 1, 6, 9
- Technique: Boundary value analysis and date validation
- Preconditions: January 10, 2027, is available.
- Specific inputs:
  - Check-in: January 10, 2027
  - Checkout: January 10, 2027
  - Guests: 2
  - Nights: 0
- Expected result: Reservation rejected with an invalid booking information error because the reservation contains zero nights and the check-in and checkout dates are equal.

#### 3. Maximum valid reservation length

- Test ID: TC-003
- Requirements tested: 1, 3, 4, 6, 7, 8
- Technique: Boundary value analysis
- Preconditions: All nights from January 1 through January 31, 2027, are available.
- Specific inputs:
  - Check-in: January 1, 2027
  - Checkout: February 1, 2027
  - Guests: 3
  - Nights: 31 (January 1–31)
- Expected result: Reservation accepted.
  - Nightly charge: 31 × $200 = $6,200
  - Cleaning fee: $50
  - Extra guest charge: $0
  - Total: $6,250

#### 4. Reservation exceeding maximum length

- Test ID: TC-004
- Requirements tested: 1, 9
- Technique: Boundary value analysis and equivalence partitioning
- Preconditions: All nights from January 1 through February 1, 2027, are available.
- Specific inputs:
  - Check-in: January 1, 2027
  - Checkout: February 2, 2027
  - Guests: 3
  - Nights: 32
- Expected result: Reservation rejected with an invalid booking information error because the reservation exceeds 31 nights.

#### 5. Minimum valid guest count

- Test ID: TC-005
- Requirements tested: 2, 3, 4, 5, 7, 8
- Technique: Boundary value analysis
- Preconditions: January 15 and January 16, 2027, are available.
- Specific inputs:
  - Check-in: January 15, 2027
  - Checkout: January 17, 2027
  - Guests: 1
  - Nights: 2 (January 15–16)
- Expected result: Reservation accepted.
  - Nightly charge: 2 × $200 = $400
  - Cleaning fee: $50
  - Extra guest charge: $0
  - Total: $450

#### 6. Reservation with zero guests

- Test ID: TC-006
- Requirements tested: 2, 9
- Technique: Boundary value analysis and equivalence partitioning
- Preconditions: January 15 and January 16, 2027, are available.
- Specific inputs:
  - Check-in: January 15, 2027
  - Checkout: January 17, 2027
  - Guests: 0
  - Nights: 2
- Expected result: Reservation rejected with an invalid booking information error because at least one guest is required.

#### 7. Maximum valid guest count

- Test ID: TC-007
- Requirements tested: 2, 3, 4, 5, 7, 8
- Technique: Boundary value analysis and pricing calculation
- Preconditions: January 20 and January 21, 2027, are available.
- Specific inputs:
  - Check-in: January 20, 2027
  - Checkout: January 22, 2027
  - Guests: 12
  - Nights: 2 (January 20–21)
- Expected result: Reservation accepted.
  - Nightly charge: 2 × $200 = $400
  - Cleaning fee: $50
  - Extra guest charge: (12 − 5) × $25 × 2 = $350
  - Total: $800

#### 8. Reservation exceeding maximum guest count

- Test ID: TC-008
- Requirements tested: 2, 9
- Technique: Boundary value analysis and equivalence partitioning
- Preconditions: January 20 and January 21, 2027, are available.
- Specific inputs:
  - Check-in: January 20, 2027
  - Checkout: January 22, 2027
  - Guests: 13
  - Nights: 2
- Expected result: Reservation rejected with an invalid booking information error because the guest count exceeds 12.

#### 9. Reservation with exactly five guests

- Test ID: TC-009
- Requirements tested: 2, 3, 4, 5, 7, 8
- Technique: Boundary value analysis and pricing calculation
- Preconditions: All nights from February 5 through February 7, 2027, are available.
- Specific inputs:
  - Check-in: February 5, 2027
  - Checkout: February 8, 2027
  - Guests: 5
  - Nights: 3 (February 5–7)
- Expected result: Reservation accepted without an extra guest charge.
  - Nightly charge: 3 × $200 = $600
  - Cleaning fee: $50
  - Extra guest charge: $0
  - Total: $650

#### 10. Reservation with exactly six guests

- Test ID: TC-010
- Requirements tested: 2, 3, 4, 5, 7, 8
- Technique: Boundary value analysis and pricing calculation
- Preconditions: All nights from February 5 through February 7, 2027, are available.
- Specific inputs:
  - Check-in: February 5, 2027
  - Checkout: February 8, 2027
  - Guests: 6
  - Nights: 3 (February 5–7)
- Expected result: Reservation accepted with an additional charge for one guest per night.
  - Nightly charge: 3 × $200 = $600
  - Cleaning fee: $50
  - Extra guest charge: (6 − 5) × $25 × 3 = $75
  - Total: $725

#### 11. Checkout date before check-in date

- Test ID: TC-011
- Requirements tested: 1, 6, 9
- Technique: Date validation and equivalence partitioning
- Preconditions: All dates from February 10 through February 15, 2027, are available.
- Specific inputs:
  - Check-in: February 15, 2027
  - Checkout: February 10, 2027
  - Guests: 4
  - Date difference: −5 days
- Expected result: Reservation rejected with an invalid booking information error because the checkout date occurs before the check-in date.

#### 12. Valid reservation within normal ranges

- Test ID: TC-012
- Requirements tested: 1, 2, 3, 4, 5, 6, 7, 8
- Technique: Equivalence partitioning and pricing calculation
- Preconditions: All nights from February 15 through February 21, 2027, are available.
- Specific inputs:
  - Check-in: February 15, 2027
  - Checkout: February 22, 2027
  - Guests: 8
  - Nights: 7 (February 15–21)
- Expected result: Reservation accepted.
  - Nightly charge: 7 × $200 = $1,400
  - Cleaning fee: $50
  - Extra guest charge: (8 − 5) × $25 × 7 = $525
  - Total: $1,975

#### 13. Unavailable checkout date excluded from reservation

- Test ID: TC-013
- Requirements tested: 1, 3, 4, 6, 7, 8
- Technique: Date validation, checkout date exclusion, and availability testing
- Preconditions:
  - March 10, 2027: Available
  - March 11, 2027: Available
  - March 12, 2027: Available
  - March 13, 2027: Unavailable for an overnight reservation
- Specific inputs:
  - Check-in: March 10, 2027
  - Checkout: March 13, 2027
  - Guests: 4
  - Nights: 3 (March 10–12)
- Expected result: Reservation accepted because March 13 is the checkout date and is not a requested night.
  - Nightly charge: 3 × $200 = $600
  - Cleaning fee: $50
  - Extra guest charge: $0
  - Total: $650

#### 14. One requested night unavailable

- Test ID: TC-014
- Requirements tested: 8, 10
- Technique: Availability testing and equivalence partitioning
- Preconditions:
  - March 20, 2027: Available
  - March 21, 2027: Unavailable
  - March 22, 2027: Available
- Specific inputs:
  - Check-in: March 20, 2027
  - Checkout: March 23, 2027
  - Guests: 4
  - Nights: 3 (March 20–22)
- Expected result: Reservation rejected with an unavailable error because March 21 is unavailable, even though the other requested nights are available.

#### 15. Multiple requested nights unavailable

- Test ID: TC-015
- Requirements tested: 8, 10
- Technique: Availability testing and equivalence partitioning
- Preconditions:
  - April 10, 2027: Available
  - April 11, 2027: Unavailable
  - April 12, 2027: Unavailable
  - April 13, 2027: Available
- Specific inputs:
  - Check-in: April 10, 2027
  - Checkout: April 14, 2027
  - Guests: 6
  - Nights: 4 (April 10–13)
- Expected result: Reservation rejected with an unavailable error because two requested nights are unavailable.
