# Spec

Write a short spec for the change in `docs/specs/<short-name>.md` and commit it on your branch. Base it on the triage outputs.

The spec has:
- What changes, for the user of the module, in at most five sentences.
- The API: each new or changed function, with its signature and behavior, including errors.
- Acceptance criteria: at most five, each one a test you will write.

Then stop at the `approval` gate. The question summarises the spec in a few lines and asks for approval.

When the answer comes:
- Approved: end the stage with `next: implement`.
- Changes requested: revise the spec, commit, and stop at `approval` again.
- Declined: end the stage with `next: end`.
