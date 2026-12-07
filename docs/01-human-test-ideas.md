# Step 1: Initial Test Ideas

These five test ideas are based on the North Vacation Booking requirements. Assume all other booking information is valid unless otherwise specified.

> **AI assistance disclosure:** The assignment asks for these ideas to be created independently, before using an LLM. These five ideas were **generated with ChatGPT assistance** and are not independent human work. They were created after the general prompt (Step 2) had been run and before the contextual prompt (Step 3). The student is responsible for reviewing and verifying them.
>
> Because of this:
>
> - No final test case in Step 6 is labeled "Human-generated." Test cases based on these ideas are labeled "AI-generated and verified" or "AI-generated and revised" after the student reviews them.
> - Step 5 cannot honestly name "a test idea I created that the LLM missed." It names an idea from this list and states that it was AI-assisted.

## Test Ideas

| # | Requirement | Input or Action | Expected Result |
| - | ----------- | --------------- | --------------- |
| 1 | Reservations must be between 1 and 31 nights. | Attempt to book a reservation for 32 nights. | The reservation is rejected and an error message is displayed. |
| 2 | Reservations must include between 1 and 12 guests. | Attempt to make a reservation with 13 guests. | The application rejects the reservation because the guest count exceeds the maximum limit. |
| 3 | Each night costs $200, plus a one-time $50 cleaning fee. | Book a reservation for 3 nights with 4 guests. | The total booking price is $650, including the cleaning fee. |
| 4 | The check-in date must be before the checkout date. | Select December 15, 2026, as the check-in date and December 14, 2026, as the checkout date. | The application displays an error and prevents the reservation. |
| 5 | All requested nights must be available. | Attempt to book a 5-night reservation where the third night is unavailable. | The application displays an unavailable error and prevents the reservation. |

## Review and Approval

The student reviewed all five ideas, verified their expected results against the requirements, and approved them. They are classified as **AI-generated and verified**.

- Idea 3 total: 3 nights × $200 = $600, plus the $50 cleaning fee = **$650**. Four guests is not over five, so there is no extra guest charge.
- Ideas 1, 2, 4, and 5 use values outside the allowed limits or rules, so an error is the expected result in each case.

These ideas have been reviewed for correctness but **have not been executed** against the application.
