# Step 2: General Prompt

## Prompt

The following prompt was entered, exactly as written, in a separate and new LLM conversation. No application requirements or other context were provided.

```text
Create tests for a vacation booking application.
```

## Complete AI Response

The response is reproduced below without changes to its content. Only the table formatting was repaired so the Markdown renders correctly.

> ### Vacation Booking Application – Test Cases
>
> #### 1. Objective
>
> Verify that the vacation booking application functions correctly, handles valid and invalid inputs, processes reservations accurately, and provides a secure and reliable user experience.
>
> #### 2. Functional Test Cases
>
> | Test ID | Test scenario | Expected result |
> | ------- | ------------- | --------------- |
> | TC-01 | Search for a vacation destination | Available vacation properties are displayed. |
> | TC-02 | Select valid check-in and check-out dates | Dates are accepted. |
> | TC-03 | Select a check-out date before the check-in date | An error message is displayed. |
> | TC-04 | Select a check-in date in the past | The application rejects the date. |
> | TC-05 | Enter a valid number of guests | Guest count is accepted. |
> | TC-06 | Enter zero guests | A validation error is displayed. |
> | TC-07 | Search for an unavailable property | An availability message is displayed. |
> | TC-08 | Complete a booking with valid information | Booking is successfully confirmed. |
> | TC-09 | Submit a booking with missing required information | Required field errors are displayed. |
> | TC-10 | Cancel an existing reservation | Reservation is canceled according to the cancellation policy. |
> | TC-11 | Modify an existing reservation | Reservation details are updated if permitted and available. |
> | TC-12 | Verify the total booking price | Total price, taxes, and fees are calculated correctly. |
>
> #### 3. Payment Test Cases
>
> | Test ID | Test scenario | Expected result |
> | ------- | ------------- | --------------- |
> | TC-13 | Pay using a valid payment method | Payment is processed successfully. |
> | TC-14 | Enter invalid payment information | Payment is rejected. |
> | TC-15 | Use an expired credit card | An appropriate error message is displayed. |
> | TC-16 | Submit payment multiple times | Duplicate charges are prevented. |
> | TC-17 | Experience a payment processing failure | An error message is displayed without creating a false booking confirmation. |
>
> #### 4. User Account Test Cases
>
> | Test ID | Test scenario | Expected result |
> | ------- | ------------- | --------------- |
> | TC-18 | Register with valid information | User account is created. |
> | TC-19 | Log in with valid credentials | User successfully logs in. |
> | TC-20 | Log in with incorrect credentials | Access is denied. |
> | TC-21 | Reset a forgotten password | Password reset instructions are sent. |
> | TC-22 | View booking history | Previous and upcoming reservations are displayed. |
>
> #### 5. Boundary and Negative Test Cases
>
> | Test ID | Test scenario | Expected result |
> | ------- | ------------- | --------------- |
> | TC-23 | Book the minimum allowed stay | Booking is accepted. |
> | TC-24 | Book the maximum allowed stay | Booking is accepted. |
> | TC-25 | Exceed the maximum allowed stay | Booking is rejected. |
> | TC-26 | Exceed the maximum guest capacity | A validation error is displayed. |
> | TC-27 | Enter special characters in required fields | Input is safely handled according to validation rules. |
> | TC-28 | Two users attempt to book the same property for overlapping dates | Conflicting reservations are prevented. |
>
> #### 6. Non-Functional Test Cases
>
> | Test ID | Test type | Expected result |
> | ------- | --------- | --------------- |
> | TC-29 | Performance testing | Pages load within acceptable response times. |
> | TC-30 | Security testing | Personal and payment information is protected. |
> | TC-31 | Compatibility testing | Application works across supported browsers. |
> | TC-32 | Mobile responsiveness | Application displays correctly on mobile devices. |
> | TC-33 | Accessibility testing | Application supports keyboard navigation and assistive technologies. |
> | TC-34 | Load testing | Application handles multiple simultaneous users reliably. |
>
> #### 7. Expected Outcome
>
> The vacation booking application should allow users to search, reserve, modify, and cancel vacations successfully while preventing invalid bookings, payment errors, unauthorized access, and duplicate reservations.
>
> Assumptions and limitations: These are general test cases because no specific application requirements were provided. Exact booking limits, pricing rules, cancellation policies, and performance thresholds must be defined before testing. These tests have been designed but have not been executed.

## Evaluation of the Response

Each idea is compared with the ten official North Vacation Booking requirements listed in [assignment instructions](assignment-instructions.md). None of these tests were executed.

- **Useful:** matches a requirement and is specific enough to perform.
- **Vague:** relates to a requirement but has no specific input or no measurable expected result.
- **Unsupported:** tests a feature or rule that the requirements do not mention.
- **Incorrect:** conflicts with the requirements.

| AI-Generated Idea | Useful, Vague, Unsupported, or Incorrect | Explanation |
| ----------------- | ---------------------------------------- | ----------- |
| TC-01 Search for a vacation destination | Unsupported | The requirements do not describe searching for destinations or properties. |
| TC-02 Select valid check-in and check-out dates | Vague | Relates to the date-order requirement, but no dates are given and "Dates are accepted" does not state the number of nights or the total. |
| TC-03 Check-out date before check-in date | Useful | Directly tests "check-in must occur before checkout" and "invalid booking information produces an error." It should use specific dates. |
| TC-04 Check-in date in the past | Unsupported | The requirements do not say whether past dates are allowed. |
| TC-05 Enter a valid number of guests | Vague | No guest count is given. It does not use the 1 to 12 range. |
| TC-06 Enter zero guests | Useful | 0 is just below the minimum of 1 guest, so an error is expected. This is a correct boundary test. |
| TC-07 Search for an unavailable property | Vague | The requirement is about unavailable *nights*, not properties. "An availability message" is less specific than the required unavailable error. |
| TC-08 Complete a booking with valid information | Vague | No inputs are given. The expected result does not include the number of nights or the total price. |
| TC-09 Missing required information | Vague | Loosely supported by "invalid booking information produces an error," but the requirements do not list required fields and no specific field is named. |
| TC-10 Cancel an existing reservation | Unsupported | The requirements do not mention cancellations or a cancellation policy. |
| TC-11 Modify an existing reservation | Unsupported | The requirements do not mention changing a reservation. |
| TC-12 Verify the total booking price | Incorrect | It assumes taxes, which the requirements do not include. It does not use the $200 nightly rate, the one-time $50 cleaning fee, or the $25 extra guest charge. "Calculated correctly" gives no expected amount. |
| TC-13 Pay using a valid payment method | Unsupported | The requirements do not mention payment. |
| TC-14 Invalid payment information | Unsupported | The requirements do not mention payment. |
| TC-15 Expired credit card | Unsupported | The requirements do not mention payment methods. |
| TC-16 Submit payment multiple times | Unsupported | The requirements do not mention payment or duplicate charges. |
| TC-17 Payment processing failure | Unsupported | The requirements do not mention payment processing. |
| TC-18 Register with valid information | Unsupported | The requirements do not mention user accounts. |
| TC-19 Log in with valid credentials | Unsupported | The requirements do not mention login. |
| TC-20 Log in with incorrect credentials | Unsupported | The requirements do not mention login. |
| TC-21 Reset a forgotten password | Unsupported | The requirements do not mention passwords or email. |
| TC-22 View booking history | Unsupported | The requirements do not mention booking history. |
| TC-23 Book the minimum allowed stay | Vague | A correct boundary idea, but it does not state the minimum (1 night) or the expected total ($250). |
| TC-24 Book the maximum allowed stay | Vague | A correct boundary idea, but it does not state the maximum (31 nights) or the expected total ($6,250). |
| TC-25 Exceed the maximum allowed stay | Vague | It should use 32 nights specifically and expect an error. |
| TC-26 Exceed the maximum guest capacity | Vague | It should use 13 guests. "Capacity" suggests a property-specific limit, while the requirement is a fixed limit of 12. |
| TC-27 Special characters in required fields | Unsupported | The requirements do not describe text input fields or rules about special characters. |
| TC-28 Two users book overlapping dates | Vague | Related to "all requested nights must be available," but it assumes multiple users and does not expect the required unavailable error. |
| TC-29 Performance testing | Unsupported | The requirements do not include response time targets. "Acceptable" cannot be measured. |
| TC-30 Security testing | Unsupported | The requirements do not mention personal or payment data. The expected result cannot be measured. |
| TC-31 Compatibility testing | Unsupported | The requirements do not list supported browsers. |
| TC-32 Mobile responsiveness | Unsupported | The requirements do not mention mobile devices. |
| TC-33 Accessibility testing | Unsupported | The requirements do not include accessibility rules. Accessibility is a reasonable quality goal, but it is not part of this assignment's requirements. |
| TC-34 Load testing | Unsupported | The requirements do not mention concurrent users or load targets. |

**Summary:** 2 Useful, 10 Vague, 21 Unsupported, 1 Incorrect (34 total).

### Unsupported Assumptions

The response added features that the requirements do not mention:

- **Payments** (TC-13 to TC-17): payment methods, credit cards, and duplicate charges
- **User accounts** (TC-18 to TC-22): registration, login, password reset, and booking history
- **Cancellations and changes** (TC-10, TC-11): a cancellation policy and modifying reservations
- **Taxes** (TC-12): taxes are not part of the pricing rules
- **Security and performance** (TC-29, TC-30, TC-34): no security rules or performance thresholds are defined
- **Other** (TC-01, TC-04, TC-27, TC-31 to TC-33): searching for destinations, rejecting past dates, special characters, browsers, mobile, and accessibility

The response's closing note admits that exact limits and pricing rules were unknown. That is reasonable, given that the prompt had no context.

### Missing Requirements and Details

- **Exact night boundaries:** 0, 1, 31, and 32 nights are not stated.
- **Exact guest boundaries:** 1, 12, and 13 guests are not stated. Only 0 is covered (TC-06).
- **$200 nightly rate:** never mentioned.
- **$50 cleaning fee:** not mentioned, including that it is charged once per reservation and not per night.
- **Extra guest charge:** $25 per night for each guest over five is not mentioned, including the 5-guest versus 6-guest pricing boundary.
- **Checkout date exclusion:** there is no test showing that the checkout date is not counted as a night, for example check-in June 1 and checkout June 4 = 3 nights.
- **Same-day check-in and checkout:** there is no test for check-in equal to checkout (0 nights).
- **Partial availability:** there is no test where only some of the requested nights are unavailable.
- **Unavailable error versus general error:** the requirements call for a specific unavailable error for unavailable dates. The response does not separate it from other errors.
- **Specific expected totals:** none of the tests give a dollar amount.

### Unclear or Incomplete Expected Results

- "Dates are accepted" and "Guest count is accepted" (TC-02, TC-05) do not say what the user should see.
- "Booking is successfully confirmed" (TC-08) has no total price or night count.
- "Calculated correctly" (TC-12) has no expected amount.
- "An availability message" (TC-07) is less specific than the required unavailable error.
- "Acceptable response times," "protected," and "reliably" (TC-29, TC-30, TC-34) cannot be measured.
