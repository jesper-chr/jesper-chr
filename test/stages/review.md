# Review

Review the run's pull request. Read the change with `git diff origin/main...HEAD` and `git log origin/main..HEAD`, and its state with `get_pull_request`.

Check that:
- It does what the spec (or the triage findings) asks, and nothing more.
- Each acceptance criterion has a test, and `npm test` passes.
- The code follows the style of the code around it, and handles bad input the way the existing functions do.

Always post what you found with `post_review`: a short summary, and one comment per finding on its file and line. With nothing to fix, say so in the summary. Put the same findings in `findings`.

Then:
- **Nothing to fix:** call `pull_request` with `draft: false`, then `merge_pull_request`. Set `verdict: accepted`, `merged: true`, and `next: end`. If the merge fails, stop at the `needs-human` gate with the reason.
- **Something to fix:** set `verdict: revision_needed` and `next: implement`. List each finding with its location and the exact correction.
- **A person must decide:** set `verdict: human_decision_needed` and stop at the `pr-check` gate. When the answer is "merge", mark the pull request ready, merge it and end; otherwise go back to implement with the person's words as the findings.

You do not edit code in this stage.
