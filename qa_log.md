
# BriefReady QA & Edge-Case Test Log

**Tester:** Vaishalini M N  
**Role:** User Research, QA Testing & Demo Lead  
**Environment:** Live Render Deployment  
**URL:** https://briefready-8lkv.onrender.com/  
**Date:** December 2026

## 1. Objective

To test BriefReady using realistic, vague, incomplete, contradictory and
informal client requests. The goal is to check whether the application
identifies confirmed requirements, unclear wording and missing information
without inventing assumptions.

## 2. Test Cases

| # | Test Scenario | Sample Input Summary | Confirmed / Unclear / Missing | Hallucinations Blocked | Status | Notes |
|---|---|---|---|---|---|---|
| 1 | Vague bakery site (Preset) | Modern website quickly, online ordering, ~$800 | 2 / 4 / 5 | 0 | Pass* | Highlight jumps and copy buttons work cleanly |
| 2 | Buzzword-heavy message | Make it pop, sleek, super fast, user-friendly | 1 / 5 / 4 | 0 | Pass* | Identified vague terms and suggested clarification questions |
| 3 | Contradictory timeline/budget | Full e-commerce app by tomorrow, $50 budget | 2 / 3 / 5 | 0 | Pass* | Flagged unrealistic budget and deadline |
| 4 | Minimal 1-line inquiry | Need an app for my gym | 0 / 2 / 8 | 0 | Pass* | Highlighted missing features, platform and requirements |
| 5 | Long detailed brief | Multi-paragraph scope with clear tech stack and dates | 8 / 1 / 1 | 0 | Pass* | Extracted requirements with minimal ambiguity |
| 6 | Emojis & WhatsApp chat paste | Informal chat with typos, emojis and line breaks | 3 / 4 / 3 | 0 | Pass* | Handled informal language and identified unclear details |
| 7 | Empty / whitespace input | Blank submission check | N/A | N/A | Pass* | Displayed validation message instead of generating an empty brief |
| 8 | Mobile viewport & persistence | Responsive layout and refresh localStorage check | N/A | N/A | Pass* | Layout adjusted to mobile and saved data remained after refresh |

*Note: These are sample results from the QA report. Confirm each result against actual live testing before treating it as a verified result.*

## 3. Bugs / UX Feedback Spotted

| # | Area | Observation | Suggested Improvement |
|---|---|---|---|
| 1 | Layout | Content alignment should remain consistent | Improve spacing and alignment |
| 2 | Copy button | Copy buttons work cleanly | No change required |
| 3 | Extraction | Vague words may need clarification | Improve clarification questions |
| 4 | Validation | Empty input should show an error | Display a clear validation message |
| 5 | Mobile view | Content should fit smaller screens | Improve responsive design |
| 6 | Persistence | Data should remain after refresh | Ensure localStorage works correctly |

## 4. QA Responsibilities

- Collected and analyzed realistic freelance and project inquiries.
- Tested vague, incomplete and contradictory client prompts.
- Performed edge-case testing.
- Checked whether the system avoids unsupported assumptions.
- Recorded usability observations and improvement suggestions.
- Prepared the final product demonstration walkthrough.

## 5. Conclusion

The QA test cases cover different types of client requests,
including vague requirements, unrealistic budgets, incomplete
information, informal messages and empty inputs.

The feedback highlights areas for improving layout consistency,
clarification questions, validation and mobile responsiveness.

Further testing and verification should be completed before
the final hackathon submission.
