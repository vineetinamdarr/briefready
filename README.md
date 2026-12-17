# BriefReady

**BriefReady** is a scope-auditing tool with a Web UI and REST API that turns vague client requests into clear, editable project briefs without inventing assumptions.

## Live Demo & Submission Links

- **Live Web App:** https://briefready-8lkv.onrender.com/ *(first load after idle may take ~30s to wake up)*
- **Built for:** CodeEncoders India 2026 (WeCodeCoders) by **Team Hack Grid**

---

## Features

### Core Scope-Auditing & Verification
- **Zero-Hallucination Audit:** Separates raw client messages into **Confirmed** requirements, **Unclear** wording (with risk explanations), and **Missing** decisions marked **`To be confirmed`**.
- **Deterministic Quote Guardrail:** Verifies in Python that every `Confirmed` and `Unclear` quote exists verbatim in the input text; any unverified AI claim is automatically downgraded to `To be confirmed`.
- **Editable Split-Pane Workspace:** Inline source-quote highlights on the left paired with an editable **Draft Brief**, **Deliverables Checklist**, and **Client Questions** on the right (persisted locally via `localStorage`).

### Round 3 Additions
- **Client Follow-Up Re-Audit Loop (`v2` Diff Tracking):** Re-audit incoming client follow-up replies against an existing scope audit and track changes with an **`Updated to v2`** state.
- **Phase 1 vs. Phase 2 Scope Tradeoff Questions:** Generates targeted client clarification questions that explicitly distinguish essential **Phase 1** launch scope from **Phase 2** follow-up enhancements.
- **Print Sign-Off Flow:** Adds a print-ready **Sign-Off** view for stakeholder review and approval, replacing the duplicate `.md` export button to keep export actions streamlined.

---

## What Changed After Round 2

| Improvement Area | What Was Implemented | User Flow Impact |
| :--- | :--- | :--- |
| **1. Client Follow-Up Re-Audit Loop (`v2`)** | Added follow-up re-audit support with `v2` diff tracking and an `Updated to v2` state indicator. | Users can paste client replies without starting over and immediately see what scope items were resolved or updated. |
| **2. Phase 1 vs. Phase 2 Tradeoff Questions** | Updated client question generation to surface scope tradeoffs between Phase 1 essentials and Phase 2 items. | Helps teams negotiate boundaries early instead of letting low-priority requests expand initial milestones. |
| **3. Streamlined Print Sign-Off Flow** | Introduced a dedicated Print Sign-Off flow and removed the duplicate `.md` export button. | Simplifies final brief sign-off while reducing UI clutter and export confusion. |

---

## Architecture & Repository Structure

The browser UI sends client requests and follow-ups from `index.html` to the FastAPI backend in `main.py`, which validates payloads and structured outputs using Pydantic schemas before calling the Gemini API. Python quote-verification guardrails check extracted quotes against the raw source text before returning results and persisting local workspace state in `localStorage`.

```text
briefready/
├── main.py            # FastAPI app, Pydantic schemas, Gemini integration, quote guardrail
├── index.html         # Split-pane UI, highlight linker, v2 state, print sign-off view
├── requirements.txt   # Python dependencies
├── qa_log.md          # Edge-case testing and QA validation log
└── README.md          # Project documentation and setup guide
```

*(Update the tree above if additional preset files or `.env.example` are added to `main`.)*

---

## Local Setup & Run Instructions

1. **Clone the repository and enter the project directory:**
   ```bash
   git clone https://github.com/vineetinamdarr/briefready.git
   cd briefready
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # On macOS/Linux:
   source .venv/bin/activate
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Create a `.env` file in the project root (see `.env.example` if present in the repo) with placeholder or real local values—never commit real secrets:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

5. **Start the development server:**
   ```bash
   uvicorn main:app --reload --port 8000
   ```

- **Web Interface:** `http://localhost:8000`
- **Interactive API Docs (Swagger UI):** `http://localhost:8000/docs`

---

## API Endpoints Overview

- **`POST /analyze`** *(initial scope audit — verify exact route path in `main.py`)*
  - **Request:** Client project request text (up to 10,000 characters) and optional context/parameters.
  - **Response:** Structured audit payload containing verified **Confirmed** items, **Unclear** items with risk notes, **Missing** items (`To be confirmed`), **Draft Brief**, **Deliverables Checklist**, and **Client Questions** (including Phase 1 vs. Phase 2 tradeoffs).

- **`POST /re-audit` / Follow-Up Endpoint** *(verify exact route path and schema fields in `main.py`)*
  - **Request:** Existing `v1` audit state plus new client follow-up message text.
  - **Response:** Updated `v2` audit state with diff/change indicators (`Updated to v2`) and refreshed brief, checklist, and open questions.

---

## Testing & QA Summary

See [`qa_log.md`](qa_log.md) for detailed test runs and validation notes. Key scenarios verified include:

- **Empty & Malformed Inputs:** Handling blank submissions, whitespace-only prompts, or oversized/unstructured text gracefully.
- **Mid-Session Page Refreshes:** Verifying `localStorage` persistence so edits, checklists, and audit states survive browser reloads.
- **Double-Clicks & Rapid Submissions:** Guarding UI actions and requests against duplicate triggers during active analysis.
- **Multi-Turn Client Follow-Up Replies:** Testing iterative client responses to confirm `v2` updates and scope tradeoff tracking behave reliably.

---

## Contributing & Support

`main` is branch-protected to keep the live Render deployment stable:

1. Create a feature branch from `main` (`git checkout -b feature/<topic>`).
2. Make your code, documentation, or QA log updates (`qa_log.md`).
3. Push your branch and open a Pull Request against `main` for review.

- **Support:** Open an issue or discussion in the [GitHub repository](https://github.com/vineetinamdarr/briefready).
- **License:** Distributed under the **Apache-2.0 License**. Pasted project requests are processed transiently and stored locally in the user's browser (`localStorage`).

---

## Team Hack Grid

- **Vineet Inamdar** — Backend & AI Pipeline (FastAPI, Pydantic schemas, Gemini structured extraction, quote-verification guardrail, Render deployment)
- **Ritvik K** — Frontend Core & UI (Split-pane workspace, source-quote highlighter, `v2` state & print sign-off flow, checklist, copy/export)
- **Rachana T** — Documentation & Product Presentation (`README.md`, setup & API docs, sample presets, Round 3 submission deck)
- **Vaishalini M N** — Quality Assurance & Validation (Edge-case test suite, messy prompt testing, `qa_log.md` feedback log, demo verification)
