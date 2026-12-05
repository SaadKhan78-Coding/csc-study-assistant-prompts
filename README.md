# CSC Study Assistant — Prompt Development

**ARIN 121 Final Project (Fall 2026), Queen's University**

CSC Study Assistant is an AI practice tool for the legacy **Canadian Securities Course (CSC)**. It is meant for students, aspiring financial professionals and independent learners. A learner picks one of the eight curriculum sections, a difficulty level (easy, medium, hard) and a question format (multiple-choice, true-or-false, numerical or mixed). The assistant then:

- generates one original question at a time from the course knowledge base
- grades the answer objectively (normalizing numerical answers)
- gives personalized feedback with a numbered topic reference
- keeps score and finishes with a summary of missed topics and review areas.

The system prompt was developed and tested in **Google AI Studio Playground** over four development cycles, then used to create the interface in **Google AI Studio Build**.

## Links

- **Published app:** https://csc-study-assistant.ai.studio
- **Build application code repository:** https://github.com/SaadKhan78-Coding/csc-study-assistant-build

## Files

| File | Purpose |
| --- | --- |
| `system_prompt_v1.txt` | Initial system prompt (V1), written from the Application Design |
| `system_prompt_v2.txt` | After Cycle 1: question generation and accuracy (source-grounding and curriculum-classification instructions added) |
| `system_prompt_v3.txt` | After Cycle 2: answer evaluation (Numerical Responses subsection rewritten for unit handling and rounding) |
| `system_prompt_v4.txt` | After Cycle 3: missing or unclear information (Answer Visibility rule so formatting examples can't reveal the answer) |
| `system_prompt_v5.txt` | After Cycle 4: edge cases and session tracking. No changes were needed, so V5 is identical to V4. This is the final prompt used in Build |
| `build-prompt.md` | Main prompt given to Google AI Studio Build to create the interface, plus the two Cycle 5 refinement prompts |
| `csc_knowledge_base.md` | Text of the knowledge base used by the app (loaded at startup). Includes the basis-point definition added to Topic 7.03 during Cycle 3 |
| `CSC_1-8_Section_SyllabusAnswers.pdf` | Original knowledge base: 8 sections, 27 chapters, 132 topics, with Investopedia and Canadian source links |

The published app loads `system_prompt_v5.txt` and `csc_knowledge_base.md` directly from this repository at startup, so the Build app uses exactly the tested prompt.

Each system-prompt file contains the **full** prompt at that stage, not only the changes. The tests, observations, prompt changes and decisions for each cycle are explained in the project workbook.

## Model and settings

Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`), minimal thinking, default temperature and top-p, no structured output during Playground testing, Google Search grounding off for formal testing.

## Note

Practice results are for study only. They are not official CSC examination results. No API keys, passwords or personal information are stored in this repository.
