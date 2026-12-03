# Changelog

## review-then-dry 1.4.0 → 1.5.0

- feat(review-then-dry): when a shared piece exists but differs from hand-written code, the reuse finding lists the differences and recommends extending it with backward-compatible options; the verifier no longer downgrades it for those differences and triage recommends Accept, not Skip
- feat(review-then-dry): reusability and verification guidance is stack-agnostic (backend and any language, not only frontend components)

## buddy 0.20.2 → 0.20.3

- fix(buddy): siblings, and a parent with its child, never become a couple: no eggs between them, and drift or evolution never writes a love between them

## buddy 0.20.1 → 0.20.2

- fix(buddy): the band's and the garden's sprites stay whole on the desktop app, drawn as plain mono text there (a click on a sprite pets only on the terminal)

## buddy 0.20.0 → 0.20.1

- fix(buddy): keep stock settings like lighthouses out of dreamt personalities; children take their parents' temperament but a past of their own, evolutions grow the inner life, not the backstory scenery

## buddy 0.19.0 → 0.20.0

- feat(buddy): children of a mixed-species couple hatch as hybrids (`goose+rabbit`), with 210 hand-drawn hybrid sprites; children already born convert once at session start
- feat(buddy): a couple's first two kids come at the usual pace, later ones ten times slower
- fix(buddy): retro hybrids only trust parent relations that point at a couple that nested

## buddy 0.18.0 → 0.19.0

- feat(buddy): a couple lays its own egg every sixth of `turnsPerHatch` turns together (234 by default) instead of every half (700)

## General fixes

- chore(capabilities): the plugin moved to nodesoccoop/node-cc-plugins and is removed from this marketplace

## buddy 0.17.0 → 0.18.0

- feat(buddy): garden view in the list pane (`g`): the crew walks a coloured ASCII lawn that fills the pane in width and height, as many at once as the lawn fits and taking turns beyond that; a click pets and the `pungola` buttons poke through the same care as the band (same gap and cap), meetings between buddies are scenery only; day or night follows the clock, or is forced with `/buddy sky day|night|auto` or the garden's sky button

## buddy 0.16.0 → 0.17.0

- feat(buddy): pet and poke speed up evolution and shape the soul: each one (30-beat cooldown per buddy) takes 5 turns off the wait, up to 7% of that evolution's cost so the bonus scales with rarity and renews after every evolution; at evolution, Haiku is told how many times the buddy was petted and poked since the last one

## review-then-dry 1.3.0 → 1.4.0

- feat(review-then-dry): add `/perf-review` skill and `performance-reviewer` agent (payload bloat, duplicate requests, eager loading, missing memoization, unbounded queries, render cost)
- feat(review-then-dry): optional third pass in the orchestrator via `/review-then-dry --perf`
- feat(review-then-dry): `findings-verifier` agent re-checks every finding against the code by default in all review skills; `--no-verify` skips it

## buddy 0.15.0 → 0.16.0

- feat(buddy): count each Stop-hook continuation (goal loops) as a turn

## buddy 0.14.0 → 0.15.0

- feat(buddy): keep buddies awake while subagents are running

## debrief 0.1.0 (new)

- feat(debrief): add end-of-branch learning plugin

## triage 1.2.2 → 1.2.3

- feat: optional Debrief phase after Review in Feature and Refactor flows

## buddy 0.13.0 → 0.14.0

- feat(buddy): count one turn every three subagent turns

## buddy 0.12.0 → 0.13.0

- feat(buddy): legendary stage for every species, with a sheen sweeping the body
- feat(buddy): relations between buddies (read when they talk, migrated from any shape, generated once on upgrade, drifting over time), love eggs from mutual lovers, relations and crew size editable in the pane, a list button among the band's quick actions, lower evolution cost

## buddy 0.11.0 → 0.12.0

- feat(buddy): in the `/buddy list` pane a click anywhere on a card picks the buddy, the actions sit right under the cards so they stay in view, and stats are drawn one per line as bars

## buddy 0.10.1 → 0.11.0

- feat(buddy): `/buddy list` opens an interactive pane to browse buddies, filter them (status, rarity, species, ready to evolve, name) and edit name, species and personality; crew, lead, evolve, hatch, add and remove work from the pane, and a rename keeps the buddy's counted turns

## buddy 0.10.0 → 0.10.1

- fix(buddy): the egg counter fills again for stores upgraded from 0.9 (it stayed at 0 turns because its starting point was never saved)

## buddy 0.9.2 → 0.10.0

- feat(buddy): eggs and evolution count turns instead of sessions, a separate notice box shows when an egg or evolution is ready, and the band follows the disk without a reload
- fix(buddy): sessions started together no longer lose each other's tallies (concurrent store writes)

## buddy 0.9.1 → 0.9.2

- fix(buddy): a buddy born without a personality (Haiku failed at hatch) gets one dreamt at the next session instead of staying bare

## buddy 0.9.0 → 0.9.1

- fix(buddy): sessions started together move the original into the buddies file once, with no numbered twin or extra random buddy

## buddy 0.8.0 → 0.9.0

- feat(buddy): add the skeleton species, with rare and epic stages
- feat(buddy): the buddies file is the single source of every buddy, the original included
- fix(buddy): drop the diamond between the epic skeleton's eyes, it read as a mouth
- fix(buddy): keep 0.8's name, personality and species options declared so the migration receives them
- fix(buddy): egg counter never goes negative after session loss or sessionsPerHatch change

## buddy 0.7.0 → 0.8.0

- feat(buddy): evolution-stage sprites and a redesign of every species

## buddy 0.6.1 → 0.7.0

- feat(buddy): evolution gap grows with rarity
- feat(sessions): increase default sessions per egg and per evolution
- docs(buddy): accurate comment for the pre-`at` evolution fallback

## buddy 0.6.0 → 0.6.1

- fix(buddy): don't repeat the name when Haiku puts it in the epithet

## buddy 0.5.2 → 0.6.0

- feat(buddy): configurable crew size, band fits as many as the terminal holds
- fix(buddy): review-then-dry fixes and Windows home resolution

## General fixes

- chore: add review checklist seeded from the buddy review

## triage 1.2.1 → 1.2.2

- fix(triage): skip plugin files without frontmatter instead of aborting

## buddy 0.5.1 → 0.5.2

- feat(buddy): /clear counts as a new session towards eggs and evolution

## buddy 0.5.0 → 0.5.1

- feat(buddy): a new buddy rolls a species nobody in the crew has, and records it in buddies.json so it can be overridden
- fix(buddy): give each buddy a fixed column so the crew lines up on desktop

## buddy 0.4.1 → 0.5.0

- feat(buddy): a crew of up to 3 buddies that take turns, with optional banter between them
- feat(buddy): the crew forms on its own from hatched buddies; /buddy join and leave manage it
- refactor(buddy): split register.tsx into focused modules

## buddy 0.4.0 → 0.4.1

- fix(buddy): repeat the egg and evolution toasts every session until acted on

## buddy 0.3.0 → 0.4.0

- feat(buddy): buddies evolve after sessions together, on /buddy evolve
- fix(buddy): draw the sprite in a monospaced face on desktop
- docs(buddy): describe evolution in the manifest, marketplace and option help

## buddy 0.2.0 → 0.3.0

- feat(buddy): several buddies, eggs every N sessions, random hatching, left/right position
- feat(buddy): buddies live in a JSON file, hatch from eggs, and get dreamt-up personalities
- feat(buddy): random name and personality wherever the user gives none
- feat(buddy): a ready egg hatches with a bare /buddy, and the name is the surprise
- fix(buddy): hatching a file buddy writes only the dreamt-up personality; tighter personality prompt
- docs(buddy): describe 0.3.0 in the manifest, marketplace and option help

## buddy 0.1.0 → 0.2.0

- feat(buddy): `language` option (`it` default, `en`) for canned lines, labels and Haiku quips
- feat(buddy): dialogue is per session; quip and turn counter no longer leak across sessions
- fix(buddy): re-hatch from ~/.claude.json and reset dialogue after /clear

## buddy 0.1.0

- feat(buddy): revive the /buddy companion as a mod — each user's original buddy, rolled from their account id, animated part by part above the prompt
- feat(buddy): per-species body language for pet, poke and sleep
- fix(buddy): rare is cyan, blue had too little contrast on dark terminals

## context-diet 0.1.0 → 0.2.0

- feat(context-diet): strip superpowers gatekeeper by default

## done-gate 0.1.0 → 0.2.0

- feat(done-gate): detect checks from the nearest markers above each edited file

## triage 1.2.0 → 1.2.1

- fix(triage): write records with Write/Edit so the record-check hook sees them

## triage 1.1.1 → 1.2.0

- feat(triage): validate triage records on write via a mod

## review-then-dry 1.2.0 → 1.3.0

- feat(review-then-dry): add checklist-whisper mod
- feat(review-then-dry): add report-relay gate mod

## context-diet 0.1.0

- feat(context-diet): add context-diet mod plugin — hides chosen skills and, opt-in, strips the superpowers gatekeeper

## done-gate 0.1.0

- feat(done-gate): add done-gate mod plugin
- feat(done-gate): detect Python projects

## capabilities 1.0.0

- feat(capabilities): add /capabilities — finds what the team already built by reading every CAPABILITIES.md in the GitHub org

## review-then-dry 1.1.1 → 1.2.0

- feat(review-then-dry): add security lens to the review pass
- docs(review-then-dry): apply prompt-audit fixes (skill count, reactivation rules, stale spec references)

## triage 1.1.0 → 1.1.1

- docs(triage): apply prompt-audit fixes (schema contradictions, phase numbering, offload-scripts policy)

## Removed plugins

- chore: remove config-doctor and scrum-toolkit plugins (no longer in the marketplace)

## General fixes

- docs(release): runtime-read references and four-location version sync

## review-then-dry 1.1.0 → 1.1.1

- fix(review-then-dry): replace source-extension allowlist with non-source denylist in get-review-targets

## triage 1.0.0 → 1.1.0

- feat(triage): add /triage-cleanup for pruning stale records, specs, and plans
- feat(triage): add shared record parsing and a schema validator
- feat(triage): add SessionStart heartbeat
- refactor(triage): cut the always-loaded body to 9.4KB
- refactor(triage): move conditional phases into references
- refactor(triage): finish removing the flow-table scaffolding

## review-then-dry 1.0.1 → 1.1.0

- feat(review-then-dry): add standalone checklist-lifecycle skill + SessionStart heartbeat
- refactor(review-then-dry): split lifecycled-code-review, trim dry description
- chore(review-then-dry): drop refs to removed urchin skill

## review-then-dry 1.0.0 (new plugin)

- feat(review-then-dry): scaffold Node-only, Windows-portable plugin (no shell/jq/yq/python)
- feat(review-then-dry): add /review-then-dry orchestrator chaining lifecycled-code-review + dry into one unified findings spec
- feat(review-then-dry): add lifecycled-code-review skill (renamed from built-in code-review to avoid collision) and dry reuse-audit skill
- feat(review-then-dry): port five helper scripts from POSIX shell to Node — get-review-targets, safe-write-yaml, get-spec-context, evict-staged, lifecycle-pass
- feat(review-then-dry): vendor js-yaml v4 ESM build (decided over npm dep) with a parity test; js-yaml kept as devDependency for CVE hygiene only
- feat(review-then-dry): add cold-start checklist gate and spec-path prompts
- test(review-then-dry): node:test suite covering all scripts plus vendor parity (zero external deps)
- docs(review-then-dry): vendor offload-scripts convention doc; add to README and sync plugin versions
- chore(review-then-dry): register plugin in marketplace; add package-lock.json for reproducible installs

## scrum-toolkit 2.1.0 → 2.2.0

- feat(user-story-edit): add /user-story-edit skill for targeted, diff-based amendments to existing GitHub user story issues
- feat(scrum): route user-story editing intent through the unified /scrum entry point
- feat(scrum-architect): support the user-story editing phase
- docs(scrum-toolkit): add GitHub API pattern for resolving project item IDs; update CLAUDE.md conventions

## triage 1.0.0 (new plugin)

- feat(triage): add /triage advisory task classifier — classifies a natural-language task into a workflow shape and maps each phase to the best installed skill, agent, or MCP server
- feat(triage): MCP-server discovery across project `.mcp.json`, `~/.claude.json` per-project entry, and plugin `.mcp.json` (wrapped and bare-map forms)
- feat(triage): cross-platform node-only helper scripts (`.mjs`) — no shell/jq/awk/sed/yq/python dependency
- test(triage): node:test parity + MCP fixture suite (24 tests, zero deps); first claude-salad plugin to ship runtime scripts + tests
- chore: lift the marketplace's pure-markdown-only rule to allow minimal runtime scripts and self-contained tests

## config-doctor 1.3.0 → 1.4.0

- feat(bootstrap): add --granularity flag for selective import control (config, code, or all)
- docs(config-doctor): update README and CLAUDE.md with granularity flag documentation

## config-doctor 1.2.0 → 1.3.0

- feat(bootstrap): add /bootstrap skill for day-0 Claude Code project setup
- feat(bootstrap): detect stack and generate tailored .claude/ configuration
- feat(bootstrap): support .claude-bootstrap.yaml template contracts (locked files, inject rules)
- feat(bootstrap): add pre-write confirmation gate and dry-run mode
- chore(config-doctor): add bootstrap schema reference and update plugin docs

## scrum-toolkit 2.0.0 → 2.1.0

- feat(user-story): add --bulk flag for batch story creation with [N/TOTAL] counters
- feat(branch): add --bulk flag for batch branch creation with skip-on-exist guard
- feat(sprint-plan): add --bulk-import mode for structured backlog publishing to GitHub
- fix(user-story): condition no-description guard to exclude --bulk path
- fix(branch): scope no-description guard to single-item mode; clarify creation loop step numbering
- fix(sprint-plan): add missing self-verification check for parse failure stop
- fix(sprint-plan): add b2 board-add failure path; clarify --bulk-import routing guard

## scrum-toolkit 1.0.0 → 2.0.0

- feat: add /scrum wrapper skill for unified entry point with intent routing
- feat: add gh-board skill for GitHub Projects v2 board management
- feat: add ceremony skills (standup, sprint-review, sprint-retro)
- feat: add DevOps skills (commit, pr, branch)
- feat: add PM/PO authoring skills (user-story, epic, milestone)
- feat: add sprint-plan skill with grooming, sprint, and full roadmap modes
- feat: add GitHub API patterns reference for JIT loading
- feat: add shared bootstrap reference for all skills
- feat: add SCRUM knowledge reference file for JIT loading
- feat(epic): add Task lifecycle and progress counters for GitHub publishing
- feat(gh-board): add Task lifecycle and progress counters for init and sync
- feat(sprint-plan): add wrapping Task for full roadmap generation
- feat(pr): check for clean tree before PR creation; enhanced PR workflow
- feat(skills): rename sprint-plan and sprint-retro skills
- refactor: rewrite scrum-architect as phase-agnostic SCRUM generalist
- refactor: rewrite all skills for GitHub Projects v2 SSoT (gh-board, plan, standup, sprint-review, retro, user-story, epic, milestone, commit, pr, branch)
- refactor: update scrum-architect for GitHub Projects v2 SSoT
- refactor: use cached conventions in branch skill
- fix: update GitHub Mapping to use custom fields model
- fix: md lint in scrum-architect
- chore: add TaskCreate, TaskUpdate to allowed-tools for epic and gh-board
- chore: skill trigger description optimization
- chore: update scrum-toolkit metadata and conventions for 1.0.0

## config-doctor 1.1.0 → 1.2.0

- fix: move references out of agents/ to prevent false agent registration
- chore: audit all agents and skill for quality improvements

## Shared

- chore: agents format (config-doctor, scrum-toolkit)

## General fixes

- doc: lint fixing
- docs: add progress tracking UX spec and implementation plan
