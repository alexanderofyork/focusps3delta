# Tasks — C++ Build Tools Upgrade Verification

This tasks file lists actionable steps for verification after the C++ Build Tools upgrade. Execute these on a new branch `upgrade/cpp-build-tools-3b8131`.

**Progress**: 2/7 tasks complete (28%) ![28%](https://progress-bar.xyz/28)
## [✓] Task 1 — Baseline commit *(Completed: 2026-03-23 13:47)*
- [✓] Create branch: `upgrade/cpp-build-tools-3b8131`
- [✓] Commit assessment files: `assessment.md`, `assessment_2_solutions.md`, and `plan.md` as the first commit on the branch.
- [✓] Validation: branch created, commit present.

## [✓] Task 2 — Rebuild verification (local) *(Completed: 2026-03-23 15:35)*
- [✓] Action: Re-run `cppupgrade_rebuild_and_get_issues` for both solutions to ensure baseline has not changed.
- [✓] Validation: both solutions build cleanly (zero errors, zero warnings).

## [⊘] Task 3 — Unit tests
- Action: Run unit tests for the project(s) using the project's test runner.
- If tests exist:
  - Capture results, fail the task if any tests fail.
- If no tests exist: mark as Not Applicable and document.

## [⊘] Task 4 — Static analysis
- Action: Run clang-tidy/cppcheck and/or MSVC Code Analysis across the project.
- Validation: no critical findings. For non-critical findings, create issues to track fixes.

## [⊘] Task 5 — CI validation
- Action: Ensure CI uses the same MSVC Build Tools; run full CI pipeline.
- Validation: pipeline succeeds; unit tests and static analysis steps pass.

## [▶] Task 6 — Documentation & Cleanup
- Action: Update README/developer setup docs with MSVC Build Tools version and any CI changes.
- Commit documentation changes to the branch.

## Task 7 — Merge
- Create PR from `upgrade/cpp-build-tools-3b8131` to mainline branch.
- PR checklist:
  - Build green
  - Tests passing
  - Static analysis findings addressed or tracked
  - Documentation updated


Notes:
- All project and source paths referenced in tasks must use the full absolute paths as required by the tooling.
- If new issues are discovered during tests/analysis, update `plan.md` and create follow-up tasks accordingly.
