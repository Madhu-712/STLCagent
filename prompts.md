Prompts in prompts.md is sent one by one to the agent, passing your feature requirements or target BigQuery dataset details when prompted, and stop at each checkpoint until verified:

Prompt 1 — Requirement Analysis & RTM Setup (Phase 1): Ask the agent to review requirements, log ambiguities and edge cases, assess automation feasibility, and build a baseline Requirement Traceability Matrix (RTM).

Prompt 2 — Master Test Plan, Risk Register & BigQuery Setup (Phases 2 & 4): Ask the agent to define test scope, entry/exit criteria, risk mitigations, and BigQuery QA table setup checks.

Prompt 3 — Test Case Authoring & Test Data Generation (Phase 3): Ask the agent to generate positive, negative, boundary, and edge test cases mapped to RTM IDs along with test data and assertions.

Prompt 4 — Test Execution & Defect Logging in BigQuery (Phase 5): Ask the agent to help execute tests, record Pass, Fail, Blocked, or Skipped statuses, and format reproducible defect logs for BigQuery.

Prompt 5 — Test Cycle Closure & Release Sign-Off (Phase 6): Ask the agent to summarize pass/fail rates, requirement coverage, defect metrics, lessons learned, and release readiness sign-off.
