# Step 7: Reflection

> **Status:** Reviewed and approved by the student.

## 1. What did the LLM help me complete more quickly?

The LLM helped me produce a full set of test ideas quickly. Once it had the requirements, it wrote 15 test ideas with specific dates, boundary values, and price calculations in one response. Working out every date range and total by hand would have taken much longer. AI tools also generated my initial test ideas, drafted the evaluations and documentation, and checked the pricing calculations.

## 2. What information did the LLM misunderstand, overlook, or invent?

With the general prompt, the LLM added features that are not supported by the stated requirements, such as payments, user accounts, cancellation policies, and taxes. It also missed the most important rules: the $200 nightly rate, the $50 cleaning fee, the extra guest charge, and the checkout date not counting as a night. With the contextual prompt, it followed the requirements closely. It repeated a similar availability test twice, and it did not raise any clarifying questions. Because the prompt only asked for questions if something was unclear, that was a missed opportunity rather than a mistake.

## 3. What knowledge did I need to evaluate its response?

Evaluating the responses required knowing the ten requirements, understanding boundary value analysis and equivalence partitioning, applying the pricing formula, and counting nights without including the checkout date. Much of the detailed checking was done with AI help: Claude Code recalculated every total, reviewed the starter application's source code, and drafted the evaluation, and an additional AI-assisted review checked the calculations and decisions. My part was reviewing and verifying the expected results of the five Step 1 ideas and deciding whether to approve the final evaluation and test cases. I still needed enough understanding of the requirements and techniques to judge whether the AI's checks made sense.

## 4. What could happen if a tester used the response without reviewing it?

If a tester used the general response without reviewing it, they could spend time testing features that are not part of the stated requirements, like payments and logins, and they would miss the real pricing and date rules. Vague results like "calculated correctly" would make it hard to know whether a test passed. Even with the better response, an unchecked calculation error could cause a correct application to be reported as failing, or a pricing bug to be missed. A tester might also plan tests that cannot be run. A source code review by Claude Code suggests that the current starter app has no checkout date or price display.

## 5. Which testing decisions should remain the responsibility of the tester?

The tester should decide which requirements matter most, which test cases to accept, revise, or reject, and what the correct expected results are. The tester should also make sure calculations have been verified, decide when a requirement is unclear and needs clarification, and decide whether a test actually passed or failed. This assignment showed me that even the checking can be AI-assisted. That makes it more important for the tester to understand the requirements well enough to take responsibility for the final test cases.
