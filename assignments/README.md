# Homeworks — CS 3892 / 5892, Fall 2026

Five homeworks, roughly biweekly, **20% of the course grade** (4% each).

These are new for Fall 2026. In Fall 2025 the course was project-plus-participation only, and the
consequence was predictable: students met the tools for the first time inside their projects,
which is an expensive place to learn `nuXmv`'s syntax. The homeworks exist to guarantee that every
student has personally run every tool class before they have to choose one for a project.

## Design principles

**One tool per homework, one property throughout.** Every homework verifies a variant of the *same*
running example — a bounded counter that must never exceed 10 — with a different tool. The machine
and the property are defined once, in
**[`labs/running-example.md`](../labs/running-example.md)**; read it before HW1. By HW5 you will
have proved essentially one fact five ways and will understand, concretely, what each style of
verification buys and what it costs. This is the [`ttj/fmaiv`](https://github.com/ttj/fmaiv)
capstone structure, spread across a semester.

**HW1 is the exception, on purpose.** It works a variant with the guard removed, where the property
is *false* and a bounded checker can find the violation. Every homework after it uses the canonical
machine, where the property holds.

**Everything runs in the browser.** No student should lose a weekend to a toolchain. Every
homework has a zero-install path (GitHub Codespaces or Google Colab); local installation is
supported but never required.

**Every homework has an AI component.** Not decoration — you will be asked to record where an AI
assistant helped, where it produced something confidently wrong, and how you detected the
difference. Detecting the difference is the skill.

**Autogradable core, judged extension.** The mechanical part (does it verify? is it `sorry`-free?)
is checked automatically. The interesting part (why does the counterexample look like that?) is
read by a human.

## Schedule

| # | Out | Due | Topic | Primary tool | Zero-install path |
|---|---|---|---|---|---|
| HW1 | Thu Sep 10 | Thu Sep 24 | Logic, SAT/SMT, bounded reachability | Z3 (Python + SMT-LIB) | Colab / Codespaces |
| HW2 | Thu Oct 1 | Tue Oct 13 | Temporal logic and model checking | nuXmv / NuSMV | smvis in browser / Codespaces |
| HW3 | Mon Oct 26 | Tue Nov 3 | Program analysis: BMC, loop invariants, abstract interpretation | CBMC 6, Z3, the course abstract interpreter | Colab / Codespaces |
| HW4 | Tue Nov 3 | Thu Nov 12 | Interactive theorem proving | Lean 4 | Colab notebook / live.lean-lang.org / Codespaces |
| HW5 | Thu Nov 19 | Thu Dec 10 | Neural-network verification | auto_LiRPA (IBP / CROWN / α-CROWN), an exact MILP (HiGHS), PGD; VNN-LIB | Colab notebook |

Due dates are on the [course schedule](../schedule/schedule.md); submission is through Brightspace.

## Late policy

Four late days for the semester, usable in whole-day units on homeworks, no more than two on any
single homework, no questions asked. Beyond that, 20% per day. Late days do not apply to project
deliverables, which are presented in class and therefore cannot slip.

## The five homeworks

### HW1 — Logic, SAT/SMT, and bounded reachability
*Out Thu Sep 10, due Thu Sep 24. Tool: Z3.*

1. **Logic warm-up.** Translate five English statements into propositional and first-order logic;
   for each, decide satisfiability and validity by hand, then confirm with Z3. (Confirming by hand
   *and* by machine is the point: you are calibrating your own judgment against a decision
   procedure.)
2. **Encoding.** Encode a combinatorial puzzle as an SMT query (pigeonhole, n-queens, sudoku, or
   KenKen — starters provided). Report solve times as size grows and say where the wall is.
3. **Bounded reachability.** Write the counter as a transition system and ask Z3 whether `x` can
   reach 11 within `N` steps. Find the smallest `N` for which the answer changes, and explain
   precisely why that `N`.
4. **AI component.** Ask an LLM to produce the SMT-LIB encoding for part 3. Report what it got
   right, what it got wrong, and — critically — *how you knew*. An encoding that is `unsat` for
   the wrong reason looks exactly like a correct one until you check it.

*Starters:* [`fmaiv/day01/examples`](https://github.com/ttj/fmaiv/tree/main/day01/examples) ·
[Colab](https://colab.research.google.com/github/ttj/fmaiv/blob/main/notebooks/01_day1_logic_sat_smt.ipynb)

### HW2 — Temporal logic and model checking
*Out Thu Oct 1, due Tue Oct 13. Tool: nuXmv / NuSMV.*

1. **Read a model.** Given an SMV file, identify its initial states, transition relation, and
   state space size, and predict each property's verdict *before* running the tool. Then run it.
   Report where your prediction was wrong.
2. **Write specifications.** Formalize eight English requirements as LTL or CTL over a supplied
   model. At least two must be liveness, at least one must require distinguishing `EF` from `AF`
   (the vehicle-actuated traffic light makes this substantive).
3. **Break it.** Introduce a bug into `next(x)`, obtain a counterexample, and explain the trace
   step by step: which transition fires, why the property fails at that state.
4. **Bound hunt.** Using `bmc_depth.smv`, which hides a bug some number of steps deep, find the smallest BMC
   bound that exposes it, and explain what a *passing* BMC run at bound 10 would and would not
   have told you.
5. **AI component.** Have an LLM produce LTL for the same eight requirements. Check its formulas
   mechanically against yours (model-check `mine <-> llm`) rather than by eye, and report the
   disagreements.

*Starters:* [`cs3892-examples/homework/hw2-temporal-logic-model-checking`](https://github.com/ttj/cs3892-examples/tree/main/homework/hw2-temporal-logic-model-checking) ·
[smvis in-browser](https://bit.ly/fmaiv_smvis) · full handout: `assignments/hw2.pdf`

### HW3 — Program analysis: bounded model checking, loop invariants, abstract interpretation
*Out Mon Oct 26, due Tue Nov 3. Tools: CBMC 6, Z3, and the course's small abstract interpreter.*

1. **CBMC.** Verify the counter in C. Weaken the assertion, read the counterexample, find the
   smallest bound that reveals it, and say what an unwinding assertion protects you from.
2. **Loop invariants.** Prove `array_max` for every array length with an invariant that is
   established, preserved and sufficient (Z3); and find out why the obvious invariant for a
   second loop is true but not inductive (a CBMC loop contract).
3. **Abstract interpretation.** Run the sign and interval domains over four programs, say which
   step lost each bit of precision, and write a program of your own where a join causes a false
   alarm — confirmed against `goto-analyzer` and CBMC.
4. **Test generation.** Generate a branch-covering suite with `cbmc --cover branch`, compare it
   with an LLM's tests, measure both with `gcov`, and see which catches a planted bug.
5. **AI component.** Have an LLM write function contracts, check them against the functions,
   against mutants, and for preconditions nothing can meet. Report the vacuous ones.

*Full handout:* `assignments/hw3.pdf` · *starters:* `homework/hw3-program-analysis/` in
[cs3892-examples](https://github.com/ttj/cs3892-examples), with a Colab notebook

### HW4 — Interactive theorem proving in Lean 4
*Out Tue Nov 3, due Thu Nov 12. Tool: Lean 4 (v4.33.0, core library only).*

1. **A tactic ladder.** Seven rungs, one idea each: computation, linear arithmetic, `∧`, `∃`, `→`
   (Curry–Howard), induction on a recursive definition, case analysis.
2. **Discrete maths in Lean.** Five set identities with sets as predicates, the propositions of week
   4 machine-checked. One needs classical logic: say which, and why.
3. **Transition system.** A rate limiter for an agent's actions, where the property "at most 10 per
   window" is true but **not inductive**, and the obvious strengthening is not enough either. You
   find the invariant that is, and prove it by the inductive-invariant pattern (init lemma, step
   lemma). That step is the whole assignment.
4. **Parametric.** The same bound for every capacity `N`, and a proof that it is tight: the thing
   HW2's model checker could not do.
5. **AI component.** Use an AI assistant as a proof partner and keep a per-theorem log: who wrote
   it, how many iterations, and every invented lemma or tactic name, with Lean's error. The compiler
   is the ground truth, which is exactly why this is a good place to study AI reliability.

**Acceptance:** `python3 check_hw4.py --strict` passes: every part builds, every statement is
unchanged, and no proof uses `sorry`, `native_decide` or an axiom of your own. `sorry` compiles and
proves nothing; the checker looks for it with `#print axioms`.

*Full handout:* `assignments/hw4.pdf` · *starters:* `homework/hw4-lean/` in
[cs3892-examples](https://github.com/ttj/cs3892-examples), with a Colab notebook ·
[Lean web editor](https://live.lean-lang.org/) · [Natural Number Game](https://adam.math.hhu.de/)

### HW5 — Neural-network verification
*Out Thu Nov 19, due Thu Dec 10. Tools: auto_LiRPA (IBP, CROWN, α-CROWN), an exact MILP encoding solved
by HiGHS, a PGD attack; VNN-LIB. The lightest homework, because final projects land the same week:
since Nov 16, Part 3 is optional and ungraded, and HW5 is graded out of 80 (Parts 1, 2, 4, 5), scaled
to 100.*

The network classifies 14×14 MNIST digits (196 → 32 → 32 → 10, ReLU); three tools answer every
query: CROWN (sound, incomplete), the MILP (sound and complete) and PGD (finds counterexamples,
proves nothing).

1. **Robustness as a query.** State local robustness at an input and `ε` as a formula, and write it
   as VNN-LIB — which states the *counterexample*. Report the three tools' verdicts, and what a
   timeout lets you conclude.
2. **The `ε` frontier.** Binary-search the largest `ε` CROWN verifies, the exact robustness radius
   (from the MILP) and the smallest `ε` at which PGD finds an adversarial example. Explain the gaps:
   what lives in them, and why incompleteness rather than a bug is the usual reason.
3. **Two verifiers** *(optional, ungraded)*. CROWN and the MILP on the same 30 queries: verdicts and times, a query where
   CROWN says "unknown" and the MILP decides, and why the two can never disagree the other way.
4. **Bounds.** IBP vs CROWN vs α-CROWN on the same properties: the precision/cost trade-off you
   measure, and the query where only α-CROWN verifies.
5. **AI component.** The network is the AI. Additionally: have an LLM write VNN-LIB from three
   English properties and check whether each is (a) syntactically valid and (b) actually the
   property you asked for; correct it; and see what the verifiers say about the wrong one.

*Full handout:* `assignments/hw5.pdf` · *starters:* `homework/hw5-nn-verification/` in
[cs3892-examples](https://github.com/ttj/cs3892-examples), with a Colab notebook

## Collaboration and AI use

Discussion is encouraged; submitted work must be your own. AI assistants are **allowed and
expected** — this is a course about the reliability of AI-produced artifacts, and pretending you
did not use one would be beside the point. Two conditions:

1. **Disclose.** Every homework has an AI-use section. Say what you used and for what.
2. **Verify.** You are responsible for everything you submit. "The model said so" is not a
   justification, and in this course it is a particularly poor one — every tool we use is a
   decision procedure that can tell you whether the model was right. Use it.

Submitting an AI-generated proof you have not checked is both an honour-code problem and, in a
verification course, a self-inflicted wound: the compiler will catch it.
