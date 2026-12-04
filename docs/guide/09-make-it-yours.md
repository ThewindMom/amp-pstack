# Make it yours

poteto-mode is one person's style. The playbooks, routing, and model roles underneath it work just as well with yours. Start small: add a skill or check only when the same failure appears twice.

## Generate your own mode with `pstack:automate-me`

```text
Load pstack:automate-me
```

You don't describe your style, because [`pstack:automate-me`](../../skills/automate-me/SKILL.md) reads it out of your history. It mines Amp threads with `find_thread` and `read_thread` for repeated preferences, then asks you which patterns are really you. It drafts `.agents/skills/<your-name>-mode/SKILL.md` through Amp's `building-skills` flow, runs the draft through [`pstack:unslop`](../../skills/unslop/SKILL.md), and waits for approval before installing.

Run it again whenever your habits drift:

```text
Load pstack:automate-me. Update my mode skill with everything since its last edit.
```

## Capture a session's lessons with `pstack:reflect`

Mode updates mine only history since the skill's last edit. Keep uncontradicted rules, revise rules when new evidence warrants it, and add sections only for new patterns.

Right after a task that taught you something, run:

```text
Load pstack:reflect. That took way too long. Capture what we learned so the next run doesn't repeat it.
```

[`pstack:reflect`](../../skills/reflect/SKILL.md) reads this thread with `pstack_read_current_thread`, including tool results. It keeps only lessons that would change a future agent's work and sorts them into Accepted, Rejected, and Backlog. Skill changes wait for your approval. Tracker writes wait too.

## Make a repeated mistake impossible with `pstack:correct`

When agents keep making the same mistake in a repository, run:

```text
Load pstack:correct. Agents keep making the same mistakes here. Make them impossible.
```

[`pstack:correct`](../../skills/correct/SKILL.md) mines git history and Amp threads for corrections that happened at least twice. For each one, it picks the strongest enforcement that fits, in this order: architecture, types, lint or CI, tests, then docs. It proves each new check fails on the commit before the original fix.

Human review is not enforcement. Run it with no argument to discover classes from history, or name the repeated mistake. Pair it with `pstack:architect` when the durable fix is a new boundary. `pstack:reflect` improves skills from one session; `pstack:correct` changes the repository so a recurring class cannot return.

## Prune agent-facing prose with `pstack:no-prose`

```text
Use pstack:no-prose.
```

[`pstack:no-prose`](../../skills/no-prose/SKILL.md) audits unstructured agent-facing markdown in scope, such as `AGENTS.md`, `CLAUDE.md`, `.agents/skills/**`, and architecture docs. It encodes mechanically enforceable claims as code, types, lints, or tests, and deletes claims that code or existing checks already enforce. If prose survives, it runs a 3-arm blinded ablation following the [Eval playbook](../../skills/poteto-mode/playbooks/eval.md) and deletes any text that misses the pre-registered prune bar.

`pstack:correct` starts from recurring agent mistakes and encodes fixes. `pstack:no-prose` audits existing docs, rules, and skills top-down and deletes prose that fails blinded ablation.

## Author a focused skill

When you already know the workflow you want to capture:

```text
Use pstack:poteto-mode. Write a skill for verifying database migrations in this repo.
```

Writing a skill matches the [Authoring or modifying a skill playbook](../../skills/poteto-mode/playbooks/authoring-a-skill.md), which loads Amp's `building-skills` and validates the frontmatter and links. Use the normal review workflow; creating or editing a PR requires explicit user approval.

Two special cases have their own generators. For driving your app and proving behavior, use [`pstack:create-verification-skill`](../../skills/create-verification-skill/SKILL.md) and [`pstack:maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md). For checking a property with a model checker, proof, or another verifier, use [`pstack:create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) and [`pstack:maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md). [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers both kinds.

## Eval a skill change before you trust it

The [Eval playbook](../../skills/poteto-mode/playbooks/eval.md) runs N candidates, then grades chain-following from each candidate's Amp thread with `read_thread`, not from self-report.

Keep candidates blind in sanitized environments. Give one blind judge neutral labels and a private rubric, then read every output before accepting its verdict.

Next: [Recipes and pitfalls](./10-recipes-and-pitfalls.md).
