---
name: statechart
description: "Only use when named or routed by poteto-mode. Checks a TLA+ model of product, protocol, or service behavior and draws its statechart, with the shortest path to each broken rule, or draws a Lean 4 proof's lemma dependencies and proof tree, flagging unproven gaps, failing steps, native code, and custom axioms. Use for pstack:statechart or showing a bug as a path through states."
---

# Statechart

The chart shows how a TLA+ system moves between states or how a Lean 4 theorem is proved, in the words of the operator who must decide whether the behavior or proof is right.

## Run

The CLI dispatches on the first positional argument: a `.tla` spec or a `.lean` file.

### TLA+ models

Work in a scratch folder outside the repo. Write a TLA+ spec and its config. Then run:

```sh
bash <loaded-skill-base>/scripts/statechart.sh SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

The launcher selects a supported TypeScript runtime: Node 22.18–22.x or 23.6+, Bun 1.1.5+, or Deno 2+. On native Windows, where the POSIX launcher cannot run, run `bun <loaded-skill-base>/scripts/statechart.ts` with Bun 1.1.5+, or `node --disable-warning=ExperimentalWarning <loaded-skill-base>/scripts/statechart.ts` with Node 22.18–22.x or 23.6+. The output directory must be new or empty; existing results are never replaced. Use a new `--out` directory for each run. The old `from-spec`, `from-chart`, `--fixed`, `--against`, and `--png` commands are no longer supported. Model comparisons require separate runs; rendering is separate below. `--tactics` applies only to `.lean` files and exits 2 on `.tla` inputs.

Inspect view modules before running them; they execute code. Set `TLA2TOOLS` to a trusted TLC 1.7.4 jar and optionally `JAVA` to a Java binary. Otherwise the first run installs checksum-pinned TLC and Java through mise and needs the network. Review these local installs before running in a restricted environment. Shared writes, publication, and changes to product code require the user's authorization. Do not treat a model result as proof of the whole system.

### Lean 4 proofs

Run against any `.lean` file pinned to Lean `v4.34.1`, or a standalone `.lean` file with no `lean-toolchain`:

```sh
bash <loaded-skill-base>/scripts/statechart.sh FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` accepts a full declaration name or a unique dotted suffix in `FILE.lean`. Unsafe declarations and non-theorem definitions exit 2.
- Pass `--out` to a new or empty scratch folder outside the repo so generated charts stay out of the checkout. Without `--out`, the output goes to `<short-theorem>-proof` beside `FILE.lean`.
- `--view FILE` applies a plain-English view module to `lemmas.mmd` and `proof.mmd`.
- `--tactics` adds raw Lean tactic lines back inside `proof.mmd` boxes for Lean authors. Without it, boxes show claims, new local assumptions, invoked lemmas, and proof outcomes, while `report.md` keeps the full hypotheses and tactic scripts.
- `--config` applies only to TLA+ specs and exits 2 on `.lean` inputs.
- Toolchain lookup checks `LEAN_SYSROOT`, then `lean` and `lake` on `PATH` from the package root, then a checksum-pinned mise `http:lean` install of `v4.34.1`, which needs the network. Every resolved binary must report `v4.34.1`; any other pin or binary version exits 2.
- Runs call `lake setup-file` in place, which writes the gitignored `.lake/` folder and may create `lake-manifest.json` if the package has none. Tactic extraction elaborates package code, so run it only on code you trust, and get the user's authorization before writing into a checkout you do not own.

## TLA+ workflow

### Write the spec

If code already has a spec, start from a disposable copy and keep its invariants. Tie each variable, action, and guard to the code it models, with file and line references. Make each action one indivisible step in that code.

- Write each rule that the operator agrees to as an INVARIANT. A rule can be about a screen, a result, a stored value, or a message. If the model has no variable for a rule, add the variable. Never weaken a rule to make it hold.
- Write `Next` as a disjunction of the actions, such as `YouPressPlay \/ YouPressStop`. If you do not, TLC names every step `Next`.
- A state with no step out breaks `NoDeadlock`, also when it is a correct end state. When an INVARIANT or a PROPERTY already has that name, the rule is `CHECK_DEADLOCK`. Add to `Next` an action that is true only in the end states and changes nothing, such as `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`, and give it a label in `step()`.

### Pick the TLA+ chart

You do the work that needs judgment: the words on each state and arrow, the phases and their colors, the title, and the report to the operator. Put your work in a view module, and give it with `--view`.

To show the operator's words, the view exports `state(vars)`. The value that `state()` returns picks the form:

- A string gives a flat chart: `export const state = (v) => (v.paid ? "Paid" : "Paying");`
- An array gives parent states: `export const state = (v) => v.main.split(".");`
- An object gives one parallel region for each key: `export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

Label each state with what the operator can see or cares about, such as "Paying" or "Lease held, write pending". Keep variable names out of labels. In `vars`, a TLA+ sequence is an object with keys from 1, so `v.pc[1]` is `pc[1]`. A set is an array.

The view can also export `step(action, from, to)`. It gets the TLC action name and the values before and after the step, and it returns the label of the arrow. Write each step label as the user sees it happen, such as "you press play" or "the connect fails". Do not name the code or the TLA+ action. Two actions that end the same in the chart get the same label, so that they share one arrow.

When a step can occur only in some conditions, end its label with the condition in brackets, in the operator's words, such as `you press play [while the file loads]`. In a regions chart, the command writes the condition on the other regions on the arrow, in the words of their labels, such as `[when Offline]`. Your brackets replace it, and two arrows from one state can then look the same. So in a regions chart, do not write brackets for a condition on another region. When a value that no label shows decides where a step goes, name the result in the label, such as "the roster read fails".

The view can also export these:

- `group(vars)` returns the name of a phase. Each chart state gets the color of its group. When the model states behind one chart state are in different groups, that state gets no color.
- `colors` gives each group name a color class.
- `title` is a string that the chart shows at the top.

The command calls `state()` and `group()` at most once for each model state, and `step()` at most once for each step. The chart and the report both use those answers. So make each function depend only on its arguments.

The chart does not draw a step that stays in one label. Split a label when the operator must see such a step.

Aim for about 20 arrows or fewer, because a busier chart is hard to read. First return coarser labels from `state()`. Give one label to values that act the same, and leave out a detail that the operator does not need, such as a call in flight whose return changes nothing. Keep each state of a bug path, and keep each mark. When a merge changes a `breaks` state to `mayBreak`, it hides where a rule breaks. Do not merge two states that break different rules, because the operator then cannot see which rule breaks where. If the chart is still too busy, return `null` from `step()` for the steps that the operator does not need, such as a reset that every state has, or a step whose arrow repeats what other arrows show. Obey these rules when you hide steps:

- Keep each chart state reachable by arrows from a start state.
- Keep at least one arrow out of each chart state that has a step out in the model.
- Hide all the steps of an arrow, or none of them. When you hide only some, its condition gets narrower.
- In the hand-off, say which steps the chart hides.

### Read the TLA+ report

- In the chart, a state that breaks a rule has the class `breaks`. When only some model states behind it break the rule, it has the class `mayBreak`. The Legend names the rules of each mark. When two rules break, it names both on one mark, so say in the hand-off which state breaks which rule. In a regions chart, a state gets a mark when each combination of region states that includes it can break a rule. When a combination can break a rule and none of its states has a mark, each state in that combination gets a mark.
- TLC goes past a state that breaks a rule, so the chart shows the states after a bug.
- Because TLC goes past bugs, a model with no limit on its states can run without end. Keep the constants small, or add a CONSTRAINT.
- With a VIEW or a SYMMETRY, TLC counts states that it treats as the same as one state, and the chart draws that one state. An arrow can lead to it rather than to the state that the step reaches, and the report says so.
- TLC checks the rules in each state past a CONSTRAINT or an ACTION_CONSTRAINT, but it does not explore that state or check it for deadlock. When TLC's shortest path for a rule ends in such a state, the chart draws that state, and the report gives that path. The chart does not draw the other states past the bound. A deadlock in such a state does not show. TLC also checks the rules after each step that an ACTION_CONSTRAINT excludes, also when it reaches the next state another way. When TLC's shortest path for a rule ends with such a step, the chart draws that step.
- The command checks the rules with TLC on the config as written, with one worker. When a rule breaks, the command removes that rule and runs TLC again, until no rule breaks. After the first break, each run stops at 100,000 distinct states, so that a large model does not run without end. When a run reaches that bound or stops on an error, the report lists the rules that it did not check under "Rules not checked", and the chart does not mark them. A rule that is not checked can hold or break. To check it, remove the rules that break from the config, or make the model smaller. The bound adds a module that changes TLC's order of the variables, so for a property TLC can find a different counterexample than a run without the bound.
- `tlc.out` is what TLC printed on the config as written. When the chart does not show the bug path of a rule that breaks, `tlc-RULE.out` is what TLC printed for the run that found it. When TLC repeats its first warning, plain TLC prints it twice, but `tlc.out` shows it once, because TLC leaves the second copy out of the output that this command reads. That happens only when Java runs with `-XX:+UseParallelGC`, since otherwise TLC's first warning is its advice to pass that flag, which it prints once.

## Lean 4 workflow

One command elaborates `FILE.lean` once and writes up to four files into `--out`:

- `lemmas.mmd`: the theorem dependency flowchart (`flowchart TD`), capped at 60 nodes. By default, each lemma leads with its docstring summary, clipped on word or clause boundaries, above its short name, and the legend notes `Arrows mean uses`. Solid edges cross compiler auxiliaries only. Dotted `via def` edges cross user definitions, opaques, or inductives. Thick edges trace shortest unproven paths.
- `proof.mmd`: the proof tree (`flowchart TD`), written when the theorem has tactic steps and capped at 40 blocks. By default, boxes omit type and binder preambles and raw tactic scripts, translate standard Lean case tags (`mp`, `mpr`, `inl`, `inr`, `zero`, `succ`, `nil`, `cons`, `true`, `false`) into plain English, strip repeated parent prefixes like `mp.` from nested splits, and show claims, new local assumptions, invoked lemmas, and outcomes (`Proven`, `Unproven gap (sorry)`, `Failing step`, `Depends on unproven gap`). Pass `--tactics` to show raw tactic lines inside boxes.
- `report.md`: the audit verdict, shortest unproven paths, full axiom list, untruncated hypotheses, goals, and tactic scripts per block, lemma statements, and Lean diagnostics scoped to the target theorem.
- `facts.json`: versioned JSON (`format: 1`) written by `scripts/lean/Extract.lean`.

### Write a Lean `--view` for non-math readers

For an operator who is not a Lean author, lead with the plain-English `lemmas.mmd` chart and treat `proof.mmd` as an optional drill-down. Inspect view modules before running them; they execute code. Put plain-English titles, claim summaries, group names, and branch descriptions in a `--view FILE` module:

- `title`: a string, or `{ lemmas?: string, proof?: string }`.
- `lemma(info)`: returns a plain-English string, `{ label, group?, hide? }`, `null` to hide a clean low-level plumbing lemma, or `undefined`.
- `group(info)`: returns a plain-English subgraph title that replaces raw module names, `null`, or `undefined`.
- `branch(info)`: returns a plain-English string or `{ label, detail? }` for a proof-tree node. `info` carries stable `id` (`"root"`, `"root.0"`, ...), `goal`, `newHyps`, `tactics`, `lemmas`, `status`, `caseTag`, `rawCaseTag`, `depth`, `isRoot`, `isLeaf`, and `times`. When `times > 1` folds branches with different goals, `info.goal` is `""` and `info.newHyps` is empty.
- `caseLabel(tag, info)`: returns a plain-English edge label for a split branch, or `undefined`.

The compiler enforces these soundness rules:

- A view can never hide the target theorem, any node with `sorry`, any node with a failing step, any custom axiom, any native computation node, or any lemma that depends on an unproven gap or axiom. Attempting to hide one exits 2.
- A view can never change trust classes or turn an unproven branch green. Status classes, red or amber shapes, thick edges, and trust badges always come from Lean facts.
- When a view hides a clean supporting lemma, the compiler bridges transitive dependency edges across it, preserves all axioms so `checkAxioms` still agrees with `Lean.collectAxioms`, and notes the hidden count in both the chart legend and `report.md`. Say in the hand-off which supporting lemmas the view hides.

### Exit codes and trust boundary

- Exit `0`: closed proof resting on `propext`, `Classical.choice`, and `Quot.sound` at most.
- Exit `1`: audit finding: `sorry`, a failing step in the target theorem, an open goal, unchecked native code such as `native_decide` or `Lean.ofReduceBool`, or a custom axiom.
- Exit `2`: invalid arguments, a bad `--view` export or soundness violation, an unsupported Lean pin, a `module`-header file, a missing or ambiguous theorem, or a hard invariant failure (`checkAxioms` or `checkTree`).
- Exit `130` or `143`: `SIGINT` or `SIGTERM` stopped the run, killed the worker process group, and wrote nothing.

Lean charts explain proofs. They do not replace a standalone build or an axiom verification gate.

## Show the chart

Mermaid is the compiler's interchange format. Share `chart.mmd` (TLA+), or `lemmas.mmd` first and then `proof.mmd` (Lean 4), as attachments and use plain `diagram` blocks or `creating-views` for inline explanations unless the user explicitly requests Mermaid syntax. The chart has a budget of 500 states, counted by TLC on the config as written. Above that, the chart draws only the paths to the rules that break, and when no rule breaks, the command writes no `chart.mmd`. It still checks each rule, and the report gives the state count and each bug path. To see the whole graph, make the model smaller.

Render charts with Pele. When the user asks for an image, or a chart is too large to read as text, follow `references/render.md`. Do not use a different renderer unless the user asks for it.

## Hand off

Give each chart and its Mermaid text to the person who must decide. Add one line for each bug: the rule, the operator's sentence for that rule, and the path as the report numbers it. Say what the model leaves out. Give the command that makes the files again, with a new `--out` folder.

When the model describes code, replay each bug path against the real code, as a test or a live repro, one step for each action. Drive reachable entry points and assert observable results, not flags the test sets itself or source-text matches. Separate what the run proves from what source inspection supports. If a bug does not reproduce, assume the model is wrong until you show otherwise. Fix the model, not the rule. For a design with no code yet, the TLC trace is the evidence, and the hand-off must say so.

For Lean 4, lead with the plain-English lemma chart, include `proof.mmd` as an optional drill-down, list each unproven path and the exit verdict from `report.md`, and note any supporting lemmas that `--view` hides.
