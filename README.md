# AD361 Learning Practice 9: Enhancing Testing with Large Language Models

## Project Overview

This project uses a large language model (LLM) to help design tests for **North Vacation Booking**, a vacation rental booking application. It compares a general prompt with a detailed contextual prompt, evaluates the AI-generated test ideas against the official requirements, and produces a final set of reviewed test cases.

The original assignment instructions are in [Assignment Instructions](docs/assignment-instructions.md). The starter application is in [`airbnb-clone-ts/`](airbnb-clone-ts/) and has not been modified.

## Assignment Objectives

- Identify ways an LLM can assist with software testing.
- Compare the results of vague and detailed prompts.
- Provide relevant requirements and context in a prompt.
- Evaluate AI-generated tests for accuracy and usefulness.
- Identify missing requirements, vague results, and unsupported assumptions.
- Use human judgment to improve AI-generated test ideas.

## Deliverables

1. [Step 1: Initial Test Ideas](docs/01-human-test-ideas.md)
2. [Step 2: General Prompt and Evaluation](docs/02-general-prompt.md)
3. [Step 3: Contextual Prompt and Response](docs/03-contextual-prompt.md)
4. [Step 4: Contextual Response Evaluation](docs/04-contextual-response-evaluation.md)
5. [Step 5: Prompt Comparison](docs/05-prompt-comparison.md)
6. [Step 6: Final Test Cases](docs/06-final-test-cases.md)
7. [Step 7: Reflection](docs/07-reflection.md)

## Application Requirements

- A reservation must be between 1 and 31 nights.
- A reservation must include between 1 and 12 guests.
- The price is $200 per night.
- Each valid reservation includes a one-time $50 cleaning fee.
- Each guest over five costs an additional $25 per night.
- The check-in date must occur before the checkout date.
- The checkout date is not counted as a reserved night.
- All requested nights must be available.
- Invalid booking information produces an error.
- Unavailable dates produce an unavailable error.

Pricing formula used to verify the test cases:

```text
Total = (Nights × $200) + $50 + (max(0, Guests − 5) × $25 × Nights)
```

## Running the Application

The application uses React, TypeScript, and Vite. Node.js and npm are required.

```bash
cd airbnb-clone-ts
npm install
```

The home page loads rentals from a local mock API. Start it in one terminal:

```bash
npx json-server --watch db.json --port 3001
```

Start the application in a second terminal, then open the local URL that Vite prints (usually http://localhost:5173):

```bash
npm run dev
```

**Note:** Based on a source code review (not a test run), the starter application does not appear to implement the North Vacation Booking requirements. Its booking form has a single date and a guest count, with no checkout date, price calculation, or availability check. The test cases in this project were designed from the requirements and **have not been executed**.

## AI Transparency

AI tools were used throughout this assignment:

- **ChatGPT** generated the general prompt response (Step 2), the contextual prompt response (Step 3), and the five initial test ideas in Step 1. The Step 1 ideas were **not** created independently. The student reviewed, verified, and approved them, and they are labeled "AI-generated and verified."
- **Claude Code** was used to organize the repository, review the starter application's source code, draft the contextual prompt, draft the evaluations, comparison, final test cases, and reflection, recalculate the pricing totals, and write this README.
- An additional AI-assisted review checked the evaluations, calculations, and documentation.
- The student reviewed and verified the five Step 1 ideas and is responsible for approving the final decisions and test cases.
- **Outstanding:** The assignment's requirement for independently created (human-generated) test ideas in Step 1 has not been met.
- Both AI responses are included in full and unedited, except for Markdown formatting repairs.
- No tests were executed against the application.
