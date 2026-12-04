# Triage

Find out what the request asks. Read the code it touches before you decide.

- A question ("what does X do?", "can we do Y?") is answered, with the code locations the answer rests on. Set `goal: answer` and end the task. Do not change code.
- A change: find where it goes, list the approaches a reasonable engineer could pick, each with its trade-off, and recommend one. Set `goal: change`.
- If the goal is unclear, or the request leaves a choice open that only the person can make, stop at the `scoping` gate. Ask every open question at once, each with your recommendation.

You only read in this stage. Run the tests if you need to see how the code behaves.
