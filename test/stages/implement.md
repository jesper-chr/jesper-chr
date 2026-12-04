# Implement

Build the change that the spec (or the triage findings, when there is no spec) describes. If the review stage sent the task back, fix each of its findings: they are in the review's outputs and on the pull request.

1. Write a test for each acceptance criterion in `test/`, next to the existing tests.
2. Change the code in `src/`. Follow the style of the existing code.
3. Run `npm test`. All tests must pass.
4. Commit the change on your branch, with a message that says what it does.
5. Call `push`.
6. If the run has no pull request yet, call `pull_request` with `draft: true`, a short title, and a body that says what changed and why, with the test result. If it has one, call `pull_request` only to bring its body up to date.

Report the commit, the test result and the pull request in `change`.
