---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the frontier with the **AskUserQuestion** tool, never as plain text in the chat. Then wait for the user's answers before the next round.

How to use the tool for a round:

- One tool call per round, up to 4 questions per call. If the frontier holds more than 4, ask the 4 that unblock the most, and keep the rest for the next call.
- Each question stands on its own: the user may see only the dialog. Say in the question the fact that makes it matter (one short sentence), and name the thing it is about.
- `header`: a short tag of at most 12 characters (e.g. "Marque", "Périmètre", "Tests dev").
- 2 to 4 options per question, each with a short `label` and a `description` giving its effect or cost. Put your recommended answer first and add " (Recommandé)" to its label. Do not add an "Autre" option: the tool adds one.
- Use `multiSelect: true` when choices can be combined (e.g. what goes into a first version).
- Use `preview` only to compare concrete artifacts (code, mockups, config), not for plain choices.
- Before the call, write at most one or two lines in the chat: new facts found since the last round, if any. No list of the questions.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
