# Changelog

## 3.3.1 (24 Dec 2026)

- **Search Console housekeeping** (`modules/public-site.md`): check a page before requesting indexing; treat 404s for removed items like redirects and check failed-validation URLs live; read Page indexing under "All submitted pages"; validations take three to four weeks; check what an item's pages earn before removing it. The order-of-work note now has the December numbers: impressions follow indexing, clicks follow position. Cogniscore lesson 33.
- **To upgrade:** nothing is required.

## 3.3.0 (15 Dec 2026)

- **What to do after launch, for SEO** (`modules/public-site.md`): the order of work (indexed, then clicked, then more of what ranks, then head terms), a weekly Search Console report, the indexing checks, Search Console housekeeping, titles, what not to do, and image costs. From Cogniscore lessons 26 to 32.
- **To upgrade:** nothing is required. A launched public site should read the new section and compare it with what it does.

## 3.2.0 (7 Dec 2026)

- **The ponytail skill ships in the template** (`template/.agents/skills/ponytail`, with its MIT licence). `AGENTS.md` and `CLAUDE.md` already told every agent to use it, but it only existed as a local copy on the owner's machine. The copy is the one Replit Agent added to Cogniscore, which matches DietrichGebert/ponytail's `skills/ponytail/SKILL.md` on 7 Dec 2026 (Cogniscore lesson 25).
- **To upgrade:** copy `.agents/skills/ponytail/` into the project if it isn't there. Nothing else changes.

## 3.1.0 (1 Dec 2026)

Six ideas borrowed from panaversity/learn-ai-native-startup, an AI-native founders course. None has been tried on one of my projects yet, so each is marked as borrowed where it lives, and none is a rule. Nothing an existing project must adopt.
- **Tests stay as they are:** `AGENTS.md` says never edit or delete a test to get green; a test that looks wrong goes to the owner.
- **The PRD's How we'll know** now also names the result that would make us stop, and both are written before building and not moved after.
- **Memory is proposed, not written:** agents propose a memory in their report and it goes in once the owner agrees (`.agents/memory/MEMORY.md`).
- **Database module:** a `docs/stores.md` of every place user data lives and how it's deleted, and an origin (observed, confirmed, reported, inferred) on every fact the app publishes or acts on.
- **A weekly production eval** for products that call a model (PLAYBOOK, after the CI baseline).
- **Security lens:** a confirmation the model can read and resend isn't a confirmation. The course's own fallback does exactly this.

## 3.0.3 (30 Nov 2026)

Third proofread of 3.0. Three places overstated or misplaced something:
- `replit.md` said the live-drift check would flag any uncommitted change; it misses new files, so it now asks for an empty `git status --short` before publishing, as the `release` skill does.
- Rule 1 said the drift check catches anything but a clean commit on `main`; it now says what it does catch: a commit not on `main`, or edited tracked files.
- `AGENTS.md` pointed at `ORG.md` for the autonomy level, which `AGENTS.md` itself records.

## 3.0.2 (30 Nov 2026)

Second proofread of 3.0.
- **Claude Code couldn't copy the template's hooks README.** Its test secret matched the guard's own `ghp_` pattern, so writing or committing the file was blocked. The test now builds the value at run time.
- **Scripts run with `bash`** in CI, the build example and `replit.md`, so a copy that loses the executable bit still works.
- **Setup and upgrade order:** the setup PRD is reviewed in PRD mode before the owner approves it; the upgrade works on a branch from the start, adds `write_version.sh` and `SITE_URL`, and lists every one-way path that makes it a Bet. Both say which placeholders to fill and which to leave.
- **Accuracy:** the drift check doesn't catch new uncommitted files, so run `git status --short` before publishing; `pr-lane.yml` keeps its read-only credentials to fetch the PR; the CI baseline lists the secret scan and design-system check; autonomy level 2 appears in the lane skill and `replit.md`; exploring projects do the starter setup.
- Learnings: three Home links pointed at the release loop for lessons it doesn't cover. Wording fixes across PLAYBOOK, README and the template.

## 3.0.1 (28 Nov 2026)

Proofread of 3.0.
- **CI fix:** `pr-checks.yml` installed `requirements.txt`, which the template doesn't ship, so a copied template failed. It now installs it only if present.
- **Security baseline:** "Never `pull_request_target`" now allows the one exception, `pr-lane.yml`, which never runs the PR's code.
- **Design timing:** `DESIGN.md` and head-of-design still said "at project start"; both now say before the first page for real users (rule 28).
- **QA scope:** `JOURNEYS.md`, `qa-tester` and ORG.md said QA runs on every PR touching the app; it runs on Features and Bets.
- **`.reviews/` file name:** CLAUDE.md and the hooks README now say `/` in the branch name becomes `-`, as `guard.py` expects. Without it, a PR from `feat/x` stayed blocked.
- The `reviewer` agent can now write its report. Privacy in logs belongs to the security lens only. Wording fixes across README, PLAYBOOK, CONTRIBUTING, SKILLS and the template.

## 3.0.0 (28 Nov 2026)

Process now depends on whether a change can be undone, and the rails that matter hold without Claude Code.

- **Lanes (rule 31).** Every change is a Fix, a Feature or a Bet. A one-way door (money, sent messages, deleted data, sign-in, secrets, personal data, public claims, URLs, anything that can't be switched off fast or wouldn't be noticed) is a Bet however small. A Fix needs CI and the owner's read; a Feature a one-page PRD, one review, and QA if it touches the app; a Bet a full PRD with an Undo, a PRD review, and a watched release. From Bezos's one-way and two-way doors, and Matt Pocock's `/pr` door line.
- **Enforced in CI, for every author.** `pr-lane.yml` runs `scripts/check_lane.py`: the PR description must carry Lane, Door, Blast radius and PRD lines; a PR touching a path in `config/lanes.json` must be a Bet; a Fix adding over 100 lines must be a Feature (deletions don't count); a Feature or Bet must link an approved PRD, and a Bet's PRD must have an Undo. Rule 29 was enforced only by the Claude Code hook before.
- **A PR can't loosen its own lane check.** `pr-lane.yml` runs on `pull_request_target`, so the workflow, `check_lane.py` and `config/lanes.json` all come from the base branch, and the PR's files are read from git as data, never run. Paths match whatever their case (`PaymentForm.tsx` is a payment file). A PRD added in the same PR is approved by the owner's merge (rule 29).
- **Live drift check (rule 1).** The build writes its commit to `version.txt` (`scripts/write_version.sh`), and the daily `live-drift.yml` fails when the live site runs uncommitted changes or a commit not on `main`, or is more than a day behind `main` on anything but docs. Lockfiles an install step rewrites don't count as uncommitted. Replit publishes the workspace, so branch protection alone never covered this.
- **One reviewer with lenses (rules 14, 23, 24).** The CTO, EM, security and CMO reviewer agents are merged into one `reviewer`, following the new `review` skill. Their checks moved to lenses (security, data, design, words) that wake by path. QA stays its own agent. A lens with no findings in 10 runs retires with the owner's OK, except security and data on Bets (from gstack). The PRD review (was the leadership review) runs only on Bets, by the reviewer in PRD mode.
- **Project skills.** `lane`, `review` and `release` ship in `template/.agents/skills/`, which Replit Agent loads, linked for Claude Code at `.claude/skills`. The release loop moved into the `release` skill.
- **What enforces each rule (rule 15, new PLAYBOOK section).** Three tiers: GitHub (free on public repos, GitHub Pro for private ones), paid Replit, and Claude Code. `replit.md`, `AGENTS.md` and skills are named as guidance, not rails.
- **Stages replace lite and full.** A project is exploring or launched (`ORG.md`). Exploring does the Day 0 list only; DESIGN.md (rule 28), the domain and the rest wait for the before-launch list (was the first-week checklist).
- **Smaller PRD.** A Feature fills Problem, journey, How we'll know, acceptance criteria and Out of scope, with an appetite. A Bet adds Door, Undo, How we'd notice and Review.
- **Autonomy ladder:** level 2 now merges Fixes once CI passes. Merging a Feature or Bet is never delegated.
- **The guard hook** asks for a `Lane:` line, and for Features and Bets `REVIEW: ship` (plus `QA: ship` on QA's paths). It no longer checks the PRD, since CI does.
- **Replit notes:** git hooks under Replit Agent are untested (with a test to run); instructions are guidance; checkpoints never restore production data.

**Upgrade from 2.9.x (required).** Use UPGRADE-PROMPT.md. In short:
1. Copy in `.agents/skills/`, the `.claude/skills` link, `.claude/agents/reviewer.md`, `config/lanes.json`, the new scripts and both new workflows. Delete `.claude/agents/{cto,em,security,cmo}-reviewer.md` and `.claude/reviewers.txt`, after moving any project-specific paths into `lenses.txt` and `config/lanes.json`.
2. Replace `guard.py`, `docs/prd/_template.md`, `AGENTS.md`'s Roles section, `CLAUDE.md` and `replit.md` with the template's, keeping project-specific lines.
3. Make the build run `scripts/write_version.sh`, add `public/version.txt` to `.gitignore`, and set the `SITE_URL` repository variable.
4. The CI jobs are now named `pr-checks`, `pr-e2e` and `pr-lane`. After the upgrade PR has run once, require `pr-checks` and `pr-e2e` in `main`'s ruleset in place of the old `checks` and `e2e`. `pr-lane` first runs on the PR after the upgrade, since it runs from the base branch; require it then.
5. Replace `Size: lite / full` in `AGENTS.md` with `Stage: exploring / launched`.

## 2.9.3 (27 Nov 2026)

- **CI fix:** the red-then-green gate runs Playwright specs in the `checks` job, which had no browser, so every spec would have "failed" on base and passed the gate. The job now installs Chromium on PRs.
- **Lite made complete:** the CEO writes lite PRDs and the owner confirms `PRD: fix`; lite's skills now include `impeccable` and leave out the CPO's and EM's.
- **Proofread:** fixes left by 2.9.2 (`AGENTS.md` still said Replit pulls `main`, the security and CTO descriptions, `replit.md` missing the gate), and small consistency fixes in STARTER-PROMPT, PLAYBOOK, SKILLS, README and `modules/public-site.md`.

## 2.9.2 (27 Nov 2026)

- **Lite and Replit Agent made consistent everywhere.** README, rules 29 and 30, the upgrade and starter prompts, ORG.md and the reviewer agent descriptions now agree on lite's reviewers and skills, and on how a PR that Replit Agent opened gets reviewed. Rule 1 says who pulls `main` before publishing.
- **Fixes in `template/`:**
  - the red-then-green gate builds base before running its specs, since Playwright now serves the built app;
  - the CI secret scan also catches AWS and Resend keys, as the guard hook does;
  - the hooks README tests that a PR with no reviews is blocked;
  - `replit.md` lists every check CI runs.
- **Proofread:** a lost `\u003c` in `json-ld.ts`, field counts, British spelling, em dashes in the gate script, and the repo skeleton now lists `.claude/` and `playwright.config.ts`.

## 2.9.1 (27 Nov 2026)

- **Cogniscore, lessons 21 to 24,** as improvements to existing guidance; no new rules:
  - rule 18: mock records must match what each spec searches for, with the Cogniscore case where Replit Agent pushed live-data specs straight to `main`;
  - `modules/database.md`: apply external schema migrations on their own, and report which stage failed;
  - the QA agent's first-render check now includes typing before hydration;
  - lesson 24 is held back until its fix is live.

## 2.9.0 (27 Nov 2026)

- **PLAYBOOK split into a core and modules.** The rules stay in one numbered list in `PLAYBOOK.md`, with the sections every project needs. What only some projects need moved, unchanged, to `modules/`:
  - `modules/public-site.md`: the SEO and GEO baseline, and growth (were sections 8 and 13);
  - `modules/database.md`: the database baseline, and admin and sign-in (were section 6 and the Admin row of section 5);
  - `modules/replit-platform.md`: the Replit platform notes (was section 11).
- **Sections are named, not numbered,** so links don't break when one moves. Rule numbers are still permanent.
- **Rule 1 rewritten in place:** Replit publishes only from `main`, whoever writes the code. It said "Replit only runs and publishes", which 2.8.0 made untrue.
- Links in learnings, the prompts, CONTRIBUTING and ORG.md point at the new homes. A lite project reads the core plus `modules/public-site.md`.
- **Upgrade from 2.8.x (optional):** update any links in your project that point at PLAYBOOK section numbers.

## 2.8.0 (27 Nov 2026)

- **`template/replit.md` for Replit Agent as the builder.** It said Replit only runs and publishes. It now has Replit Agent branch from `main`, run the CI checks before pushing, open a PR marked "Reviews not run yet", leave `.reviews/` to Claude Code, and push review fixes to the same branch. PLAYBOOK section 2 and Day 0 and the starter prompt match.
- **Upgrade from 2.7.x (optional):** replace your project's `replit.md` "how you change code" part with the template's, keeping your own project notes.

## 2.7.0 (27 Nov 2026)

- **Day-one checks in `template/`,** for the three mistakes that reached more than one project. Each fails CI until it's set up:
  - `playwright.config.ts` serves the built app, and `scripts/test_release_guards.py` fails if e2e points at a dev server; `e2e/home.spec.ts` is the first journey;
  - `scripts/check_bundle.py` fails when a public entry statically imports private code or exceeds the budget in `config/bundle.json` (Vite);
  - `scripts/check_external_writes.py` fails when a known provider write (Resend, Supabase, Stripe) isn't wrapped in `checked()` from `lib/checked.ts`.
- **Lite or full** (`template/ORG.md`): a lite project keeps the guard hook, CI, PRD-first, the journeys and the release loop, with QA (plus CMO on a public site) as its only reviewers.
- **Repeat of:** an optional learnings field naming the earlier lesson about the same mistake. Backfilled on four lessons. `grep -n "Repeat of" learnings/*.md` is the list of what the playbook failed to prevent.
- **Upgrade from 2.6.x (optional):** copy the three checks, fill in their config, and add them to `pr-checks.yml`. Small projects can switch to lite.

## 2.6.0 (27 Nov 2026)

- **Rule 20 widened, not a new rule:** success must mean the work was done, for any call that writes somewhere else (storage, email, payments, webhooks), not only scheduled jobs. Cogniscore, Impact Connect and Adam Accounting each hit a version of this.
- **STARTER-PROMPT:** checks Day 0 first, fills every placeholder including CI, matches reviewer paths to the repo, clears unused Replit scaffolds, proves the built app with one journey test, decides where uploads live, and ends with a definition of done. It says the hooks and review agents bind Claude Code only.
- **Proofread:** fixed rule references (CONTRIBUTING, QA), reviewer scope wording (QA, CLAUDE.md, README), who runs the PRD review (CPO, PRD template), and removed guidance kept in two places (guard list, AI tells, live check, Replit scaffolds, Search Console, tokens, section 14). The repo skeleton lists every template folder. Learnings may give a month range in **When**.
- **Upgrade from 2.5.x (optional):** check every external write in your project returns and reports failure (rule 20).

## 2.5.0 (27 Nov 2026)

- **Impact Connect, lessons 8–12:** publication-safe autofill, form refetch races, optional enrichment failures, actual zoom checks and fonts in generated graphics.
  QA gains a "Feature-specific cases" list; PLAYBOOK section 8 gains a packaged-font check.
- **Personal Website, lessons 1–2:** Replit's dev workflow hid a hydration failure that only the built artifact showed, and a blanket artifact rewrite overrode the site's 404 rule. Rule 17 gains the example; the section 10 release loop gains both checks.
- **Adam Accounting, lessons 1–11:** a mobile speed fix that broke desktop, SSR imports left in the browser bundle, compression and cache headers, lost artifact registration, unchecked email results, sitemap dates, filled-field readability, SEO warning triage, search titles vs headlines, unstyled first paint and ARIA roles.
  Examples extend rules 9 and 30 and sections 7, 8 and 11. QA checks the first render and filled form fields; the CMO records justified non-fixes and keeps search titles apart from headlines; design checks ARIA fits the element's role.
- **CONTRIBUTING:** a lesson must say what the next build does differently, and what its evidence leaves unverified.
- **Upgrade from 2.4.x (optional):** copy the QA, CMO and design checklist additions where they fit, plus the section 8 font and delivery checks. For static Replit artifacts, test a known and an unknown route over HTTP, and check hydration against the built artifact. No rules, roles, skills, hooks or CI changed.

## 2.4.1 (27 Nov 2026)

- README: each project's lessons come back with evidence of what worked, what failed and what to do differently, and the test is whether the same mistakes stop. No workflow or upgrade changes.

## 2.4.0 (27 Nov 2026)

- **SKILLS.md:**
  - adds the core `caveman` skill (juliusbrussee/caveman), pinned to a commit, for shorter chat replies; written work stays in plain prose;
  - lists the Caveman CLI under "Looked at, not chosen", with the reasons.
- **Upgrade (optional):** `npx skills add juliusbrussee/caveman --skill caveman`, then check `skills-lock.json` records it.

## 2.3.1 (27 Nov 2026)

- Proofread after the Impact Connect lessons: README lists all three projects and every template file; changelog wording no longer points at unfixed issues; patch versions defined; consistency fixes across learnings, QA verdicts, ROADMAP and SKILLS.

## 2.3.0 (27 Nov 2026)

- Seven approved Impact Connect lessons: CLI isolation in bundled servers, confirmed upload backups, decoded production image checks, missing-asset responses, raster social previews, initial public HTML and built route-graph checks. Raw evidence and limits are in `learnings/impact-connect.md`; examples extend rules 17 and 22, and checklists extend sections 7, 8 and 11.
- **Upgrade from 2.2.x (optional):** adopt the new route-graph, public-content, image-response, social-preview and upload-durability checks where they apply. No rule numbers, reviewers, skills, hooks or CI changed, so each project wires up the checks that fit it.

## 2.2.3 (27 Nov 2026)

- README: the template list now covers every folder, the intro mentions Ihsan, and "each rule" is now "most rules".

## 2.2.2 (27 Nov 2026)

- Cogniscore lesson 3 marked fixed, with the audit that shows it. Lesson 10 held back until it's fixed.

## 2.2.1 (27 Nov 2026)

- Proofread: fixed contradictions (who moves a PRD to Shipped, who keeps the roadmap, merging vs the autonomy ladder, live data writes at level 3, where the review file goes, model per role); one owner for each `code-review`; project stories moved out of SKILLS.md; rule 22 made general; role table and token budget no longer copied into PLAYBOOK; a cost section in the retro template; project details removed from the test-gate script; small wording fixes.
- Bug fix: `guard.py` now also blocks `git push origin HEAD` while on `main`, which it was always meant to. Nothing changes for correct use.

## 2.2.0 (27 Nov 2026)

- **One format for learnings files:**
  - `learnings/_template.md` sets an About block plus numbered lessons, each with When, Kind, What happened, Impact, Evidence and Home;
  - `cogniscore.md` and `ihsan.md` are converted to it (lesson numbers in `ihsan.md` unchanged);
  - CONTRIBUTING describes the format.
- **`CONTRIBUTE-PROMPT.md`:** adds a project's lessons in that format; linked from the README and CONTRIBUTING.

## 2.1.1 (27 Nov 2026)

- `UPGRADE-PROMPT.md`: brings an existing project up to the latest version. Linked from the README.

## 2.1.0 (27 Nov 2026)

- Four further approved Ihsan lessons: distinguish Replit-provided guidance from installed skills in `SKILLS.md`; record actual review methods and bounded specialist handoffs in `template/ORG.md`; separate implementation, privacy and live-release evidence in the QA report. Raw entries extend `learnings/ihsan.md`.
- **Upgrade from 2.0.0 (optional):** copy the new QA report and the handoff and review-record sections of `ORG.md`. Nothing enforced changed: no new rules, reviewers, skills, hooks or CI.

## 2.0.0 (27 Nov 2026)

- Eight approved Ihsan lessons: production-bundle checks (rule 17), controlled non-production integration tests (rule 18), preview proxy QA, cached private-screen access, private crawler controls, resolved dependency verification and accurate metric labels (a ninth is held back). Raw evidence summaries are in `learnings/ihsan.md`.
- **Upgrade from 1.1.x:** use the amended rules 17 and 18 and CI baseline when configuring QA. Adopt the Admin, Supply chain and private-portal SEO baseline changes where applicable. Update the QA and security reviewer files from `template/.claude/agents/`. Reviewer ownership, numbered rules, hooks and CI behaviour are unchanged.

## 1.1.2 (27 Nov 2026)

- Project details removed from security lessons that aren't fixed yet in the project they came from: rule 2 is made general, the project lines on rules 3 to 6 and their learnings rows are removed, and two template comments are made general. They come back once fixed. A brand name is removed from rule 8.

## 1.1.1 (27 Nov 2026)

- README rewritten in plain English.

## 1.1.0 (27 Nov 2026)

- **The AI company (`template/ORG.md`):**
  - the owner as board, plus CEO, CPO, CTO and CMO and their teams, one owner per job;
  - the feature flow;
  - the token budget;
  - the autonomy ladder.
  - New agents: `cpo` and `cmo-reviewer` (which replaces `seo-geo-reviewer`, adding copy review).
- **No feature factory (rules 29 and 30):**
  - `docs/ROADMAP.md` (three items under Now at most; every other idea, including Replit's suggestions, is parked);
  - PRDs reviewed by the leadership agents and approved by the owner (`docs/prd/`);
  - `docs/JOURNEYS.md`, with QA running every journey on every PR.
  - The hook blocks a PR without an approved PRD or `PRD: fix`.
- **Reviews:** em, qa, cto, security, design, cmo and data. They're path-scoped in `.claude/reviewers.txt`, and the hook blocks `gh pr create` until every required reviewer signs off.
- **Writing and design quality:**
  - the `humanizer` skill for text;
  - the `impeccable` skill and `design/DESIGN.md` for agency-grade UI;
  - a list of AI-made patterns to avoid.
- **`find-skills`**, with vetting rules and "one skill per job".
- **Rules 16 to 30:**
  - the red-then-green gate;
  - verifying on what production serves;
  - mocked e2e;
  - gated code-editing agents;
  - one job per purpose;
  - measuring before cutting;
  - live checks;
  - the AI company;
  - scoped reviews;
  - a finding seen twice becomes a check;
  - autonomy;
  - writing;
  - design;
  - PRD first;
  - journeys.
- **Rule 7 corrected:** Next's type check stalled deploys, so `tsc` in CI is the gate.
- **New PLAYBOOK sections:** Replit platform notes, working with the owner, growth.
- **Housekeeping:**
  - sections renumbered (rule numbers unchanged);
  - CONTRIBUTING rewritten so every kind of change has one home;
  - this changelog added.

## 1.0.0 (27 Nov 2026)

- First version from Cogniscore: rules 1 to 15, the Day 0 and first-week checklists, baselines, the starter prompt, and `template/` (AGENTS.md, head-of-design and cto-reviewer, guard hook, CI, design-system check).
