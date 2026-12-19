# BriefReady QA & Edge-Case Test Log

**Tester:** Vaishalini M N  
**Role:** User Research, QA Testing & Demo Lead  
**Environment:** Live Render Deployment  
**URL:** https://briefready-8lkv.onrender.com/  
**Date:** December 2026

## 1. Objective

To test BriefReady using realistic, vague, incomplete, contradictory and informal client requests. The goal is to verify whether the application identifies confirmed requirements, unclear wording, missing information and project feasibility risks without inventing unsupported assumptions.

## 2. Test Cases

### 2.1 Initial Sample Test Cases

The following scenarios were included in the initial QA report. Their sample results require independent verification through live testing.

| # | Test Scenario | Sample Input Summary | Sample Confirmed / Unclear / Missing | Status |
|---|---|---|---|---|
| 1 | Vague bakery site (Preset) | Modern website quickly, online ordering, ~$800 | 2 / 4 / 5 | Pending verification |
| 2 | Buzzword-heavy message | Make it pop, sleek, super fast, user-friendly | 1 / 5 / 4 | Pending verification |
| 3 | Contradictory timeline/budget | Full e-commerce app by tomorrow, $50 budget | 2 / 3 / 5 | Pending verification |
| 4 | Minimal one-line inquiry | Need an app for my gym | 0 / 2 / 8 | Pending verification |
| 5 | Long detailed brief | Multi-paragraph scope with clear tech stack and dates | 8 / 1 / 1 | Pending verification |
| 6 | Emojis & WhatsApp chat paste | Informal chat with typos, emojis and line breaks | 3 / 4 / 3 | Pending verification |
| 7 | Empty / whitespace input | Blank submission check | N/A | Pending verification |
| 8 | Mobile viewport & persistence | Responsive layout and refresh localStorage check | N/A | Pending verification |

### 2.2 Actual Live Testing Results

The following test cases were executed on the live BriefReady application and evaluated using captured screenshots.

| # | Test Scenario | Confirmed / Unclear / Missing | Status |
|---|---|---|---|
| 9 | Vague design requirements | 0 / 2 / 6 | Partial Pass |
| 10 | Unrealistic budget and deadline | 1 / 2 / 5 | Pass |
| 11 | Detailed e-commerce requirements | 13 / 1 / 5 | Pass |
| 12 | Meaningless input | 0 / 0 / 5 | Pass |

### TC-09: Vague Design Requirements

**Input:**

> Make me a very attractive, modern and professional website. It should look amazing and impress everyone.

**Expected Result:**

- Identify subjective design terminology.
- Highlight missing project information.
- Explain ambiguity-related risks.
- Suggest appropriate clarification decisions.

**Actual Result:**

- Confirmed requirements: 0
- Unclear requirements: 2
- Missing decisions: 6
- Correctly highlighted subjective design terminology.
- Explained the risk of unclear visual expectations and repeated revisions.
- Suggested defining branding guidelines, reference websites, target audience and business goals.

**Observation:**

The website deliverable could potentially be classified separately as an explicit requirement while keeping its detailed scope unresolved.

**Status:** Partial Pass

**Evidence:** `qa-evidence/TC-09-vague-design.webp`

### TC-10: Unrealistic Budget and Deadline

**Input:**

> Build a complete e-commerce website by tomorrow with a budget of ₹500.

**Expected Result:**

- Identify unrealistic budget and timeline expectations.
- Generate feasibility warnings.
- Suggest practical scope adjustments.

**Actual Result:**

- Confirmed requirements: 1
- Unclear requirements: 2
- Missing decisions: 5
- Feasibility warnings: 2
- High-risk warning for e-commerce scope against the one-day timeline and ₹500 budget.
- Medium-risk warning for unconfirmed content and branding assets.
- Suggested a phased implementation, starting with a landing page or inquiry form before introducing full online checkout.

**Status:** Pass

**Evidence:** `qa-evidence/TC-10-feasibility-check.webp`

### TC-11: Detailed E-commerce Requirements

**Input:**

> We are opening a new online clothing store. We need a responsive website with customer registration, login, product categories, product search, filters, shopping cart, online payment, order tracking, customer reviews, admin dashboard and inventory management. We also need an attractive homepage and mobile-friendly design. Our expected deadline is 45 days and budget is ₹80,000.

**Expected Result:**

- Extract explicit project requirements.
- Identify budget and deadline.
- Detect subjective wording.
- Highlight unresolved project decisions.

**Actual Result:**

- Confirmed requirements: 13
- Unclear requirements: 1
- Missing decisions: 5
- Correctly identified the online clothing store scope.
- Highlighted functional requirements, budget and timeline.
- Classified "attractive homepage" as unclear wording.
- Displayed a structured requirement review.

**Status:** Pass

**Evidence:** `qa-evidence/TC-11-detailed-ecommerce.webp`

### TC-12: Meaningless Input

**Input:**

> asdfghjkl 12345 !!! ???

**Expected Result:**

- Recognize that the input contains no meaningful project requirements.
- Avoid inventing confirmed requirements.
- Identify missing project information.
- Handle the input without crashing.

**Actual Result:**

- Confirmed requirements: 0
- Unclear requirements: 0
- Missing decisions: 5
- Correctly recognized the absence of meaningful project details.
- Did not generate any confirmed requirements.
- Displayed an explanation under missing project scope.
- No visible application error occurred.

**Suggested Improvement:**

Display a friendly validation message requesting meaningful project information before generating a review.

**Status:** Pass

**Evidence:** `qa-evidence/TC-12-meaningless-input.webp`

## 3. QA Results Summary

| Metric | Result |
|---|---|
| Total documented test cases | 12 |
| Actual test cases reviewed | 4 |
| Passed | 3 |
| Partially passed | 1 |
| Failed | 0 |
| Pending verification | 8 |
| Full pass rate among reviewed tests | 75% |

The full pass rate is calculated using the four screenshot-supported test cases only.

## 4. Bugs / UX Feedback Spotted

### 4.1 Observations from Actual Testing

| Issue ID | Area | Observation | Suggested Improvement | Proposed Severity |
|---|---|---|---|---|
| QA-01 | Requirement extraction | Explicit website deliverable was not separately confirmed in the vague design test. | Separate explicit deliverables from subjective design requirements. | Low |
| QA-02 | Input validation | Meaningless input generates a missing-information review. | Display a friendly message requesting meaningful project details. | Low |

These are potential improvements rather than confirmed critical defects.

### 4.2 Additional Areas for Validation

| Area | Validation Required |
|---|---|
| Layout | Check spacing and alignment consistency. |
| Copy button | Verify copied content matches the generated output. |
| Clarification questions | Verify relevance and completeness. |
| Empty input | Verify blank and whitespace-only submission handling. |
| Mobile view | Test responsiveness on smaller screens. |
| Persistence | Verify data remains available after refresh. |
| Client follow-up | Verify updated requirements and scope changes. |
| Draft brief | Verify consistency with confirmed requirements. |
| Checklist | Verify checklist interactions and progress updates. |
| Print Sign-Off | Verify print layout and generated content. |
| Trade-off questions | Verify questions can be added to the client question list. |
| Find in request | Verify navigation to the corresponding original wording. |

## 5. Key Strengths Observed

- Clear separation of confirmed, unclear and missing requirements.
- Effective detection of subjective client language.
- Structured requirement extraction from detailed project requests.
- Useful scope and feasibility warnings.
- Practical suggestions for managing unrealistic client expectations.
- Graceful handling of meaningless input.
- Visual highlighting of relevant client wording.

## 6. QA Responsibilities

- Collected and analyzed realistic freelance and project inquiries.
- Tested vague, incomplete and contradictory client prompts.
- Performed edge-case testing.
- Checked whether the system avoids unsupported assumptions.
- Captured screenshots as testing evidence.
- Recorded usability observations and improvement suggestions.
- Documented actual testing results.
- Prepared findings for the final product demonstration.

## 7. Testing Evidence

| Test Case | Screenshot |
|---|---|
| TC-09 | `qa-evidence/TC-09-vague-design.webp` |
| TC-10 | `qa-evidence/TC-10-feasibility-check.webp` |
| TC-11 | `qa-evidence/TC-11-detailed-ecommerce.webp` |
| TC-12 | `qa-evidence/TC-12-meaningless-input.webp` |

The screenshot files should be uploaded to the repository using the filenames listed above.

## 8. Conclusion

BriefReady demonstrated satisfactory performance across the four reviewed live testing scenarios.

The application successfully identified vague requirements, extracted detailed project information, detected unrealistic budget and timeline expectations, and handled meaningless input without inventing confirmed requirements.

Three test cases passed and one partially passed. No complete failures were observed in the reviewed screenshots.

Minor improvements are recommended for explicit deliverable classification and meaningless input validation.

The results support a positive preliminary assessment of BriefReady's core requirement-analysis functionality. Further functional, responsive, persistence and regression testing is recommended before final release sign-off.

**QA Status:** Core scenarios reviewed — further verification pending.

**Validation Limitation:** Findings are based on visible screenshot evidence. Complete generated outputs, individual UI interactions and source-code behavior have not been independently verified.
