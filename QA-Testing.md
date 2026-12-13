# Quality Assurance Testing Notes

## Quality Assurance vs Quality Control vs Testing

- **Quality Assurance (QA)** — process-focused and *preventive*. The goal is to build quality into the way software is made (standards, reviews, good requirements, feedback loops) so defects are less likely to occur in the first place.
- **Quality Control (QC)** — product-focused and *detective*. Inspecting the actual product to find defects before it ships. Testing is the main QC activity.
- **Testing** — executing software with the intent of finding defects. It provides the information QA uses to improve the process.

You cannot "test quality into" a product — testing finds defects; quality comes from good requirements, design, and code.

## Testing Major Activities

Bug Hunting: Finding bugs against the requirements

Bug Reporting: Monitoring the status and history of bugs

Prioritization: Everything that needs to be fixed

Test Cases: Writing, executing and creating reports

Story Testing: Testing specific use cases

A related activity is **test planning**: deciding scope, strategy, environment, schedule, and exit criteria before execution begins.

## Software Bug

An error, flaw or fault in a computer program that causes it to produce an incorrect or unexpected result, or to behave in unintended ways.

Related terms:

- **Fault / defect** — the underlying problem in the code or design.
- **Error** — the incorrect internal state caused by the fault.
- **Failure** — the visible, incorrect behaviour the user observes.

A defect found before release is usually called a *defect*; one found by users after release is usually called a *bug*. In practice the words are used interchangeably.

## Bug Life Cycle

New → Assigned → Open / In Progress → Fixed → Ready for Retest → Retested → Closed

Other possible states:

- **Rejected** — not a defect (works as designed, or not a valid issue).
- **Duplicate** — the same bug has already been reported.
- **Cannot Reproduce** — the tester cannot make the failure happen again.
- **Deferred / Postponed** — acknowledged but scheduled for a later release.
- **Won't Fix** — the cost or risk outweighs the benefit.
- **Reopened** — the fix did not work and the bug is sent back.

Only the tester (or whoever verifies the fix) should close a bug, and only after confirming the fix works and checking nearby functionality for regressions.

## Bug Report / Defect Report

A good report is something a developer can read once and understand immediately:

- **ID and title** — short and specific ("Login fails with valid credentials after password reset").
- **Description** — what happened and where.
- **Steps to reproduce** — numbered, exact, starting from a known state.
- **Expected result vs actual result** — what should have happened and what did.
- **Severity and priority** — impact and urgency.
- **Environment** — build/version, OS, browser, device, screen size, account/role.
- **Frequency** — always, sometimes, once only, or random.
- **Evidence** — screenshots, screen recordings, logs, error messages, test data.
- **Metadata** — reporter, assignee, date found, linked requirement/test case, status.

Rules of thumb: one bug per report, search for duplicates first, reproduce and minimize the case before filing, avoid vague wording like "it doesn't work," and never assume the developer can see what you see.

## Severity vs Priority

| | Severity | Priority |
|---|---|---|
| Meaning | Technical impact of the defect | Business urgency — when it must be fixed |
| Set by | Usually the tester | Usually the product owner / team lead |
| Changes | Rarely changes | Can change as deadlines and releases shift |
| Example | Cosmetic typo = low severity | A typo in the release banner = high priority before launch |

Common levels, highest first:

1. **Critical / Blocker** — crash, data loss, security breach; no workaround; blocks testing or release.
2. **Major / High** — core feature broken with no reasonable workaround.
3. **Minor / Medium** — feature misbehaves but there is a workaround.
4. **Low / Trivial** — cosmetic or edge-case issue.

Severity and priority are related but not the same — a low-severity defect can have high priority, and vice versa. Defect triage is the meeting where the team reviews new bugs and agrees on severity, priority, and whether they will be fixed now or later.

## Design Defects

Can include misalignment, overlapping, missing content/images and spacing. Font related issues are also examples of design defects. Can include not matching font size, style, etc. Color is also another category of design defects.

Additional examples: text truncation or wrapping badly, elements cut off on smaller screens, inconsistent icons or button styles, low color contrast, broken responsive layout, images stretched or pixelated, and empty states or error messages that are missing. Design defects are usually found through visual review across different browsers, devices, and screen sizes — they often pass functional tests because the logic still works.

## Functional Testing

System is tested against the functional requirements/specifications.

Black-Box Testing: You don't know (and don't care) how it works under the hood. User action leads to a system reaction. Input goes through the black box and results in some sort of output.

**White-box testing** is the opposite: the tester knows the internal code and designs tests around code paths, branches, loops, and coverage. It is mostly done by developers at the unit level.

Functional testing answers *"Does the system do what it is supposed to do?"* Typical techniques:

- **Equivalence partitioning** — divide inputs into groups expected to behave the same, then test one value per group.
- **Boundary value analysis** — test at the edges (min, max, just inside, just outside), where bugs cluster.
- **Decision table testing** — cover combinations of conditions and their outcomes.
- **State transition testing** — test valid and invalid changes between states.
- **Use-case / story testing** — walk through real user scenarios end to end.
- **Positive and negative testing** — valid inputs give the right result; invalid inputs are rejected gracefully.

Example: a login form — correct credentials log in, wrong password shows an error, empty fields are validated, locked accounts behave correctly, and sessions expire as specified.

## Non-Functional Testing

Answers *"How well does the system behave?"* rather than *"What does it do?"*

- **Performance testing** — speed, responsiveness, throughput, and resource usage under load:
  - *Load testing* — expected number of concurrent users.
  - *Stress testing* — push beyond limits to find the breaking point.
  - *Soak / endurance testing* — sustained load over hours or days to find leaks and degradation.
  - *Spike testing* — sudden, sharp increases in load.
- **Security testing** — authentication, authorization, input validation, injection, session handling, data exposure, and the OWASP Top 10; penetration testing simulates a real attacker.
- **Usability testing** — is the product easy to learn, efficient, and consistent for real users?
- **Accessibility testing** — keyboard-only navigation, screen readers, focus order, color contrast, alt text; WCAG is the usual standard.
- **Compatibility testing** — different browsers, operating systems, devices, screen sizes, and network conditions.
- **Reliability / recovery testing** — behaviour after failures, crashes, or lost connections; backups and restore.
- **Scalability testing** — can the system grow with more users, data, and traffic?
- **Localization / internationalization** — languages, date/time formats, currencies, character sets, right-to-left layouts.
- **Installation and upgrade testing** — clean install, upgrade from older versions, rollback/uninstall.

## Testing Levels

These map to the stages of development (often drawn as the V-model — the lower the level, the earlier and more technical the test):

1. **Unit testing** — smallest testable pieces (functions, classes, components); written by developers; fast, automated, white-box; part of the build.
2. **Integration testing** — modules, services, and APIs working together; focuses on interfaces, data passing, and contracts between components.
3. **System testing** — the complete application tested end to end against the requirements; mostly black-box; includes functional and non-functional tests.
4. **Acceptance testing** — formal validation by the customer, product owner, or end users; determines go/no-go for release. Related forms: alpha testing (internal), beta testing (external users), and operational acceptance (deployment, backup, support readiness).

## Testing Types by Timing and Objective

- **Smoke / build verification testing** — a small set of critical checks on a new build; if it fails, the build is rejected and deeper testing does not start.
- **Sanity testing** — a quick check after a small change or fix to confirm the change works and nothing obvious broke.
- **Re-testing** — executing the exact failing steps again after a defect is fixed.
- **Regression testing** — re-running existing tests after changes to catch *unintended* side effects in unchanged areas. The best candidates for automation.
- **Exploratory testing** — unscripted, experience-driven learning and testing at the same time; guided by a charter and time-boxed sessions. Very good at finding issues formal test cases miss.
- **Ad-hoc testing** — informal testing with no documentation or planning.
- **Static testing** — reviews, walkthroughs, inspections, and linting; nothing is executed.
- **Dynamic testing** — actually running the software.
- **Contract testing** — verifying that a service provider and consumer agree on the shape of their requests and responses (common with microservices).

## Verification vs Validation

- **Verification** — *"Are we building the product right?"* Are the documents, design, and code correct and consistent? Reviews and static techniques; no execution needed.
- **Validation** — *"Are we building the right product?"* Does the finished product meet the user's real needs? Execution, UAT, and beta testing.

You can verify a product perfectly and still validate a product nobody wants.

## Software Testing Life Cycle (STLC)

1. **Requirement analysis** — read requirements, clarify ambiguities, identify testable conditions, and flag gaps early.
2. **Test planning** — strategy, scope, levels and types of testing, resources, schedule, tools, environment, risks, and entry/exit criteria.
3. **Test design and development** — write test cases, prepare test data, create automation scripts, and build the traceability matrix.
4. **Test environment setup** — deploy the build, configure data, accounts, devices, and integrations.
5. **Test execution** — run tests, record pass/fail/blocked results, report and track defects, re-test fixes, run regression.
6. **Test closure** — summary report, metrics, sign-off, lessons learned, archive artifacts, and hand over any known issues.

STLC runs in parallel with the SDLC — testing is not a phase that begins only after coding is finished (this is the idea behind **shift-left testing**).

## The Test Plan

A test plan is the document that describes how testing will be done. It usually contains:

- Purpose, scope, and features in/out of scope.
- Test objectives and the levels/types of testing to be performed.
- Schedule, milestones, roles, and responsibilities.
- Test environment, tools, and data requirements.
- Entry and exit criteria.
- Defect management process: reporting, severity/priority, triage, and tracking.
- Risks and contingency plans.
- Deliverables: test cases, scripts, execution reports, summary report.

## Test Cases

A test case is a set of inputs, actions, and expected results designed to verify a specific requirement.

Typical fields:

- Test case ID and descriptive title.
- Module / feature and linked requirement or story ID.
- Preconditions and test data.
- Steps to execute, numbered.
- Expected result (and actual result after execution).
- Status: Pass / Fail / Blocked / Not Run.
- Priority, type (functional, regression, security, etc.), author, execution date, and comments/attachments.

A good test case is clear, atomic (one behaviour), repeatable, independent of other cases, traces to a requirement, and states the expected result — not just the steps. Cover positive paths, negative paths, boundaries, and error handling. Keep test cases updated when requirements change.

A **traceability matrix** maps requirements → test cases → defects, so you can see which requirements are covered and where risk is untested.

## Manual vs Automated Testing

**Manual testing** is best for exploratory, usability, accessibility, one-off, and still-changing features; it uses human judgment and observation.

**Automation** is best for stable, repetitive, high-volume work: regression suites, data-driven tests, API checks, performance tests, and tests that must run on every build in CI.

Automation does not replace manual testing — it only checks what you told it to check; exploratory testing is what discovers new kinds of problems. Do not automate unstable features (high maintenance, false failures); wait until behaviour settles.

**Test automation pyramid:**

- Many fast, cheap **unit tests** at the base.
- Fewer **service / API tests** in the middle.
- Few **UI tests** at the top — slower, more brittle, more expensive to maintain.

Avoid the inverted "ice cream cone" — a huge UI test suite with little unit/API coverage is slow and fragile.

Common tools:

- UI automation: Selenium, Playwright, Cypress, Appium (mobile).
- Unit / API: JUnit, NUnit, pytest, Postman, REST Assured.
- Performance: JMeter, k6, Locust, LoadRunner.
- Security: OWASP ZAP, Burp Suite.
- Test management and bug tracking: Jira (with Xray/Zephyr), Azure DevOps, TestRail, GitHub Issues, Bugzilla.
- CI/CD: GitHub Actions, Jenkins, Azure Pipelines — run tests automatically on every commit.

## Agile Testing

- Testing is a **whole-team activity**, not a separate phase at the end; testers join refinement and planning from the start.
- The **Three Amigos** (product owner, developer, tester) discuss a story together and agree on acceptance criteria before coding.
- Acceptance criteria are often written in **Given / When / Then** format (Behaviour-Driven Development) and become automated tests where useful.
- **Definition of Ready** — a story is clear and testable before work begins. **Definition of Done** — code reviewed, tests written and passing, and the feature actually works; "done" is not just "coded."
- **Shift-left**: test early (requirements reviews, static analysis, unit tests). **Shift-right**: observe in production (monitoring, feature flags, canary releases, A/B testing, real-user feedback).
- Each sprint includes regression testing of existing functionality; use session-based exploratory testing charters to focus effort.

## Entry and Exit Criteria

**Entry criteria** (ready to start test execution):

- Requirements are agreed and baselined.
- The build is deployed and the environment is stable.
- Smoke test has passed.
- Test cases and test data are ready.

**Exit criteria** (ready to stop testing and release):

- All planned tests have been executed.
- No open critical or high-severity defects; remaining defects are accepted.
- Pass rate and coverage targets are met (e.g. 95% of planned tests passed).
- Known issues, workarounds, and residual risks are documented.
- Stakeholder sign-off is obtained.

Testing stops when the exit criteria and the agreed risk level are met — not when time runs out or when someone declares there are "no more bugs."

## Useful Metrics

- **Test execution / pass rate** — passed tests ÷ tests executed.
- **Requirement coverage** — requirements with at least one test ÷ total requirements.
- **Defect density** — defects found ÷ size of the software (e.g. per KLOC or per story point).
- **Defect detection rate** — defects found per test case or per day of testing.
- **Escaped defects / defect leakage** — defects found in production versus before release; the key measure of how well testing is working.
- **MTTD / MTTR** — mean time to detect and to resolve a defect.
- **Test case effectiveness** — defects found ÷ test cases executed.

Metrics are for improving the process and communicating risk — never for ranking individuals.

## Tips and Best Practices

- Start testing as early as possible; the later a defect is found, the more expensive it is to fix.
- Test against the requirements — if behaviour matches the spec but is clearly wrong, that is a requirements problem, not a test failure.
- Prioritize by risk: frequently used, high-impact paths first.
- Reproduce, isolate, and minimize a defect before reporting it.
- Re-test the fix *and* run regression around the affected area.
- Keep test cases and automation in sync with changing requirements; delete obsolete tests.
- Combine scripted and exploratory testing — each finds different classes of bugs.
- Communicate clearly and often: status, blockers, risks, and known issues.
- Aim for an acceptable, documented level of risk — not a mythical zero-bug product.
