# review-then-dry plugin — dev notes

**Core precept:** keep the reusability and findings-verification guidance stack-agnostic, covering
backend and any language, not only frontend components. UI terms appear only as one case among others.

Five-skill suite: `lifecycled-code-review`, `dry`, the `review-then-dry` orchestrator and the
standalone `checklist-lifecycle` (backported from personal `~/.claude` skills), plus `perf-review`
(written here).

- Agents: `agents/code-reviewer.md` (dispatched by `lifecycled-code-review`) and
  `agents/reusability-refactor-expert.md` (dispatched by `dry`), and
  `agents/performance-reviewer.md` (dispatched by `perf-review`). These are the dispatch
  targets the skills reference by `subagent_type`; they MUST ship with the plugin or the
  skills fail to dispatch on a fresh install. The first two were backported from personal
  `~/.claude/agents` (`reusability-refactor-expert` has since been made stack-agnostic); `performance-reviewer` is new.
- `perf-review` mirrors `dry` (thin dispatcher, shared `get-review-targets.mjs`, verbatim report,
  read-only). The orchestrator runs it only with `--perf`, as Step 2b after `dry`, and strips the
  flag before passing arguments on. Findings carry `Source: perf-review` in the unified spec.
  The relay gate needs no change: it matches any `review-then-dry:*` agent by prefix.
- Verification (default on, `--no-verify` skips; every review skill and the orchestrator) dispatches
  `agents/findings-verifier.md` on a pass's findings before they are presented; procedure in `references/verify-findings.md`.
  Verdicts CONFIRMED / DOWNGRADED / NOT_FOUND are shown in a table after the unedited report and
  steer triage (NOT_FOUND → recommend Reject, never auto-reject). The orchestrator verifies per
  pass, not the merged report. `checklist-lifecycle` has no findings, so no flag there.
  A shared piece that differs from hand-written code is a reuse finding with an "extend it
  with backward-compatible options" fix: the verifier does not downgrade it for UI or behavior differences,
  and triage recommends Accept, not Skip ("Extend the shared piece" in `verify-findings.md`).
- Skill bodies: `skills/*/SKILL.md`. In-plugin paths use quoted `"${CLAUDE_PLUGIN_ROOT}"`.
- Helper scripts: Node only, no shell/jq/python/yq. Each has a fixed argv signature + stdout
  contract in its header, ported 1:1 from a POSIX `.sh` original.
- YAML parsing uses the vendored `scripts/vendor/js-yaml.mjs`. `js-yaml` is a
  devDependency for CVE hygiene only; it is NOT installed at plugin-install time.
- `lifecycled-code-review` is renamed from the built-in `code-review` to avoid collision; the
  orchestrator's `Skill()` calls use the namespaced `review-then-dry:<skill>` form.
- `checklist-lifecycle` is Phase 0 extracted as a standalone skill, so the lifecycle
  pass can run without paying for a whole review. It shares `lifecycle-pass.mjs` and
  `safe-write-yaml.mjs` with `lifecycled-code-review` — no duplicated rule logic.
- `hooks/checklist-heartbeat.mjs` (SessionStart, auto-discovered from `hooks/hooks.json`)
  is the clock the lifecycle never had: its thresholds are in days, but Phase 0 only
  fired when someone ran a review. The hook detects and reports, never writes.
  Throttled by `--frequency <hours>` (default 24) with state in `${CLAUDE_PLUGIN_DATA}`.
  It returns `additionalContext` and always exits 0 — on SessionStart, exit 2 prints
  stderr to the user and bypasses Claude, which is the wrong direction for a note that
  Claude is supposed to relay.
- Run tests: `npm test` (uses node:test). Run `npm install` first to pull the js-yaml
  devDependency for the parity test.
- `hooks/register.ts` (named under `modules` in `hooks/hooks.json`, beside the command hook) is
  the checklist-whisper mod: after an `Edit`/`Write` succeeds on a file matching an `active`
  check's `applies_to`, it appends `Project rule <id> (<severity>): <rule>` as model-only
  context, once per file per check per load. Never denies. Needs Claude Code ≥ 2.1.287; older
  builds ignore `modules` and keep the heartbeat.
  - `active` only: a `staged` check earns promotion by real review hits, and whispering it would
    pre-empt exactly the violations that prove it. `frozen` checks are frozen because nobody
    violates them.
  - It imports the vendored `scripts/vendor/js-yaml.mjs` (pure ESM, runs in the mod sandbox)
    instead of a sidecar or a hand parser: one source of truth, and real checklists use folded
    `>` and multi-line scalars. Unparseable YAML → silence; the review flow reports it.
  - Glob matching is a small glob→regex in `hooks/whisper.ts` (`$` has none): `**/`, `**`, `*`,
    `?`, `{a,b}`, and comma-separated globs, which real checklists use.
  - Mod tests are `hooks/*.test.ts`, run by `claude plugin test plugins/review-then-dry`; `npm test`
    is scoped to `test/*.test.mjs` because Node ≥ 22 would otherwise pick up the `.ts` files.
- The same module holds the report-relay gate (`hooks/relay.ts`), which enforces Post-Review Flow
  step 1 ("present the report") instead of only describing it. Agent tool results never reach
  the user, and two rounds of skill rewording didn't stop the model from triaging a report it
  had only read.
  - A main-loop `Agent` call to a `review-then-dry:*` agent marks its report pending, by length.
  - Assistant text appended on the main loop (`session.append`, door `response`) counts toward
    relaying it: 30% of the report's length, capped at 1,500 chars.
  - While a report is pending, the first `AskUserQuestion` is denied with a "present the report
    first" reason. Only one deny per report, so a wrong guess costs one retry and never loops.
  - Inline triage questions (plain text, no `AskUserQuestion`) are not gated.
  - Tests raise `session.append` and swallow its rejection: the test kit has no bottom for that
    event, and the hook has already counted the row before calling `next`.
