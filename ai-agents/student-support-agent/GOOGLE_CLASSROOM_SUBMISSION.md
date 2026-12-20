# Assessment 1: Intelligent Student Support Agent

- **Roll number:** NLBIT25009
- **Repository:** https://github.com/kamaleshct118/navigate-task
- **Version:** Staff-authorized offline version

## Concepts Used

- Python and an offline model-provider interface.
- Tool-calling agent loops, including ordered execution of multiple tool calls
  and a maximum-step limit.
- Retrieval-augmented generation (RAG), Markdown section chunking, citation
  IDs, BM25 ranking, vector similarity, and citation grounding.
- Student-data access checks and memory filtering by student ID.
- Human-in-the-loop approval for actions.
- Tool argument validation, timeouts, retries, backoff, and safe error handling.
- JSON execution traces, pytest acceptance tests, and Ruff linting.

## Concepts Learned

The main concepts I learned from reviewing and testing the project are that
important rules should be enforced in application code, not left only to a
model prompt; that document boundaries affect retrieval and citations; and that
an agent needs to handle every tool call while respecting a step limit.

I also learned why actions should require explicit, single-use approval and
why tool inputs need validation, timeouts, and retries. Tests and execution
traces help verify those behaviors and make failures easier to investigate.

## Detailed Report: What Was Done, What Was Fixed, and How It Helps

### Scope and work completed

This submission uses the offline version authorized by staff. It does not use
a live Nexus API key, and no live Nexus test or Nexus-generated trace is
claimed.

The copied repository already contained the implementations for core
SPEC-01 through SPEC-06. I used that existing implementation as the starting
point, reviewed its core behavior, and ran the acceptance tests and trace
checks. My submission-specific changes were to add this detailed Classroom
summary, update the packaging script to include it, generate the package for
roll number NLBIT25009, and push the submission changes to my repository.
The existing Git history was retained rather than backdated or rewritten.

### Core fixes and features present in the repository

1. **SPEC-01 — Student-data isolation:** Record access verifies that a
   requested student ID belongs to the active student, and recent-ticket
   memory is filtered by student ID. This helps prevent one student from
   seeing another student's records.
2. **SPEC-02 — Document chunking:** Markdown headings and end-of-file handling
   preserve section boundaries. Sentence-aware chunking and overlap avoid
   cutting context arbitrarily, while citation IDs let retrieved passages be
   identified in answers.
3. **SPEC-03 — Agent loop:** The loop processes each tool call in order and
   pairs its result with the correct call ID. It handles the step limit with a
   controlled response rather than crashing. This supports multi-step requests
   and keeps tool history consistent.
4. **SPEC-04 — Human approval:** Approval decisions use explicit words,
   prioritize denial when a response is ambiguous, and require a fresh,
   single-use approval for each pending action. Unclear replies are handled
   without executing the action. This helps prevent accidental or repeated
   actions.
5. **SPEC-05 — Hybrid retrieval and citations:** BM25 and vector scores are
   combined, weak matches are filtered, duplicate sections are limited, and
   answer citations are checked against retrieved material. This makes policy
   answers more relevant and helps avoid unsupported citations.
6. **SPEC-06 — Resilient tools:** Tool inputs are checked against their
   schemas; timeouts and retry/backoff behavior are supported; and failures
   return safe, structured results. This makes tool execution more predictable
   and prevents many failures from crashing the agent.

### How the work is helpful

These safeguards address different risks in a student-support agent. Access
checks protect private student records. Grounded retrieval makes policy
answers easier to trace to their source. Approval prevents the agent from
taking an action without the student's consent. Validation and controlled
failure handling help keep tool errors from disrupting the whole conversation.

### Verification and known limits

- The core acceptance-test selection passed: **83 tests**.
- Ruff passed.
- All four required core traces passed `scripts/check_traces.py`: policy
  query, multi-step tools, approval, and simulated failure.
- The full test suite reports **45 failed and 85 passed**. The failures are
  in the unclaimed stretch specs SPEC-07 through SPEC-10; those specs are not
  claimed in this submission. The manifest records the full-suite result.
- Because this is the authorized offline version, live Nexus verification was
  not run.
- The offline model uses keyword matching, so nuanced phrasing may not trigger
  the expected tool. The default lightweight embeddings are lexical rather
  than fully semantic. These limitations are noted in `DESIGN.md`.

## Google Classroom files

Upload the generated project package and its manifest:

- `submission/submitted.zip`
- `submission/submission-manifest.json`

For the detailed-report file upload, use
`Google_Classroom_Report_NLBIT25009.docx`.
