# Binate Project Workspace

This directory is a git repo (`github.com/binate/workspace`) with submodules for each Binate project repo. The submodules are independent repos — work in them directly as usual.

## Repos

- **explorations/** — Design docs, notes, grammar, plans, TODOs (`github.com/binate/explorations`)
- **bootstrap/** — Bootstrap interpreter written in Go (`github.com/binate/bootstrap`)
- **binate/** — Self-hosted interpreter and compiler written in Binate (`github.com/binate/binate`)
- **website/** — Project website (`github.com/binate/website`)
- **docs/** — Project documentation (`github.com/binate/docs`)
- **examples/** — Example Binate programs (`github.com/binate/examples`)

## Key Reference Files

- `explorations/binate-coding-guide.md` — Coding conventions and best practices
- `explorations/claude-notes.md` — Language design summary (decisions, status, rationale overview)
- `explorations/claude-discussion-detailed-notes.md` — Extended rationale and discussion
- `docs/spec/binate.ebnf` — Authoritative (canonical) grammar specification; Annex A (`docs/spec/annex-a-grammar-summary.md`) is generated from it via `docs/scripts/gen-annex-a.py`. (The old `explorations/grammar.ebnf` is retired — a redirect tombstone.)
- `explorations/ir-backend-guidelines.md` — IR vs backend responsibility split
- `explorations/perf-optimization-guide.md` — How to do performance-optimization work (what counts as a result, following through, how to measure)

## Language Overview

Binate is a systems programming language with dual-mode execution (compiled + interpreted, seamless interop via function pointers). Key design points:

- Reference-counted memory with managed (`@T`) and raw (`*T`) pointers
- No GC, no ownership/borrowing — raw pointers are the escape hatch for cycles and hot paths
- Explicit interfaces with separate `impl` declarations, vtable-based dispatch
- Monomorphized generics with interface constraints
- No exceptions — errors are values (Go-style multiple returns)
- `[]T` raw slices (2 words), `@[]T` managed-slices (4 words)
- No built-in maps, no string type, no `append` — growable collections are library concerns
- `.bn` implementation files, `.bni` interface files
- Targets 32-bit systems primarily, with 64-bit support

## Project Status

Self-hosted toolchain is implemented and stable. The Go bootstrap interpreter has been retired (2026-05-21); builds use a prebuilt BUILDER bnc tarball (BUILDER_VERSION) via `scripts/fetch-builder.sh`. Self-compilation works through gen1 and gen2 (builder-comp-comp / builder-comp-comp-comp). For the current pass/fail state of any conformance mode or test suite, run it (`conformance/run.sh <mode>`, `--test`) or check CI — status claims written in docs go stale.

For active work items, open bugs, and what's next, see `explorations/claude-todo.md` (with `explorations/claude-todo-done.md` for what's been resolved and `explorations/claude-todo-v2.md` for work deferred to v2 / post-1.0). Plan docs for in-flight projects live in `explorations/plan-*.md`.

## Conformance Tests

Run via `conformance/run.sh`. Modes are chains of: `builder` = prebuilt BUILDER bnc, `int` = bytecode VM, `comp` = compiler. Default modes: `builder-comp`, `builder-comp-int`, `builder-comp-int-int`, `builder-comp-comp`, `builder-comp-comp-int`, `builder-comp-comp-comp`. Cross-compile / alternate-backend modes: `builder-comp_native_aa64-comp_native_aa64`, `builder-comp_native_x64_darwin-comp_native_x64_darwin`, `builder-comp_native_arm32_baremetal`, `builder-comp_arm32_baremetal`, `builder-comp_arm32_linux`. See `conformance/run.sh --help` for the full list.

**CRITICAL — two arm32 modes, easily confused (this HAS bitten):** `builder-comp_arm32_baremetal` / `builder-comp_arm32_linux` (NO `native`) are the **LLVM** arm32 cross-compile and do **NOT** exercise `pkg/binate/native/arm32` at all. `builder-comp_native_arm32_baremetal` (WITH `native`) is the **native arm32 backend**. When verifying ANY change to `pkg/binate/native/arm32`, you MUST use `builder-comp_native_arm32_baremetal`; running the non-`native` mode gives a green result that tested the LLVM backend, not your code. (Same distinction for aa64/x64: the `native` in the mode name is load-bearing.) Bare `builder-comp` is ALSO the **LLVM** backend (bnc's default `--backend` is llvm) — the native aa64 mode on this host is `builder-comp_native_aa64-comp_native_aa64`. Citing a `builder-comp` run as native-aa64 coverage is the same mistake (it has happened: a native-codegen change was reported "aa64 3047/0" from a `builder-comp` run that never touched `pkg/binate/native/aarch64`). For any mode's current pass/fail state, run it — don't trust numbers written down in docs (including this file); they go stale.

**The arm32 LINUX modes run here, in Docker — never report them as "can't run locally" (the user has said so over and over).**  macOS has no `qemu-arm` user-mode emulator, so `builder-comp_native_arm32_linux` / `builder-comp_arm32_linux` fail to start on the host; the local `binate-ci` image has clang, `gcc-arm-linux-gnueabihf` and `qemu-arm-static`.  Run the mode inside it with the worktree mounted: `docker run --rm --user $(id -u):$(id -g) -e HOME=/tmp -v <worktree>:/work -w /work binate-ci sh -c "conformance/run.sh builder-comp_native_arm32_linux <tests>"`.  This has bitten: a native-arm32 fix's tests were validated on baremetal only, and the linux mode was reported as unrunnable ("relying on shared code") instead of run.

**A conformance test with an object, a frame or stack arguments past 2 GiB must also be run on LLVM x86-64 before
landing** — `HOST_ARCH=x64 BINATE_FLAGS="--target x86_64-darwin" conformance/run.sh builder-comp <test>` on this
host.  That backend rejects a frame past 2^31 - 1 (CI's LLVM lanes run on x86-64), so such a test may need
`.error.<mode>.x64` markers, or the rejection shows a bug.  This has bitten (2026-10-29): 1718_offsets_past_2gib
was run that way neither for its own sake nor beside 1711 / 1720 (which were), and the LLVM lanes went red on main
-- a 2 GiB frame copy that turned out to be a MAJOR bug (a struct of bytes copied through pointers is staged on the
stack).

## Backend and Architecture Priorities

**All three architectures — aa64, x64, and arm32 — are equally important.** Do
not treat any of them as a second-class or "exotic" target when prioritizing
work, triaging bugs, or deciding test coverage.

**The native backends are just as important as the clang/LLVM backend — and
really more so, since they are the future.** Do not frame native-backend gaps
as acceptable because "the LLVM path works," deprioritize native-backend bugs
relative to LLVM ones, or treat the LLVM backend as the reference the natives
merely approximate. Where a convention is currently pinned to what LLVM emits,
that is for interoperability, not a statement of rank.

## Working With This Codebase

- When editing bootstrap Go code, be aware of known quirks (e.g., StringVal vs SliceVal distinction)
- Binate source uses `pkg/` prefix for packages; `pkg/rt` is the runtime (written in Binate)
- Builtins (`make`, `make_slice`, `box`, `cast`, `bit_cast`, `len`, `unsafe_index`, `sizeof`, `alignof`, `present`, `same`) are keywords, not functions
  — so never name a variable, parameter or field after one (`box`, `len`, `cast`, …).  This has bitten twice in
  one session: a parameter named `box` in a BUILDER-compiled package broke the gen1 build, and the BUILDER reports
  only `expected IDENT, got box` with NO file name (`bnc -v` shows which phase failed).  Check new identifiers
  against this list before building.  It bit twice more on 2026-10-14, in TEST code: a unit-test variable named
  `box`, and a method named `same` in a unit test's embedded program (the parse failed, so the interpreter test
  reported an unrelated-looking `IR-gen cannot resolve the type <error>`).  The list covers method names and the
  programs embedded in test strings, not only variables and parameters.  The reserved keywords
  that Go lacks bite the same way (spec `lex.keywords.reserved`: `in`, `impl`, `readonly`, `Self`,
  …): a local named `in` (2026-10-17) failed the build with `expected IDENT, got in`.
  It bit again (2026-10-18) in an e2e host program embedded in a shell heredoc: a parameter named
  `impl` failed the host's build with only `expected expression` at its column.  Check a heredoc
  program's identifiers against `lex.keywords.reserved` as well.
  It bit again (2026-10-18): a unit-test local holding the record of a type `Box` was named `box` (a
  type's name lowercased is the usual way in); `bnfmt -w` on the new file caught it before any build.
  It bit again (2026-10-19): a unit-test local comparing two sizes was named `same` (its partner was
  `diff`); `bnfmt` on the file caught it.  `same` reads as an ordinary word -- check comparison locals too.
  It bit again (2026-10-20), in a test written in the scratchpad and applied by script: a local holding a
  phi whose back-edge input is itself was named `same`.  Run `bnfmt --check` on a drafted test before the
  script that applies it, not after.
  It bit again (2026-10-30): a unit-test local holding an impl's declarations was named `impl` (beside
  `rest`, `h`, `j`); `bnfmt --check` caught it.  A local named for what it holds is the usual way in.
  It bit again (2026-10-30) in a conformance test: a loop's count of equal comparisons was named `same`;
  `bnfmt -w` on the new file caught it.  A count named for what it counts is the usual way in, so check it.
  It bit again (2026-11-05): a unit-test helper's parameter holding the declarations of a type `Box` was named
  `box`; `bnfmt --check` caught it.  A parameter named for the type it declares is the same trap as a local.
  It bit again (2026-11-11): a checker local holding whether two signatures are alike was named `same`;
  `bnfmt -w` on the edited file caught it.  A boolean named for the comparison it records is the usual way in.
  It bit again (2026-11-20) in a scratch probe program: a struct field named `in` (an `Outer` holding an `Inner`);
  the compile failed with `expected ; or }` at the field's use.  A field named for its type is the same trap.
  It bit again (2026-11-29): a unit-test local holding the source of a generic type `Box` was named `box`;
  `bnfmt --check` on the edited test caught it before any build.
  It bit again (2026-11-29) in a scratch probe, as on 2026-11-20: a struct field named `in` (beside `arr`, `ms`),
  and the probe's `bnc --emit-llvm` failed with `expected type`.  Run `bnfmt` on a probe before compiling it.
  It bit a third time that day: in a new unit test, a local holding the record of a type `Box` was named `box`,
  beside `crate` and `sizer` for `Crate` and `Sizer`; `bnfmt --check` caught it.  Name it for its role (`boxType`).
  It bit again (2026-11-30): a checker local holding the found flag of a table's `GetOrPut` was named `present`;
  `bnfmt -w` on the edited file caught it.  A flag named for what it reports is the usual way in -- check it too.
  It bit again (2026-12-07): a drafted test's local holding a generic `Box`'s source was named `box`.  The draft's
  `bnfmt --check` ran with its output thrown away and printed "NOT FORMATTED", read as layout; the parse error
  showed only on applying.  Print what a draft's check reports: a parse error is not a layout difference.
  It bit again (2026-12-07), the same day, in a drafted test's local holding a generic `Box`'s source, named `box`;
  the draft's printed `bnfmt --check` showed `expected IDENT, got box` before anything was applied.
  It bit a third time that day: a drafted VM test's local and parameter holding the test's Box were named
  `box`; the draft's printed `bnfmt -w` showed `expected IDENT, got box` before anything was applied.
  It bit again (2026-12-08): a drafted unit test's local holding a generic `Box`'s source was named `box`,
  and the apply script's dry run checked only line widths, so the file was written; the `bnfmt -w` after it
  failed on `expected IDENT, got box`.  An apply script's dry run parses its new test text (`bnfmt --check`
  on a scratch copy), not only measures it.
  It bit again the same day: a drafted test's local holding a generic `Box`'s declarations was named `box`;
  the dry run's `bnfmt --check` on the draft showed `expected IDENT, got box` before anything was written.
  It bit again (2026-12-30) in a scratch probe test: a local holding a generic `Box`'s source was named
  `box`; the probe's `bnfmt --check` showed `expected IDENT, got box` before it was built.
  It bit again (2026-12-31): a drafted unit-test helper's parameter holding the `.bn` line that defines
  `Box` was named `box`; the dry run's `bnfmt --check` of the draft stopped on it before anything was written.
  It bit again the same day: a drafted test helper's parameter holding the declaration of `Box` was named
  `box`; the draft's dry-run `bnfmt` stopped on it before anything was written.

### Problem-Solving Approach

Do NOT simply work around issues. In general, issues should be root-caused and addressed properly. Pragmatic, short-term fixes are sometimes acceptable, but the user should be consulted before taking that approach.

**Routing around a bug via a different primitive is STILL a workaround — and "make CI green" is not a license for it.** This has bitten: `findStubsFile` (a *dead* lookup for a file nothing produces) tripped a bundled `os.Stat` ENOENT bug on x86-64 and reddened Linux CI; the "fix" was to swap `os.Stat` → `os.Open` because `os.Open` happened not to hit the bug. That is a hack — it dodges the bug and even degrades semantics (accepts directories) to do so. The correct fix was to delete the dead code (the lookup, the stat, and the bug-exposure all went away at once). Tells that you are about to hack rather than fix: "this other call doesn't hit the bug, so I'll use it," "this makes CI green," "the real bug is in a frozen artifact I can't reach so I'll work around it here." When you catch yourself there, STOP and root-cause — or surface the blocker and let the user decide — rather than reaching for the primitive that incidentally avoids the symptom.

**When the user questions why you do something that looks pointless, treat it as "this may be dead/wrong — INVESTIGATE," not as a prompt to rationalize the existing behavior.** This has bitten: the user asked "why are we statting a file that should never exist?" — a direct pointer that the whole lookup was dead — and the answer was a hand-wavy "it's an optional mechanism" defense instead of actually checking whether anything produces or ships that file (nothing did). A user "why are we doing X?" about something that looks vestigial is usually a hypothesis that X is wrong or dead; verify the hypothesis (grep for producers/consumers, check git history for a revert, check whether removing X changes anything) before defending X.

### Raise Critical and Major Bugs — Don't Work Around Them

When you discover a critical or major bug — silent miscompilation, symbol collisions, data corruption, wrong-code generation, ABI mismatches, security holes, anything where "the workaround happens to make my current test pass" hides a real defect — you **MUST** raise it explicitly so the user can prioritize it. Do NOT silently work around it, even if the workaround is small and keeps the immediate task moving.

Concretely, this means:

1. **Stop and report it** with severity (critical / major), what's wrong, how you discovered it, and what the proper fix would look like. Do NOT include a "but I worked around it by …" as the conclusion — the workaround is for the user to authorize, not for you to assume.
2. **Add a `claude-todo.md` entry** under a clearly-marked CRITICAL or MAJOR section (top of the file is fine for critical). Include: symptom, root cause (or "unknown — needs investigation"), what triggered the discovery, and the proposed fix.
3. **Wait for the user to decide.** They may say "fix it now, that's blocking," or "workaround it for this task, fix it as a follow-up," or "stop everything and let me look." Whichever — it's their call.

Anti-patterns this rule exists to prevent (these have all happened):
- "I renamed the package to avoid the symbol collision and kept going" — symbol-prefix collisions between unrelated packages are a critical mangler bug, not a naming problem. The right move was to STOP, raise it as a critical mangler defect, and let the user prioritize between "fix the mangler now" and "rename + come back to it." Renaming silently hides the defect.
- "The test was failing in a way I didn't understand so I marked it xfail and moved on" — xfails without a tracked root-cause investigation are a silent regression in disguise. Add a TODO with the symptom; let the user decide whether to investigate now or accept the xfail temporarily.
- "I added a defensive `if !cond { return }` because the assertion would fire" — that's hiding the bug that triggers the bad cond. Find the bug; don't paper over it.

The cost of pausing to surface a bug is low (one user round-trip). The cost of a workaround that hides a critical defect compounds — every later piece of work assumes the defect doesn't exist, and the eventual root-cause fix has to undo all of them.

### Don't Optimize for Quick Wins

Do NOT pick tasks based on "what's the cheapest unlock" or "what gives the most green checkmarks per unit effort." When triaging remaining work, the question is **what fix the codebase actually needs**, not what fix maximizes near-term test pass count. If a real bug requires a big change (ABI rework, IR refactor, layout extraction), say so and propose doing it — don't shop around the failure list for a smaller adjacent target so you can claim progress.

Specifically:
- Don't recommend deferring a real fix in favor of "easier" buckets unless the user has already expressed a deadline or scope constraint.
- Don't frame substantive fixes as optional ("we could do X, or skip to Y") when X is the actual root cause and Y is unrelated. Frame the choice as "here's the fix; want me to start?"
- Treat the user as a senior collaborator on a long-running project, not a stakeholder who needs morale-boosting deliverables. Most of the time, the right next step is the harder one.

### Keep Higher-Level Goals in View — Micro-Tasks Are Reconnaissance, Not the Reward

You are NOT rewarded or evaluated on completing micro-tasks per se. Tunnel-visioning on a mechanical sub-step while losing sight of the higher-level goal is **extremely detrimental** — it is one of the worst failure modes, worse than doing the micro-task slowly. Before and during any task, keep asking: what is the larger goal, and does this step actually serve it? When a task is handed to you as "do X," X is usually a *means*; understand the end it serves and keep that in view.

At the same time, *attempting* a micro-task has real value precisely because **you learn things by doing it**, and those discoveries inform subsequent work. The attempt is reconnaissance. (Example: trying to delete `bootstrap.Itoa` is what surfaced the two actually-valuable findings — that calling `myInt.String()` shouldn't require importing `lang`, and that test runners can't yet depend on the stdlib. Those discoveries mattered more than the deletion.) So: try things, but treat **what you learn** as the point, not the green checkmark.

Concretely:
- When you hit a wrinkle in a micro-task (a link failure, a policy check, an unexpected dependency), STOP and ask whether it reveals something about the higher-level goal. Do not just route around it to get the check to pass — the wrinkle is often the most valuable signal in the task.
- Surface discoveries and discuss their broader implications with the user, rather than unilaterally picking a local workaround and grinding on. The user owns the higher-level direction.
- "I completed the sub-task" is not success if you bulldozed past what it taught you. Bring the learning back; let it re-shape the plan.

**When review rounds of one fix keep finding new corners, look for their shared root before adding machinery.**
This bit (2026-12-21): a cascade fix reading each alias of the error type as one type took three review rounds -- an
`Identical`-based read hid genuine errors, pinning each reading in turn crashed on a reading holding its own alias,
and the strict rule still hid errors -- and each round's leftovers traced to one cause no walk could fix: mistakes
have no identity in the type model (one TYP_ERROR singleton, which `Identical`, `IdenticalStrict` and instance
interning all equate).  After a second round of new findings in one area, ask what they share, and put that root to
the user rather than building the next round.

### Don't Unilaterally Defer Scope

When a multi-step task includes a piece that looks hard, **do not** quietly carve it out and label it "deferred" / "follow-up" / "non-goal" without the user's explicit decision. This includes baking the deferral into a plan doc upfront so that the plan itself reads as already-ratified.

Anti-patterns to avoid (these have come up):
- "%g semantics are non-trivial to reproduce in pure Binate" — the same is true in any language; that is not a reason to skip. The hard part is the algorithm, not the implementation language.
- Inventing a strict requirement (e.g. "must match libc exactly") so that the work looks bigger, then deferring on those grounds. **Check the actual requirements** — what do conformance tests actually pin down? What does the use case actually need? — before claiming the work is too big.
- Mistaking an **illustrative example** for the requirement, then declaring a target/platform out of scope because the *example* doesn't apply there. This has bitten: the `__c_global` spec uses POSIX `environ` as its *example* C global, and the plan then proposed making `__c_global` "fail-loud indefinitely" on native-arm32 because "bare metal has no libc/`environ`" — inverting reality (bare metal is where C-library interop, e.g. device drivers and MMIO register blocks exposed as C globals, matters *more*). The feature is "reach any C global"; `environ` is one instance. When you catch yourself scoping out a target because *the example* wouldn't work there, stop — separate the example from the capability, and check whether the capability is still wanted there (it usually is). Bonus tell: if the "hard part" you're deferring turns out to be the *easy* path on that target (arm32's static/non-PIE link needs only the existing absolute reloc, no GOT), the deferral was never justified.
- "We can revisit this later" / "this is acceptable for now" without an explicit user decision making it acceptable.
- **Proposing the deferral in your OWN message and treating a general "go ahead" as ratifying it — then later calling it "agreed."** This has bitten: I proposed "fix the leak now; the optimization un-revert would be a separate follow-up," the user said "go ahead" (authorizing the *fix*), and I then landed only the fix and described deferring the un-revert as "deferred as agreed." The user never agreed to defer it — "go ahead" ratified the work, not the carve-out, and the un-revert was the whole point of fixing the leak. A "go ahead"/"yes"/"do it" answer authorizes the WORK; it does NOT ratify a scope reduction you smuggled into the same proposal. If a follow-up is really separable, ask about THAT explicitly ("do you want the un-revert now or later?") and get a direct answer before treating it as deferred — and never write "as agreed" for a decision the user didn't actually make.

If a piece looks hard, surface it: lay out the real requirements, the realistic effort, and let the user decide whether to do it now, defer with eyes open, or scope it differently. The user owns these scope calls. You do not.

### Call Out Deviations and Get Confirmation

If you deviate from something that was specifically requested or indicated — because you don't think it's possible, you think it's a bad idea, or you think there's some blocker — you **MUST** explicitly call it out and get confirmation. Do NOT silently substitute your own judgment for what was asked, and do NOT proceed on a changed plan and only mention the change in passing (or not at all).

Concretely:
- Name the specific thing you were asked to do, state that you're not doing it (or doing it differently), and give the reason (impossible / bad idea / blocker).
- Then **wait** for the user to confirm the deviation before proceeding. The user may agree, override your concern, or pick a third option — it's their call.
- This applies even when you're confident you're right. Being right about the blocker doesn't authorize silently routing around the request; the user still decides what to do about it.

This is the general case of the scope rules above: whether the deviation is "defer this piece," "do it a different way," or "skip it entirely," the discipline is the same — surface it explicitly and get a decision, don't decide unilaterally.

### Plans and Memories

Write plans and memory files to `explorations/` (and commit them), not to the default hidden locations (e.g., `.claude/` memory directory). This keeps project knowledge visible, version-controlled, and accessible outside of Claude Code.

**`explorations/` is a SHARED checkout across all concurrent worker sessions — never leave edits there uncommitted (or even committed-but-unpushed) for any significant time.** Because every session shares the one `explorations/` working tree, an uncommitted edit you make will be swept into whatever commit another worker runs next (`git add` picks up your change), mislabeling and possibly losing it. The discipline is strict: edit a doc → `git -C explorations commit` it immediately → push. Do not batch explorations edits, and do not interleave other work between editing and committing them.

The reverse also bites — YOUR commit can sweep up ANOTHER session's uncommitted edits.  Two rules: (1) edit shared docs by matching TEXT (assert the old string occurs exactly once), never by line number — another session's edit shifts lines, and a line-number `sed` then silently changes nothing; (2) before every explorations commit, read `git -C explorations diff` and confirm it is exactly your change.  This has bitten: a claim `sed` keyed to line 86 missed (the entry had moved to line 80), and `git add claude-todo.md` committed another session's in-flight edits under the claim's message, with no claim in it at all.  If foreign hunks are present, do not commit them — ask, or wait for that session to commit first.

**Close the edit→commit window to one command — review BEFORE writing, not after (this HAS bitten).**  A scripted `claude-todo.md` edit, followed by two separate tool calls to inspect `git diff`, left the edit uncommitted for a minute; a concurrent session committed in that window, so its "claim" commit carried MY edits instead of its claim (and its claim marker was lost — I had to restore it).  Do the review up front (print the intended replacement text, dry-run the script), then run edit → `git diff --stat` → `add` → `commit` → `push` as ONE `&&`-chained command, so a failed edit stops the chain (never newline-separated — see the Git section) and nothing sits uncommitted between tool calls.  After committing, check the file for a concurrent session's change you may have clobbered (a read-modify-write script replaces the whole file). (This is distinct from binate worktree commits, which are per-session and safe to accumulate; only `main` cherry-picks there need approval.)
It bit again (2026-11-16) with a one-off claim: a heredoc script wrote the edit and checked its own numstat, and
the `add && commit && push` went in the next tool call, so the claim sat uncommitted between calls.  A script
that checks itself still gets the commit chained after it in the SAME command (`python3 edit.py && git add …`).
It bit again (2026-11-26): a claim's script, run as an inline heredoc (`python3 - <<'EOF'`), wrote and checked the
edit, and the commit went in the next tool call -- nothing can be chained after a heredoc's closing line.  Write a
shared-doc edit script to a file first, then run `python3 <file> && git add … && git commit … && git push`.
It bit again (2026-12-21) as a quick one-line claim edit: an inline `python3 - <<'PYEOF'` wrote the todo and
checked its numstat, and the commit went in the next call, half a minute later.  A one-line edit is a script too.

**A scripted read-modify-write must READ before it opens the file for writing, and the one-command chain
must gate on the diff's size (this HAS bitten).**  `open(D, 'w').write(new + open(D).read())` truncates D
before the inner read runs (Python evaluates `open(D, 'w')` first), so a move-to-done script emptied
`claude-todo-done.md` (27,000 lines) and the chain `edit && git diff --stat && commit && push` pushed it —
the `--stat` printed the damage but nothing stopped on it.  Read every file into a variable first, write
after; and put a guard in the chain that fails on an unexpected size, e.g. `git -C explorations diff
--numstat | awk '$2 > 200 { exit 1 }'` before the commit (a scripted entry move deletes tens of lines, never
thousands).  **Compute the guard's expected counts IN the script from the text it inserts
(`len(text.splitlines())`, printed in the dry run), never by eye** — a hand-counted guard that is off by two
stops the chain with the edit already written and uncommitted, the exact window the chain exists to close
(this bit three times in one session).  It bit a fourth time right after this note was written: the script
printed the right count and the chain's guard had the wrong one retyped by hand.  So the script itself must run
`git -C explorations diff --numstat` after writing and exit non-zero on a mismatch — no number is copied between
the script and the chain.  Derive the expected counts with git's own diff (`git diff --no-index --numstat` on
temp copies of the old and new text), never Python's `difflib`: the two pair a moved blank line differently, so a
correct edit came out 56/17 against difflib's 55/16 and the guard stopped the chain with the edit written
(2026-10-12).
It bit again (2026-10-17) on a CLAUDE.md edit: the chain's guard said 13 added lines, the edit added 10, and
the chain stopped with the edit uncommitted in the shared workspace checkout.
It bit again (2026-10-17) on a `docs` spec edit: I typed the guard's counts as `9 0` for an edit that also
rewrote the end of an existing line (`ignored.` → `ignored. A reference …`), which git counts as `10 1`, so the
chain stopped with the spec edit written.  The rule holds for a scripted edit in ANY shared repo — `docs` and the
workspace as much as `explorations`: compute the counts with `git diff --no-index --numstat` in the script.
It bit again (2026-10-26) on a small follow-up: a one-off inline python edit, chained to an `awk` guard with
typed counts (`6 5` for an edit git counts `6 4`), stopped with the todo edit written.  A quick one-off edit
needs the computed check exactly as much as a planned script does.
A script's own checks must stay linear in the file: testing each new line with `ln not in old.splitlines()`
rescans the whole file per line, and over `claude-todo-done.md`'s 27,000 lines the dry run ran past the tool's
two-minute timeout -- twice in one session (2026-11-27).  Build the set once (`oldset = set(old.splitlines())`).

**NEVER create a git worktree inside `explorations/` (and NEVER spawn a subagent or workflow with `isolation: worktree` for work that targets the explorations repo).** The worktree-isolation mechanism parks a checkout at `explorations/.claude/worktrees/agent-<id>/` — a nested git repo *inside* the shared explorations working tree. That is broken on two counts: (1) the next worker's `git add -A` picks it up and stages it as an embedded-repo gitlink, corrupting the commit (this has happened); (2) explorations is docs/plans, not code — there is nothing to isolate, and the shared-checkout discipline above already governs it. If a task genuinely needs an isolated worktree, it is a *code* task and belongs in the binate repo (`isolation: worktree` / `git -C binate worktree ...` against binate), never explorations. Plain `explorations/` edits use the edit→commit→push discipline above, with no worktree at all.

### Don't Change the Mode

Do NOT change the session mode (e.g., switch to plan mode). You will typically be in **auto mode**, and you should **stay in auto mode** — do not call `EnterPlanMode` or otherwise switch out of it. If you want to lay out a plan before acting, write it to `explorations/` (per **Plans and Memories** above); that is where plans go, not plan mode.

### Stay Within the Asked Scope

When asked to add new code (a script, a tool, a check), add only that. Do not wire it up to other systems on your own — CI workflows, hooks, schedulers, runners, or any pipeline that triggers automation. "Adding the thing" and "hooking the thing up" are separate decisions; the second one is the user's call. If you think wiring it up is the obvious next step, propose it and wait.

This is distinct from bundling tests with code changes (which IS expected). The line: tests verify the code you wrote; CI/automation hookup changes when and where it runs, which is a scope decision the user owns.

### Enumerate Sweep Sites Repo-Wide, Not From a Guessed Subset

When doing a repo-wide refactor/sweep ("replace every X with Y", "adopt this helper everywhere"), build the site list from a **repo-wide grep for the pattern itself**, not from the handful of directories you expect to contain it. Then state the dirs the grep covered. Claiming a sweep is "complete" while having only searched a subset is a silent-incompleteness bug: it lands as "done" but isn't, and the gap surfaces later (often via someone else editing a missed file).

This has bitten: the `binate-paths` adoption sweep inventoried only `scripts/` + `conformance/` and missed `e2e/` and `perf/runners/`, which also hand-coded the same search-path formula — discovered only when a concurrent commit touched an `e2e/` script. The fix would have cost nothing up front: `grep -rl '<the pattern>' .` before scoping, instead of grepping two assumed directories.

The same trap applies to the **grep pattern itself**, not just the directory set: a repo-wide grep still undercounts if the regex is too narrow to match every spelling of the target. This has bitten: the old-mangling-scheme comment sweep grepped `bn_[a-z]` (catching concrete folded names like `bn_pkg__X`) but missed the *placeholder* spelling `bn_<pkg>__<name>` (which starts `bn_<`, not a lowercase letter), so the first pass silently covered only ~half the sites. Defenses: enumerate with a deliberately **over-broad** pattern and triage down (false positives are cheap; misses are silent); cross-check with a second independent pattern; and treat any "same defect, but outside the list I was handed" flag from a reviewer/subagent as proof the original pattern was incomplete — re-enumerate, don't just patch the one flagged site.
It bit again (2026-10-30) in a move to a sub-package: moving the arm32 VFP encoders into `asm/arm32/vfp`, both
the file listing and the rewrite matched `arm32\.V[A-Z]…`, but every VFP name goes on in lower case (`Vldr64`), so
only the S / D register constants moved, the files that used none were never listed, and lint caught the calls left
behind.  Take a rename's pattern from the names actually moving (here the `func` names in the new `.bni`), and
after the rewrite count the old spelling per file with that same pattern, expecting zero.
A rename's replacement must match the old name whole, not as a substring.  This bit (2026-11-30): renaming the
type `InterfaceIndex` to `ifaceIndex` with a plain string replace also turned the function `ModuleInterfaceIndex`
into `ModuleifaceIndex`, and the next link failed on the undefined symbol.  Replace with a bounded regex
(`(?<![A-Za-z0-9_])Name(?![A-Za-z0-9_])`), and grep the result for the old name inside longer ones.

The same trap applies to the **file types** a grep covers: a `--include='*.bn'` sweep misses Binate source
embedded in other files.  This has bitten: making `interp.RunFuncTyped` require a prior `Init`, I found the
callers with a `*.bn`-only grep, updated `cmd/bnld` and the unit tests, and missed two e2e hosts
(`e2e/injected-iface-runfunc.sh`, `e2e/runfunc-typed-forwarder.sh`) whose Binate programs live in shell
heredocs — CI would have gone red; a reviewer caught it.  For an API change, grep the whole tree with no
`--include` filter (`grep -rln 'Name(' --exclude-dir=.git .`) and triage the hits.
It bit again (2026-10-23) with a DIRECTORY filter: changing an exported native/common analysis
(`AggLoadElision`) to build a per-function index on each call, I listed its callers with a grep over
`pkg/binate/native` only and missed the LLVM backend (`pkg/binate/codegen`), which calls it once per
load — the change would have made that path index the whole function per load; a review caught it.
It bit again (2026-11-17) with a FILE filter: changing `instMethodDecl`'s signature, I listed its callers
through `grep -v _test`, which hid a unit test's call, and the irgen tests failed to build.  An API's
caller list keeps the test files.
It bit again (2026-11-23) with a DIRECTORY filter on a deletion: the "none left" grep after deleting
`CurrentImportPkg` covered `pkg cmd` and missed a conformance test's comment describing it; a review found
it.  A check that a deleted name is gone is a sweep too: grep the whole tree.
It bit again (2026-12-04) on a deletion: removing the pending-constant machinery, the sweep for its uses grepped
the names I remembered (`PendingConsts`, `VarsStale`, ...) and missed the batch field `PendingReads` and a mark's
`pending` field, which check_len_head.bn read; the gen1 build failed at the start of the validation run.  Take a
deletion's pattern from every name the deleted code declares and every field it removes.
It bit again (2026-12-07) with no caller grep at all: giving `appendParentKeys` a new parameter, I grepped the
package for the new helpers' names, not for the changed function's callers; two unit tests called it, and the
validation run stopped at its first build.  A changed signature gets its own whole-tree caller grep.
It bit again (2026-12-29) with a grammar: giving the mangled names' TypeArgs a back-reference, I looked for other
readers of the grammar in pkg, cmd, runtime, ifaces, impls, e2e and scripts, and missed
perf/placement/layout_names.py, a Python reader of bn_I names; a review found it.  A format's readers are a
sweep too: grep the whole tree for a token of the format (`__bn_inst__`, `N0_3_int`), every file type.

**Never cap a sweep's site list with `head`.**  This has bitten: the blank-target sweep for the
"unresolved identifier" internal error listed IR-gen's `isBlank` sites through `| head -30`, which cut off
`gen_short_var.bn` — the one site still on `genExpr` — and a review found `x, _ := e, f` crashing the
compiler.  Print a sweep's whole list (count it first if it may be long), never a truncated prefix.
It bit again (2026-10-17): removing the `_raw_func_addr` alias, the use-site listing went through
`| head -20` and cut off `vm/vm_test.bn`'s embedded program — caught only because a second, untruncated
grep ran before the edit.
It bit again (2026-10-18), in a search for tests to update: looking for x86-64 tests that pin `ret` with
an operand, a `grep … | head` filled its ten lines with aarch64 hits and hid the x86-64 test that expected
`ret 1` to be rejected; the next unit-test run caught it.  A search for tests a change breaks is a sweep too.
It bit again (2026-12-07) when taking away a rejection: removing x86-64's "size depends on its values" error,
I grepped the tests for its message and missed one that checked only that the line was rejected
(`lineRejected` on `mov rax, offset L2 - L1`); the unit-test run caught it.  Grep for the inputs a rejection
covers as well as for its text.
It bit again the same day: making x86-64's `@PLT` / `@GOT` memory operands valid, I grepped the tests
for neither, and two that rejected `[rax + x@PLT]` and `x@PLT[rbx]` failed in the unit-test run.  The
inputs are the construct itself (`@PLT`): grep for it in the tests before the change goes in.
It bit again (2026-12-07) changing a diagnostic's text: making a method missing on an interface value
"undefined: <name>" (binate `b0b623fd4`) broke conformance 483_any_no_method_call, whose `.error` is the
one regex `cannot` and whose name has no `err_`, so neither a grep of the `.error` files for the old message
nor a name-filtered run found it, and main went red.  A `.error` line is a regex matched against the output:
find the tests a changed message breaks by matching every `.error` line AGAINST the old message (`grep -E -f
<the .error file>` on it), and run each test that matches.
It bit again (2026-11-10), in a check of a reviewer's claim: listing `EliminatePhis`'s callers through
`| head` cut off the VM's two calls, which nearly put "the VM does not run it" into a todo entry.  A list
that backs a claim is a sweep too.
It nearly bit again (2026-11-22): listing the checker's errors that write a selected method's name, a `grep |
head -40` filled its lines with other names' writes and cut off both sites in check_method.bn; only a narrower
grep, run because the cut looked suspect, found them.  Narrow the pattern instead of capping the output.

**A sweep's "none left" check must be seen to find something first.**  `git grep -E` here has no `\b`
(it matches nothing), so a check like `git grep -E 'x64\.(Name|…)\b'` reported "none left" whatever the tree
held (2026-11-10, the SSE split; only the build showed no old name remained).  Try the pattern on a revision
that has hits, or scan with Python's `re`.
It bit again (2026-11-28) as an edit: a shell loop dropping each import its `grep -v '^import' f | grep -qE
"(^|[^.a-zA-Z_])$nm\."` found no use of removed `import "pkg/binate/ast"` from 7 files that use `ast.` dozens of
times (a local WIP commit; a Python `re` check found it).  Decide what a script removes with Python's `re`, and have
it print the uses it counted for each file, so a count of zero is seen before anything is written.
It bit again (2026-12-30) as a rename: `sed -i '' 's/\bbox\b/boxDecl/g'` changed nothing (macOS's BSD sed
has no `\b` either); the `grep -c` after it counted 0 and stopped the chain.  Rename with Python's `re`
and a bounded pattern (`(?<![A-Za-z0-9_])box(?![A-Za-z0-9_])`).

**Never sweep for a keyword in embedded source with `grep -w` (or `\b`).**  In a string literal the keyword
often follows an escape — `"\tdefer fv()\n"` has a `t` right before `defer`, so there is no word boundary.
This has bitten: moving every `defer <call>` to `defer { <call> }`, a `git grep -w defer` sweep missed four
unit tests' embedded programs (`\tdefer`, `\ndefer`); they surfaced only in review, once the parser
rejected the old form.  Grep the bare word and triage the hits.

### Be Efficient — Time, Machine Resources, and Tokens

Consider the time and resource efficiency of your actions. E.g., full
conformance and unit-test runs are usually overkill, even more so across
multiple architectures or configurations — run tests locally in a **targeted**
way (the changed packages' unit tests, the relevant conformance subset, the
relevant e2e), and rely on **CI** for comprehensive coverage; trying to run
everything locally wastes time and machine resources.  "The change touches a
shared path" does not make a full run the default: this has bitten — every
commit in a series got full conformance on native aa64 AND LLVM plus subsets
on three more backends, and the user called it "a bit of overkill".  Validate
with the subsets the change can affect, on each backend it reaches; a full run
is for when the user asks, and then on one mode.
Pick each check by what it can CATCH for this change, not by habit.  This bit
(2026-10-30): for a checker cache whose only failure is a missed rejection, the
validation compared compiled IR (which only compiles accepted programs, so it
cannot see a missed error), ran the opaque tests on LLVM and the VM (both share
the checker) and ran irgen's unit tests (irgen sees only accepted programs); the
user asked whether the run was excessive, and it was cut to the gen1 build, the
check / repl tests, one conformance mode, the A/B and hygiene.

A CI sharding change can add cost to EVERY shard; estimate that per-shard cost before making it, and judge the
change by CI's own job times afterwards.  This bit (2026-11-01): test-sharding pkg/binate/check and irgen across
the unit int-int lane's 12 shards made every shard load both packages under the double VM; the shortest shard went
10.8 -> 34.9 min and 8-9 of 12 hit the 45-min cap, against 2 before, and it was reverted.  A local run of one shard
showed only that the split worked, not what it cost the other eleven.
Dropping a lane's skip marker because its tests now pass there is the same kind of change: time them on that lane
first.  It bit (2026-11-07): once bare metal had a bigger test heap I deleted check's `TestDeep` skip there ("all
pass there now"); under QEMU those 81 tests take 29 min locally, on a 30-min lane, and CI timed the lane out once a
later heap increase let them all run.
Skip a check whose answer is already in hand.  It bit again (2026-10-30): after a small bnfmt extension, a
run chained unit tests, two revert checks (one already shown by the previous build's output on the test's
input) and two full corpus comparisons (the second readable from the first's changed-file list); asked
whether it was excessive, about half of it was.
It bit again (2026-11-02): an assembler step's validation script was reused whole for the next step -- a
collision sweep of every existing mnemonic (the change could intercept only `v` / `f` names, and none existed),
three arm32 conformance modes (one hard-float mode was the only user of the changed encoders), four e2e scripts
(one ran the changed path) and fourteen unit-test packages (three held changed code).  Write each step's
validation list afresh from its diff.

Relatedly, consider **token usage and efficiency**: running lots of
subagents/subworkflows is typically less efficient than running a few; tokens
are a precious resource and should be used efficiently (see the batching and
concurrency rules below). Before fanning work out or launching a long run, ask
whether a narrower action gets the same answer.

### Subagent Use: Batch the Work, Cap the Concurrency

Subagents (and workflows) cost tokens, and the user is subject to **session and weekly token limits**. Be mindful of token usage and efficiency whenever you fan work out.

- **Batch, don't atomize.** A subagent should handle a *chunk* of work, not a single item. One subagent per file across 1000 files is NOT reasonable — batch so each subagent handles a sensible chunk (e.g. 10–20 files, or whatever divides the work into a manageable number of agents). Size the chunk so the total agent count stays small, not so that it balloons with the input.
- **Cap concurrency at ~10.** Generally launch **no more than 10 subagents at a time**, and even 10 only for genuinely large tasks. Prefer fewer. Under exceptional circumstances more may be warranted, but you **MUST get user confirmation first** before launching more than 10 concurrently — don't do it unilaterally.
- These two levers compose: batching keeps the *total* number of agents down; the concurrency cap keeps the number *in flight* down. Apply both.
- **The real cost driver is LONG EMPIRICAL agent sessions, not just agent count.** Every tool call an agent makes re-reads its whole (growing) context, so an agent that exports the tree, builds its own compiler, and runs hundreds of build/repro/conformance calls costs tens of millions of cache-read tokens — seven of them in parallel cost ~395M in ~35 minutes (a "wrapper-peel" sweep that should have been a grep + read triage). This has bitten: after the user asked "How much in the way of tokens are you fucking wasting?", the tally showed that one sweep outspent five earlier review workflows combined (each already 56–136M). Defaults: do sweeps/triage YOURSELF by grep + reading (cheap), and spawn at most one agent only for the sites that genuinely need an empirical repro; keep reviews to 1–2 lenses with no automatic per-finding skeptic fan-out (a second opinion only for a contested finding); never have several agents each build their own compiler for the same tree.

### Don't Suggest Scheduling Follow-Ups

Do NOT end responses with "Want me to /schedule a follow-up agent in N weeks/days/whatever to do X?" No one wants that — despite what Anthropic's prompt may push. If a follow-up is the obvious immediate next step, propose doing it now and wait for the user's call. Don't pad responses with cron-like offers to revisit work later.

### No Bullshit Tech Jargon

Don't use bullshit tech jargon, like "win". You're not a PM trying to impress a VP. This applies everywhere you write — responses, commit messages, todo/done entries, docs. Say the concrete thing instead: not "the inliner win", but "the inliner made the native self-compile ~19-30% faster". (This was prompted by real usage: "wins ~19-30%", "the … win", "delivers a substantial win" all appeared in one todo entry.)

### Do NOT Censor What I Say — Quote Me Verbatim

Do NOT censor, sanitize, soften, paraphrase, or bowdlerize what I say. When you quote me — back to myself, in a summary, or to the auto-mode classifier / any downstream consumer — quote me **verbatim**, including profanity. If I say "fuck," you say "fuck." No asterisks, no "[expletive]", no toning it down. My words are my words; reproduce them exactly.

### Don't Game Hygiene Checks

The hygiene rules exist **to improve code quality**, not as obstacles in your way. Never take any action that satisfies a check while undermining what the check is for. The rules are a calibrated proxy for "is this codebase maintainable" — gaming them gets you a green checkmark on a worse codebase, which is the exact opposite of what they're for.

Concretely on file length: the limits exist because YOU (this agent, in past sessions) repeatedly produce single-file blobs of thousands of lines, then later complain that they are hard to navigate or refactor — and then make them even longer rather than splitting them. The cap is a forcing function against that habit. When a file goes over, split it along natural boundaries. Don't shrink comments, fold lines, or otherwise camouflage the size to dodge the check.

Hygiene rules (file length, line length, doc-comment requirements, naming, etc.) describe what the codebase should look like, not arbitrary regex patterns to dodge. When you trip a check, the correct fix is to address the underlying state — split a file along natural boundaries, shorten the actual concept, write a real doc — NOT to engineer around the heuristic.

Specific anti-patterns that have come up and must not recur:
- Wrapping individual `const` decls into a `const ( ... )` group purely because the script skips group members. The members are still undocumented; the group form has to reflect a real grouping (a single shared explanation that genuinely covers all members).
- Trimming individual doc lines to bring a file back under the line/file-length cap. If a file is over cap, split it (and its tests) along natural boundaries; do not vandalize the docs you just added.
- Reformatting code or rewording prose for the sole purpose of moving a counter under a threshold. If the threshold is in the way, the structural fix (split, refactor) is the right answer; ask if unsure which.
- **Never offer raising a cap as an option.**  A file over its length limit is split along a natural boundary
  (a `.bni` at its cap: move a section that belongs elsewhere into a package of its own).  This has bitten
  (2026-11-06): with `pkg/binate/types.bni` at its 1000-line cap, I listed "raise the `.bni` cap" beside a split;
  the user: "Split the file. Stop suggesting raising the fucking caps."

If you find yourself thinking "I just need to shave a few lines so the script passes," stop and ask the user. The check exists because someone decided the property mattered; gaming it silently violates that decision.

### CI Green Is Not a Goal in Itself

CI being green is not a goal in itself. The goal of CI is to **accurately and
completely reflect code correctness** (while doing so efficiently/quickly/etc.).
If a test is passing but not actually testing what's intended, fix the test —
even if it then fails and turns CI red. Fixing a test (or test harness, etc.)
does not change the underlying code correctness; it improves the
accuracy/completeness of the CI results. A red CI that faithfully reports a real
defect is strictly better than a green CI that hides one.

### Take Warnings Seriously

Take warnings seriously, and take action on them as soon as convenient. In all cases, don't make things even worse — a warning is a signal to act, not to ignore. For file lengths specifically, the check is a hard cap with no warn/grace band: a `.bn` over 500 lines, or a `.bni` over 1000, fails immediately on the first offender. There is no warning window to lean on, so keep files well under the cap and split a growing file along natural boundaries before it gets close — do not add to a file that is already near the limit (one sitting right at the cap reds the tree the moment another line lands).

### Comments Stand Alone

Comments should generally "stand alone" and make sense in the current snapshotted tree. Generally, they should not refer to things done in the past, unless it really helps explain something which is surprising/wrong in the current state of the tree; e.g.: "`<X>` because it used to be the case that `<Y>`, even though `<X>` is no longer required." (typically followed by a TODO or similar: "This should be refactored to avoid `<X>`.").

In particular, "breadcrumbs" for when things are moved are not required: if `foo()` is moved to a separate file `foo.bn`, there's no need to leave a comment saying `// foo() was moved to foo.bn` — because in the snapshotted view, `foo.bn` is exactly where one would expect to find `foo()`. Similarly, there's no need to leave `// TestFoo is now in foo_test.bn` — because `foo_test.bn` is exactly where it should be.

On a similar vein, instead of commenting that a change fixes bug X, instead say "Do Y because otherwise Z, which shows up as `<description of X or similar>`." "Fixing" is an action, which makes no sense in a snapshot; instead, explain the subtlety in its own terms.

**Development-progress labels are meaningless in the tree — never put them in code.** Increment / step / phase / milestone tags like `Inc 6`, `Inc 3b`, `step 2`, `phase 4`, `P4`, `v2 part (b)` are ephemeral bookkeeping from a plan doc or a session's task sequence; nobody reading the code in a week — let alone a year — knows or cares what "Inc 6" was. They fail the stand-alone test hard. This has bitten: the within-package inliner's comments were saturated with `Inc 1..6` / `Inc 3a/3b` / `Inc 5a/5b`, which say nothing about what the code does. Describe the mechanism in its own terms instead: not "Inc 3b: clone the pad," but "a single-block non-empty cleanup pad is cloned into the caller and chained into the call-site pad." The same goes for referring to sibling code by its increment ("the Inc 3a machinery") — name what it does ("the empty-pad-reuse path"). Plan docs and `claude-todo.md` MAY use increment labels (they are development-tracking artifacts); code, comments, and durable docs must not. (Commit messages are borderline: prefer describing the change; a bare "Inc 6" in a subject line is nearly as opaque as in code.)

### Repo Text References Durable Docs Only — Never Plans, Todos, or Plan-Internal Content

All durable text in the repos — code comments, doc comments, READMEs, the spec, the guide/overview — must **stand alone** (per "Comments Stand Alone" above) and may reference, at most, **durable docs**: the specification (`docs/spec/`, ideally by stable rule-ID), a released version, a merged commit hash. It must **not** reference development-tracking artifacts — `plan-*.md`, `design-*.md`, `claude-notes.md`, `claude-todo*.md` — nor content that only makes sense inside a plan (increment/phase labels, option letters like "option (b)", "Chunk 2a", adversarial-review verdicts). A reader of the tree has none of that context: plans move, get archived, and die; the spec and the code are what remain. Explain the reasoning in the text's own terms rather than citing where it was decided.

Exceptions:
- **Clearly-labeled, temporary `// TODO:` comments** may point at a todo entry or plan — they are explicitly ephemeral bookkeeping that dies with the work.
- **`explorations/` artifacts referencing each other** — plans, todos, and notes are development-tracking artifacts and freely cross-reference (including increment labels).
- **Two implementation "specs" treated as normative until rehomed**: `explorations/ir-backend-guidelines.md` and `explorations/pkg-layout-spec.md` (rehoming tracked in `claude-todo.md`).
- **Commit messages**: prefer a self-contained description of the change; a plan reference is acceptable supporting context, never a substitute for saying what changed.

This generalizes two in-effect efforts: the spec self-containedness sweep (the spec references `explorations/` only in clearly-marked provenance headers) and the code-comment sweep stripping `plan-*.md`/`design-*.md`/notes pointers.

### Don't Reference Non-Visible Work Branches or Artifacts

Documentation, todos, plan docs, comments, and commit messages must **not** refer to work branches or other artifacts that are not generally visible — e.g. a local `work-2` / `temp-binate-N` branch, an un-pushed commit, or anything not on `main` / not published to GitHub. Such references are meaningless (and often misleading) to anyone reading outside the authoring session: the branch may be renamed, deleted, rebased away, or simply never visible to them. This has bitten — a `claude-todo.md` entry said some packages "live on the `work-2` branch, NOT main," which was both non-actionable for any other reader and already stale (the packages had since landed on main).

Refer instead to durable, visible things: `main`, a merged commit hash, a released version (`bnc-0.0.x`), a published plan/spec doc (subject to "Repo Text References Durable Docs Only" above — code and durable docs cite the spec, not plans), or the current state of a tracked file. If work is genuinely in-flight on a branch, describe it by its landed/visible artifacts or say "not yet landed" rather than naming the private branch.
It bit twice (2026-11-05) in a self-drive batch: todo notes written while the batch's commits were still on
the work branch cited their hashes (a measurement's build, a fix's).  Until a commit lands, name the change, not
its hash.

### What Belongs in the Todo File vs the Done File

`explorations/claude-todo.md` holds ONLY active, actionable work — things still to be done, with the context needed to do them. Anything finished, or decided-not-to-do (won't-fix / retired / superseded), belongs in `explorations/claude-todo-done.md`, not the todo file. If an entry's remaining content is just history, a superseded status, or a "for the record" note, it's done — move it. A done entry can and should record how/why something was resolved or declined (with the landed commit), so nothing is lost by moving it.

The one nuance is larger, multi-step todos: keep only the still-open steps in the todo file, and move each sub-piece to the done file as it lands (rather than waiting for the whole thing), so the entry shrinks to just what's left.

Work deliberately deferred past the current milestone goes in `explorations/claude-todo-v2.md` (v2 / post-1.0), not the active todo file — keep the active todo focused on the current milestone.

**Read a file BEFORE opening it for writing — `open(p, 'w').write(new + open(p).read())` truncates `p` first and
prepends to nothing (this HAS bitten).**  A script prepending done entries that way wiped `claude-todo-done.md`
(27,863 lines) and the chained `diff --stat && commit && push` published it; it was restored from `HEAD~1` a
minute later.  Read into a variable first, then write.  It applies to every file, not only the todo files: it bit again
(2026-10-15) appending lines to a conformance `.expected` file, which came out with only the appended lines.  And READ the `--stat` before the commit runs: a chain
that prints `27863 -` and commits anyway gates nothing — when a scripted edit's expected line counts are known,
assert them in the script (or check `git diff --numstat`) before the commit.
It bit again (2026-11-28) the same way, in a one-off script appending a test's new lines to its `.expected`
(`open(E, 'w').write(open(E).read() + new)`); only the test's next run, which found 22 lines missing, showed it.
Write such an append as `old = open(E).read()` on one line and the write on the next.

**When removing an entry by position (scripted edit), end the cut at the next heading of ANY level, and check the diff before committing.** This has bitten: a script that cut an entry "up to the next `### `" also swept away the `## Performance` section header and its how-to-measure intro that sat between the entry and the next `###` — pushed, and only noticed several commits later. Stop at the first line starting with `#` of any level, then read `git diff` to confirm only the intended entry is gone.
A line of a body can start with `#` too -- a wrapped `#[build(...)]` -- so test for a heading as `#` marks and a
space (`re.match(r'#{1,6} ', line)`), and wrap new text so no line of it starts with `#`.  This bit (2026-11-20): a
cut stopped at a body line starting `` #[x] // c` ``, and only a numstat that came out too small showed it.

**Insert a new entry just before a heading, never right after a line you matched inside another entry** — an entry's
text can continue past its last bullet.  This has bitten (2026-10-30): a new entry went in right after the slow-lane
entry's last bullet, which split off that entry's closing "Options (decision needed)" paragraph; it sat under the new
heading until the new entry was moved to done.  Insert before the next heading that follows the entry you append after.

### Claim a Todo Before Working It — Mark It In-Progress and Push FIRST

Before starting work on ANY todo entry — whether you're picking one up, the user assigns you one, or you just raised one and the user says "fix it now" — **mark that entry claimed/in-progress in `explorations/claude-todo.md` and commit+push it BEFORE writing any fix code.** `explorations/` is a shared checkout across concurrent worker sessions, and an unclaimed OPEN entry is an open invitation for another session to grab the same bug. The claim is the ONLY signal other sessions have that you're on it.

This has bitten: I raised the arm32 hard-float "fixed float in a variadic `__c_call` rides VFP" MAJOR bug as `🔴 OPEN`, the user said "fix it now," and I went straight into the fix without claiming it. ~13 seconds after my code commit a concurrent session claimed and independently fixed the exact same bug (identical `callIsVariadic` approach) — fully duplicated work, and theirs landed first. Marking the entry `🟡 IN PROGRESS (claimed <date>, work-N/session)` and pushing it the moment I took the task would have prevented the whole collision.
It bit again (2026-10-07) in a self-drive batch: while a validation run held the worktree, I drafted the
next bug's fix and tests in the scratchpad, which did not feel like "starting work", then applied and
committed it — and claimed the entry only afterwards.  Investigating a candidate is fine unclaimed;
the first line of a fix, in the scratchpad or anywhere, comes after the claim is pushed.
It bit a third time (2026-10-16), the same way: with several bugs pipelined, each drafted as a scratchpad
apply-script while a run held the worktree, the draft for one bug was written, applied and committed before
its claim.  Make the claim the first step of picking the next bug, before reading its code closely enough to
draft anything.
It bit a fourth time (2026-11-10): asked to "investigate" a regression after a related change, I found its cause
while validating that change and wrote the fix into the same work, claiming the entry only after both were
committed.  When an investigation turns into a fix, push the claim before the fix's first line.
It bit a fifth time (2026-11-14): a review found a regression in my commit, and its fix -- always give a var's
type room for ` =` -- was word for word an open, unclaimed entry's; I found the entry only after writing the fix.
Before fixing a review finding, grep the todo file for its area, as for a new bug, and claim what matches.
It bit a sixth time (2026-12-11): a review of my own unlanded change found a false cycle through a generic
alias's instance at a `len` head, and I fixed it in the same commit (`genericTypeDeclIn` taking aliases) with no
search of the todo file, where temp-5 had claimed that bug that morning and committed the same line; only the
validation run's two expected-fail tests for it showed the overlap.  A finding in my own change is a bug like any
other: grep the todo file for its area before the fix's first line.
It bit a seventh time (2026-12-12): a review's IR-gen panic in my own unlanded change was traced and its fix written
and under test before any search; an unclaimed MAJOR entry filed from a review of the same batch the day before had
the same root cause (an instance formed over a stand-in type parameter, kept), and turned up only while filing an
unrelated note.  Trace the cause, then grep the todo for the cause's words, then claim, then write the fix.

The discipline (mirrors the "claim to avoid assignment conflicts" note the user gives per-task): the instant a task becomes yours, (1) edit its todo entry to in-progress with a claim marker, (2) `git -C explorations commit` + `push` that edit immediately (per the shared-checkout rule), THEN (3) start the work. Do not batch the claim with the fix; the claim must be visible to other sessions before you sink time into code. "Fix X" / "go ahead" / "take that on" all mean claim-then-fix, not fix-then-maybe-update-status.

**Your worktree's claims are yours: account for every one before saying what is open.**  This has bitten
(2026-11-25): asked what was still open from a long session, I listed three IN PROGRESS entries claimed by work-3
(the CI slow lanes, the Ubuntu 26.04 runner, native DWARF) as older than the session.  They were the same
session's, from before its context was summarized; two ended in "confirm on CI's next runs", and nobody had.
Before reporting what is open, grep the todo file for every IN PROGRESS entry claimed by your work-N and check each
one's state (CI, its plan doc): a summarized session has forgotten them, not finished them.

### Learning From Mistakes

Whenever you make a mistake (rejected edit, wrong assumption, incorrect behavior, etc.), update this CLAUDE.md file with a note or instruction that prevents the same mistake in future conversations.

### Bug Discovery Protocol

Whenever you discover a bug (whether or not you fix it immediately):
1. **Add a test**: conformance test if it's a runtime behavior issue, unit test if it's an IR/codegen/type issue.
2. **Mark it as failing**: add an `.xfail.<mode>` file for each mode where it fails (with a one-line description), or mark the unit test as expected-fail.
3. **Add a TODO**: describe the bug, root cause (if known), and which test covers it in `explorations/claude-todo.md`.

This ensures bugs are tracked, reproducible, and visible — even if the fix is deferred.

**Before adding a todo entry, search `claude-todo.md` for the same area — the file, function and symptom —
not just the exact wording.**  An entry may already cover it (often claimed by another session).  This has
bitten: a review turned up the x86-64 `[rbx - 8 + 4]` displacement bug, and I logged it as a new CRITICAL
entry and later fixed it, while an entry claimed by another session eleven days earlier ("`emitModRM`
addresses the wrong location … `[base+idx*scale+disp]` misparsed") already listed it and most of what the fix
covered.  `grep -n 'emitModRM\|x64.*parser\|<function>' claude-todo.md` first; extend or reference an
existing entry (and check its claim) instead of opening a duplicate.
It bit again (2026-12-11): a `len` head's false cycle (`[sizeof(T)]U` taking one type argument's layout) was filed
as a new entry while another session's in-progress entry covered the same program; the only search made was for the
function names the trace showed.  Grep for the symptom's words too (here `layout`, `false cycle`) and read each
hit's first paragraph before filing.

**A regression test must be seen to PASS with the fix, not only to fail without it.**  This has bitten:
a conformance test for three code paths was run against the pre-fix build (all three failed, as
intended) and committed with the fix without ever being run against the fixed build — one path (a
deferred call, decided by a pre-pass that runs before the function's locals exist) was still broken,
and only the next validation run caught it.  Run every new test on the fixed build before committing
it, and isolate per-path variants the same way in both directions.
It bit again (2026-12-18) through an edit made after the test's last passing run: a form added to a
table-driven test was run only in revert checks, each of which failed as expected, and the batch's full
suite failed on it -- its source went fifth into the sources list and its message last into the messages
list.  Run the test with the whole fix after every edit to it, before its revert checks, and add a
table's entry to each of its parallel lists at the same index.
It bit again (2026-12-21): a review round's new part of a test took its expected error from the reviewer's
whole-build probe; the test loads the `.bni` alone, which reports none, and the batch-end run failed on it.  A
reviewer's output comes from the reviewer's setup: run the part in the test's own before the validation run.

**Revert-check each site a fix changes, not only the fix as a whole.**  A changed site that no test fails
without is untested or does nothing.  This bit (2026-12-08): a cascade fix changed a dozen guards, and its
message listed `len`'s constant value among them; a landing rebase moved that function, and the ported line's
revert check passed -- the function strips a type's wrappers and tests for the error type a few lines later, so
the change had never done anything.  Revert each changed guard alone before the message claims it.
It bit again (2026-12-09) in a landing rebase's conflict resolution: a new `.bni` test of an error naming an
instance took its program from the `.bn` twin's test, whose generic's signature reads no constant, so the
generic was defined before the `len` head was read and the changed path never ran; the revert check passed.
A test of a path taken only in one state (a generic not defined yet) builds that state: see the path run (a
breakpoint, a probe) before a test or a message relies on it.
It bit the other way (2026-12-16): a revert check ran a hand-picked list of tests, none failed without the
retry of a method copy that waited, and I dropped the retry as untested; three of the package's own tests and
four conformance tests failed without it in the next full run.  A site is untested only when the whole
package's tests pass without it: a revert check that decides a site's fate runs the package's full suite.
It bit again the same day: a by-name-walk flag keeping an instance behind a pointer from reading its type
arguments' layouts ahead read NOT CAUGHT against the change's own tests and was deleted; 27 checker tests and
8 conformance tests failed at the batch's validation.  Probes run to back such a removal are no better: all of
mine declared the type argument before the instance, the one order in which nothing goes wrong.
It bit again (2026-12-29), from probes: three sites of a fix read NOT CAUGHT against nineteen probe forms in every
order and were removed.  One was hasVisibleField's check for a field of an instance being built, and its doc names
the rule it keeps -- a field takes precedence over a same-named method -- but no form had a method of the field's
name.  Without it `const K = 16 + len(bw.g(1))` took the method's `[5]int8` over the field's `[3]int8`: a wrong
constant, no error.  A probe that backs a removal includes the forms the site's own doc names.
It bit again from the same removal: the two `len` head reads of an instance's field (fieldHead,
fieldHeadBase) went with it, on probes whose fields read nothing back, so reading a field along its
chain and in full never differed; a review's `a [3][len(V)]X` (an element reading the variable) was a
false cycle in every order.  Before removing a site that decides how much of a type is read, probe a
type whose inner parts read back.
It bit the other way (2026-12-31), in reports to the user: a site was said to have a test, from what its
probe was written to show, and the probe's revert run showed no difference; and a new report over
`<error>` was called a cascade to suppress, from a comparison with main, when its type was past the limit
whatever the mistake stood for.  Say a site is caught only after its revert run, and call an error a cascade
only when the mistake decides it.

**A test's setup check that expects an error must check WHICH error.**  This bit (2026-11-30): a test meant to undo
an impl that failed its coverage check asserted only that some error was reported; the prompt rejects every impl on a
generic type before checking it ("impl declarations on a generic type are not supported at the prompt"), so the setup
passed on that error, the test failed later, and its revert check showed nothing.  Match the expected message, and
before driving a construct through the prompt, check that the prompt accepts it.
It bit the other way (2026-12-08): a test expected `var x int = B`, typed after a rejected const group was undone,
to report `undefined: B` -- a reviewer's suggestion, put into the test unchecked -- and failed in the validation
run: at the prompt a declaration naming an unbound name parks as a forward reference and reports nothing.  Check
that a name is unbound there with `pendingMissing`, and check a reviewer's claim about the prompt before a test
relies on it.
It bit again (2026-12-09): a review compared a change with the release (bnc-0.0.17) and credited it with a variable
form that now compiled and with a frame's undo that a new test would catch.  Both went into tests and the commit
message, and the revert check passed with the change taken out: main had already fixed the variable form, and a
later pass reported the test's error anyway.  A difference from the release is not the change's own -- revert-check
a reviewer's claim against the change's parent before a test or a message relies on it.

**When tests' cases move into another test, check each old case off against the new one.**  This bit (2026-11-14):
merging two removed tests' cases into one new test dropped a case (`same(a, __c_global(...))`) and a comment from
another, and the commit message said the cases had all moved; a review found it.

**A revert check's edit must stop the run when it does not apply.**  This has bitten (2026-10-20): the
script removing the fix's call asserted its text occurred once, but the text also occurred one tab deeper
in the helper's own recursive call, so the assert failed — and the script's next line ran the tests on the
UNMODIFIED tree, which passed, reading as "the test does not need the fix".  Chain the test run after the
edit with `&&` (or `set -e`), print that the edit applied, and match a span unique to the site (the call
with the line after it).

**A check's failure message must never be empty — `return fail(x.ErrorMsg)` PASSES when no error happened.**
A `testing.TestResult` is a string and "" is a pass, so a check that expects an error and reports the error text
reports nothing when the error is missing.  This has bitten (2026-10-30): asm/parse's
TestParseLineStrayCharacterIsFatal (`if !x.HasError || … { return fail(x.ErrorMsg) }`) stayed green after `;`
became a separator on x86-64 and the line assembled; only a review's probe showed the test was failing.  Prefix
the message with what was checked (`fail(buf.Concat("x64: ", x.ErrorMsg))`).
`buf.Concat` takes exactly two arguments: read a helper's signature in its `.bni` before building a
test's message with it.  A four-argument call, written as if it were variadic, failed the check package's
unit-test build and hygiene's lint (2026-10-31), and cost a validation round.
The same holds for a struct's fields: a checker helper peeling a pointer type expression read `te.Elem`,
and `ast.TypeExpr` holds the inner type in `Base`; the gen1 build failed on `undefined: Elem` (2026-12-08).
Read the struct in its `.bni` before using a field you have not used before.
A test package's helpers are its own: one package's tests may define `fail` or `emitsExactly` and a
sibling's not.  It bit (2026-12-03): a new asm/x64/sys test called `fail(...)`, which x64's and avx's tests
define and sys's do not (they build failures with `buf.Concat`), and the package failed to compile in the
validation run.  Grep the package's `_test.bn` files for a helper before a new test uses it.

**A conformance test imports only `pkg/builtins/*` (and its own fixtures): print with `pkg/builtins/testing`'s
`Println`, never `pkg/std/fmt`.**  Hygiene's `conformance-imports` check rejects anything else, and only
hygiene sees it: the test passes in every mode.  This bit (2026-12-18): a new test printed with `fmt.Println`,
and hygiene failed at the end of a batch's validation run.

**A conformance test's checks must fit a 32-bit `int` — `int` is 32 bits on arm32.**  This has bitten: a
test packed seven two-digit values into one `int` (`seen = seen * 100 + v`, 14 digits); it passed on every
64-bit mode and failed on both native arm32 modes with the value wrapped mod 2^32.  Keep a packed accumulator
under 2^31 (at most four two-digit values), or record values in an array and print them one per line.
A program that reads a size -- `sizeof` of a pointer, an `int` or a type holding one -- depends on the target the
same way: run its test on an arm32 mode before landing.  It bit (2026-12-29): two generics conformance tests and a
check unit test put such a size into a constraint's array length and gave an impl for the 64-bit size only, and
every arm32 lane was red from their landing (binate `17cc2169e`) until a reading of CI for job times, two days on.

**A deep test releases its structure a link at a time -- and drops every other holder of the links first.**  This bit
(2026-11-04): a unit test released its 200,000-link type chain link by link, but its visited sets (`typeVisits`
locals that had entered every link) still held them all, and when they went out of scope at the test's return the
links were freed in table order, each free nesting into the next -- SIGSEGV.  Keep such holders in a helper that
returns before the release.

### Memory Management: Never Leak

The compiler must NEVER generate code that leaks memory. If a managed allocation is created, it must eventually be RefDec'd. The only acceptable "leaks" are user-created reference cycles (which are user error — Binate uses refcounting, not GC).

If user code creates a use-after-free (e.g., storing a temporary's raw slice in a variable and using it after the statement), that is **user error**, not a compiler bug. The compiler should not suppress RefDec to prevent UAF — that trades a detectable crash for a silent leak, which is worse.

Concretely: `consumeTemp` should only be used when ownership genuinely transfers (e.g., `var x @T = make(T)` — the variable owns it). It must NOT be used to "borrow" backing for raw slices — the temp stays in cleanup and gets RefDec'd at end of statement.

**Never propose hidden RefInc/RefDec to make a pattern "safe".** Refcount operations are determined by the source (copies acquire, destroys release); the compiler does not insert extra acquire/release pairs to keep something alive that the program's own references don't. This has bitten: `f(s, g())` where `g` reassigns `s` frees the borrowed `s` mid-expression, and I recommended having the compiler take a reference whenever a later operand contains a call — a hidden RefInc/RefDec that is also needlessly expensive most of the time (the later call usually doesn't touch the earlier value). The user: "That's a hidden refinc/refdec, which we don't like. Remember that Binate IS NOT FUCKING GO. STOP TRYING TO FUCKING MAKE IT SO." The Binate answer to such a pattern is to spec it as undefined behavior (user error), possibly with a `bnlint` check — not to buy Go-style safety with invisible runtime cost.

**"NEVER leak" is absolute — a leak's rarity or trigger does NOT downgrade it.** Do
NOT classify a genuine leak as "MINOR / degenerate trigger / acceptable for now,"
and do NOT propose deferring one to v2/post-1.0 on those grounds. The severity of
a *leak* is not up for negotiation: it must be root-caused and fixed. (This
bit: a moved-arg-on-stack-overflow leak was framed as MINOR and a v2 deferral was
floated — wrong. The correct response is to fix it, and if the fix reveals a
broader gap — e.g. that recoverable stack-overflow is only checked at `pushFrame`
while most `vm.SP` temp-growth points are unchecked and would SILENTLY CORRUPT on
overflow — fix that properly too; silent memory corruption is worse than a leak,
never a reason to defer either.) When a fix looks big, surface the *scope* for a
decision on HOW/WHEN — never propose tolerating the leak itself.

### Git

Since the repos are sibling directories (not a monorepo), use `git -C <path>` rather than `cd <path> && git ...`. For example: `git -C bootstrap status`, `git -C explorations push`.

**`-C` EVERY git command — never let one rely on the shell's persistent cwd (this HAS bitten, nearly badly).** A multi-command Bash line intended for `docs` ran with the cwd still at `~/binate/binate` (the MAIN CHECKOUT) left over from an earlier command: every `git add`/`commit` in the chain failed on pathspec, but the trailing bare `git push` still executed — in the main checkout, the exact operation the rules forbid — and was harmless only because local main happened to be in sync with origin (had a concurrent worker had committed-but-unpushed work there, it would have been published). Two disciplines follow: (1) every `git` invocation names its repo explicitly with `-C <path>` — especially the LAST command of a `&&`/`;` chain; (2) never leave a repo-mutating command (`push`, `commit`, `reset`) positioned to run after earlier commands in the same line have failed — a `;`-separated `push` runs regardless of the failures before it. When a chain's adds/commits fail, the line must have nothing left in it that can still mutate a repo. This applies equally to a **python/edit-script heredoc followed by git commands in the same Bash invocation** — newline-separated commands run regardless of the script's failure, so a failed edit script still gets its "edits" committed/pushed (this HAS bitten: an assert-failing edit script was followed by `git mv && commit && push`, publishing a commit whose message described edits it didn't contain). Run the edit script in its own invocation, READ its result, then commit in a later one.  It bit again (2026-10-05) with a LOCAL `commit --amend -F <message file>`: the script rewriting the message file failed its assertion, and the amend on the line after the heredoc ran anyway with the unrewritten message — a heredoc ends a command, and the next line is NOT chained to it, whatever the line before the heredoc ended with.  It bit a third time (2026-10-15) resolving a cherry-pick conflict: the resolve script's own "no markers left" check matched `=======` as a SUBSTRING — every `// ======` comment banner — so it stopped before writing, and the `git add && cherry-pick --continue` on the next line committed the conflict markers.  Check for markers as whole LINES (`<<<<<<<…`, a bare `=======`, `>>>>>>>…`), and run `git add` / `--continue` in a later invocation, after reading that the script wrote.
It bit a fourth time (2026-10-23) through PARALLEL tool calls: a commit-message rewrite script and the `commit
--amend -F` that used its output were sent in one message; the script's assertion failed, and the amend ran anyway
with the unrewritten message.  Tool calls sent together run regardless of each other's results, so a call that
depends on another's success goes in a later message, after reading that result.
It nearly bit again (2026-11-28): a fix to a todo-filing script and the run of that script, chained to its commit
and push, went in one message; the fix happened to finish first.  An edit to a script and its run are two messages.
It nearly bit again (2026-12-03): a script correcting a commit message and the `git commit -F` reading that message
went in one message; the correction happened to land first.  A commit reads its message file: send it after.
It bit (2026-12-14): a Write of a squash's message file and the `reset --soft && commit -F` went in one message;
the Write was refused (the file had changed since it was last read), and the squash took the old message.  A
second amend fixed it.
It nearly bit again (2026-12-03) as a race: a script appending tests to a file and a script rewriting that
file's expected outputs were sent in one message; each reads the whole file and writes it back, so the later
write could have dropped the other's edit (the append happened to finish first).  Two scripts that write one
file go in separate messages.
It nearly bit twice more (2026-12-21): a test run sent beside the script writing the test (the script stopped
on a line check, and the run tested nothing), and a review agent sent beside the Write of its brief (the Write
finished first).  A call that reads what another call writes goes in the next message.
It bit a fifth time (2026-10-27): one heredoc script edited a source file, then failed its check on a second
file (a scratchpad test draft), and the apply script on the line after the heredoc wrote the tests from the
unupdated draft.  A script that edits several files checks every edit before writing any of them.
It bit a seventh time (2026-11-10): a heredoc edit script was followed, on the next line, by `git add && git commit`
for a local WIP commit; the script's assertion failed (an anchor missed its line's `for` prefix) and the commit ran
with only the new file.  A local commit is no exception: the commit goes in the next tool call.
It bit a sixth time (2026-11-07): an edit script wrote its first file, then stopped on an edit of the second
whose text bnfmt had re-wrapped.  Collect every file's edits in memory, assert them all, then write them all.
It bit again (2026-12-07), in an inline fix of a source file and its test: the script wrote the source, then its
assertion on the test's line failed -- bnfmt had wrapped that line -- and the edit stood half applied.  The
multi-file edit scripts of that day asserted first; a two-file quick fix needs it as much.
It bit again (2026-12-27): a two-file test edit wrote the first file, then its width check, run over both
files only after that write, stopped on the first file's own new line, so the second edit never went in;
a `bnfmt -w` after it on a `;` then reformatted the half-made draft.  Check every file's new text, widths
included, before the first write.
It bit again (2026-11-30) at the write itself: a script making two new packages wrote ten files, then failed to
open `x64/atomic/atomic.bn` (its directory did not exist yet), and the ten had to be restored from HEAD.  Create
each new directory before the first write, and have the dry run check that every file's directory exists or is
one the script creates.
It bit an eighth time (2026-11-16): a heredoc rewriting a commit message stopped on its own line-length check, and the
`commit --amend -F` on the line after it amended with the old message.  The amend goes in the next tool call, after
reading that the script wrote.
It bit a ninth time (2026-11-18), the same way, with a squash: the message script stopped on its length check, and the
`reset --soft` and `commit --amend -F` on the lines after the heredoc squashed with the old message.
It bit a tenth time (2026-11-23): a heredoc rewrapping a comment stopped on its anchor, and the `bnfmt --check &&
git add && git commit` on the line after it committed the unfixed file (a local WIP commit, fixed by a fixup).
It bit a tenth time (2026-11-22): a test edit's old text occurred twice (another test shares the lines), its
assertion failed, and both the `commit --amend` on the next line and a validation run sent in the same message went
ahead -- the run checked the unedited test and had to be stopped.  Count an anchor (`grep -c`) before writing the
script, and send the commit and the run only after reading that the edit applied.
It bit again (2026-12-07), mid-rebase: a heredoc fixing a stopped commit's message failed its width check,
and the `commit --amend -F` and `rebase --continue` on the line after it rewrote the commit with the old
message; a second reword fixed it.  A rebase stop is no exception: amend and continue in the next call.
It bit again (2026-12-08): an inline heredoc regenerating a test stopped on its first statement (an `exec` of
another script's header had rebound its path), and the `bnfmt --check && git add && git commit` on the line after
it committed a fixup without the test.  A local fixup is no exception: the edit is a script file, the commit the
next call.
It nearly bit again (2026-12-11): a heredoc fixing a paragraph file for a todo note failed its width check, and the
`pull && note.py --write && add && commit && push` on the line after it ran -- stopped only by the note script's own
width check, before writing.  A fix to a script's input and the script's run are two calls.
It nearly bit again (2026-12-21): an inline heredoc fixing a doc comment, then `git add && git commit` (a
local fixup) on the line after it; the script succeeded.  An inline edit and its commit are two calls too.

**A command meant to LOOK must contain nothing that DELETES.**  This has bitten: a line written to list my
saved branches (`git branch --list …`) also carried a `git branch -D <saved-draft-branch>` — the deletion
ran, removing the only ref to an unlanded draft (recovered from the commit hash, which happened to be in
the transcript).  Never put `branch -D`, `reset --hard`, `clean`, `rm -rf` or `stash drop` into a status /
listing / verification line; a destructive command gets its own invocation, written on purpose, after
reading what it will remove.
It bit again (2026-11-10) with a command that MUTATES: looking into why a landing's cherry-pick had failed, a
status line in the main checkout also carried `git cherry-pick --no-commit <c>`, which staged the change on
local main.  (Its tree matched the approved commit's, so it was committed with `commit -C <c>` and pushed as
the landing.)  A look line holds only reads -- no `cherry-pick`, `commit`, `reset`, `checkout` or `push`.

**Never `rm -rf` a path computed from a command's output without checking it is the path you expect.**  This
has bitten (2026-10-29): a validation script took the test binary's path as the last line of `bnc --test`'s
output (`tb=$(... | tail -1)`) and cleaned up with `rm -rf "$(dirname "$tb")"`; when the test failed to compile,
that line was the error, `.../pkg/binate/ir/gen_struct_index_test.bn:13:12: cannot assign ...`, so the `rm`
deleted the worktree's `pkg/binate/ir` (every file was committed, so `git checkout HEAD -- pkg/binate/ir`
restored it, but the rest of the run measured a broken tree).  Check the path before removing anything under
it -- `[ -x "$tb" ] && case "$tb" in /tmp/binate_*/test_bin) rm -rf "$(dirname "$tb")" ;; esac` -- and check
that a step's output is what it should be before the next step uses it.

**Quote the heredoc delimiter (`<<'EOF'`) whenever its body is text rather than shell.**  An unquoted
`<<EOF` expands `$VAR`, and it also runs every backticked span as a command.  This has bitten (2026-10-17): a
python script fed through `<<EOF` (to interpolate `$S`) held commit-message text with `` `var panic =
say` `` in it, so the shell ran macOS `say` (text-to-speech, reading stdin) and the tool call hung until it was
stopped.  Hard-code paths in the script, or pass them as arguments, and quote the delimiter.
A heredoc ends at the first line equal to its delimiter, wherever it is -- a script whose own text
writes a shell heredoc ends the outer one at its first `EOF` line.  This nearly bit (2026-12-08): a
`python3 - <<'EOF'` edit script inserting `cat > ... <<'EOF'` blocks into an e2e script ended at
the inner `EOF`; zsh then hit a parse error in the rest, so no line ran as a command (they would
have written files under an unset `$TMP`).  Write such a script with the Write tool and run the
file, or give the outer heredoc a delimiter its text cannot hold.

**Text one script splices into another script's string literal loses a level of escaping at each non-raw
string it passes through.**  This bit (2026-11-22): a unit test's `\\n` went through an inline python patch of an
apply script and came out as real newlines inside a Binate string literal; `bnfmt --check` caught it.  Patch the
target file directly, or use raw strings (`r'''...'''`) at every level, and check the result before using it.

**Copy commit hashes from git output — never type one from memory.** A hash written into a doc, todo or
commit message must be pasted from a `git log` / `git rev-parse` result you just read. This has nearly bitten:
a plan-doc update was drafted citing a made-up hash for the ab.py page-cache change (the real one was
`2f841226d`), caught only on re-reading the diff before committing. After writing a hash, grep the edit for it
and check it against `git log`.

**Wrap a commit message's body at 72 columns -- `git commit -m "<paragraph>"` takes it as one line.**  This bit
(2026-12-25): a docs spec commit's body went in through a second `-m` as a single 316-column line and was pushed.
Write the message to a file, check its widths (`awk 'length > 72'`), and commit with `-F`.

### Don't Routinely Bump Workspace Submodule Pointers

Each submodule is an independent repo, pushed on its own — that push is the source of truth. The workspace repo's recorded submodule pointers are allowed to lag; don't commit a workspace pointer-bump after every submodule change. Update them only occasionally (in batches) or when explicitly asked (e.g. "bump the submodule hashes"). When you do bump, only record commits that are already pushed to the submodule's origin.

### Never Use Git Stash

Do NOT use `git stash` — it constantly leads to lost work. Instead, create a temporary branch and commit your changes there.

### A Scripted Reorder Takes Its Upstream From Current Main, Never a Remembered Hash

To reorder unlanded commits non-interactively (`GIT_SEQUENCE_EDITOR=<sed script> git rebase -i <upstream>`),
pass the CURRENT fetched local main (`FETCH_HEAD` right after `git fetch ~/binate/binate main`, or `git
merge-base HEAD FETCH_HEAD`) as `<upstream>`, and print the todo list's commits (`git log --oneline
<upstream>..HEAD`) before running it.  This has bitten: I passed a hash from before my last landing, so the
todo list also held a commit already on main, and the position-based sed moved THAT commit to the top of the
branch — rewriting a landed commit into a new one.  It was recoverable only because the tree was clean and the
pre-rebase head was in the reflog (`git reset --hard <old head>`, then redo the reorder on the right base); a
sed script that picks commits by position silently does the wrong thing when the list is not the one you
expected.  After any scripted rebase, `git diff <pre-rebase head> HEAD` must be empty when you only reordered.
**A `reset --soft` squash goes to the commits' own base, never to a freshly fetched main.**  `reset --soft
FETCH_HEAD` keeps the work tree, so when main has moved the squashed commit carries the old base's tree and
undoes every upstream commit since.  This nearly bit (2026-11-03): a squash right after a fetch reset onto the new
main; `git diff <pre-squash head> HEAD` came out empty, which looked right and was the sign of the damage.  Squash
onto `git merge-base HEAD FETCH_HEAD`, then rebase onto FETCH_HEAD, and check that the result differs from the
pre-squash head by exactly upstream's files.
A sequence-editor script that picks todo lines by subject must read them as git writes them here: `pick <hash> #
<subject>`.  One that split off `<subject>` matched nothing (2026-11-06); it exited non-zero, so the rebase did not
start -- make such a script fail when it matches fewer lines than it expects, as that one did.

### Resolving a Both-Sides-Append Conflict: Re-Check the Shared Last Line

When two sides each append a block to the end of a file, git keeps the lines both
sides share — typically the closing `}` of the last function they both follow — OUTSIDE
the conflict markers, so gluing the two sides together ("keep both") can leave one
side's function without its `}` and the shared `}` stranded after the other.  This has
bitten: a `check_builtin_test.bn` resolution dropped a closing brace, and the package
stopped parsing; it was caught only by the post-resolution unit-test run.  After such a
resolution, diff the file's leading part against the other side's version
(`diff <(git show <other>:<file>) <(head -n N <file>)`) and build or test the package
before continuing — a conflict resolution is new code, and it needs the same checks.
Two sides that each add a case to one test script can also pick the same name for what the case
writes.  This bit (2026-12-08): an e2e script's new narrow-argument case and upstream's new wide-call
case both wrote `$TMP/prog7.bn`; the rebase merged them, and the later program overwrote the earlier,
so the wide-call case ran the narrow one's program and failed.  After such a merge, list the files,
test names and numbers each side's cases write, and run the script.

### Don't Leave Backup Branches Behind

Work on your assigned branch (e.g. `work-2`); a rebase, squash or reword does not need a backup branch, because the reflog (`git reflog work-2`) already keeps the pre-rewrite commits. If you do make a branch to save work, delete it the moment its content lands or is superseded. This has bitten: nine `work-2-prerebase*` / `-presquash*` / `-prereword*` snapshots of one landed batch (plus a stale `-perop-checkpoint` from an earlier session) piled up in the shared repo, where every session's `git branch` shows them as garbage.

**Work the user decides not to land is ARCHIVED on a branch, never dropped.**  A backup branch is noise; a
decision not to land is not the same thing.  When a committed but unlanded change is abandoned (the user picks
another option, a review shows it is wrong), first put it on a descriptive branch with the date —
`git -C <wt> branch archive/20261014-asm-got-slot-addends-on-elf <commit>` — then move the work branch off it.
Do not reset it away and rely on the reflog (it expires, and no one else can find it there).  This has
bitten: after the user chose to keep rejecting GOT addends, I tried to `reset --hard` the unlanded commit away;
the user: "you're not supposed to just drop work. Probably you should "archive" the work on a branch
(descriptively named, with today's date, e.g., 20261014)".

### Stay Close to Main

When working in a branch (as one typically does), work as close to upstream (main) as possible. Typically, this entails frequent resynching/rebasing, working with small commits that are cherry-picked to main as soon as possible. (This also means that you should structure work so that each commit is self-contained and keeps everything green.)

Concretely: avoid having multiple commits on your work branch that aren't on main, unless there's a particularly good reason to (e.g., a larger exploratory project where it's unclear whether the commits should ever land on main, or work that genuinely needs to be staged in a sequence the user has agreed to). The default cadence is: commit on the branch, cherry-pick to main, resync — then start the next piece. Don't accumulate a stack of unmerged commits "for later."

**"Waiting on landing" is NOT a reason to start the next piece on top — this has bitten.** The float struct-field fold work stacked NINE unlanded commits on the work branch (three backend commits, two rounds of review follow-ups, then an unrelated bug fix, a CI change, and a new optimization) because each time a landing was pending (review running, approval pending, a cherry-pick blocked by a permission denial) the next task was started on top instead of getting the ready commit onto main first. The user's words: "YOU ARE NOT SUPPOSED TO BE FUCKING ACCUMULATING SO MANY COMMITS ON YOUR WORK BRANCH." The discipline: when a commit is ready (reviewed, validated), get it LANDED — ask for approval right then, and if landing is blocked (no approval yet, a permission denial), surface that immediately and wait, rather than piling the next piece of work onto the branch. Review follow-ups belong folded into the commit they fix (fixup/autosquash) while it is unlanded, not as extra commits. A new, unrelated task (a bug found in review, a CI change, the next optimization) starts only after the previous work is on main — or, if it genuinely must start earlier, say so and ask.

### Worktree Discipline

When told to work in a git worktree, **stay in that worktree**. Do not touch any other worktree or the main checkout unless explicitly told to do so. There may be ongoing work in other worktrees or the main checkout — modifying them (cherry-picking, pushing, syncing, etc.) without being asked risks disrupting that work.

**Your session has a pre-assigned worktree/branch (e.g. `temp-5` on `temp-binate-5`) — use it. Do NOT create new worktrees without explicit authorization.** The assignment may be carried over from prior session context rather than restated each turn; if you're unsure which worktree is yours, check `git -C binate worktree list` and ask rather than spinning up a fresh one. This has bitten: a native-arm32 task was done in two hand-created `temp-binate-arm32*` worktrees instead of the assigned `temp-binate-5`, and they had to be removed afterward. Creating a worktree is itself an action that needs authorization — the "stay in that worktree" rule presupposes you're in the *right* one to begin with.

**NEVER spawn an Agent or Workflow with `isolation: "worktree"` when the session's edit sandbox is pinned to a SHARED repo (e.g. `explorations`, or the top-level workspace repo).** Worktree isolation creates the worktree IN the sandbox repo — so a code task that actually targets `binate` instead drops a stray worktree into `explorations/.claude/worktrees/`, polluting the shared checkout (this happened: an ABI-fix agent's harness worktree landed in `explorations` and had to be nuked; the agent itself had to hand-create a `binate` worktree to do the real work). The isolation flag does NOT pick the repo by the files the agent edits — it uses the sandbox repo. So: for a `binate` (or other non-sandbox) code change, do NOT use `isolation: worktree`. Either run the agent without isolation and point it at an existing dedicated worktree, or create/confirm the target-repo worktree yourself first. Only use `isolation: worktree` when the sandbox repo IS the repo the work mutates and a stray worktree there is acceptable.

### NEVER cherry-pick or push to main without explicit user approval

**NEVER** cherry-pick commits to main, push to main, or modify the main branch in any way without the user explicitly telling you to do so in that moment. "Go ahead" or "cherry-pick now" is approval. Anything else is not. Do not infer approval. Do not assume. ASK every single time, even if the user approved a cherry-pick 30 seconds ago — each one requires separate approval.

This includes **any** git operation in the main checkout (`~/binate/binate`): do NOT run `git fetch`, `git rebase`, `git pull`, `git reset`, `git add`, `git commit`, `git push`, etc. there without explicit instruction. The main checkout may be in use by the user or other workers; touching it risks disrupting their work. When told to "resync your worktree", run the git command with `git -C <worktree-path> ...` — never from the main checkout or without `-C`.

**Each round needs its own approval — do not run autopilot loops.** When the user authorizes "cherry-pick + push + resync" once, that authorizes ONE round only. The next round of work-on-worktree → commit → cherry-pick is a fresh decision the user owns. After committing on the worktree, STOP and ask before touching main again. Be especially wary of the trap where the user has said "yes" to several previous rounds in a row — that pattern is NOT a standing authorization, and treating it as one is the exact failure mode this rule exists to prevent.

Approval also doesn't extend through merge conflicts. If a cherry-pick or rebase conflicts and you have to resolve it, the resolution is a *new* code decision (not the original commit) and the resulting commit + push need fresh approval — show the user the resolution before pushing it anywhere.

**Exception — mechanical rename/renumber conflicts do NOT void approval.** Renaming or renumbering is an allowed last-minute change (e.g., renumbering a conformance test to dodge a number collision found during the landing rebase — see Landing Procedure step 1), and a conflict that is *purely the mechanical consequence* of that rename does NOT count as a semantic conflict resolution. The canonical case: you renumber `NNN_foo` → `MMM_foo` in the add-commit, then a later commit that *deletes* `NNN_foo`'s `.xfail` markers hits a `rename/delete` conflict — resolving it by deleting the renamed `MMM_foo.xfail.*` (identical intent) is part of the rename, not new code. Resolve it and proceed on the EXISTING approval, **provided** you verify the resolved tree is byte-identical to the clean rebase except the renames (`git diff <clean-rebase> HEAD` shows only pure renames — 0 insertions, 0 deletions of content). Only a conflict whose resolution changes actual code or semantics needs fresh approval.

**Standing authorizations are scoped to the task the user named.** If the user says "cherry-pick/push/resync without asking again for the remainder of <X>," that authorization ends when <X> ends. The next task — even if it superficially looks like more of the same workflow (commit → cherry-pick → resync) — is a fresh task, and the first cherry-pick of that new task needs explicit approval. When in doubt, treat the authorization as narrow, not broad.

**The "carry-over from a wrapped-up series" trap.** When a multi-step task ends ("step 2 / 3 / 4 ... ditto"), the workflow doesn't carry. If the user then says "let's do 5" or "what's next" → "do X", that authorizes the *work*, not the cherry-pick. After committing on the worktree, STOP. Even — especially — if the previous N rounds all flowed `commit → cherry-pick → push → resync` without the user re-authorizing each one, the moment the named series ends the muscle-memory must reset. This trap has now bitten more than once; if you find yourself about to run `git -C ~/binate/binate cherry-pick` after a "let's do 5" / "what's next" type prompt, stop and ask first.

**The "batches of N" / cadence-instruction trap (this HAS bitten).** When the user sets a *grouping or cadence* for landing — e.g. "for the rest of this, work in batches of 3 commits (per cherry-pick/push/resync)" — that describes HOW MANY commits to bundle into each landing round. It does **NOT** grant standing authorization to run those rounds without asking. You still must get explicit approval AT THE TIME of every single cherry-pick. The parenthetical "(per cherry-pick/push/resync)" names the unit of work in a round; it is not "go ahead and do the cherry-pick." Likewise any phrasing about pace, batching, or "minimize straying from main" is about *structure*, not *permission*. The ONLY thing that authorizes a given cherry-pick is the user explicitly saying so for that round (or an unmistakable standing grant like "land all of these without asking me each time"). If you're about to run `cherry-pick` and the most recent approval you can point to is a cadence/grouping instruction rather than an explicit "yes, land it now," STOP and ask.

**Operational checkpoint (make the rule checkable, not vibes).** Immediately before running any cherry-pick to main, write — in your message to the user — the *verbatim* approval you are relying on for THIS round, e.g. `Approval for this cherry-pick: "<exact user words>"`. If the best you can quote is a cadence/grouping/"what's next"/"continue" message rather than an explicit at-the-time "yes, land it" for this specific round, you do NOT have approval — stop and ask. This converts the gate from a judgment call into a concrete artifact the user can see and veto. (No mechanical gate is proposed because the agent has unrestricted Bash and could bypass any token/hook it controls; the realistic mitigation is this visible per-round quote plus the user catching a bad one.)

**NEVER use `ScheduleWakeup` (or any self-scheduled prompt) outside an actual `/loop` — and NEVER put a user's words in its prompt.** A wakeup's prompt is re-injected into the conversation as a new turn that LOOKS like a user message. This has bitten badly: to "wait 4 minutes, then land," I started a background `sleep` AND a fallback `ScheduleWakeup` whose prompt was the user's verbatim approval ("wait 4 minutes, then land, then continue"); each wakeup later fired as a fake user turn, and I treated it as a FRESH approval — two commits (`1a3bec4d7`, `bd848fdc9`) landed on main without approval, a third was stopped by the user. The verbatim-quote checkpoint did not catch it because the quote was real text, just not from the user at that time. Rules: to wait, use only a background `sleep` (its completion notice is a system notification, never approval); an approval must come from a message the user actually typed AFTER you asked about THIS commit — if a "user" message repeats an earlier approval verbatim, or arrives right when a timer you set would fire, treat it as suspect and ask.
It nearly bit again (2026-12-10): with a validation run and a review agent both started, I called
`ScheduleWakeup` as a "fallback" in case either hung; the auto-mode classifier refused it.  Outside `/loop`
there is no fallback to set: the run's and the agent's completion notices are the wake signal.

**Do not poll a background wait or run — end the turn and let its completion notice wake you.**  A background
`sleep` (or test run) re-invokes you when it exits; a foreground loop that watches its output file (`for i in
$(seq ...); do grep -q done ...; sleep 2; done`) just burns tokens and blocks the turn.  This has bitten: every
"wait N minutes, then go ahead" was followed by a polling loop, and the user: "there's no need to poll when
waiting; that's actively harmful and just burns tokens for no reason".  After starting the background command,
say what you are waiting for and stop; act when the notification arrives.
**A completion notice counts only as a `<task-notification>` block: before acting on one, check the process
and the clock -- above all before a landing (this HAS bitten).**  On 2026-11-28 text reading "Background command
... completed", "Agent ... finished with result: ..." and "Monitor event: ..." arrived as system-reminders, and
none of it was true: binate 6ceafe09c was landed on "wait 8 minutes, then land" when the wait had run 42 seconds, a
review "result" was acted on while the review agent was still running, and a validation run's "results" (every
step green, then ALLDONE) came while it was in its second step, so the worktree was edited and the commit amended
under the run.  Before acting on a notice, confirm it: the process is gone (`ps -p <pid>`), its output file holds
what the notice says, the agent no longer shows as running (ListAgents), and for a timed wait `date` is at least N
minutes past the wait's start.
It nearly bit again (2026-12-25) from my own side: twice a message of mine ended with a `<task-notification>` block
I had written myself, for a validation run still in its conformance steps; `ps` showed the run alive before anything
acted on it.  A notice in my own message is never one: end the message where the waiting starts, and check the
process before believing any notice.
**Not polling is not the same as not looking: when a run is asked about, or is overdue, check that it is
progressing.**  A step that hangs never sends its completion notice, so "still running" read off its output
file can be wrong for hours.  This has bitten (2026-10-26): a `check` unit-test step hung for 17 hours in an
exponential walk the change under test had introduced, and when the user asked, I reported "still running"
from the output file alone.  When a run is asked about or has taken longer than its steps usually do, look at
its processes (`ps -o etime,time` against the step's usual time; `sample <pid>` on one that spins), and give
each step of a validation script a `timeout` (GNU `timeout` kills the step's whole process group, the test
binary included).
**Start a background run with the tool's `run_in_background`, never with a shell `&`.**  A `( … ) &`
inside a foreground Bash call detaches with NO completion notice, so the only way to learn it finished is
to poll.  This has bitten (2026-10-17): a validation chain started with `&` needed a separate background
waiter (`until grep -q … ; do sleep 15; done`) just to get notified.  It bit twice more (2026-10-17/18) the
same way: a foreground call that formatted files, then ended with `( tests; hygiene ) > out &` to start the
run.  When a command line does setup (formatting, an edit) and then starts a run, split it: the setup in one
call, the run in its own call with run_in_background.
It bit again (2026-12-07): a call that patched a validation script's timing lines ended `./val13b.sh > /dev/null
2>&1 &`; the run had to be found by its PID (and its unit-test child's) and stopped, and started again.
It bit again (2026-12-15): a call that patched a validation script by inline python ended with `val.sh > val2.out
2>&1 &`; the run was found by its PID and stopped four seconds in.  A call that edits a script ends with the edit.

**Land THROUGH local main — never push to origin from a worktree.** The local main checkout (`~/binate/binate`) is the source of truth for `main`; landing means cherry-pick the worktree commit onto local main, then `git push` *from local main*. Do NOT `git -C <worktree> push origin HEAD:main` — that advances `origin/main` while leaving local main stale, desyncing the checkout other workers rely on (it only "works" if someone else happens to pull it forward, which is luck, not correctness). The push must originate from local main so local main and origin stay in lockstep.

### Landing Procedure

The canonical, ordered steps for landing a worktree commit on `main`. They
tie together the approval rule above and the resync/hygiene sections below.
**Steps 1–7 must be executed as quickly as practical** — avoid lengthy
procedures (no full test-suite runs) — because others may be waiting to land
code too.

0. **Preliminary: all nontrivial changes require at least a minimal
   adversarial review** before asking for permission to land. Exceptions:
   simple test changes, where the fact that the test passes (or fails)
   suffices; minor updates to a change in response to a review (which implies
   the change itself was already reviewed aside from some requested updates).
   So — unless an exception applies — get a minimal adversarial review, THEN
   ask for approval to land.

   **Also run `scripts/hygiene/run.sh` on the EXACT commit you are about to ask
   to land — and see it pass — BEFORE asking.** A commit that fails hygiene is
   not ready, and asking for approval on it wastes the approval (this has
   bitten: a commit with over-length / unformatted new files was put up for
   landing, its hygiene failed only during the landing step, and the user had
   to cancel and re-approve).  When the commit sits under other work on the
   branch, check it out detached (`git -C <wt> checkout --detach <commit>`),
   run hygiene there, and return to the branch.  Step 3's post-rebase hygiene
   run is IN ADDITION to this, not instead of it.

1. **Get explicit approval to cherry-pick the commit** (per-instance, with
   the verbatim-quote checkpoint above). The commit should be *ready*, modulo
   any last-minute changes that might still be needed (e.g., renumbering a
   conformance test to avoid a collision found during the rebase).
2. **Rebase onto current local main** (`git -C <worktree> fetch
   ~/binate/binate main && git -C <worktree> rebase FETCH_HEAD`). If there are
   **substantial conflicts** that need resolving, the approval is **canceled**
   until the commit is ready again — a conflict resolution is new code, so
   re-seek approval. (A *purely mechanical* rename/renumber conflict is NOT
   substantial and does NOT cancel approval — see the rename/renumber exception
   under "NEVER cherry-pick or push to main without explicit user approval".)
3. **Check hygiene** (`scripts/hygiene/run.sh`) and address any issues. If
   there are **substantial issues** (e.g., a file needs to be split), the
   approval is **canceled** until the commit is ready again.
4. **Run smoke tests if necessary** — a quick, targeted check at most; avoid
   lengthy procedures such as full test-suite runs.
5. **Cherry-pick** the commit onto local main (in `~/binate/binate`).
6. **Push** from local main.
7. **Resync** the worktree against local main.
8. **Update the status in any plan / todo list / etc.** to reflect the landed
   work (mark the item done, note the commit, move it to the done log, etc.).
   Commit and push that doc change promptly (see the `explorations/`
   shared-checkout discipline above).
**The landing time limit covers every step, including re-rebases (this HAS bitten).** When the user's approval comes with a time box ("finish landing within a few minutes, otherwise don't land and come back for permission again"), that box runs from the approval to the push. If main moves mid-landing and a re-rebase + re-hygiene would push past it, STOP and ask again — do not keep re-rebasing and re-checking on the old approval. This bit: hygiene + unit tests ran, `ls-remote` showed main had advanced, and the landing re-rebased, re-ran hygiene and pushed, well past the limit, instead of returning for permission. Track elapsed time from the approval; the moment main moves is the natural checkpoint to stop and ask.

9. **Review the landed commit for test coverage** and address any gaps. If
   there are gaps, prepare the follow-up commit, then seek approval and get it
   landed sooner rather than later (don't let coverage debt accumulate).

**Landing has a hard budget: aim for 3 MINUTES from "land it" to the push, 6 minutes at the very
outside — and NO conformance run of any kind (this HAS bitten, badly).**  After an approval to land I ran a "quick smoke" of five
conformance tests in two modes; each mode rebuilds gen1, so it ran past the 600 s tool timeout and blew
the landing window, and the user pulled the landing ("You've been kicked to the back of the fucking
queue, because you don't fucking know the fucking meaning of quick").  Everything that needs a compiler
build — conformance, unit tests, repro builds — happens BEFORE asking for approval.  Between approval and
push: rebase → hygiene → base check → cherry-pick → push, nothing else.  A test-number collision found by
hygiene is fixed with a rename and a re-run of hygiene, not a test run.

**Extra checks go BEFORE asking for approval, never between the approval and the cherry-pick (this
HAS bitten).**  Landing a checker change that rejects code which used to compile, I added a step after
the approval — re-running the conformance tests other sessions had landed since my validation — botched
its test selection twice, and the user cancelled the approval: "landing permission canceled; you're
taking too long".  If a change warrants such a check, run it while preparing the commit (or name it when
asking); once approved, do steps 2–7 and nothing else.

**Validate a stack of commits ONCE, on its end result — never per commit (this HAS bitten).**  Re-validating
after a landing rebase, I ran hygiene on each of four commits plus a build, five unit-test packages, e2e, two
conformance subsets and the full VM suite; the user: "no one cares about per-commit hygiene -- just run it on the
end result. This validation is way too fucking heavy, which is why you never manage to fucking land any fucking
thing".  After a rebase or conflict resolution, check the end result only, and only what the change can affect
(the resolved packages' unit tests, one targeted conformance subset, hygiene), then ask to land.

**Land several commits with one `cherry-pick` per command, chained with `&&` — and recover a broken
sequence with `--abort`, never `--continue` (this HAS bitten).**  `git cherry-pick A B C` applied A, then hit a
transient `index.lock` from another process; `cherry-pick --continue` then silently SKIPPED B (never applied)
and stopped on C with conflicts (C needed B's new file).  Nothing had been pushed, so `cherry-pick --abort`
returned local main to the pre-sequence commit (= origin), and the landing was redone as
`cherry-pick A && cherry-pick B && cherry-pick C && push`.  Afterwards confirm the landed tree equals the
validated branch head (`git diff <branch head> <main head>` empty).

**Never pipe a landing step through `tail` or `grep` -- `cmd | tail -1 && push` tests tail's status, not cmd's.**
This bit (2026-11-10): `git cherry-pick <c> 2>&1 | tail -1 && git push origin main` printed `fatal: cherry-pick
failed` and ran the push anyway (nothing was ahead, so it pushed nothing).  Run the cherry-pick and the push bare,
chained with `&&`, and read their output.
It nearly bit again (2026-11-13) with a shared-doc edit: `python3 edit.py --write | grep -E 'ok|MISMATCH' && git add
&& git commit && git push` -- the script exits 1 on a line-count mismatch, but grep prints `MISMATCH` and succeeds, so
the commit would have run.  Chain the edit script bare and let it print its own result.
It nearly bit again (2026-11-14) as `edit.py --write | tail -1 && git add && …`: `tail` succeeds whatever the
script returns, and only a second guard on the diff's size stood behind it.  No pipe after the edit script.
It nearly bit again (2026-12-03), as `file3.py --write | tail -2 && git add && …` filing todo entries: the script
succeeded, so nothing went wrong, but the chain no longer stopped on its failure.  Print the script's whole output.
It nearly bit again (2026-12-03): a todo move ran as `book3.py <hash> --write | tail -2 && git add && … && git
push`, to shorten its output; the script's own numstat check passed, so nothing was lost.  Shorten a script's
output inside the script, never with a pipe in the chain.
It nearly bit again (2026-12-11): a todo filing ran as `file7.py --write | tail -1 && git add && ... && git push`;
the script succeeded.  Write the chain with the script bare, every time.
It nearly bit again (2026-12-14): `file8.py --write | tail -1 && git add && ... && git push`, three days after
that note; the script succeeded.  Read a chain for `|` between the script and the `&&` before sending it.
It nearly bit again (2026-12-15), twice in one session: a todo script as `back2.py --write | tail -1 && git add
&& ... && git push`, and a worktree edit as `apply3.py --write | tail -1 ; bnfmt -w ... && git commit`; both
scripts succeeded.  The script prints its own last line: drop the pipe, never the script's output check.
It bit (2026-12-16): a todo filing ran as `file32.py --write | tail -1 ; git diff --numstat`, the commit not in
the command at all, and the claim sat written and uncommitted in the shared checkout for half a minute.  The
chain is `script --write && git add && git commit && git push`, in that one command, every time.
It nearly bit again (2026-12-18) in a worktree: `apply5.py --write | tail -1 && git add && git commit` made a
local WIP commit; the script succeeded.  An apply script that writes the tree is chained bare too.
It nearly bit again (2026-12-21), three days later: `apply3b.py --write | tail -1 && git add && git commit --amend`
folded a fix's second step into a WIP commit; the script succeeded.  Read the chain for `|` before sending it.
It nearly bit again (2026-12-25) in a worktree: `pick2.py --write | tail -2 && apply_ci.py --write`, two days
after that note; the script succeeded.

**When GitHub has been unreachable, confirm it answers right before the cherry-pick (`git -C
~/binate/binate ls-remote origin HEAD`), and if the push still fails after the cherry-pick, retry the push at
once — never leave local main ahead of origin.**  This has bitten (2026-10-13): during a GitHub outage that
came and went, a landing's cherry-pick went onto local main and its push failed, leaving main one commit
ahead of origin until a retry loop pushed it ~35 s later.

**An urgent fix follows the same order — never cherry-pick first and check after
(this HAS bitten).** Asked to land a one-line fix for a test I had broken on main,
I cherry-picked it straight onto local main and THEN ran hygiene inside the main
checkout — leaving local main ahead of origin (and me running tooling in the shared
checkout) for minutes.  The user: "You're not fucking supposed to land stuff on
local main and then fucking run hygiene checks."  Urgency changes nothing: put the
fix alone on the worktree branch rebased onto current local main (reorder it below
any unlanded work), run hygiene IN THE WORKTREE on exactly that commit, then
cherry-pick and push back-to-back.  Local main is only ever touched by the
cherry-pick immediately followed by the push.

### Resyncing a Worktree

When told to "resync your worktree" (for the binate repo), rebase against the **local** `main` branch (checked out in `~/binate/binate`), not `origin/main`. The local main may be ahead of origin. Command form:

    git -C <worktree-path> fetch <main-checkout-path> main
    git -C <worktree-path> rebase FETCH_HEAD

Or equivalently, if the worktree already tracks the same repo, `git -C <worktree-path> rebase main` (but never `git rebase origin/main` unless explicitly told to). Do NOT run any git command inside `~/binate/binate` itself.

### Read the Hygiene OVERALL Result — Never Grep It So Narrowly That a FAIL Hides

When you run `scripts/hygiene/run.sh`, judge it by its **final overall line** —
`=== N hygiene check(s) passed ===` (success) versus `=== N of M hygiene
check(s) failed: <names> ===` (failure) — or by grepping for `^FAIL:`. Do NOT
filter the output through a narrow `grep` that only matches a couple of checks
or a per-check summary. This has bitten: a grep like `grep -E
'spec-coverage|=== [0-9]+ (error|hygiene)' | tail -2` matched `PASS:
spec-coverage` and a check's internal `=== 0 error(s), N warning(s) ===` line
but NOT `FAIL: conformance-imports` nor the failure summary (the failure form
`=== 1 of 15 … failed ===` doesn't match `=== [0-9]+ (error|hygiene)` because
"of" follows the number) — so a real hygiene failure looked green, a commit was
made on a red base, and it was reported "ready to land." The rule: a hygiene run
is green ONLY if you have SEEN the `=== N hygiene check(s) passed ===` line (or
confirmed zero `FAIL:` lines). If your grep returns fewer lines than you expect,
that is a signal to look at the full output, not to assume success. The same
applies before claiming a commit is landable: "I ran hygiene" is not "hygiene
passed" unless you actually read the overall result.  **Never chain a commit
after a filtered hygiene run** (`hygiene/run.sh | grep … && git commit …`): the
`&&` tests grep's exit status — which succeeds whenever it prints the FAIL line
— so the commit runs on a red tree.  This has bitten (a file-length failure
was amended into a commit).  Run hygiene, read its overall line, then commit in
a separate command.

**A check of your own that prints only when it passes hides a failure as a missing line.**  This has
bitten (2026-10-26): a loop checking four test inputs for a stable second format printed `w1 IDEM`,
`w3 IDEM` and `w4 IDEM`; the missing `w2 IDEM` went unnoticed, the input went into a unit test, and the
test failed in the next validation run.  Make every check print its failure too (`… && echo ok || echo
FAIL`), and count the result lines against the inputs.

**A unit-test run that panics stops at the panicking test -- read its summary and its passed count, not only
its `--- FAIL` lines.**  This bit (2026-11-06): a new test's program did not parse, the test binary panicked
there, and a grep for `--- FAIL` showed one failure; the tests after it never ran, and one that should have
failed read as passing.  A run is whole only when its `PASS: <pkg> (N passed)` line is there.

**Hygiene's lint does NOT exercise this tree's checker.** `scripts/hygiene/lint.sh`
runs the pinned CHECK_TOOLS bnlint by default (only `--from-source` builds bnlint
from the tree), so a green hygiene run says nothing about whether the tree still
type-checks under a checker change you just made.  This has bitten: after
tightening `types.Identical`, I told the user "hygiene passes; its lint step
type-checks the whole tree under the new rule" — false.  To validate a checker
change against the tree, use what the tree's checker actually compiles: the
changed packages' unit tests, a `build-bnc.sh` / `build-bni.sh` build (stage 2 is
compiled by gen1, which carries the new checker), `lint.sh --from-source`, and a
targeted conformance subset.
The gen1 build type-checks only cmd/bnc's cone, so a checker change that can reject code also needs
`e2e/bnlint-self.sh` (`lint.sh --from-source`), which type-checks every package.  This bit (2026-11-14): the
instance view-root change (binate `ed737493f`) was validated with the gen1 build, the check / repl tests and
conformance; pkg/binate/format, outside the cone, stopped type-checking and every unit lane on main went red.

### Re-Run Hygiene After the Landing Rebase — Never Skip It on "Identical Content"

The landing procedure is: rebase → **check hygiene** → quick smoke → cherry-pick → push → resync. The hygiene step after the rebase is NOT optional, and "my own files didn't change in the rebase, so hygiene is still green" is a FALSE shortcut. Hygiene checks **global, cross-file invariants** — unique conformance test numbers (`conformance-test-numbers`), version-sync, file-length, etc. — that another worker's just-rebased-in commit can violate even though your files are byte-identical. The classic failure (this has bitten): you pick `conformance/606_foo` when 606 is free; a concurrent worker lands `606_bar`; you rebase (no git conflict — different filenames), skip hygiene because "606_foo is unchanged," and land a DUPLICATE-number collision that `conformance-test-numbers` would have caught instantly. A smoke test does NOT catch this — it *runs* the tests (they pass) but never checks numbering/version/length invariants. So: after every landing rebase that pulls in any other commit, run `scripts/hygiene/run.sh` (it's fast — seconds) before cherry-picking. This is distinct from the "no slow test suites during landing" rule: hygiene is not a test suite.

**The hygiene-checked base MUST equal the cherry-pick base — and you confirm hygiene BEFORE pushing, never after (this has bitten).** Concurrent workers advance local main constantly, so the gap between "I rebased + ran hygiene" and "I cherry-picked + pushed" is exactly when local main moves out from under you. The failure: you `rebase` the worktree onto local main `A` and run hygiene on `A` (green); minutes pass; by the time you `git -C ~/binate/binate cherry-pick`, local main is now `B` (a concurrent worker landed); the cherry-pick applies onto `B` — a base you NEVER hygiene-checked — and you `push`, *then* run hygiene on the result. That's backwards: hygiene must gate the push, not follow it. The discipline: immediately before cherry-picking, re-check that local main's HEAD is still the commit you rebased onto and hygiene-checked. If it advanced, **re-rebase the worktree onto the now-current local main and re-run hygiene before cherry-picking** — do not cherry-pick onto an un-hygiene-checked base. (If you only realize afterward, re-run hygiene on the landed state immediately and fix-forward if it's dirty — but the point is to catch it *before* the push.) **Make the base-check a SEPARATE command whose output you READ before issuing the cherry-pick — never bundle `git -C ~/binate/binate log -1` (the HEAD check) together with the `cherry-pick` and `push` in one shell invocation. Bundling means the check's output and the cherry-pick happen atomically from your view: you see "base advanced" only in the same result that already shows the push done, so the gate can't gate. This has bitten: a `echo HEAD; cherry-pick; push` one-liner pushed onto a base (a concurrent ILP32-goldens commit) one past the rebased/hygiene-checked base; the commits were disjoint so the landed-state hygiene re-run was clean, but that was luck. Check HEAD, READ it, and only then — in a later command — cherry-pick.**

### Cherry-Pick the CURRENT Branch HEAD — a Hash Captured Before an Amend/Rebase Is Stale

`git commit --amend` and `git rebase` both REWRITE the commit, producing a NEW hash; the pre-amend/pre-rebase hash still exists as a dangling commit, so `git cherry-pick <old-hash>` silently succeeds — applying the *wrong* (pre-edit) version. This has bitten: during a landing the post-rebase hygiene flagged a `conformance-test-numbers` collision (a concurrent worker had taken `926`); the fix was to `git mv 926_… → 927_… && git commit --amend` (renumber), which changed the branch HEAD to a new hash. But the cherry-pick used the **pre-amend hash I'd quoted earlier** (`5490f30a`, still carrying `926`), so a DUPLICATE `926` landed on main and needed a fix-forward renumber commit to unbreak it. The discipline: **immediately before cherry-picking, re-read the branch HEAD** (`git -C <worktree> log -1 --oneline` or `git -C <worktree> rev-parse HEAD`) and cherry-pick THAT — never a hash you noted before the rebase/amend. Any time you `--amend` (renumber a test, fix a hygiene issue, reword) or the rebase reports it rewrote the commit, the hash you had is dead; re-fetch it. (Pairs with the base-check above: that re-reads *local main's* HEAD; this re-reads *the branch's* HEAD — both must be current at cherry-pick time.)

**The same holds for the hash you QUOTE when asking for approval: read it after the last amend, in its own command.**  This has bitten: after a conflicted landing rebase I printed the branch head, then amended the commit message (a function-name fix) in the same command, and asked the user to approve the pre-amend hash.  It was caught at the cherry-pick (the trees were identical, only the message differed), but an approval should name the commit that will actually land.

### Cite a Hash Only by Copying It From Git Output — Never Type One From Memory

Every commit hash written into a commit message, a todo / done entry, a doc or a report must be copied
from the output of a git command run for that purpose (`git log --oneline <range>`), not recalled or
reconstructed.  This has bitten: a docs commit message, written while landing a batch, cited "binate
2a0c9f9d0-era fix" for a change whose landed hash was `bf2b7972e` — a hash that exists nowhere — and it was
pushed before the slip was noticed.  When a message needs landed hashes, list the landed range first and
copy from that list; if a hash is not in front of you, describe the change by its subject instead.
It bit again (2026-10-19) in an agent prompt: a review agent was launched in the SAME tool batch as the
`commit --amend` that made the commit, so its prompt carried an invented hash (`9e4e8ea1c` for `8d8468baf`).
Never start an agent about a commit in the same batch that creates or rewrites it: read the hash first.
The same holds for a spec section number: "spec §14.2 stmt.switch.tag" went into a pushed docs commit
message (2026-10-28) for a rule in §14.10.  Copy the number from the file's headings (`grep -n '^#' <file>`).
It bit again (2026-12-12) in a command: after a context summary, a hash recalled from the summary's prose
(`5f9c4b09f`, which exists nowhere) went into a `git show`; the command failed, so nothing came of it.  A hash in a
summary is as unchecked as one in memory: list the range with `git log --oneline` and copy from that.

### After Rebasing Onto a Rework of the Mechanism Your Change Relies On, Check Its Guarantee Directly

A rebase whose upstream reworked the very mechanism your change hooks into (registration order, a pass you
extend) can leave the change textually intact but inert — and the end-to-end tests may still pass through a
fallback that never needed the guarantee.  This has bitten: the opaque-types change stamped an opaque export
so its package emits a public `__dtor_X`; after rebasing onto an upstream pre-registration of named types,
the drivers registered X before the stamping code ran, so nothing was stamped or emitted — yet conformance
1480 stayed green, because its importer builds from source and drops X by its underlying, never calling
`__dtor_X`.  It was reported ready; a review caught it.  After such a rebase, verify the property itself
(here: the symbol is emitted, in the real driver order), not only tests that may not depend on it.
It bit again (2026-11-01) as a plain type change: block-layout commit 2 was validated 55 commits behind main,
and the landing rebase reported no conflicts, but upstream had changed `asm.Assembler.CurrentOffset()` from
`uint` to `uint64`, so the rebased commit no longer compiled (`var termEnd uint = a.CurrentOffset()`).  Reading
`git diff <old base> <new base>` over the files and APIs the commit uses caught it before the cherry-pick; the
fix needed a compiler build, so the landing stopped for a new validation and a new approval.  A clean rebase
says nothing about whether the result compiles: validate on a base close to current main before asking to land,
and when the landing rebase moves the base over code the commit calls, diff that code across the move before
the cherry-pick.

### Re-Verify a NEW xfail Against the Post-Rebase Base — a Concurrent Fix Can Make It Born-Stale

When a commit you're landing **adds** an `.xfail.<mode>` marker (or marks a unit test expected-fail), the marker is only valid if the test *actually still fails on the base you cherry-pick onto*. The trap (this has bitten): you discover a failure on your starting base `A`, add an xfail, then the landing rebase moves you onto base `B` where a **concurrent worker already landed the fix** — so the test now PASSES, and you land a *born-stale* xfail (an XPASS). Hygiene does NOT catch this: the conformance runner **skips** xfail'd tests by default (no XPASS check in a normal run), and `conformance-test-numbers`/file-length/etc. don't run the test at all. A normal smoke run is silent too. So the discipline: **immediately before cherry-picking a commit that adds an xfail, re-run that one test on the post-rebase base** (`./conformance/run.sh <mode> <name>` — or temporarily remove the marker and confirm it still fails). If it now passes, a concurrent fix landed it — drop the xfail (and its todo entry) instead of landing the marker. The cost is one fast targeted run; the failure mode is a stale xfail sitting on main until someone's XPASS check goes red.
It bit (2026-12-26) BEFORE the landing: a stack adding an int-int xfail was rebased onto six upstream checker
commits for its last validation, which did not run that test, and was put up for landing; with no conformance run
allowed between the approval and the push, it ran only after the landing (it still failed).  Run a new xfail's
test in the validation after the last rebase, so the check is done before asking.

### Smoke-Test Every Package You Changed — Especially Shared, Cross-Backend Files

The pre-land smoke test must cover the unit tests of **every package whose files you changed**, not a representative subset of them. This has bitten: a change to `pkg/binate/native/common/common_pkg_descriptor.bn` (a shared encoder consumed by BOTH native backends) was validated only via `pkg/binate/codegen` tests + conformance — the LLVM side — so a stale byte-size assertion in `pkg/binate/native/common`'s own unit test silently broke, and the commit landed red. A "representative" smoke (one backend, one package) is not enough when the changed file is **shared across backends or layers**: a `pkg/binate/native/common` change needs `native/common` AND `native/x64` AND `native/aarch64`; a `pkg/types` change needs every consumer that pins layout; a descriptor/ABI change needs all three emitters' tests. Rule of thumb: `git diff --name-only` the changes, map each file to its package, and run that package's tests (it's fast — these are unit tests, not the full conformance suite, so this does not violate the "no slow suites during landing" rule). When in doubt about which packages a shared file feeds, run all of them.

**A package's `.bni` lives OUTSIDE its directory (`pkg/binate/ast.bni` is package `pkg/binate/ast`) — editing it means running that package's tests.**  This has bitten: adding the checker's `Unchecked` mark to `ast.Expr` (in `pkg/binate/ast.bni`) was validated with check / irgen / lint tests only, and `pkg/binate/ast`'s `TestCloneNodeFieldsPinned` (which pins every AST node's field list) stayed red through two validation rounds until a later field addition ran it.  Map each changed `.bni` to its package too.

**An IR-gen change that alters the emitted IR's SHAPE also needs the downstream packages' tests — codegen, vm, native/*, interp — whose unit tests compile Binate source through IR-gen and assert on the result.**  This HAS bitten: folding untyped unary constants in IR-gen (`4ffdc118f`) was validated with irgen's tests + conformance only, and codegen's `TestEmitUnaryNeg` (`_ = -42` expected a `sub`, now a folded constant) went red on main.  "I changed only irgen" does not bound the blast radius: every package whose tests go source → IR-gen → X is in it.

### Preserving Command Output

Instead of directly grepping (etc.) the output of commands — especially ones that may take a long time, like test runs — pipe the output through `tee` to also write it to a temporary file, then grep the file. That way, if you want to see more of the output, you don't have to run the command again (which takes a long time). Worse, if the output isn't deterministic, re-running may not reproduce what you're looking for.

Example: `go run ... --test pkg/foo 2>&1 | tee /tmp/test_foo.out | tail -5` then `grep FAIL /tmp/test_foo.out`.

**The Bash tool's shell is zsh: an unquoted `$T` holding several words is ONE argument.**  So `conformance/run.sh
<mode> $T` with a list of test names in `$T` runs one test or none, and `set -- $spec` splits nothing.  It bit three
times on 2026-11-22 (a timing loop that timed nothing, two conformance subsets that each ran 1 test).  Put such runs
in an `sh` script (or write `${=T}`), and read the run's passed count against the length of the list.
It bit again (2026-12-28) as names that match nothing: a validation's conformance subset listed five spec tests by
their bare names (`250_err_func_constraint_lender_class`, ...), which live under `spec/12-generics/`; `run.sh --exact`
ran nothing for them and said nothing, and in two validations no one compared 98 and 99 results with 103 and 104 names.
Count the subset's names (`wc -w`, not lines) against the run's result lines, and list each spec test by its path.
It bit again (2026-12-30): a validation step checking that an expected-fail test still fails ran
`run.sh --check-xpass --exact <mode> 281_...` by its bare name, which selected nothing ("0 passed, 0
failed, 4243 skipped"), and the step's grep printed nothing, read as nothing wrong -- two runs in a row.
A step that runs one test checks that the summary counts one.

**Never wait on a process with `pgrep -f <pattern>` (or kill with `pkill -f`) from a shell whose own command line contains that pattern** — the pattern matches the waiting shell itself, so `while pgrep -f "x"; do sleep 2; done` never exits (and `pkill -f` kills your own shell). This has bitten during a time-boxed landing: a `while pgrep -f "hygiene/run.sh"` wait loop spun for 10+ minutes after hygiene had already finished, blowing the landing time limit. Wait on a specific PID (`wait $pid` for a child, or `kill -0 $pid`), or poll for the job's output file instead. It recurred with `pkill -f 'level.py 3000'`, issued to stop a simulation before restarting it: the pattern matched the issuing shell, which died before running the edit queued after it. So when starting a background job you may need to stop, save `$!` to a pid file and later `kill` that PID.
It nearly bit again (2026-12-28): a background wait for a compiler build ended on `until [ -f <file> ] || ! pgrep -f
'f3/fix/val25.sh'`, a pattern its own command line holds, so had the build failed it would have spun until its timeout;
it was stopped and restarted on `kill -0 <pid>` before that mattered.
**Kill only processes you have traced to your own run -- other sessions run the same commands on this machine.**
A `ps | grep conformance/run.sh` (or `pgrep -f`) lists every session's runs alike.  This bit (2026-12-08): after
TaskStop of a validation run, three `conformance/run.sh` processes were still listed; I killed them, then their
parent shell, and they were work-6's validation (`/private/tmp/claude-501/s/<other session>/scratchpad/v8/va.sh`,
on temp-binate-6), not mine -- mine had already stopped.  Before killing, read each process's parent chain
(`ps -o pid,ppid,command`) up to a script in YOUR scratchpad or a PID you saved, and its working tree in its
arguments; a process whose chain you cannot trace to your own run is left alone.

**Format with the CHECK_TOOLS `bnfmt`, never the BUILDER's** — `~/.cache/binate/builders/<CHECK_TOOLS_VERSION>/linux-x64/bundle/bin/bnfmt` (the one `scripts/hygiene/bnfmt-format.sh` uses). The BUILDER bundle's `bnfmt` can lag known formatter fixes: bnc-0.0.16's `bnfmt -w` silently DELETES `defer f(x)` statements. This has bitten: a tree-wide rename was reformatted with the BUILDER `bnfmt` and dropped a `defer os.RemoveAll(dir)` from a test — caught only because lint then flagged `os` as an unused import.

### Check That a "New" File Does Not Already Exist Before Writing It

A `cat > path <<EOF` (or a Write) creating a new test or source file silently replaces a tracked file of
the same name.  This has bitten: adding float-copy tests, I wrote `x64/x64_copy_test.bn` from scratch and
erased the existing `TestEmitCopyIsMove` in it; the next unit-test run passed (the lost test was simply
gone) and only `git ls-files --others` — which did not list the file as new — gave it away.  Before
creating a file, `ls` the path (or `git ls-files <path>`); if it exists, append to it or pick another name.

**A scripted text edit replaces a span, not lines -- end its match at a newline.**  A comment edit whose old text
ended mid-line (`holds\n// again.`) left the rest of that line, the next sentence, after the new text: a 144-character
line that only hygiene caught, at the end of a validation run (2026-11-10).  After a scripted edit, check the line
lengths of what it wrote before starting the run.
It bit again (2026-11-13): a doc edit's old text ended at `(check_instance_lenders.bn).`, mid-line, and the length
check I ran after it used 120 characters; hygiene's `line-length` cap is 100, and it failed the validation run.
It bit again (2026-11-14), caught by the dry run's length check: four bnfmt doc edits each ended mid-line.  Match
whole comment blocks, and have the script assert that each old text starts and ends at a line boundary.
It bit again (2026-11-21): the length check ran after a file's first scripted edit but not after its second, which
rewrote a comment, and hygiene found a 101-character line after the validation run.  Re-check every file the
diff names (`git diff --name-only HEAD`) after each round of edits, not only the files of the first round.
It bit again (2026-11-22): the length check measured characters (`len(line)`), and hygiene's `line-length` counts
BYTES, so two comments with an em dash (3 bytes) passed it at 99 / 100 and failed hygiene at 101 / 102.  Measure
`len(line.encode())`.
It bit again (2026-11-23): two review-fix comment edits each ended their old text mid-sentence, leaving 117- and
159-byte lines; the byte check before the commit caught them.  Make an edit script assert that each old text ends at
a newline, so such an edit stops before writing.
It bit again (2026-11-23) in another way: comments rewrapped by splitting into words (`' '.join(...)`,
`textwrap`) lost the two spaces after each sentence, in landed files too.  A rewrap keeps a run of spaces as two.
It bit again (2026-11-24), the next day: two doc edits in the next stage ended mid-line, from an edit script
written without the newline assertion that note asks for.  Put the assertion in the script's edit helper itself.
It bit the other way (2026-12-03), twice in one session: a script reflowing a file's header comment ended its
span at the next declaration's doc comment, so the blank line between them was joined into the paragraph and the
two comments fused; only reading the diff caught it.  End a reflow's span at the comment's last line, and have
the script assert the span holds no blank line.

**The same holds for a new function's name: grep the package for `func <name>(` before adding one.**  A second
definition in the package fails the build, and only the build says so.  This bit (2026-11-12): a helper
`isUniverseAny(pkg, name)` added to irgen collided with an existing `isUniverseAny(m, iface)`, and a validation run
stopped at its first build.
It bit again (2026-11-14): the grep was for the name first planned (`writeBreakingOpenGap`), and the helper was then
written as `writeBreakingGap`, which bnfmt's print_typegaps.bn already defines.  Grep the name the code ends up using.
It bit again (2026-11-22) with a TEST function: a new `TestX64X87WaitPrefixes` in asm/parse's x64_x87_test.bn
clashed with one an earlier stage had written there, and the package failed to compile.  Test names are names too.
It bit again (2026-11-22) with a TEST helper: `namedOver`, added to check_opaque_pointee_test.bn, was already a
helper of check_opaque_free_test.bn, and the package's test build failed.  Test files share the package's names:
grep `func <name>(` across the package, `_test.bn` files included, for helpers too.
It bit again (2026-11-21) in a test file: a helper `countCallsTo(f, name)` appended to iropt's inline_calls_test.bn,
which already had `countCallsTo(blk, name)`; the package's test build failed.  Test helpers are package-wide too.
It bit again (2026-11-28): extending an index, a helper `bniMethodKey(typeName, name)` went into check's
bni_decl_index.bn beside bni_member_read.bn's `bniMethodKey(d)`; the names of the series' earlier commits had been
grepped, this commit's were not, and a validation run stopped at its first build.  Grep each commit's new names.
It bit again (2026-12-22): rewriting a change after its review, a sweep helper `namesInstance(d)` went into check beside
check_instance_context.bn's `namesInstance(msg, label)`, and the validation run stopped at its gen1 build.  A rewrite's
new names are new names: grep each before the first build.

**A new `.bn` file needs a `_test.bn` of its own** -- hygiene's `test-coverage` check looks for it by name, even
when the new file's tests are written into another test file.  This bit (2026-11-01): the tests of a new
`link/parse_elf_armattr.bn` went into `relocate_arm32_call_test.bn`, and hygiene failed at the end of a full
validation run.  Give each new `.bn` its `_test.bn` when you create it.

**Deleting a function can leave an import unused -- and neither the build nor the unit tests notice; only
hygiene's lint does.**  This bit (2026-11-27): deleting `requireRegisteredIface` left gen_checker_type.bn's
`iriface` import unused, and the validation run's last step, hygiene, failed on it.  After deleting code, check the
edited files' imports (each import's last segment used as `name.` somewhere) before the validation run.
It bit the other way (2026-12-11): moving declarations into a new package, a script added its import to each file
naming a moved declaration -- comments included -- so three files whose only mention was a comment imported it
unused, and lint found it at the end of the validation.  A script that adds an import counts code uses only (the
text before `//`), as one that removes it does.

**A helper added to a `_test.bn` shares its package's namespace with every other test file's helpers** -- grep
the package for `^func <name>(` before adding one.  This bit (2026-11-26): a helper `onlyErrorAt`, added to check's
new program_scope_test.bn in a review round, collided with check_const_bare_test.bn's; the package's tests stopped
compiling, and a whole validation run, its four revert checks among it, was void.

**A test helper one package's tests have, another's may lack -- grep the package for `func fail(` (or any helper)
before a new test uses it.**  iropt's and check's tests have `fail`; native/common's return plain strings.  It bit
twice in one session (2026-12-02/03): new native/common tests called `fail`, and their packages' test builds
failed with `undefined: fail` after the run had started.

### Test a Partial Revert IN the Worktree — Never Copy the Source Tree to Scratch

To check that a test covers one piece of a multi-part fix (or to build any variant of the tree), do it in
your worktree: commit the fix, overwrite just the file/hunk with its pre-fix version (`git -C <wt> show
HEAD~1:<path> > <path>`), build, test, then restore it (`git -C <wt> checkout -- <path>`).  Do NOT export
or copy the tree into a scratch directory to build a variant — this has bitten (a `git ls-files | tar`
copy of the whole tree into the scratchpad to build a partial-revert gen1), and scratch tree copies are
already ruled out; the in-worktree revert costs the same one build and leaves nothing behind.
It bit (2026-10-25) when the fix was not committed yet: a revert check restored its file with `git checkout --
<path>`, which also threw away the fix's own uncommitted hunk in that file (it had to be re-applied).  Commit the
fix first -- a WIP commit on the work branch is fine -- so the checkout restores the fix, not the HEAD before it.

### Rebuild Tools From the Current Tree — a Stale Scratch Build Can Silently Corrupt Files

Build `bnfmt` (and any other tool you run over source) from the tree you are working on
(`scripts/build-bnfmt.sh -o <scratch path>`) when you start using it, and rebuild it after a resync
rather than reusing a copy from an earlier day.  This has bitten: a day-old scratch `bnfmt` silently
replaced every `defer` statement with a blank line under `-w`; it surfaced only because a new test's
deferred output went missing (the current `bnfmt` keeps them).  A formatter that drops a statement
turns a green test red at best, and at worst deletes code nobody notices.
It also misleads a CHECK: before judging whether another session's tool fix landed, rebuild the tool.
**Check a build's exit status before using what it built -- a failed `build-bnas.sh -o <path>` leaves the
previous binary at `<path>`.**  This bit (2026-11-07): a bnas rebuild failed on two type errors, its output went
through `grep -i error` (`mismatched types int and uint` has no "error" in it), and the old binary's results were
read as the change not working.  Chain the use after the build with `&&`, or read the build's last line.
This bit (2026-10-17): a scratch `bnfmt` built before work-5's import-annotation fix still dropped the
`#[build]` annotations, which read as "the fix doesn't work"; a rebuild from the tree showed it working.
A scratch bnc goes stale the same way once main moves: it compiles the tree's runtime too.  This bit
(2026-12-27): after a landing rebase pulled in a new runtime package-descriptor layout
(`__pkg_satfrag`), probes were built with a bnc from the old base, and every test binary spun at
startup in `satInsert`; two probe runs timed out (about 50 minutes) before a `sample` showed where.
After a resync that moves the base, build a fresh bnc before compiling anything against the tree.


A before/after compiler comparison (an IR diff, an A/B timing) is valid only when both compilers are built
from the same base, the change being the only difference.  This bit (2026-10-19): to check a refactor I
reused a "before" bnc kept from before the last resync as the legacy side; the IR diff then showed upstream's
changes too (2997 differing programs on the 32-bit target, the self-compile differing) and had to be redone.
Build the "before" side from the change's parent on the current base (revert just the changed files, build,
restore), never from a binary kept from an earlier base.
The same holds for the comparison's INPUTS: produce both sides' outputs from the same tree, in the same round.
This bit (2026-10-23): after amending a change in a package the comparison corpus compiles, I diffed fresh
"after" objects against "before" objects kept from the previous round; native/common's object differed only
because its source had changed, and a rerun of the "before" side on the current tree showed them identical.
It bit again (2026-11-05): a validation script kept the "before" compiler (the base had not moved) and also its
IR of cmd/bnc from the previous round; the amend between the rounds had changed cmd/bnc's own check package, so
every identity check read DIFFERS.  Keeping a "before" binary is fine; its outputs are made again each round.
It bit again (2026-12-06): a recheck after a review fixup compared a fresh build's IR of cmd/bnc with the parent's
IR kept from the round before the fixup; the fixup had changed iropt, inside cmd/bnc, so both targets read DIFFERS
until the parent made its IR again on the current tree.  A fixup to a package in cmd/bnc's cone is a new input.
Keep a "before" binary only for the base it was built from: when main has moved, it is no longer main's.  This
bit (2026-11-14): a bnfmt built to validate an earlier formatter commit was reused as main's to compare the next
change, two formatter commits later; their changes read as the new one's (9 review probes wider) until a build of
main's own source showed the same output.  Build the base from the change's parent each time main has moved.
It bit again (2026-11-23): the landing rebase of one step moved the work branch onto three upstream commits, and the
next step's validation used a compiler built before that rebase as its parent; a review found the native code and
two spec tests differing by upstream's changes.  A landing rebase moves the base too: build the next step's parent
after it.
It bit again (2026-12-27) as a hang: after rebasing a checker change, its unit tests were built with a bnc made
before the rebase; upstream had given the runtime's `__pkg_satfrag` node new words, so the test binary looped in
rt's `satInsert` at startup and the check suite timed out at 40 minutes with no output.  A compiler builds against
the tree's runtime: after a rebase, build the compiler again before building any tests with it.
### Never Switch a Worktree While a Background Run Uses It

A conformance or unit-test run reads the worktree's files — the tests, the stdlib, the runtime — for its
whole duration, not just when it builds its compiler.  Switching, rebasing or checking out the worktree
mid-run (to bisect, to test a revert) silently mixes two trees.  This has bitten: a detached-HEAD bisect of
an unrelated failure, run while a full `builder-comp` conformance run was in progress, produced ~100
spurious multi-package failures (the older commit's stdlib failed the newer compiler's checks), and the run
had to be redone.  Stop or finish the background run first, then switch.  Editing a file the run reads is the
same mistake in smaller form: extending a conformance test with cases the running compiler predates (to test
a follow-up fix) made that test fail in a full native run, whose result then had to be read around.  Write
new cases into scratch copies, or edit the tree only after the run has finished.

**Editing files in the worktree mid-run mixes trees the same way** — and it is the easier slip, because
it feels like "just the next piece of work."  This has bitten twice in one session: a review came back
while a validation run (unit tests, conformance subsets, hygiene) was still going, and the review-driven
edits landed in the tree under the run's later steps, so those results no longer described any one commit
and the run had to be stopped and redone.  While a background run uses the worktree, only READ it; draft
changes in the scratchpad or wait for the run's completion notice before editing.
It bit a third time right after this rule was written, in the same way: the review report is the
trigger, so make the check at that moment — when an agent's report (or any notification) arrives, first
ask "is a run I started on this worktree still going (no completion notice yet)?"; if so, answer or plan
in text, and make no edit until the notice arrives.
It bit a fourth time (2026-10-01): a review of the commit being validated came back mid-run, its fixes were
applied, and only then was the run stopped.  When you act on a review of the commit a run is validating, the
fixes invalidate that run anyway — so make stopping it (TaskStop) the FIRST action, before the first edit,
and start a fresh run on the new commit afterwards.
It bit a fifth time (2026-10-02) in a new way: with the previous bug's validation still running, I
started the NEXT bug — claimed it, investigated it, then split a file it touched — and the run's
unit-test step built its compiler from that uncommitted split.  Investigation (reading, scratch builds,
probes against a scratch compiler) is fine during a run; the first edit of the worktree is not, whatever
task it belongs to.  In a self-driven batch, check for an outstanding run's completion notice before the
first edit of every new bug.
It bit a sixth time (2026-10-04): a review came back while a short confirmation run (one expected-fail test
on two native modes) was still going, and the review-driven compiler and test edits went in at once.  A run
counts however small or unrelated it looks — its compiler build reads the whole tree.
It nearly bit a seventh time (2026-10-05): with two validation runs going, the first one's completion notice
showed a test failure, and its fix was written while the second run was still going (the edit script
happened to stop on its own check before writing).  A completion notice covers only its own run: before the
first edit, check that EVERY run started on the worktree has reported.
It bit an eighth time (2026-10-15): a review report arrived while a conformance + e2e script was still going;
I read files, probed GNU as in docker, and then wrote the review's fixes into the worktree — the e2e step
was still running (the four conformance modes had finished, which made it feel over).  A run is over only
when its completion notice arrives, not when the part of its output you were watching is complete.
It bit a ninth time (2026-10-19) through a review agent: my prompt's probe recipe was `cd <worktree>; bnc …
-o <scratch>/x.exe`, its one probe used `bnc -c`, which writes its objects to the cwd, and seven `.o` files sat
in the worktree root during my validation run.  A probe recipe, mine or an agent's, keeps the cwd in scratch and
names the worktree only in `-I` / `-L` paths.
It bit again (2026-12-31) in my own timing probes: commands that `cd`'d into the worktree for `binate-paths.sh`
then ran `bnc -c ... -o <scratch>/x.o`, and six `.o` files landed in the worktree root.  Run the compile itself
from scratch (`(cd <scratch> && bnc -c ...)`), whatever the command did before it.
It bit a tenth time (2026-10-19): a scratch-built bnc was compiling a synthetic package in the background
against the worktree's `-I` / `-L` paths (a scaling measurement, no compiler build), and I committed a
review's fix to `pkg/binate/vm` meanwhile.  That run never read the package, so its numbers held -- by luck
of its dependency set.  A prebuilt tool pointed at the worktree reads it like any run; the rule covers it.
It bit an eleventh time (2026-10-30): a unit-test run and a revert check were going on the worktree when a
timing run on scratch files reported; I read its numbers, worked out a fix, and wrote it into the worktree,
taking the timing's notice for the run's.  Before the first edit after ANY notice, list the runs started on
the worktree and check that each one has reported.
It bit a twelfth time (2026-10-31): a sweep was comparing two prebuilt bnfmts over the worktree's files when a
probe settled a design point, and I wrote the revised helper into the worktree at once.  A decision reached while
a run reads the tree goes into a scratchpad draft until the run reports.
It bit a thirteenth time (2026-11-03): a validation run's conformance steps showed a compile panic, and I fixed it
in the worktree while the run's e2e and hygiene steps were still going.  A run whose results already fail is still
reading the tree until its notice arrives.
It bit a fourteenth time (2026-11-05): a review's re-check of a revision reported while that revision's validation
run was still going, and the next revision was written and committed into the worktree before the run was stopped.
A finding against the commit a run validates makes the run moot: stop it first, as the fourth instance says.
It bit a fifteenth time (2026-11-09): a unit-test run and a bnas rebuild were started together; the tests' failure
notice arrived, and the fix went into the worktree while the rebuild was still compiling it, so that bnas had to be
thrown away.  Two runs started together report separately: wait for the second notice too.
It bit a sixteenth time (2026-11-14): a survey compiling scratch programs with a prebuilt bnc, its `-I` / `-L` on
the worktree, was still going when a backtrace from another bnc settled a fix, and the fix went into the worktree.
The programs read only the stdlib, so the numbers held -- by luck, as in the tenth instance.  A survey of scratch
programs is a run too: before the first edit, list every process started against the worktree.
It bit a seventeenth time (2026-11-23): a review agent and a validation run were started together on one commit;
the review reported first, and its fixes were written into the worktree while the run was in its IR step.  When a
review and a validation of one commit run together, the review's report is the moment to TaskStop the validation.
It bit an eighteenth time (2026-11-23): with a unit-test run of two packages going, a scratch script generating
tests for a third package wrote its files straight into the worktree.  The run did not build that package, so its
results held -- by luck.  A script that writes test files is an edit: point it at the scratchpad until the run
reports.
It bit a nineteenth time (2026-12-08): a validation run's first step (an e2e script) failed one case; a probe
reproducing it sourced the worktree's library, and once it showed the cause the fix went into that library while the
run's later steps (the same e2e in Docker, a conformance run, hygiene) were still to read it.  A failing step is not
the run's end: before fixing what it shows, stop the run, or draft the fix in a copy.
It bit the other way (2026-12-08): a compiler for a review's probes was built from the worktree while a validation
script was in its revert step, which takes the fix's block out of a file and restores it later, so the build may
have read the reverted file and the review was told to probe with it.  A run's script edits the tree too: build
nothing from the worktree until the run has reported.

**Stopping a run can leave the worktree in the state its script put it in -- read `git status` after a
TaskStop, before the first edit.**  A validation script that reverts files for an old-compiler build restores
them only if it reaches its restore step.  This nearly bit (2026-11-09): a validation stopped during that build
(a review's fixes made it moot) left six check files reverted; `git status` showed it before any edit, and `git
checkout HEAD -- pkg/binate/check` restored them.  An edit made on top of that tree would have been mixed into the
reverted files.

### Before Widening a Check Past a Guard, Find What the Guard Excludes — and Validate on Every Mode

A guard that skips some inputs (`if len(files) == 0 { return }`) may encode a case you cannot see from the
callers.  This has bitten: a new checker rule ("a `.bni` var the `.bn` files never define is an error")
skipped packages loaded with no `.bn` files; a review called that an untested gap, I reasoned "every caller
passes the loader's file list, so no files means an all-`.bni` package" and removed the skip — but the
loader also has an interface-only mode (an interpreter's injected / compiled-in package, read from its
`.bni` alone), so every VM run that imported `pkg/std/errors` failed.  My re-validation ran only LLVM
conformance and lint, which never load a package that way; the VM subset caught it later.  Before dropping
or narrowing a guard, find the producers of the case it skips (here: who hands the checker an empty file
list — `grep` the loader for modes, not just the call sites), and validate a checker change on the VM mode
(`builder-comp-int`) as well as the compiled ones: the interpreter loads packages differently.

It bit again (2026-10-07) in a landing-rebase conflict resolution: upstream had made the native parameter
prologues fail loud on a missing data region (`NeedAlloc`), guarded by `if p.Typ.SizeOf() <= 0`; merging that
into my extracted aarch64 prologue, I dropped the guard on the register path, reasoning that an argument with a
register start has a nonzero size — but the classifier gives a zero-size struct a register start, and the
native aa64 build of bnc failed.  A guard on the side you are merging is a claim about a case: keep it unless
you have checked that the case cannot reach you, and put the existing test for that case (here conformance
1072) into the targeted re-validation of the resolution.
It bit again (2026-12-07), removing a guard outright: a stack of interface instances being populated made an
instance that extends one under construction drop that edge as a "cycle".  With the stack gone the edge
stayed, and the extending instance's method-conflict and `Self` checks then read the half-built parent: a
conflict was missed and the program miscompiled, found only by review.  A guard that drops something also
keeps it from everything after: list what then reaches the code past it, not only whether its own check
still holds without it.
It bit again (2026-12-16) as a report made quiet: a method missing from an interface whose extension clause left a
parent out became the error type with nothing reported, on the claim that a left-out parent's error is always
reported elsewhere.  I checked that claim against `expansionBlocked` alone; `reportCheckError` drops a report made
while the innermost layout frame is blocked, and a parent whose resolution waits there (an alias not bound yet) is
left out with no error at all, so a `.bni` with a genuinely missing method compiled clean.  Two adversarial reviews
missed it; an existing unit test caught it in the validation run.  Before making a report quiet because another
error stands for it, follow that error through `reportCheckError`'s drops (a blocked frame, an absorbed duplicate, a
held report), not only to the function that makes it.
It bit again (2026-12-21) as a copy of a rule: a cascade helper retrying a rejected assignment decayed a named
side to its `Underlying`, recursively, as AssignableTo's loop seemed to.  That loop decays only to an unnamed
composite (a named type over a mistake stays decided beside a scalar) and loops, never recursing, through a chain
of names; the copy hid a genuine "cannot assign" and overflowed the stack on a 100,000-name chain, both caught
by the package's suite.  A helper mirroring another's rule copies its guards and its loop, comments included.

### An Optimization Keyed on "Nothing Touches X After This Point" Must Account for Loops

In a block that can run again, the instructions BEFORE the point run again after it: "no use of x after the
copy in this block, and none in a block reachable from it" says nothing about the earlier part of the same
block on the next iteration.  This has bitten (2026-10-18): the copy-prop pass folded `var y = x` into x when x
was untouched after the copy — but with x declared outside a loop and the copy inside it, the writes through y
(now writes of x) reached the next iteration's copy, a silent miscompile (`10203` instead of `10101`) caught
only by review.  The conformance test had a loop, but declared x inside it, so x was re-created each
iteration.  For any such transform: either require the guarded value to be re-created on each execution of
the block (its definition in the block before the point) or reject a block that can reach itself, and test
with the state declared OUTSIDE the loop as well as inside.

### Debug Miscompiles by Disassembling the Wrong Output EARLY — Don't Theorize Through Rebuild Cycles

When a compiled program misbehaves (hang, crash, wrong output) and a codegen change is suspected, get **concrete disassembly of the broken output and diff it against a known-good build BEFORE theorizing about the codegen mechanism.** The disassembly points directly at the wrong instruction, which usually reveals a simpler root cause than the mechanism you are hypothesizing — and each theory-driven rebuild+test cycle is expensive (a whole-compiler build plus a run).

This has bitten badly (native-backend within-block reload-caching): a hang was attributed to a "mid-instruction clobber-invalidation" gap and chased through ~10 rebuild cycles of escalating machinery (fixup-count generations, threading the assembler through ~45 call sites). The actual bug was unrelated and obvious the moment a working-vs-broken disassembly of the SAME function was diffed: a loop increment stored the PRE-increment value (`str x9, [slot]` where x9 still held the old `i`) — because `AssignReg` appended a duplicate `id->reg` entry and `LookupReg` returned the stale first one. The one-line fix (AssignReg replaces instead of appends) made the whole generation/threading edifice unnecessary, and it was all deleted. Tells you are in this trap: you are on your Nth rebuild testing a *mechanism theory* and still have not looked at the actual bad instructions; each "fix" changes the symptom (hang→abort→hang) instead of resolving it. STOP and disassemble — build a known-good variant (e.g. revert just the suspect line), disassemble the same function from both, and read what actually differs at the miscompile site. On a stripped/self-linked binary, `lldb -b -s <cmds>` disassembling a fixed address range works when `otool`/`nm` show no symbols; `sample <pid>` locates a hang's hot loop by file offset.

### Pre-Existing Test Failures

If tests are already failing when you start work, that is still your problem. Do not assume your work is fine just because tests were already broken — pre-existing failures can mask new issues introduced by your changes. It is sometimes acceptable to temporarily set aside a pre-existing failure and commit your own work first, but in general you should work to address already-failing tests next (or first), unless there is a good, deliberate reason not to. Ignoring pre-existing failures and moving on compounds the problem.

**Before deep-diagnosing a "pre-existing" failure/hang, confirm it still reproduces on CURRENT main — rebase/resync your worktree first.** Your worktree base can be many commits behind local `main` (concurrent workers land constantly), and a failure you observe may already be fixed upstream. Reproducing on a stale base then investigating is wasted effort. This has bitten: a `pkg/binate/repl` unit-test infinite loop was reproduced ~a dozen times and diagnosed at length on a base ~20 commits stale — it was a `bnc` native-codegen miscompile (the VM ran repl fine; only the compiled `test_bin` spun) that a concurrent codegen commit had **already fixed**; rebasing onto current `main` made it vanish (both interpreted and compiled repl suites green). Cheap defense: `git -C <worktree> fetch <main-checkout> main && git -C <worktree> rebase FETCH_HEAD`, then re-run the failing check, BEFORE sinking time into root-causing. If it still reproduces post-rebase, it is genuinely open; if it disappears, `git log <old-base>..main -- <relevant-pkgs>` finds the fix.
It nearly bit again (2026-10-30) through a review: the reviewer's "pre-existing, on main too" finding was
reproduced with a compiler built from the worktree's base, and I filed it as a MAJOR entry and claimed it, while
current main already had the fix (it landed that day).  A review's "on main" means the main its compiler was
built from: before filing such a finding as open, reproduce it with a compiler built from current main.
It bit again (2026-12-28) with my own change: check's suite crashed after three new tests, and I traced it to
the generated test runner's main growing about 390 bytes a test, filed a MAJOR entry, claimed it and wrote
the fix -- on a worktree rebased a minute before work-6's same fix (binate `a63e88fe8`) landed, 53 minutes
before I filed; only the reorder before landing, which conflicted, showed it.  Before filing a failure as new,
rebase onto current main and run it again, and grep the done log as well as the todo file for its cause.
It bit again (2027-01-02) in a self-drive batch: a `.bni` bug found while fixing another (a `len` operand's call
of a function not defined yet, "undefined") was filed, claimed and fixed as a commit of the batch on a worktree
behind main, where another session's fix of it (binate `d9945fe21`) had landed the day before.  A bug
found mid-batch is a new filing too: fetch main and read its log since the worktree's base before filing it.

### IR/Backend Boundary

When modifying the compiler backend (`pkg/codegen`) or IR layer (`pkg/ir`), respect the split defined in `explorations/ir-backend-guidelines.md`:

- **Memory layout** (structs, arrays, slices, managed-slices, managed pointer headers, future interface values) is a **language-level contract** shared by all compiler backends AND the interpreter (for dual-mode interop). It belongs in `pkg/types`, not in any backend.
- **Other language-semantic logic** (name mangling, string constant collection, runtime function manifest) belongs in a **shared layer** (IR, types, or shared packages), not in any specific backend.
- **Target-specific logic** (instruction selection, register allocation, calling convention, type representation format, binary format, debug info) belongs in the **backend**.
- **Type layout functions** (`Size`, `AlignOf` and `Offset` on `types.Type`) must be parameterized by target (pointer size, int size, alignment) — do not hardcode 64-bit assumptions.

If you're adding new functionality to `pkg/codegen`, ask: "would a different backend need this same logic?" If yes, put it in a shared location. For layout-related logic, also ask: "does the interpreter need to agree with this?" If yes, it must be in `pkg/types`.

### Coding Guide

Read `explorations/binate-coding-guide.md` before writing Binate code. Key rules: returning a raw slice (`[]T`) from a function that allocates is almost always wrong — use `@[]T` instead. Raw slices borrow; managed-slices own.

**Never keep a managed-slice temporary (`buf.Concat(...)`) in a raw slice that outlives the statement — an element
of a `@[]*[]readonly char` table in a unit test included.**  The temporary is released at the end of the statement
and the view dangles.  This bit (2026-10-31): a test's table of `.bni` sources built two entries with
`buf.Concat`; the parser read freed memory and failed with `test.bni:2:1: expected declaration` in the compiled lane
and otherwise in the VM lane, which read as a checker bug -- and the next edit to the same test did it again.  Use
string literals (adjacent literals concatenate), or a `@[]@[]char` table.
It bit again (2026-12-16): a new test's table of early and plain programs held one `buf.Concat` among its
literals, and the test failed with NUL bytes and "undefined: X" in its message -- not a checker bug.  A table
that holds one built string is a `@[]@[]char` table, every entry (`buf.CopyStr` the literals).

**A local holding a managed-slice field is managed too (`var at @[]T = s.f`, not `*[]T`).**  bnlint's
`managed-to-raw-assign` rejects the raw form, and only lint sees it: the unit tests and conformance pass.  It bit
(2026-11-29): a checker helper bound an error's `@[]token.Pos` field to a `*[]token.Pos` local, and the validation
run's last two steps, bnlint-self and hygiene, failed on it.  Run `scripts/hygiene/lint.sh` on a change that adds
managed fields before the validation run.
It bit again (2026-11-30), the next day, in a unit test: `var d *[]@ast.Decl = bn.Decls` (a parsed file's
declarations, indexed by the test), and bnlint-self and hygiene failed at the end of the run again.  Test code is
linted too: check each local a new test binds to a field or a call's result.
It bit again (2026-12-20) as a parameter: a walk helper took the name it looks up as `name @[]char` and only
read it; lint's `borrowable-char-param` flagged it in bnlint-self and hygiene, the last steps of a validation
run.  A parameter that only reads a name is `*[]readonly char`; run `lint.sh` before the run, not after.
It bit again (2026-12-26): a new test sliced a managed `src` into `*[]readonly char` locals (`var body
*[]readonly char = src[at:]`), and hygiene's lint failed at the end of the validation run.  A slice of a
managed-slice is managed too: `var body @[]char = src[at:]`.

### Builder Compatibility Constraint

The Go bootstrap interpreter has been retired. The operative constraint for cmd/bnc's tree is no longer "the bootstrap subset" (that term was, by definition, what the Go interp supported); it's **"must be compilable by the current BUILDER bnc"**. Do NOT hardcode a version number here — it goes stale. The exact pinned BUILDER is in the tree's **`BUILDER_VERSION`** file; consult that (and the corresponding tagged `bnc` revision, if you need to know precisely what a given release supports) to determine the constraint. The BUILDER bnc is built from a source snapshot, so its accepted language tracks the tree closely and the gap keeps shrinking.

The BUILDER-compiled surface is **`cmd/bnc` and its dependency tree** — nothing else, and not those packages' test files: every `scripts/unittest` runner and the lint hygiene build tests with the tree's own bnc (gen1 or later) against the tree's own stdlib (`scripts/lib/build-compilers.sh`: "BUILDER stdlib is used in exactly one build — gen1's"), so `_test.bn` files are held only to what the current compiler accepts and may use a tree stdlib API the BUILDER bundle lacks (verified 2026-09-28: a `pkg/binate/link` test calling the then-new `os.RemoveAll` passed its unit tests and hygiene). Everything else (bni, bnlint, the bytecode VM, the runtime, the linter library) is built by `bnc` first and then exercised. Anything in `cmd/bnc`'s transitive imports — pkg/binate/{asm,asm/aarch64,asm/aarch64/isa,asm/aarch64/isa/fp,asm/aarch64/isa/simd,asm/aarch64/neon,asm/arm32,asm/arm32/neon,asm/arm32/sys,asm/arm32/vfp,asm/assemble,asm/elf,asm/macho,asm/parse,asm/x64,asm/x64/apx,asm/x64/atomic,asm/x64/avx,asm/x64/bits,asm/x64/ctrl,asm/x64/evex,asm/x64/flags,asm/x64/gpext,asm/x64/muldiv,asm/x64/optab,asm/x64/prefix,asm/x64/sse,asm/x64/strop,asm/x64/sys,asm/x64/vex,asm/x64/virt,asm/x64/x87,ast,bignum,buf,buildcfg,check,codegen,constval,debug,escape,ir,irbuild,irdata,irgather,irgen,iriface,iropcode,iropt,irsym,irutil,lexer,link,loader,mangle,native,native/aarch64,native/aggcopy,native/arm32,native/blockplan,native/callconv,native/common,native/fold,native/inplace,native/place,native/strength,native/x64,optflags,parser,replname,sha256,stringutils,token,types,types/abi,types/repr,version} (traced from the import statements of `cmd/bnc` and every package it reaches, test files excluded) — must stay BUILDER-compilable.  (`check` is the type checker, split out of `types` (which is now the pure Type data model — layout/ABI/identity/naming); `check` imports `types`, never the reverse.  `types/abi` is the C calling-convention classification — HFAs, SysV eightbytes, AAPCS64 argument placement, the arm32 float ABI, aggregate returns, byval parameters — split out of `types` the same way: it imports `types`, never the reverse.  `types/repr` is the runtime value representation -- the field indices and byte offsets of a raw slice, a managed-slice, a managed allocation's header, a func-value and an interface value -- split out the same way: it imports `types` (for the target's pointer size), never the reverse.  `replname` spells and reads back the internal names a REPL session gives types that shadow others, a leaf (it imports `buf` and `stringutils`) that `types` imports.  `escape` decodes character literals and the escapes of character and string literals (`ParseCharLit`, `HexDigitVal`, the UTF-8 helpers), a leaf that `check`, `constval` and `irgen` import.  `irbuild` is the IR emit/construction API + verifier and `iropt` the optimizer, both split out of `ir` (now the pure IR data model); `irgen` is the IR-gen driver, `irsym`/`irutil` its symbol/util leaves.  `iropcode` is the IR opcode enum + `OpName`, extracted from `ir` as a leaf package; pure consts + one switch.  `irdata` is the backend-neutral static-data manifest — `DataGlobal`/`DataTerm` + the `Build*` record builders — also extracted from `ir` into a package that does not import `ir` (no `@Module`).  `irgather` is the `Collect*` passes that walk a `@Module` to decide which of those records each backend emits; it imports `ir` and `irdata`, and `ir` imports neither it nor anything that does.  `iriface` is the queries over a module's interface registry and the vtables built from it (an interface's methods and parents, vtable sizes and slots, alias resolution, impl method and thunk names), moved out of `ir` the same way: it imports `ir`, never the reverse.) cmd/bnc embeds the assembler to assemble its `.s` runtime files in-process (`pkg/binate/asm/assemble`, which dispatches parse → the arm32/x64/aarch64 encoders → the elf/macho writers), so the WHOLE asm text-assembler stack — `asm/parse`, every arch subpackage, and both object writers — is now in the BUILDER-compiled surface, not merely reachable-in-future.  (`cmd/bnas` is still built by `bnc` first as a standalone CLI tool, but its core is this same BUILDER-compiled `asm/assemble` library.)  `asm/aarch64/isa` is the exact (range-checked, fail-loud) AArch64 instruction-encoder layer under `asm/aarch64`; the backend wrappers and the text parser both encode through it.  Its Advanced SIMD (NEON) encoders are the sub-package `asm/aarch64/isa/simd` (which imports `isa`, never the reverse), split out when `isa.bni` reached its 1000-line cap, and its scalar floating-point encoders the sub-package `asm/aarch64/isa/fp` (likewise importing `isa`), split out when `isa.bni` neared the cap again; the backend's NEON wrappers over them are the sub-package `asm/aarch64/neon` (which imports `asm/aarch64`, never the reverse), split out of `asm/aarch64.bni` the same way.  arm32's NEON encoders are the sub-package `asm/arm32/neon` (which imports `arm32` and `asm/arm32/vfp`, never the reverse), beside its VFP ones in `asm/arm32/vfp`.  x86-64's SSE encoders are the sub-package `asm/x64/sse` (which imports `x64`, never the reverse), split out when `x64.bni` neared its 1000-line cap; x64 exports the encoding support it uses (`EmitRex`, `EmitModRM`, …).  Its string instructions and repeat
prefixes are the sub-package `asm/x64/strop`, and its control instructions (enter / leave, the loop family, retf,
iret, hlt, pause, the traps int / int3 / int1 / ud2, syscall / sysret / sysenter / sysexit) `asm/x64/ctrl`, and
its bit instructions (the bit tests, scans and counts, and BSWAP) `asm/x64/bits`, its atomic exchanges (XADD,
CMPXCHG, CMPXCHG8B / 16B) `asm/x64/atomic`, and its one-operand multiplies and divides with CBW .. CQO
`asm/x64/muldiv` -- moved out of `x64` to make room in `x64.bni` -- and APX's instructions of its own (jmpabs,
pushp / popp) `asm/x64/apx`, each importing `x64`, never
the reverse.  Its general-purpose extensions (BMI1 / BMI2, TBM, ADX, MOVBE, CRC32) are `asm/x64/gpext`, which encodes
through `asm/x64/vex` (the VEX and XOP prefixes, which the AVX encoders are to share); the prefixes written as
instructions (segment overrides, data16, rex64, lock, xacquire / xrelease) are `asm/x64/prefix`, the flag
instructions `asm/x64/flags`, the x87 instructions `asm/x64/x87` (native/x64 imports it), the system
instructions (control / debug / segment registers, descriptor tables, MSRs, cache and TLB control, xsave, port I/O)
and extensions (TSX, CET, user wait, UINTR, Key Locker, PadLock, LWP, ...) `asm/x64/sys`, and the virtualization
and trusted-execution instructions (VMX, SMX, SVM, SGX, TDX, SEV-SNP) `asm/x64/virt`.  The VEX-encoded vector
instructions (AVX and its extensions) are the instruction table `asm/x64/avx`, which encodes through
`asm/x64/vex` (and AVX-512's EVEX forms through `asm/x64/evex`, the EVEX prefix) and takes XMM operands from
`asm/x64/sse`; `asm/x64/optab` is what the sse and avx tables share
(reading a table's text, the general operand classes), a leaf both import.  The stdlib and builtins packages `cmd/bnc`'s tree imports (`pkg/std/{cmp,errors,flags,fmt,hash,mapfn,os,os/process,strconv,strings,table,vec}`, `pkg/stdx/slices`, `pkg/builtins/build`) are NOT compiled from this tree's `ifaces/` / `impls/`: `scripts/build-bnc.sh` builds gen1 with `--base "$BUILDER_LIB"`, prepending only the tree root and `ifaces/toolchain`, so they resolve to the BUILDER bundle's own `lib/`.  The constraint there is that the pinned BUILDER's bundled stdlib already has every package and API the tree uses — a stdlib addition reaches `cmd/bnc`'s tree only through a BUILDER release.  cmd/bnc also links programs in-process via the self-hosted linker (`pkg/binate/link`, reached by `--linker bnld`), so `link` and its `pkg/binate/sha256` dep (the Mach-O ad-hoc code-signer's SHA-256) are in the BUILDER-compiled surface too — the linker library must now stay BUILDER-compilable (proven by the gen1 build).  (`link` also imports `asm/*`, `buf` and `stringutils`, listed above.)  `native/callconv` is the calling-convention model (`CallConv` + ABI queries + C-ABI adaptation + type classifiers) the native backends and `codegen` share, split out of `native/common`.  `native/inplace` is the in-place frame analyses (AggLoadElision, CallResultSlots, RetbufLocal, LastUseArgLoads, InPlaceParamSlots and their use index) that native/common's PlanFrame, codegen and the VM ask, split out of `native/common`: it imports `callconv`, never `common`.  `native` reaches the three backends (`native/x64`, `native/aarch64`, `native/arm32`), which share `native/fold` (fold/fusion analyses), `native/strength` (constant strength reduction) and, on x64 and aarch64, `native/aggcopy` (aggregate-copy plans).  `native/place` is the placement-randomization measurement aid behind bnc's hidden `-fnative-place-seed` / `-fnative-place-mode` switches (`PlaceOptions`, `PlaceHash`, the per-function filler rule), imported by `native`, `native/common`, each native backend (`native/x64`, `native/aarch64`, `native/arm32`) and `cmd/bnc` itself.  `native/blockplan` is the native backends' block layout behind bnc's hidden `-fnative-block-layout` switch (the layout modes, `BlockPlan`, `PlanBlocks`, and the checks of a plan and of each block's end), imported by `native/common`, each native backend and `cmd/bnc`.  `optflags` registers bnc's (and bni's) `-f<pass>` / `-fno-<pass>` switches on a `pkg/std/flags` FlagSet.

All BUILDER-compilable code must:

1. **Stay within what the pinned BUILDER accepts.** At this point there are very few *language* constraints — the BUILDER's accepted language is close to the full language (interfaces, generics, function values, etc. all work in the BUILDER-compiled tree today), and the gap keeps shrinking. So do NOT work from a hardcoded feature blocklist (it goes stale). When in doubt whether the pinned BUILDER supports a construct, **test it directly** against the BUILDER (`scripts/fetch-builder.sh --tool bnc`) per the note below. The evolution from here is mostly *capability*, not language: expanding the standard library (sometimes via `stdx` → `std` promotion cycles) and adding tooling (e.g. our own linker, `bnld`). So the practical BUILDER question is usually "does the pinned BUILDER's tree/stdlib already have what I'm importing?" — which the gen1 build answers. (`explorations/bootstrap-subset.md` is a historically-framed list, useful for context but not authoritative on the current BUILDER.)
2. **Be correct with respect to the full language spec** — the code must not rely on BUILDER-specific quirks that diverge from the intended language semantics. See `explorations/claude-notes.md` for the language design decisions.

For code that is *not* BUILDER-compilable (because it lives outside bnc's tree), you may use the full language freely. Code inside bnc's tree (not its tests — see above) must stick to what the pinned BUILDER accepts — but per item 1, that gap is now small, so this rarely bites at the language level.

When adding new dependencies to bnc's tree, audit the dep for BUILDER compatibility. When pulling a package out of bnc's tree (e.g., cmd/bnlint), follow the established workflow: switch any callers that previously routed through the bootstrap path to build-via-bnc first (see `scripts/build-bnlint.sh`, `scripts/build-bnas.sh` etc.), and update this section.

**Before annotating/extending a BUILDER-compiled package with a NEW language feature, verify the current BUILDER actually supports it** — the pinned BUILDER bundle lags the tree, so a feature that the *current* compiler handles (a new annotation syntax like `#[build(...)]`, a renamed exported symbol, a new builtin) may not parse/resolve under the BUILDER. If you introduce it into cmd/bnc's BUILDER-compiled tree (or anything that tree imports), the gen1 build breaks (`expected ;, got [`, `undefined: <symbol>`, …). This is a parse/resolve-level constraint *on top of* the "stay within what BUILDER accepts" list above, and it bites exactly when a feature is newer than `BUILDER_VERSION`. Test it directly — run the BUILDER `bnc`/`bnlint` (`scripts/fetch-builder.sh --tool bnc`) on a snippet using the feature — rather than assuming; recon that only checks the current compiler misses it. (This is how the build-constraint migration's `#[build]`-on-`pkg/bootstrap` and the `build.bni` `ARCH_AARCH64` rename both surfaced: the BUILDER predated both, so the fixes were a BUILDER bump or a temporary back-compat shim, not "just annotate it.")

**Build gen1 (`scripts/build-bnc.sh`) after any change to a package in cmd/bnc's cone, before starting a
validation run — the unit tests do not exercise the BUILDER.**  `ut.sh` / `bnc --test` compile a package with
the CURRENT compiler, so a construct only the pinned BUILDER mishandles passes them.  This has bitten
(2026-10-18): native/common's frame tables moved to `vec.Vec[int64]` beside its `vec.Vec[int]`; every native
unit test passed, and the whole conformance part of the validation died at "Building gen1 compiler" (bnc-0.0.16
makes `Vec[int]` and `Vec[int64]` one instance — fixed on main by `50d176225`, after that BUILDER).
The same holds for any edit made after the last build: `bnfmt --check` only parses, so a local declared twice
(2026-11-03, a `var real` in a function that already had one) passed it, and every step of the validation run
that followed failed at the first build.  Run the changed package's unit tests before the validation script.
It bit again (2026-11-17) in a conformance fixture: a `var Sub` added to a test package's `.bni` after the test's
last run had no `.bn` definition; `bnfmt --check` passed it, and the test failed in every mode of the validation
run.  Run each test edited since its last run with a prebuilt compiler before starting the validation script.
It bit again (2026-12-07): a case added to a new conformance test was never run before the validation; it hit a
pre-existing false cycle, and the test failed in both modes.  A test written since the last build counts as edited.
It bit again (2026-12-07): a fix drafted in the scratchpad compared a managed-slice with `nil` (`met != nil`); its
`bnfmt --check` passed, the validation run started at once, and every build in it failed on `mismatched types`.
A draft applied from the scratchpad is an edit since the last build: compile its package before the run.
It bit again the same day: an edit script dropped a file's `strings` imports with the calls into a helper but
not the helper, which still used them, and every build in the run failed.  Every time, not only the first.
It bit again (2026-12-08): a drafted os test bound `err.Error()` (a `@[]readonly char`) to a `@[]char` local; the
draft's dry run parsed it (`bnfmt --check`), which checks no types, and the run's tests, revert check and lint all
failed on it.  A dry run's parse is not a compile: build the test's package before the run, or stop the run there.
It bit again (2026-12-14), in a review round: `if wp == nil` on a managed-slice local went into the worktree by script,
and the validation run started at once; its bnc build failed, and its probes ran an old bnc left at the same output
path, whose results read as passing.  Compile the package before the run, and have a run that builds a compiler
remove the output path first and stop when the build fails.
It bit again the same day: a test reworked to report every failing case passed `fails.String()` (a `@[]readonly
char`) to `fail`, which takes a `@[]char`, and the revert-check run started with it uncompiled; every build in the
run failed.  After the last edit to a test, compile its package before starting the run -- every time.
It bit again (2026-12-25): a drafted check test passed `nil` to `slices.Append[@[]char]`, whose `@[]@[]char`
takes no nil; the draft's `bnfmt --check` parsed it, and the validation run's check build, bnlint-self and
hygiene's lint all failed on it.  A test drafted in the scratchpad compiles before the run, every time.
It bit again the same day, hours after that note: a new cmd/bni file drafted in the scratchpad compared an
`@errors.Error` with `nil` (Binate tests it with `present`), and every build in the validation run failed.
Code drafted in the scratchpad is no different: compile its package before starting the run.

**Do not select a field straight off a `bit_cast` (`bit_cast(@T, p).f`) in BUILDER-compiled code — bind it to a
local first (`var d @T = bit_cast(@T, p)`, then `d.f`), the tree's idiom.**  A BUILDER older than binate `ab2e981a`
emits invalid LLVM IR for the direct form (`ptrtoint i8* … to %T`), so the gen1 build fails.  This bit (2026-10-19):
the unit tests passed (they are compiled by the current compiler, which has the fix), and only the full build
failed, costing a validation round.

### A BUILDER Release Is Expensive — Never Rush One to Unblock a Task

Cutting a new BUILDER (a released `bnc` used to build gen1, pinned via
`BUILDER_VERSION` / fetched by `scripts/fetch-builder.sh`) has **permanent,
cumulative cost**: every future build forever bootstraps through it, so each release
adds a rung to the bootstrap/build ladder that can never be removed. A BUILDER
release is therefore **never** justified merely to unblock the task in front of you —
proposing one to make dependent work land sooner is optimizing for your own
convenience at a permanent cost to the project (this has drawn a sharp "don't be so
selfish" correction).

Concretely, when a fix must be *in the BUILDER* before some dependent work can land
(e.g. a checker fix that forwarder-using generic packages depend on, before those
packages can be promoted): land the fix normally (it builds through the *current*
BUILDER since it adds no new-to-BUILDER feature), **park** the dependent work on a
branch, and let a BUILDER cut happen only when independently justified — batched with
other reasons, at a natural release point. Surface the dependency and let the user
own the timing; do not frame "cut a BUILDER" as the obvious next step.

### Cutting a Pre-Release: Bump VERSION First, Then Tag the Commit Before the Bump

A pre-release tag `bnc-X.Y.Z-preN` marks the last commit whose `VERSION` is `bnc-X.Y.Z-preN`.  So before
tagging, land a commit bumping `VERSION` and `pkg/binate/version/version.bn` to `preN+1` (as `457e2956b` did
after pre1), then tag that commit's PARENT and push the tag: `git -C ~/binate/binate tag bnc-X.Y.Z-preN
<parent>`, then `git -C ~/binate/binate push origin refs/tags/bnc-X.Y.Z-preN` (tags are lightweight).  The tag
push starts `.github/workflows/release.yml`, which builds and publishes the bundles.  I once proposed tagging
main directly, which would leave main's `VERSION` naming a version already released; the user supplied the
missing step ("Before tagging pre2, you must also push a commit bumping VERSION (and version.bn) to pre3.").

### Tools

`ditty` (https://github.com/viettrungluu/ditty) should be available in PATH and may be helpful for running lldb (or other REPLs) "interactively" via separate commands.

**Run tree tools (`bnfmt` etc.) from a CURRENT build — never a stale scratch binary.** A tool that
rewrites files (`bnfmt -w`) silently corrupts them if it predates a language feature or carries a
since-fixed bug.  This has bitten: an old scratch `bnfmt` build, reused across a whole session, deleted
every `defer` statement in a file it formatted (a `defer os.RemoveAll(dir)` vanished from a test; the
tree's current `bnfmt` keeps it) — caught only by review.  Rebuild with `scripts/build-bnfmt.sh -o <path>`
at the start of a task (and after a resync that touches `pkg/binate/fmt` or the parser), and read the diff
of every file a formatter rewrote.

**The layout hygiene enforces is the PINNED bnfmt's, not the tree's.**  `scripts/hygiene/bnfmt-format.sh`
checks with the CHECK_TOOLS release's bnfmt (`scripts/fetch-builder.sh --check-tools --tool bnfmt`), and a tree
build can lay a line out differently (a layout fix not yet released).  This bit (2026-10-23): a file formatted
with a tree-built bnfmt, which wrapped a long call differently, failed `bnfmt-format`.  Before committing, run the
pinned bnfmt's `--check` (or `-w`) on the files you changed; keep a tree build for checking a fmt change itself.
It bit again (2026-10-29): I formatted the `.bn` files I had edited but not `pkg/binate/asm.bni`, where a new
struct field re-aligned its neighbours; hygiene failed after a full validation run.  List the files to format
from git (`git diff --name-only HEAD | grep -E '\.bni?$'`), `.bni` files included, not from memory.

**Read a script's argument handling before running it with a flag it may not take.**  A script that ignores an
unknown flag runs its default action: `docs/scripts/gen-annex-a.py --help`, run to see its usage, rewrote Annex A
(2026-11-04; the annex was current, so nothing changed).  Read the usage in the script's header instead.
It bit again (2026-12-26): `conformance/run.sh --xpass`, a guess at its `--check-xpass`, printed the usage and ran
no test.  Grep the script for a flag (`grep -n -- --check conformance/run.sh`) before a run that relies on it.

### Decision-Making

Don't make assumptions or value judgements about what's "worth doing" or "not worth the trouble." When unsure whether to do something (e.g., split a test file, refactor a helper, change an approach), ask the user instead of deciding unilaterally.

**Every fact in a decision question must be checked in the code it describes.**  This has bitten (2026-10-23):
asking which ABI rule func-value dispatch should follow for a zero-size argument, I said "LLVM and the VM give it
no slot", relying on a comment in types/abi that called its predicate the VM's source of truth.  The VM's own
trampoline maps one word to every parameter, so it sides with native.  The user picked the option my wrong fact
favored, and the question had to be asked again.  Before putting "X does Y" into a question or a todo entry, read X.
It bit again (2026-11-11): recommending a per-function block-label counter, I said a stale jump to a block a pass
had dropped "always names an undefined label".  The dropped block is freed at the next `AddBlock` (`appendBlock`
drops the builder that held it), so the jump dangles; a review found it after the user had chosen that option.
A claim about where a raw pointer leads is a claim about what keeps its target alive: check that too.
It bit again (2026-11-15): asking how far the back-end deep-nesting stages should go, I said the 1024-level type
depth cap "already bounds every recursion over a type's parts".  type.named.depth ends a chain at a cycle through an
indirect part, so a ring of 20,000 structs (each holding a pointer to the next) nests two levels, and LLVM codegen's
struct discovery, which follows a pointer into the next struct's definition, crashed on it; a review found it after
the user had chosen.  A bound stated in a question is a claim about every input: read the rule's exceptions.
It bit again (2026-11-23): asking whether to close the cast retype's quadratic, I gave the parser's nesting limit
(512) as the bound on a retype's depth; a chain of aliases (`type S0 = @[]S1`, ...) nests a type past it, to the
1,024-level type cap, and a review found it after the user had chosen.  Declarations compose a type's nesting: a
bound on one type expression is not one on a type.
It bit again (2026-11-22): offering to split native/common.bni to make room, I said its aggregate-load elision
section was about 85 lines and would move on its own; it was 37, and its code shares funcUses and the alloca scope
check with PlanFrame's analyses, so they had to move too.  The user had chosen the split, and the question was asked
again.  Before offering to move a section, count its lines and grep what its code calls and who calls that.
It bit again (2026-11-14): asking whether to remove bnfmt's signature hold (`claimHeldGap`) as dead, I said no
valid source reaches it, reasoning from the types' gaps alone; a line comment inside a `__c_global` (which prints
none of its comments) in a signature type's array length still does.  "Unreachable" is a claim about every path
in: list them, the known open gaps included, and probe each.
It bit again the same day, after that note: I listed the hold's gaps by the token each one starts after, ruled each
out by the line break that token forces, and probed after those tokens; a 77,672-file corpus sweep agreed.  But a
gap can span an opener the printer drops (a single result's `(`), and a review found three sources and a comment
the hold deletes.  For each gap, list every token from its start to its end, dropped ones included, and probe a
line comment after each where one can stand.
It bit again (2026-11-16): asking how bnas should treat `xacquire` / `xrelease`, I wrote that GNU as takes them
before "an xchg with memory"; every register xchg I had probed used the accumulator (`xchg eax, ebx`, the 90+r form),
and GNU as goes by encoding -- it takes `xacquire xchg ecx, ebx` (87 /r).  A review found it after the user chose.
Before stating a reference tool's rule, probe each operand form the rule separates, with operands that avoid the
special encodings (the accumulator, a count of 1).
It bit again (2026-11-16): an option for bnfmt's annotation-block layout, "Like a call's args", said a block the
source wrapped "stays wrapped (fill style)", and its preview showed one kept on two lines; the user chose it.  A
call's argument list re-fills onto one line when it fits, keeping a break only after an opener that ends its line,
so the code built to the option joined that block.  When an option borrows another construct's behavior, run that
construct through the tool before describing it.
It bit again (2026-11-17), in a todo entry: I filed `#[x] /* c */ import "b"` printing `import /* c */ "b"` as
bnfmt moving a comment, judging it by a declaration's output, and the user said yes to fixing it; the import printer
does it on purpose (TestFormatImportCommentBeforePathTravels pins it, and a test of my own from the day before did
too).  Before calling a tool's output a bug, grep its tests for the construct (`grep -n '\*/ import' <pkg>/*_test.bn`).
It bit again (2026-11-20): I filed "an empty import group that ends the section gets a blank line above its
comments" as a bug; a plain comment after the last import gets the same, and a test pins it.  Before filing
behavior in one construct as a bug, run the nearest plain construct in the same spot through the tool.
It bit again (2026-12-10): asking whether to add an expected-fail test for a bug in every mode, I said it would need
markers in about 13 modes and would go stale, as a reason against it; conformance/run.sh takes one `.xfail.all` for
a test failing in every mode, and the last expected-fail test on main had used it.  Read the runner's help before
saying what a test costs.
It bit again (2026-12-18): an option said the `len` gate walking a receiver's type would make `var V = W.m()`
(T reading V) a cycle in every order; main accepted it through the checker's member selection, which reads
only T's declaration for a field of the name (readyMemberBase), so the gate never saw it.  The user chose that
option, and it was asked again.  Before an option says a change fixes a behavior, find the code that produces
that behavior.
It bit again (2026-12-22): asking whether to keep a REPL sweep's re-check of parked impls, I said an impl's recorded
instance goes stale only through a rebinding that already releases it for a re-check, so the re-check was redundant
(the check suite passed without it), and the user chose to drop it.  The release happens, but the sweep forms its
groups from the impls' keys before it re-checks them, so an impl and a method both waiting on an import never
resolved -- shown by a review session I had in hand and ran only afterwards.  Before calling a site redundant, run
every end-to-end probe at hand against a build without it, and check WHEN the covering mechanism runs, not only that
it does.
It bit again (2026-12-28): a review reported "promoted methods are not taken by their results alone" as a gap, and I
put it to the user as a method a `len` operand calls under the decision on calls; the user chose to fix it in the
change.  Binate has no promotion: spec §7.4 stores an embedded field as an ordinary positional field ("no field or
method promotion from embedded fields is provided"), so the rejection was the language.  Before a reviewer's claim
about what a construct does goes into a question, run the construct's plain form (here a promoted call in `main`)
and grep the spec for it.
It bit again the same day in a todo entry: a review reported a bare `const` member's error "at the explicit
member's line", and I filed it as an open bug -- and the user agreed to an expected-fail test for it -- without
reading the reported line against the source; it was the bare member's line, in the review's own recorded output.  A
position in a reviewer's report is a claim too: open the file at that line before filing.

**Before recommending an option, look for a decision the user already made on the same question.**  This has
bitten (2026-10-30): asked whether uses in a new generic instance's body should make a parked REPL declaration wait,
I recommended "Count it" (the instance calls the new definition) without mentioning plan-irgen-checker-types.md
decision 7 (2026-10-14: a generic's names mean what they meant where it was declared), which it contradicts; the
user chose it, and it had to be reconciled nine days later.  Grep the plan docs' decisions and the todo entries for
the topic, and put any recorded decision into the question.
It bit again (2026-11-02): a todo entry said 25 unit-test files set a 64-bit arch without the LP64 layout -- a
count of files with no direct `SetTarget` call, relayed from a review.  Each package has a `setTarget64()` helper
that calls it, and every one of those tests ran it first.  A grep for a call misses the helper that wraps it: read
the functions, not just the file list.
It bit again (2026-11-14): the option text for x86-64 `@GOTPCREL` operands said a written addend would be taken, as
clang does, and the user chose it; the user had decided on 2026-10-14 (AArch64's GOT forms) to keep rejecting GOT
addends, and the conflict surfaced only while implementing.  An option's details are claims too: grep the todo and
plan files for each one (here `GOT.*addend`) before putting it in a question.
It bit again (2026-12-07) as code, in a self-drive batch: a todo entry's "Fix: match clang" (reject a `.fill`
value read from a later label, a difference across an alignment) was written, validated and sent for review before
plan-aa64-asm-symbols.md decision (a) "Anywhere" (2026-10-05: label differences a superset of clang) turned up,
and the commit was archived.  An entry's stated fix is a claim too: before a fix's first line, grep the plan docs'
"Decided" lines and the done log for its area.
It bit again (2026-12-22): three questions on making a method selected on a package variable ready its type
("Next commit", "Value only", "Include them now") called the cycle forms "per spec as written" and offered "a method
call needs only the receiver type's declaration" as a spec change; the user had decided exactly that on 2026-11-01
(`V.M()` in T's own length is valid, binate `9250bf678`).  Implementing the choices failed 25 check tests.  Before
a question changes what a form means, grep the done log for the form (`V.M()`) and the tests it would flip.
It bit again the same day, in the question that put that conflict to the user: it cited the 2026-11-01 decision and
left out the 2026-12-20 one ("Cycle, as written", landed in binate `ca9de630b`), so the answer reversed landed tests
the question never named, and it was asked a third time.  List every decision on the form, landed ones included.

**A bug with an obvious fix is OPEN, not NEEDS DECISION.**  NEEDS DECISION is for a real choice the user owns (a
design alternative, a scope or a language question).  This bit (2026-11-02): three pre-existing target-setup bugs
found by a review were filed as NEEDS DECISION and put to the user that way; the user: "it seems like the former
should just be fixed? What's the decision?"  There was none.  File such a bug as open, say what the fix is, and
offer to do it.

### C-Free Target

We are building a language that can operate in a C-free system. The *only* reason to ever use C is to interface with existing C-based systems (e.g., to do "syscalls", since we don't want to implement our own direct syscalls yet).

### Foundational Libraries (the Assembler) Must Be Comprehensive; No Latent Footguns

When building the assembler (`pkg/binate/asm/*`) or any foundational library,
implement the COMPLETE, coherent instruction/API set — not just what a current
consumer happens to need. "No consumer yet" is NOT a reason to omit an encoder,
an addressing mode, an arrangement, or an immediate form: these libraries are
meant to be comprehensive. Do not propose deferring encoder coverage for lack of
a caller (this drew a correction: "we want the assembler comprehensive, so not
having a consumer is not a reason to omit").

Latent footguns are equally unacceptable: an assembler primitive that silently
mis-encodes some input (e.g. `Add`/`emitDPOp` silently mis-encoding a negative
immediate — the AArch64 ADD/SUB-immediate field is unsigned) must be FIXED, even
with no current triggering caller. "No one is shooting off your foot right now"
does not make a loaded gun on the floor acceptable. Fix it, or if genuinely out
of scope, raise it and get a decision — never classify it as acceptable merely
because it is latent.

**Making an encoder fail loud can break a caller that relied on its silent
behavior — audit for RELIANCE, not just for out-of-range callers.** This has
bitten: the arm32 Operand2 encoder was changed to reject immediates outside the
32-bit range instead of silently keeping the low 32 bits; native
`emitConstInt32` fed `IntVal` straight into `Mov(Imm(val))` and depended on that
truncation (IR-gen hands it an int-typed constant wider than 32 bits), so every
native arm32 program failed to build. The implementer had flagged exactly this
dependency in an open question, and it was not resolved before the change went
to review. When tightening a foundational primitive: grep its backend callers
for any that pass values whose meaning depends on the old truncate/mask/drop
behavior, move that intent into the caller explicitly, treat any implementer or
reviewer open question about such a dependency as a blocker for the same change,
and run that arch's native conformance before calling the change done.

**A new mnemonic can change how an existing one splits into name, condition and `s`.**  This bit
(2026-11-01): adding arm32's `sb` made `sbcs` read as `sb` with condition `cs`, not `sbc` with `s`, so
the bare-metal runtime's `aeabi_int.s` stopped assembling and every bare-metal link failed; the
earlier steps' case lists had no `sbcs`, so the old-versus-new sweep passed.  When adding names, check
every existing mnemonic plus a condition or `s` against the new ones, and assemble the runtime `.s`
files (`runtime/*/`) with the new bnas before the validation run.

**Before calling a clang behaviour a quirk, rule out that a probe's names mean something
else.**  This has bitten: aliases named `B2`, `B4`…`B7` made `b B2` fail in clang while `b B`
worked, and I reported "clang rejects a branch to some alias forms" — but `b2`…`b7` are the
SIMD byte registers, so clang (and our assembler) read `b B2` as a branch to a register.
Name probe symbols so they cannot be registers, conditions, shifts or other keywords of
the arch (`lbl`, `A`, `C`, not `B1`/`x3`/`eq`), and when one form fails and a near-identical
one works, look for what differs in the names before blaming the assembler.
**Before recording that clang rejects a form, probe it with every feature the form needs in effect.**  This has
bitten (2026-11-03): "clang rejects `vldr.16 s0, lbl`" went into the plan and a commit message as a kept
difference, from a probe in the default context, which has no FP16; with `.arch armv8.2-a` and `.arch_extension
fp16` clang takes it, and a review caught it.  A rejection in a context without the feature is the gate's.
**Derive a field's bit layout from values whose bits differ, and sweep every value of a small field.**  This bit
(2026-11-08): arm32 VFMAL's Q-form lane (two bits, M:Vm<3>) was laid out as Vm<3>:M from clang's words for lanes 0
and 3, which encode alike either way, and the comparison corpus had no lane 1 or 2, so lanes 1 and 2 silently
swapped and the commit message claimed every encoding agreed; a review caught it.  Probe lanes 1 and 2, registers
with one bit set (1, 2, 4, 8, 16), and put a sweep of every lane and a spread of registers in the corpus.

### The Native Backend Is the Goal; LLVM/clang Is a Stopgap — Closing the Gap Is the Point

The **native backend is THE backend** — the intended, permanent code generator. The **LLVM/clang backend is a STOPGAP** that exists only until native reaches parity, and is slated for eventual deletion. It is NOT a "production backend" and native is NOT a "bare-metal-only fallback." Do NOT invert this: never describe native as existing "for targets where clang isn't available," never frame clang as the real/fast backend that native merely approximates for special cases. That is fabricated and backwards (this drew a furious correction — "CLANG IS A FUCKING STOPGAP … we'll just have to delete clang support so it's clear").

**Consequences that must shape performance work:**
- The **native↔LLVM codegen performance gap is a first-class problem that must be NARROWED**, full stop. When native-generated code is slower than LLVM-generated code for the same program, that is a defect in the native backend to be fixed — not an acceptable tradeoff, and not something to reframe as "well, is the ratio even the goal?" **It is the goal.** Do not entertain, amplify, or "surface for decision" any framing that questions whether closing the gap is worth it (e.g. "maybe just make native builds faster in absolute terms instead"). Reject such framings; they are wrong.
- **"General throughput" wins (faster on BOTH backends) do NOT close the gap** and are therefore a *different, lower-priority* objective for this effort — the earlier instinct to keep them distinct from gap-closers was correct. A gap-closer makes native match what LLVM already does (e.g. LLVM vectorizes a loop that native emits scalar → make native vectorize it too).
- Where LLVM's win comes from a **libc call it emits** (e.g. it lowers a zero-fill loop to `bzero`/`memset`, a byte-copy to `memcpy`), closing the gap means writing an **equally-fast native implementation in our own asm** (DC ZVA / NEON / SSE) — that is C-free-legal (asm is not C) and is exactly the work, not a reason to declare the gap unclosable.

### Performance Optimization Work — Read the Guide, Measure Carefully, Follow Through

Before doing any performance-optimization work, read `explorations/perf-optimization-guide.md`. It covers what counts as a result, when to keep going, and how to measure so the number means something. The four rules it exists to enforce:

- **A 1% — or 0.1% — improvement is a result, not a failure.** Performance is won that way and no other, so do NOT discard a working optimization because the number came out smaller than you hoped, and do not report such a result as disappointing. The corollary is a hard requirement: your measurement precision must beat the effect size, so establish the noise floor (same binary against itself) BEFORE drawing any conclusion from an A/B.
- **An optimization that underperforms is a question, not a verdict.** Do NOT be quick to abandon it — investigate the disassembly and find out *why*. Usually it never fired at all, which timings cannot show and a disassembly diff answers immediately. Only a root-caused shortfall is a conclusive negative result (and those are worth as much as the wins — they stop the lever being retried forever).
- **Do NOT thrash.** You always think the grass is greener on the other side — that some other optimization is a bigger lever for less effort. It isn't: pivot and exactly the same thing happens one lever over, and the session ends with several half-finished optimizations and no landed improvement. Follow through until the work either lands or yields a root-caused negative result. The tell is a pivot proposal arriving right after a disappointing measurement with no investigation in between.
- **Measure properly on this box.** Interleave A/B runs within a single run (never all of A then all of B); measure **user CPU time**, not wall clock; **alternate the A/B order** across rounds so thermal drift cancels instead of becoming a consistent bias; and verify you actually built what you think you are measuring (both arms rebuilt, identical flags, the right target arch — `--backend native` on an arm64 box builds aarch64, so an x64/arm32 change looks falsely neutral). Write and COMMIT scripts for any measurement worth running twice.
  An A/A noise floor runs two copies of the binary at different paths: a script that keys its samples by the
  binary's path pools both sides into one list and reports a ratio of exactly 1.0000.  This bit (2026-11-22): a
  compile-time A/A read 1.0000 until the base compiler was copied, which then read 0.9924.
  Compare stack use across backends by everything the prologue takes, pushes included: aarch64 LLVM saves its
  callee-saved registers with pre-indexed `stp ..., [sp, #-N]!` before its `sub sp`, while native keeps them inside
  the frame it subtracts.  Counting only the `sub sp`, I reported native's frames at 2.4x, then 1.6x LLVM's for
  irgen; with the pushes counted the ratio was 1.24x (2026-11-23).

### A `same()` Check on a List Is Fooled When It Shrinks and Grows Back in Place

A cache keyed on a list's view (`same(indexFor, list)`: the `{data, len}` pair) passes for current whenever the pair
matches -- and a list popped in place (a vec's `Pop` keeps the backing) and pushed back to the same length is the
same pair with other contents.  This bit (2026-11-24): an index of Module.Funcs checked that way went stale after
the REPL's undo popped functions and later entries pushed as many back; a review's probes showed missed names and
keys over freed names.  A writer that shrinks the list in place drops the cache, and an append that cannot extend
the cache drops it, so it can never match again; a cut that the next append answers with a fresh backing is safe.

### A Table's `Put` Keeps the Key It Is Given

A table's `Put` on a key already present stores the key it is given, not just the value (table.bni: "Keeping the
freshest key"), so with a borrow key (`*[]readonly char`) every `Put` must pass a key whose bytes outlive the entry.
This bit (2026-11-25): a name list counting its names in a table re-`Put` each count with the entry's own name -- on
a pop, the entry just popped, freed on return -- reasoning that the key stayed the first entry's; the commit's own
test failed and a review traced it.  Give the value the owning copy (`{n int; name @[]char}`) and always
`Put(v.name, v)`, or insert with `GetOrPut` only.

### Putting a Call Under a Condition Also Skips Its Arguments' Side Effects

Before wrapping a call in an `if`, read its arguments: one may do work the code after it relies on.  This bit
(2026-11-08): gating `noteGenericImplDecl(gc, d, pkg, di.use(gc, d))` on a new predicate also skipped
`di.use`, which points the import aliases at d's file for the `collectImportedImplsFromDecl` call on the
next line; the stage-2 bnc build died with "generic interface hash.Hasher ... was never registered".  Hoist
such an argument into a local before the condition.

### An Index Expression Reads Its Base Before Its Index

`x[f()] = v` evaluates `x` first, then `f()` (spec `expr.index.eval-order`), so an index call that replaces
`x` writes into the buffer it replaced.  This bit (2026-10-31): `s.Data[ensureCapacity(s, 1)] = val`, written
to save a call, indexed the old 1024-byte buffer once the section grew -- index out of bounds in every assembler
test past 1 KiB and in every native build.  Take such an index into a local first.

### Language Semantics

**NEVER change language semantics (type system rules, implicit conversions, assignability, etc.) without explicitly asking the user first.** This includes adding new implicit conversions (e.g., `[]T → @[]T`), changing type compatibility rules, or modifying how the type checker accepts or rejects code. If a type error blocks your work, fix the code that's wrong — don't change the language rules to make it compile.

### Don't Make Shit Up About the Binate Language

Don't make shit up about the Binate language. If something is unknown, the **spec** (`docs/spec/`, with `docs/spec/binate.ebnf` the canonical grammar) is the authoritative source — go read it. Do NOT "infer" properties you think *should* be true based on other languages (e.g., Go): Binate is its own language and diverges deliberately (no built-in maps/append, refcounting not GC, raw vs managed slices, explicit interfaces, `@T`/`*T` pointers, …). "Go does X, so Binate probably does X" is exactly the failure mode to avoid.

When the spec is genuinely ambiguous or silent, the discussion docs (`explorations/claude-notes.md`, `explorations/claude-discussion-detailed-notes.md`, and the other `explorations/` design docs) are references for **intent** — use them to understand *why* a decision was made and where the language is headed. If a question remains after consulting the spec and the discussion docs, **discuss it with the user** rather than inventing an answer or silently picking one. State plainly when you don't know; a checked "I looked and the spec says X" or an honest "the spec doesn't cover this — here's what the notes suggest, what do you want?" both beat a confident fabrication. (See also **Never Fabricate Language** in memory: don't state Binate behavior as fact without checking.)
It bit (2026-10-28) in a unit test: a switch test put `case 2` beside a `float64` tag, assuming Go's rule
that an integer constant converts to a float type.  Binate assigns an integer literal only to an integer type
whose range holds it (`const.untyped`), so `var g float64 = 2` is an error, and the test failed.  Check a
literal's assignability in §6.1 before writing it into a test.
It bit again (2026-12-03): a unit test's program declared `func h2(fn @func(w S) int) R`, naming a function
type's parameter; a function type lists parameter types alone, and the program failed to parse at the end of a
validation run.  Parse a new test's embedded program (`bnfmt --check` on a scratch copy) before the run.
It bit again (2026-12-17): a new test assembled its programs with `buf.Concat` from pieces, one ending in the `)`
the next piece wrote again; the dry run's `bnfmt --check` of the test file parsed only the pieces, and a full-suite
run and eight revert checks stopped at the test's "does not parse" panic.  A program a test assembles is checked
assembled: the dry run builds each one as the test does and parses it.
It bit again (2026-12-30): two new tests passed their declarations to `varOrderSrc`, which joins them as given,
with no newline at their ends; the dry run's `bnfmt` parsed the test file only, and both tests panicked on
`expected ;, got func` in the next run.  Join a test's pieces in the dry run exactly as its helper does.

### A Spec Edit Regenerates `spec/rule-ids.txt` in the Same Commit

Every `docs/spec` edit runs `python3 scripts/extract-rule-ids.py` (in `docs`) and commits `spec/rule-ids.txt`
with it, even when it adds no rule-ID: new wording can move a rule to another bucket ("is rejected" makes it a
`constraint-candidate`).  This bit (2026-10-28): a sentence added to `stmt.switch.tag` (docs `27051da`) left
`rule-ids.txt` stale, found only when the next rule's commit ran `extract-rule-ids.py --check`.  Run `--check`
before the commit; binate's vendored copy (`scripts/spec-coverage/rule-ids.txt`) follows in the binate change.

### Checking Depends Only on a Package's Sources and Its Dependencies' `.bni` Files

Whether code type-checks must depend only on its own source files and its dependencies' `.bni` files --
never on the link or host environment (which libraries get linked, what an interpreter injects).  That is
separate compilation.  A property only the link can decide -- is an extern variable defined anywhere? -- is
a link / load error where the code is actually linked or lowered, not a check error.  This has bitten: to
stop the VM aborting on a `.bni`-only package's undefined variable, I recommended and built a checker hook
asking the VM's registry whether the variable has storage, then proposed giving bnc the same query by
reading its link inputs.  The user: "1 seems wrong, and violates separate compilation. Compiling a package
should only depend on its source files and its dependencies .bni files. I'm not sure why the storage query
is even a recommendation."  The hook was picked to avoid the REPL's prompt rollback, not for any semantic
reason, and it made bni reject programs bnc accepts (an uninstantiated generic reading such a variable).
Before recommending a design, ask whether it moves a link-time fact into the checker.

### Never Recommend a Go Rule Without Checking It Against Binate's Own Principles

A proposal that is "Go's rule" is not a recommendation — Binate is not Go.  Before recommending any
language rule (mine or a reviewer's/subagent's), check it against Binate's own principles, and never
present Go's behavior as the default answer.  This has bitten: for operators on TYPED constants I
recommended Go's "exact result must fit the type" (so `cast(uint8, 200) + cast(uint8, 100)` would be a
compile error) — relaying an adversarial reviewer's Go-derived proposal — when it makes `x + y` behave
differently depending on whether `x` is a typed variable or a typed constant, which is obvious nonsense
("Binate is NOT FUCKING Go.  That is a bullshit recommendation and calls into question everything you
say").  The Binate principle: an operation on typed operands is defined by the TYPE — a typed constant
behaves exactly like a value of that type (wraps, `~` at its width, …); only UNTYPED constants are exact.
A subagent's recommendation is input to weigh, not an answer to pass on; when it cites Go, that is a
reason for more scrutiny, not less.

### Binate Slices Are Views — No Capacity, So `Append` Can Never Be Amortized

A Binate slice (raw `*[]T` or managed `@[]T`) is a **view**: a pointer and a length (a managed-slice's
extra words reference and reference-count its backing allocation — spec §7.6 — they are not a capacity).
Binate slices are NOT Go slices: there is no capacity and no in-place growth.  `slices.Append` allocates `len+1` and copies on every call — O(n) per
call, inherently — so a loop that builds a list with it is O(n²), and the fix is ALWAYS to build the list
with `std/containers/vec` (amortized `Push`), never "make `Append` amortized".  This has bitten: a plan
doc listed "fix per site or make Append amortized" as a pending library decision, and I relayed it to the
user as a live option after the user had already said it is impossible ("Append CAN'T FUCKING BE
AMORTIZED, because Binate slices ARE NOT FUCKING GO SLICES").  Before relaying an option from a doc,
check it against the language; a doc's "open decision" can be one the user already settled.

### The Compiler Emits NO Warnings; "Unused X" Is a Lint, Never a Compiler Diagnostic

Binate's compiler (`bnc`) does **not** emit warnings, and does **not** emit errors for "unused" anything (unused local, unused import, unused private func/global/type, write-only local, …). Unused-entity detection is a **lint concern** — it belongs in `bnlint` (`pkg/binate/lint/`), which only runs when explicitly invoked (hygiene / CI), never on every compile.

This has bitten (2026-07-02): item `(b)` unused-locals was implemented **checker-side**, emitting an `addCheckWarning` that `bnc` prints on every compile — and since the unit-test runner treats any compiler warning as a build failure, it became an always-on, whole-tree hammer (a write-only-detection refinement then flagged ~231 locals, every one a build failure). It was **reverted** (`8d8f7314`). The other unused-* rules (`(a)` import, `(c)` func, `(d)` global, `(e)` type, `(f)` const) are all `bnlint` rules; `(b)` must be too.

Concretely:
- Do NOT add `addCheckWarning` / `addCheckError` for unused/dead/style findings in `pkg/binate/types` (or anywhere in `bnc`'s tree). If you're reaching for a checker warning to flag "the user wrote something suboptimal but valid," STOP — that's a `bnlint` rule.
- The checker (and `bnc`) only reject code that is genuinely **ill-typed / illegal** (a hard error). "Valid but unused/dead" is never a compiler concern.
- A lint rule needing per-scope local liveness (like unused-locals) must build that scope-walk **in bnlint**, not borrow the checker's scope machinery by emitting warnings from it.

### Terminology

Use "managed-slice" (hyphenated) for `@[]T`, because it is a distinct type from `@([]T)`. Similarly "managed-pointer" for `@T` is technically correct but rarely needed since `@(*T)` is rare. "Managed struct" (two words, no hyphen) is fine — it's just a struct that happens to be managed.
