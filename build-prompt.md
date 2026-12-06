# Build Prompt — CSC Study Assistant

This is the main prompt given to Google AI Studio **Build** to create the CSC Study Assistant interface.
It describes the interface and workflow, and it states which tested Playground instructions govern the AI's responses.

---

Build a web app called **CSC Study Assistant**: an interactive practice tool for learners studying the legacy Canadian Securities Course (CSC). Use React + TypeScript + Tailwind and the Gemini API (`@google/genai`).

## 1. Which instructions govern the AI

- The AI's behaviour is governed by our final tested Playground system prompt (**system_prompt_v5.txt**, identical to V4). Load it verbatim at startup from our prompt repository and pass it as the `systemInstruction` on every Gemini call. Do not shorten, rewrite or hard-code a different version:
  `https://raw.githubusercontent.com/SaadKhan78-Coding/csc-study-assistant-prompts/main/system_prompt_v5.txt`
- Load the knowledge base at startup from:
  `https://raw.githubusercontent.com/SaadKhan78-Coding/csc-study-assistant-prompts/main/csc_knowledge_base.md`
  Append it to the system instruction under the heading `# Supplied CSC Knowledge Base`.
- If either file cannot be loaded, show a banner — "Knowledge base unavailable. Practice is paused until access is restored." — and disable the Start button (this is the system prompt's Knowledge Base Availability rule).
- Use model `gemini-3.5-flash-lite` with minimal thinking, matching our Playground settings. No Google Search grounding.
- The interface replaces the chat. The system prompt still controls question content, verification, difficulty, accuracy, answer visibility, feedback content and guardrails. Only the **presentation** changes: ask the model for JSON (using `responseSchema`) so the app can render it.

## 2. Screens and workflow

### Screen A — Practice settings
- Title "CSC Study Assistant" and a one-line subtitle: "Practice the Canadian Securities Course one question at a time."
- **Curriculum section (required):** eight selectable cards, each with the section number, name and a short focus line:
  1 The Canadian Investment Marketplace · 2 The Economy · 3 Investment Products · 4 The Corporation · 5 Investment Analysis · 6 Portfolio Analysis · 7 Analysis of Managed and Structured Products · 8 Working with the Client.
- **Difficulty:** segmented control Easy / Medium / Hard — default **Medium**. Show a hint underneath: Easy = recall, Medium = apply a concept or formula, Hard = connect concepts or multiple steps.
- **Question format:** segmented control Multiple-choice / True-or-false / Numerical / Mixed — default **Mixed**.
- **Start practice** button, disabled until a section is chosen (with helper text "Choose a section to begin").

### Screen B — Practice
Layout: a slim header with the current settings as chips (Section · Difficulty · Format) and a **Change settings** button; a score strip ("Score 3 / 4 · 75%"); then a question card; the feedback panel appears **below** the question card only after a valid answer.

**Question generation.** Call Gemini with the schema below. Send the current section, difficulty, format and a list of the topic IDs and question stems already used this session, plus missed topics, so the model avoids repetition and can revisit missed topics with new values.

```
{ topicId: string,            // e.g. "7.01"
  topicTitle: string,
  format: "multiple_choice" | "true_false" | "numerical",
  question: string,
  options?: string[4],        // multiple-choice only, four distinct options
  correctOption?: "A"|"B"|"C"|"D",
  correctBoolean?: boolean,
  correctValue?: number,      // numerical only, unrounded
  unit?: "dollars" | "percent" | "percentage points" | "shares" | "units" | "years" | "ratio" | "none",
  decimals?: number,          // required rounding precision
  explanation: string,        // concept explanation, grounded in topicId
  calculation?: string }      // formula, substitution, result, rounding
```
Keep the correct answer, explanation and calculation in React state only. **Never render them before the learner submits a valid answer or presses "Show answer."** Show a loading skeleton while generating.

**Question card.** Show a format badge and difficulty badge (the topic reference is hidden until feedback).
- Multiple-choice: four large option buttons labelled A–D; one can be selected; then **Submit answer**.
- True-or-false: two large buttons, True and False.
- Numerical: a single input with the required unit shown beside the field and a hint such as "Round to 2 decimal places." Never show an example value that could equal the answer.

**Answer checking in code (not by the model).**
- Multiple-choice and true-or-false: compare to the stored answer.
- Numerical: trim; strip commas, spaces and the words "dollars", "percent", "shares". Accept `$` only when the unit is dollars and `%` only when the unit is percent or percentage points. If the learner uses an incompatible unit (e.g. `920%` when dollars are required) or the input is not a number, show an inline message such as "This question asks for a dollar amount — please re-enter your answer." Keep the question active and do not grade it. Otherwise round both values to `decimals` and compare.
- Blank answer: inline "Please choose or enter one answer." Not graded.

**Feedback panel** (separate, clearly divided sections):
1. **Result** — green "Correct" or red "Incorrect" banner.
2. **Correct answer** — option letter and text, truth value, or number with unit.
3. **Explanation** — the stored explanation.
4. **Calculation** — numerical questions only, shown as steps.
5. **Why your answer may differ** — only for incorrect answers: make a second Gemini call with the question, the learner's answer and the correct answer, asking for 2–3 sentences identifying the likely misunderstanding without assuming the learner's exact reasoning.
6. **Topic reference** — e.g. "Review Topic 7.01 — Calculating Price and Yield of a Bond."

**Controls** (below the card): **Next question** (primary, after feedback), **Skip** (closes the question ungraded), **Show answer** (reveals answer and explanation, closes it ungraded and labels it "Revealed — not scored"), **Report a problem with this question** (if already graded, remove that attempt from the score and missed topics; then load a replacement), and **Finish session**.

**Scoring rules in code.** One point for correct, zero for incorrect. Record each graded question once — after grading, disable Submit. Record missed topics only for valid incorrect attempts. Skipped, revealed and reported questions are never scored. Changing settings closes any unanswered question ungraded and keeps earlier results.

### Screen C — Session summary
- Valid graded attempts, correct answers and percentage (hide the percentage if there are no graded attempts and say "No questions were graded this session").
- Missed topics as a list of topic IDs and titles, with counts.
- **Recommended review areas:** one Gemini call that turns the missed topics into 2–4 short study suggestions (or general next steps if nothing was missed).
- Counts of skipped and revealed questions, shown separately from the score.
- Footer note: "Practice results only — not official CSC examination results."
- Buttons: **Start a new session** and **Practise missed topics** (starts a new session in the same section, focused on the missed topics).

## 3. Visual design
- Clean, readable study tool: white cards on a light slate background, deep navy (#1e3a5f) primary colour, green and red only for results.
- Large tap targets, 16px+ body text, clear headings, consistent spacing, responsive down to mobile width.
- Session data lives in memory only (no accounts, no personal or financial information collected).

## 4. Errors
- If a Gemini call fails or returns invalid JSON, retry once, then show "Couldn't generate a question — try again" with a Retry button. Never show a half-formed question.

---

## Cycle 5 refinement prompts

These follow-up prompts were sent in Build after rerunning Playground tests through the interface (see workbook Section 3, Development Cycle 5). The system prompt itself was not changed.

### Refinement 1 — layout, feedback voice, calculation lines, difficulty, originality

> Cycle 5 refinements from testing. Keep system_prompt_v5.txt loading exactly as it is. Make these changes in the app code and in the per-request messages only:
>
> 1. Layout order on the Practice screen: put the feedback panel directly under the question card, and move the action buttons (Next question, Skip, Show answer, Report a problem, Finish session) BELOW the feedback panel. In testing the buttons sat between the question and the feedback, so the "Next question" button was the first thing seen and the feedback could be missed. After feedback appears, scroll it smoothly into view.
> 2. "Why your answer may differ" must speak to the learner in the second person ("You may have divided by the face value…"), never "the learner".
> 3. Calculation section: show each part on its own line with a label (Formula, Substitution, Unrounded result, Rounded result) instead of one run-on line. Ask for these as separate fields in the response schema.
> 4. Difficulty calibration. In testing, a "Hard" question was a single-step current-yield calculation and a "Medium" question only tested a definition. In the question-generation request, restate the system prompt's difficulty rules: Easy = recall of a fact or definition; Medium = apply one concept or formula; Hard = connect two or more concepts or require at least two dependent calculation steps. Add a `reasoningSteps` integer and a one-sentence `difficultyCheck` field to the schema. In code: if the selected difficulty is Hard and reasoningSteps < 2, or Medium and reasoningSteps < 1, regenerate once (do not show the rejected question).
> 5. Originality: in the request, tell the model not to reuse the worked-example numbers from the knowledge base (e.g. $150 current assets / $100 current liabilities, $40 coupon / $800 price). Use new hypothetical values.
> 6. Session summary header: show every section practised in the session (e.g. "Sections practised: 3 · 5"), not only the last one.

### Refinement 2 — numerical answers verified in code

> Retest found an arithmetic error: for a 2-year, 6% semi-annual bond at an 8% yield, the app showed "Correct answer $963.67 (unrounded 963.667954)". The true value is $963.70 (963.7010). A learner who entered the right answer would have been marked wrong. Please move numerical answer verification into code:
>
> 1. Add a required field `answerExpression` to the numerical question schema: a plain arithmetic expression that computes the unrounded answer using only numbers, + - * / ^ and parentheses, e.g. "30/(1.04)^1 + 30/(1.04)^2 + 30/(1.04)^3 + 1030/(1.04)^4". For percentage answers the expression must already give the percentage value.
> 2. Evaluate it in code with a small safe parser (no eval / new Function). Use the code result as the authoritative correct value for grading and for the "Unrounded result" and "Rounded result" lines.
> 3. If the parsed value and the model's `correctValue` differ by more than 0.5 of the last required decimal place, or the expression cannot be parsed, discard the question and regenerate once without showing it. If the second attempt also fails, show the retry message.
> 4. Keep everything else (layout, second-person feedback, labelled calculation lines, difficulty check) exactly as it is now.

### Refinement 3 — topic variety enforced in code

> Topic variety fix. A test session in Section 3 (Medium, Mixed) produced 5 questions that were all on bond coupons and current yield (three were the same current-yield calculation with new numbers). Our system prompt requires "Use the relevant supported topics throughout the selected curriculum section" and "Avoid unnecessary repetition". Please enforce this in code. Keep system_prompt_v5.txt loading exactly as it is and keep every other behaviour unchanged.
>
> 1. When the knowledge base loads, parse it into a topic list per section: each "### N.NN — Title" heading belongs to the most recent "# Section N" heading. Store {topicId, title, section, chapter}.
> 2. Before each question, the app chooses the target topic in code:
>    - Prefer topics in the selected section that have not been used yet this session, and pick from a different chapter than the previous question when one is available. Choose randomly among the eligible topics.
>    - After a valid incorrect answer, revisit that missed topic once, at least two questions later, with a new question.
>    - Only reuse a topic after every topic in the section has been used.
> 3. Send the chosen topicId and title in the question request ("Write the question on Topic 10.04 — Options"). Also send the list of topics and question stems already used.
> 4. If the returned topicId does not match the chosen topic, regenerate once. Never show a question on the wrong topic.
> 5. Mixed format: choose the format that suits the chosen topic (definitions → multiple-choice or true-or-false, formulas → numerical), and avoid the same format three times in a row when the topic allows another one.
> 6. Keep the topic hidden until feedback, as now. On the summary screen, also show "Topics covered: N".
