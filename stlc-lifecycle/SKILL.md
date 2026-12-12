---
name: stlc-lifecycle
description: Guide software testing teams and QA engineers through the complete Software Testing Life Cycle (STLC), from requirement analysis to test closure. Use when the user asks to plan QA testing, create a test plan, design test cases, set up test environments, execute test cycles, track defects, or run an end-to-end STLC workflow.
---

# Software Testing Life Cycle (STLC)

Guide software testing and quality assurance workflows systematically across all six phases of the Software Testing Life Cycle (STLC) to ensure comprehensive test coverage, clear entry and exit criteria, and verifiable quality gates.

## When to Use

- Planning QA and testing activities for a new feature, release, or sprint
- Generating STLC deliverables such as Requirement Traceability Matrices (RTM), Test Plans, Test Cases, or Test Closure Reports
- Establishing entry and exit criteria between testing phases
- Structuring defect reporting, test execution tracking, or environment readiness checklists

## STLC Workflow Phases

Execute the lifecycle sequentially, verifying that exit criteria are met before advancing to the next phase.

### Phase 1: Requirement Analysis
- **Objective:** Identify testable requirements and define what needs to be tested.
- **Activities:**
  - Review functional and non-functional requirements (PRD, user stories, acceptance criteria, API specs).
  - Identify ambiguities, missing edge cases, and technical constraints; log clarification questions for stakeholders.
  - Determine test types required (functional, integration, API, UI, performance, security) and assess automation feasibility.
- **Deliverables:** Requirement Traceability Matrix (RTM) baseline, Automation Feasibility Report, Clarification Log.
- **Exit Criteria:** All critical ambiguities resolved and RTM mapped to requirements.

### Phase 2: Test Planning
- **Objective:** Define the test strategy, scope, schedule, resources, and risk mitigation plan.
- **Activities:**
  - Define in-scope and out-of-scope features, test environments, and browser/device matrices.
  - Estimate effort, assign roles, and establish schedule milestones.
  - Identify project risks (unstable APIs, late builds, environment downtime) and define mitigations.
  - Specify tools for test management, automation, and defect tracking.
- **Deliverables:** Master Test Plan, Effort Estimation Sheet, Risk Register.
- **Exit Criteria:** Test Plan reviewed and signed off by QA lead and project stakeholders.

### Phase 3: Test Case Development
- **Objective:** Author detailed, repeatable test cases and prepare synthetic or anonymized test data.
- **Activities:**
  - Write step-by-step test cases covering positive, negative, boundary-value, and edge-case scenarios.
  - Map every test case back to a requirement ID in the RTM.
  - Create reusable test data sets and automated test scripts where applicable.
  - Conduct peer reviews of test cases for clarity and coverage.
- **Deliverables:** Test Cases / Test Scripts, Test Data Sets, Updated RTM.
- **Exit Criteria:** 100% of scoped requirements covered by peer-reviewed test cases and test data ready.

### Phase 4: Test Environment Setup
- **Objective:** Provision and validate the hardware, software, network, and test data configurations needed for execution.
- **Activities:**
  - Configure staging/QA servers, databases, mock services, and environment variables.
  - Verify network access, test user accounts, roles, and permissions.
  - Run a smoke test build to confirm environment stability before full test execution.
- **Deliverables:** Configured Test Environment, Environment Readiness Checklist, Smoke Test Results.
- **Exit Criteria:** Smoke tests pass on the target build with no blocking environment issues.

### Phase 5: Test Execution
- **Objective:** Execute test cases against the build, log defects, and verify fixes.
- **Activities:**
  - Run manual and automated test suites according to priority (smoke, sanity, functional, regression).
  - Record actual results vs. expected results (`Pass`, `Fail`, `Blocked`, `Skipped`).
  - Log reproducible defect reports with severity, priority, steps to reproduce, logs, and screenshots.
  - Perform defect triage, retest resolved bugs, and run regression suites on patched builds.
- **Deliverables:** Test Execution Report, Defect Logs, Updated RTM with execution status.
- **Exit Criteria:** All planned test cases executed, zero open critical/blocker defects, and regression suite passed.

### Phase 6: Test Cycle Closure
- **Objective:** Evaluate release readiness, summarize testing metrics, and archive artifacts for future cycles.
- **Activities:**
  - Analyze test metrics: pass/fail rates, defect density, defect leakage, and requirement coverage.
  - Document lessons learned, bottlenecks, and process improvements for the next sprint or release.
  - Archive test plans, scripts, execution logs, and final reports.
- **Deliverables:** Test Closure Report, Final Metrics Summary, Lessons Learned Document.
- **Exit Criteria:** Test Closure Report approved and formal sign-off issued for release.

## Output & Formatting Guidelines

- **Tailor to context:** Adapt the depth of each phase to the user's methodology (Agile sprint vs. Waterfall release) and product domain (web, mobile, API, data pipeline).
- **Use structured tables:** Present test cases with columns for `Test ID`, `Requirement ID`, `Title`, `Preconditions`, `Steps`, `Expected Result`, and `Priority`.
- **Enforce traceability:** Always link test scenarios back to explicit requirement IDs so coverage gaps are immediately visible.

## Gotchas

- **Skipping Entry/Exit Criteria:** Never advance from Test Case Development to Test Execution without verifying smoke tests and environment readiness, or environment bugs will pollute defect metrics.
- **Testing Only Happy Paths:** Always include negative inputs, boundary conditions, permission checks, and failure recovery scenarios in Phase 3.
- **Vague Defect Reports:** Ensure every logged failure includes exact environment details, input payloads, expected behavior, and actual behavior.
