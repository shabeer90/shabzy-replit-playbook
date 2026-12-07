# Playbook

Most rules here are something that went wrong, or worked, on a real project. "*On <project>:*" says what happened, so you can judge whether a rule fits the next one. Rules without a project line are how we've chosen to work, not lessons yet.

Read it all once, when you set a project up. After that, nobody reads it before every change: agents start each change with the `lane` skill, which says how much process the change needs and which rules and modules it triggers.

- **Start a project:** [STARTER-PROMPT.md](STARTER-PROMPT.md).
- **Files:** in [`template/`](template/), including [ORG.md](template/ORG.md), which defines how the AI company is organised.
- **Project skills,** which Replit Agent and Claude Code both load: [`lane`](template/.agents/skills/lane/SKILL.md), [`review`](template/.agents/skills/review/SKILL.md) and [`release`](template/.agents/skills/release/SKILL.md), plus the [`ponytail`](template/.agents/skills/ponytail/SKILL.md) coding skill.
- **Skills:** [SKILLS.md](SKILLS.md).
- **Modules:** read the ones that fit the project.
  - [modules/public-site.md](modules/public-site.md): SEO and GEO launch baseline, and growth;
  - [modules/database.md](modules/database.md): database access rules, admin and sign-in;
  - [modules/replit-platform.md](modules/replit-platform.md): Replit quirks found on past projects.
- **Adding what you learn:** [CONTRIBUTING.md](CONTRIBUTING.md).

Behaviour of Replit, GitHub or Claude Code that wasn't confirmed on a project is marked **(check current docs)**. Platforms change.

---

## How much process a change gets

Process follows the door, not the size (rule 31). Jeff Bezos's 2015 letter to shareholders splits decisions in two. One-way doors can't be walked back, so they're made slowly and carefully. Two-way doors can, so one person or a small group should make them fast. His warning was against using the slow process on everything. Here the opposite mistake, walking through a one-way door fast, does more damage.

| | Fix | Feature | Bet |
|---|---|---|---|
| Door | two-way | two-way | one-way |
| For example | a typo, a broken link, a dependency bump | a search bar, a new page, a filter | payments, sign-in, dropping a column, an email to every user, changing URLs |
| Before building | nothing | a one-page PRD the owner approved | a full PRD with an **Undo**, reviewed, then approved by the owner |
| Before merging | CI, and the owner reads the PR (at autonomy level 2, CI alone) | CI, one review, QA if it touches the app | the same |
| Release | the release loop | the release loop | the release loop, behind a switch where there can be one, watched for an hour |

A change is a one-way door if it moves money, sends something that can't be recalled, deletes or overwrites data, touches sign-in, secrets or personal data, publishes an indexed claim or changes URLs, can't be switched off within five minutes, wouldn't be noticed within the hour, or changes something others depend on. When unsure, it's one-way. The full test and each lane's steps are in the [`lane` skill](template/.agents/skills/lane/SKILL.md). [`config/lanes.json`](template/config/lanes.json) lists the paths that make a PR a Bet, and CI checks every PR against it, whoever opened the PR.

**Stages.** A project is *exploring* (no real users yet) or *launched* ([ORG.md](template/ORG.md#stages)). While exploring, do the Day 0 list and nothing more; the before-launch list waits until there's something to launch. Bets are Bets in both.

## The rules

Rule numbers are permanent. New rules are added at the end. A rule that turns out wrong is rewritten in place, with one line saying what changed.

1. **GitHub is the source of truth. Replit publishes only from `main`.**
   Make every change on a branch and merge it through a pull request, whoever writes it (Claude Code or Replit Agent). Pull `main` in the Replit Shell, then publish (the `release` skill).
   The build writes its commit to `version.txt` (`scripts/write_version.sh`), and a daily job (`live-drift.yml`, on once `SITE_URL` is set) fails when the live site runs a commit that isn't on `main` or has edited tracked files, or when a merge has waited more than a day to go live. Branch protection can't do this: Replit publishes the workspace, not GitHub.
   Was "Replit only runs and publishes" until Cogniscore showed Replit Agent building and pushing (2.8.0).
   *On Cogniscore:* Replit publishes from its own workspace copy, not from GitHub. The live site lagged `main` several times until someone ran `git pull origin main` in the Replit Shell and republished. A merged PR is not a deployed PR.

2. **No secret ever goes in a tracked file.** That includes `.replit`, `[userenv]` and scripts.
   *On an earlier project:* provider keys were committed to a Replit config file. Deleting them later didn't help, because git history keeps them. Every key that touches a repo must be revoked and reissued, not just deleted.
   Only values that are public by design belong in `.replit`, such as a Supabase URL or publishable key.

3. **Decide database access rules on day one, per table and per column.**
   Write the RLS policy for each table when you create it, and give the anon role only the columns the page shows.

4. **Public routes never use the service-role key for anything a visitor can trigger without a limit.**

5. **Treat third-party text as hostile all the way to the page.** That means scraped pages, model output and brand data.
   - Validate URLs: https only, with no quotes or `<>`.
   - Sanitise HTML.
   - Escape `<` in every JSON-LD `<script>`.

6. **Admin needs real auth from the start.** That means signed session tokens with an expiry, rate-limited login, constant-time secret comparison, an Origin check on writes, and every admin page and route checking for itself.
   *On Ihsan:* an open staff tab could keep confidential records visible after access changed. Live revalidation now hides them when verification fails, including offline failures ([modules/database.md](modules/database.md#admin-and-sign-in)).

7. **Type errors must fail CI, even if the build doesn't check them.**
   Run `tsc --noEmit` as a required CI step.
   *On Cogniscore:* Next.js's own type check stalled deploys for minutes on a fresh environment with no incremental cache. The fix was `typescript.ignoreBuildErrors` and `eslint.ignoreDuringBuilds` in `next.config`, with `tsc` in CI as the real gate. Don't remove those flags thinking they're sloppy, and don't drop the CI step thinking the build covers it.
   Was "the build must fail on type errors" until Cogniscore showed the build's own check stalled deploys.

8. **Tests carry the history.** When something breaks, write a test whose docstring says what happened, the date, and why the rule exists. The next person, or agent, can't then "simplify" the fix away.
   *On Cogniscore:* `scripts/test_*.py` (image hosts, self-hosted fonts, a brand scraper's COA fallback) worked well.

9. **Evidence first, then the write.** Any published fact comes from a saved source file in the repo. Write a dry run first and compare it with the live result.
   *On Cogniscore:* the batch releases that ran from `evidence/brands/` were repeatable to the decimal. Hand-seeded data was the biggest source of wrong scores.
   *On Ihsan:* metric definitions separated application submissions from unique startups, and distinct primary email addresses from verified people. Those labels are not interchangeable.
   *On Adam Accounting:* sitemap dates come only from editorial records; pages without one get no date, rather than the build date.

10. **Dangerous scripts are never run by hand or by CI by accident.** These are seeders, resets and anything that writes live data. Put a test or a guard in place that blocks them.
    *On Cogniscore:* scoring was kept out of CI (`test_no_ci_scoring.py`). The seed and reset scripts were off-limits.

11. **On a public site, SEO is built in, not added later.** This means:
    - one canonical host;
    - a sitemap;
    - JSON-LD;
    - self-hosted fonts;
    - an image optimiser limited to listed hosts, not `hostname: '**'`;
    - Search Console from day one.

    *On Cogniscore:* the wildcard image optimiser was the busiest path on the server, an open proxy paid for by us.

12. **One brand, batch or feature at a time, and check it live before the next.** Small releases kept every problem small.

13. **One design system, owned by head-of-design.**
    - Tokens live in `design/tokens/`, and components in `components/ui/`.
    - Pages use only those. A component that's missing is added there first, never built as a one-off in a page.
    - `scripts/check_design_system.py` fails CI on raw colours and arbitrary Tailwind values outside the design system.

    *On Cogniscore:* the colours lived in the Tailwind config, with no owner and no check. The rule is new from here.

14. **Features and Bets are reviewed by an agent that didn't write them, with lenses chosen by what they touch.** One reviewer opens the security, data, design and words lenses whose paths the change wakes (`template/.agents/skills/review/`), and QA tests changes to the app. A Fix gets CI and the owner's read. The guard hook blocks `gh pr create` until `.reviews/<branch>.md` has a `Lane:` line and, on a Feature or Bet, `REVIEW: ship` (plus `QA: ship` when QA's paths are touched).
    Was "every change is reviewed by the agents who own that area" (seven of them) until 3.0.0. A panel of seven on a one-line fix is the one-size-fits-all process rule 31 exists to stop.
    *On Cogniscore:* the security audit, the SEO audits and the data retros each found real problems, but only when someone asked. Reviews still happen without anyone asking; they're sized to the change.

15. **Rules that matter are enforced by something that binds every author, not just written.** GitHub branch protection and CI bind Replit Agent, Claude Code and people alike. The guard hook binds Claude Code only, and `replit.md`, `AGENTS.md` and skills are guidance. Which tier enforces what is in [What enforces each rule](#what-enforces-each-rule).
    Was "hooks block, CI blocks, branch protection covers the rest" until 3.0.0, when Replit Agent, not Claude Code, became the builder most changes come from.

16. **A test that passes before the fix proves nothing.** CI runs the PR's new tests against the base commit and requires them to fail there (`template/scripts/assert_new_tests_fail_on_base.sh`).
    *On Cogniscore:* three fixes shipped on a plausible mechanism in one day, and two did nothing. The gate stopped that happening again.

17. **Verify on what production serves.** Before a fix, name the observable that must change, then show it changing.
    | Bug is about | Decisive test | Not enough |
    |---|---|---|
    | Prerendering, status codes, route config | build and serve production output (`next build && next start` for Next.js), then check the path over HTTP | the build's route table |
    | Page content, links, schema | the served production output with synthetic data; read HTML and exercise client-rendered content in a browser | reading the component |
    | Client runtime, shared hooks, providers | a browser journey against the production bundle and server, exercising hooks beneath the real provider | a passing dev-server journey or build |
    | Sitemap, redirects | the production server, then fetch the real path | unit tests on the generator |
    | Real data, Google's view, CDN | the live site, after a deploy | anything local |

    Was "read page content on the dev server" until Ihsan showed the production bundle can break where the dev server works.
    *On Ihsan:* different dependency versions split a shared hook from its provider in the production bundle, despite passing development checks. Replaying the served bundle with synthetic responses reproduced the blank page. Built-frontend regression checks verified the local fix, not a signed-in live release.
    *On Impact Connect:* a direct-execution guard in an imported logo validator ran its CLI exit path after bundling and stopped the server. Moving the CLI into a separate entry point removed that startup path; source-module checks alone missed it.
    *On Personal Website:* Replit's dev workflow hid a hydration fallback that replaced prerendered content. The static artifact also had a blanket production rewrite alongside route-specific redirects; the rewrite was removed so the 404 catch-all could apply. The built-site trace showed the hydration issue, but live route status was not checked.

18. **e2e tests never touch production or live data.** Keep mocked database-API tests (`e2e/support/mock-<db>.mjs`) for fast, credential-free checks. Add controlled non-production integration tests when real passwords, sessions, roles or database behaviour matter.
    - Use a confirmed non-production service and database, with owned synthetic accounts and records only. Never write real customer records, even in development.
    - Roll back transactions or reliably clean up exact owned fixtures, including sessions and test-owned rate-limit entries, after success or failure. Never reset shared limits.
    - Mock records match what each browser test searches for or filters on. A spec that only passes against live rows is a live-data test.
    - Keep authentication, authorisation and rate limits unchanged. Test transport isolation belongs in the test harness, never in production auth code.
    - CI retries a failing e2e test once. Investigate the cause. A passing retry doesn't clear the failure.

    *On Cogniscore:* a click landing before hydration failed about one CI run in three, and never once in 60 local runs.
    *On Cogniscore:* Replit Agent pushed new search specs straight to `main`, written against the live catalogue, so CI never ran them. The mock lacked the two brands they searched for, and 13 to 14 browser tests then failed on every later PR until the mock was fixed.
    *On Ihsan:* synthetic accounts exercised real password validation, sessions and role revocation against the development API and database. Mocked browser responses remained useful for deterministic runtime failures.
    Was mock-only until Ihsan showed that real password, session, role and database checks needed controlled non-production integration tests.

19. **An agent that edits code is bounded by a gate, not by its good behaviour.** Give it a policy file of the paths and line patterns it may change, and a CI check that reads the diff and refuses anything outside the policy.
    *On Cogniscore:* the weekly SEO agent opens PRs only inside `seo/agent/policy.json`. `check_claim.py` checks the diff itself, not the agent's description of it.

20. **One scheduled job per purpose, and success must mean the work was done.**
    - A job that needs a secret it doesn't have fails loudly at the start, not on its last line.
    - Two workflows must never do the same work.
    - The same goes for any call that writes somewhere else (storage, email, payments, webhooks): check the returned result and report failure. A call that returned without throwing hasn't succeeded. Test the path where the provider returns an error.

    Was "a green tick must mean the job did its work" until Impact Connect and Adam Accounting showed request-path calls failing the same way.

    *On Cogniscore:*
    - two workflows scraped the same pages every week for five months;
    - the monitor went red nine Mondays in a row because a secret was missing, and before that it ran green while sending nothing.

    *On Impact Connect:* a storage helper returns `false` on failure, so awaiting it proved nothing unless the caller checked the result.
    *On Adam Accounting:* the contact route awaited the email SDK but ignored its returned error. It now checks the result and rejects unsaved enquiries when the provider fails. Provider acceptance still doesn't prove the email arrived.

21. **Measure before cutting cost.** Add timings first, then cut the step that's actually slow. Sampling to save time can fake a regression in a report that compares runs.
    *On Cogniscore:* the weekly SEO report took 16 minutes, and the obvious trim would have saved 22% and invented a drop in indexed pages.

22. **The live site is checked by a script, not by eye.** After every release, a script compares each sitemap page with what the database says it should show. A separate scheduled job checks production health. List the command under *Live check* in `AGENTS.md`. Image checks fetch each published image URL and decode the bytes; a file existing, or an HTTP 200, isn't proof.
    Was "compare pages with the database" until Impact Connect showed an image file can exist while its public URL serves the wrong thing.
    *On Cogniscore:* `check_live_site.py` did this after each release, and `live-observables.yml` checked health on a schedule.
    *On Impact Connect:* the logo validator checked that files existed, not what the published image URLs returned, so it couldn't confirm the live site had no broken logos.

23. **Every project runs as a small AI company, and most changes meet only part of it.** The owner is the board and the main session is the CEO. Specialists own one job each and wake only when a change needs them (`template/ORG.md`). No two agents do the same check.
    Was "the CPO, CTO and CMO and their teams" until 3.0.0 merged the CTO, EM, security and CMO reviewers into one reviewer with lenses.

24. **Reviews cost tokens, so they follow the lane, and checks that find nothing retire.** Fixes get no review agents. Lenses wake only for their paths. The retro counts each lens's runs and findings, and a lens with none in 10 runs is switched off with the owner's OK, except security and data on Bets. The full budget is in `template/ORG.md`. Retiring after 10 empty runs is borrowed from gstack's review specialists (garrytan/gstack).

25. **A finding seen twice becomes a check.** Make it a test or a CI step (a hook rule binds Claude Code only), so no reviewer has to spot it a third time. This is how the work gets cheaper and more autonomous from one project to the next.

26. **Autonomy is earned, one level at a time, and only the owner moves it.** The ladder, and what's never delegated, are in `template/ORG.md`.

27. **Words read like a person wrote them.** Every user-facing word, and every report to the owner, is plain and specific, with no AI tells. The words lens checks with the `humanizer` skill.
    *On Cogniscore:* drafts were rewritten for plain English again and again, by hand. The rule is new from here.

28. **The product looks agency-built, not AI-made.** head-of-design writes `design/DESIGN.md`, with real references and a point of view, using the `impeccable` skill, before the first page meant for real users and by launch at the latest. While exploring, plain components are enough. Generic AI patterns (purple gradients, glass cards, three equal icon cards, emoji icons, invented stats) are never the default.
    Was "before any component exists" until 3.0.0. An approved design direction before you know the idea works is effort in the wrong place.

29. **No PRD, no feature: the project is not a feature factory.**
    - `docs/ROADMAP.md` is the only list of what gets built, with at most three items under **Now**. **Next** holds what the owner has agreed to do after them. Every other idea, including Replit Agent's suggestions, is parked with its source and date.
    - A Feature needs a one-page PRD the owner approved. A Bet needs the full PRD, with an **Undo**, reviewed before the owner approves it. A Fix needs none.
    - CI (`scripts/check_lane.py`) fails a Feature or Bet PR that doesn't link an approved PRD, whoever opened it. CI can't tell who wrote `Status: approved`: a PRD added in the same PR is approved by the owner's merge, so the owner reads it first.

    Was "a PRD for anything bigger than a small fix, after a leadership review", enforced by the Claude Code hook alone, until 3.0.0.

    *On the owner's Replit projects:* Replit kept suggesting features, and building them was tempting. Products drifted, and what was actually planned got forgotten.

30. **The user's end-to-end journey always works.**
    - `docs/JOURNEYS.md` lists the paths a user takes from start to done, each with an e2e test.
    - CI runs their tests on every PR. QA also runs them by hand on Features and Bets that touch the app, and won't sign off if one broke.
    - After a release, the CEO runs them against the live site.

    A feature that works on its own but breaks the journey is a failed feature.

31. **Process follows the door, not the size.** Every change is a Fix, a Feature or a Bet ([How much process a change gets](#how-much-process-a-change-gets)). A one-way door is a Bet however small. A two-way door takes the light path however big, split into small PRs. Signals only raise a lane: CI makes any PR that touches a path in `config/lanes.json` a Bet, and a Fix that adds more lines than the limit has to become a Feature (deletions, lockfiles and snapshots don't count).
    From Bezos's 2015 letter to shareholders, and Matt Pocock's `/pr` skill, which puts the door and the blast radius in every PR. The rule is new from here.

## What enforces each rule

Replit Agent does most of the building, and Claude Code is optional. So every rule that matters has to hold without Claude Code.

| Tier | Costs | What enforces it | Binds |
|---|---|---|---|
| 1. GitHub | Free on a public repo. A private repo needs GitHub Pro (about $4 a month) for branch protection **(check current docs)**. | `main` protected: PRs required, no force pushes, `pr-checks`, `pr-e2e` and `pr-lane` required. CI: the secret scan, types, tests, the red-then-green gate, the day-one checks and the lane check. The daily live-drift check. | Everyone: Replit Agent, Claude Code, people |
| 2. Replit, paid | A paid Replit plan | Replit's security scan, which can block publishing above a severity you set on team plans **(check current docs)**. Agent Skills in `.agents/skills/`, which guide but don't enforce. | Replit Agent |
| 3. Claude Code | A Claude subscription | The guard hook: secrets in files, pushes to `main`, force pushes, `--no-verify`, the blocked scripts, any PR without a lane, and a Feature or Bet PR without review ([what it blocks](template/.claude/hooks/README.md)). Reviews by agents that didn't build the change. | Claude Code only |

Some things look like rails and aren't:
- `replit.md`, `AGENTS.md` and skills are guidance. Replit's docs say strict requirements in custom instructions "aren't guaranteed". Telling Agent to freeze the code doesn't stop it.
- Replit checkpoints roll back code, and the development database if you tick it. They never restore the production database; only its own backups or point-in-time restore can.
- Secret push protection isn't offered on private repos for personal accounts **(check current docs)**, so the CI secret scan is the floor there.
- Whether a git hook runs when Replit Agent commits is untested ([modules/replit-platform.md](modules/replit-platform.md)). Don't count on one.

Without Claude Code, a Feature's or Bet's review is a new Replit Agent chat with the `review` skill (the chat shares the builder's blind spots), or the owner reading the diff with that skill open. The PR says which.

## How the company works

[`template/ORG.md`](template/ORG.md) is the single source for who owns what, the stages, the roadmap that stops a feature factory, the token budget and the autonomy ladder. The agent files are in [`template/.claude/agents/`](template/.claude/agents/). When Replit Agent builds, [`template/replit.md`](template/replit.md) has it pick the lane, work on a branch, run the CI checks and open a PR.

## Day 0: before the first prompt to an agent

- [ ] **Create the GitHub repo first.** Protect `main` with a ruleset: PRs required, no force pushes, `pr-checks`, `pr-e2e` and `pr-lane` required (GitHub lists a check to require once it has run on a PR, so add `pr-checks` and `pr-e2e` after the setup PR, and `pr-lane` after the next one: it runs from the base branch, so the setup PR can't run it). On a private repo this needs GitHub Pro; without it, nothing stops a push to `main`.
- [ ] **Import the repo into Replit.** Whoever writes code (Replit Agent, Claude Code, or both) works through branches and PRs.
- [ ] **Store secrets only in Replit's Secrets tool** and in GitHub Actions secrets **(check current docs for how Replit splits workspace and deployment secrets)**. Write down which key lives where, without the values.
- [ ] **Turn on GitHub secret scanning and push protection** where the plan offers them **(check current docs)**. The CI secret scan runs either way.
- [ ] **Commit a `.gitignore`.** It covers `.env*` (including `.env.production`), `.venv`, `node_modules`, `.next*`, `.reviews/`, logs and test output.
- [ ] **Commit `CLAUDE.md` / `AGENTS.md`** with the project rules (template in `template/`).
- [ ] **Choose the stack and pin it.**
  - Node and Python versions go in `.replit` modules and in CI.
  - Commit one lockfile.
  - Pin Python dependencies; add hashes if you can.
- [ ] **Separate test and live environments.** Use a second Supabase project, or at least a separate schema, so agents and tests never write live data.
- [ ] **Set the stage** in `AGENTS.md`: exploring, unless real people already use it.

## Repo skeleton

```
app/ or src/            site code
lib/                    shared helpers (json-ld.ts, sanitise, auth, supabase clients)
agents/ or jobs/        scheduled Python/Node jobs
scripts/                one-off scripts + scripts/test_*.py (CI runs these)
scripts/schema.sql      every table, RLS policy and grant (the source of truth for the DB)
evidence/               saved source files for every published fact (if a content site)
config/                 allowlists (image hosts etc.) and lanes.json, read by code, tests and CI
.github/workflows/      pr-checks.yml, pr-lane.yml, live-drift.yml; other scheduled jobs later
.claude/                agents, hooks, settings.json, and a skills link to .agents/skills
.agents/skills/         lane, review (with its lenses), release and ponytail
playwright.config.ts    e2e against the built app
AGENTS.md, CLAUDE.md    rules for agents
ORG.md                  who owns what
design/DESIGN.md        the visual direction
docs/                   runbooks, retros, decisions
docs/prd/               PRDs for Features and Bets (cpo writes; owner approves)
docs/ROADMAP.md         the only list of what gets built
docs/JOURNEYS.md        the user journeys that must always work
.replit                 runtime config only: no secrets
components/ui/          shared components every page uses
design/tokens/          colour, font, spacing and radius tokens
e2e/                    Playwright journeys
.agents/memory/         facts agents shouldn't relearn
GLOSSARY.md             the project's words
```

## Security baseline (check before launch)

| Area | Minimum |
|---|---|
| Secrets | Only in Replit Secrets and GitHub secrets. A secret scan in CI. A server-only key never gets a `NEXT_PUBLIC_` prefix. |
| Admin and sign-in | See [modules/database.md](modules/database.md#admin-and-sign-in). |
| Writes from the public | Size caps, a rate limit (not keyed only on the first `X-Forwarded-For` entry), the anon key or a narrow RPC. Never the service role unchecked. |
| Rendering | No `dangerouslySetInnerHTML` without sanitising. JSON-LD through one helper that escapes `<`. Outbound links allowlisted to http(s). |
| Fetching URLs from data | An SSRF guard: block private IPs, re-check every redirect, pin DNS. |
| Headers | HSTS and a CSP on public pages. Don't trust `X-Forwarded-Host`; pin the site URL. |
| CI | Actions pinned to a SHA. No `pull_request_target`, except a check like `pr-lane.yml` that never checks out, installs or runs the PR's code. `workflow_dispatch` inputs passed via `env:`, never `${{ }}` inside `run:`. `persist-credentials: false`, except in `pr-lane.yml`, whose read-only token fetches the PR. Tokens with write access kept in protected environments. |
| Supply chain | A lockfile with integrity hashes. Nothing installed unpinned at runtime (`npx x@latest`). Review what Replit's `postMerge` script runs. After a dependency fix, check what actually got installed and re-run the audit. A more specific pnpm override can beat a broad one, so editing `package.json` doesn't prove the fix. |
| LLM | Model output is data. Validate it against the source before publishing, and add a human approval step for anything public. |

*On Ihsan:* a range-specific pnpm override kept an affected dependency installed after a broad override was changed. What was actually installed, plus a clean audit, proved the fix. The edit didn't.

## CI baseline (`pr-checks.yml`)

1. Install from the lockfile.
2. Secret scan (`git grep` for known key patterns).
3. Type check (`tsc --noEmit`).
4. Design system (`scripts/check_design_system.py`, rule 13).
5. Unit tests (`pytest`; add `node --test` if the project has Node unit tests).
6. Build.
7. New tests must fail on the base commit (rule 16).
8. e2e (Playwright) against the built app, using the test modes and safeguards in [rule 18](#the-rules).
9. The day-one checks from `template/`, each written after the same mistake reached more than one project:
   - **e2e on the built app:** `playwright.config.ts` serves the production output, and `scripts/test_release_guards.py` fails if it points at a dev server (rule 17);
   - **bundle:** `scripts/check_bundle.py` fails when a public entry statically imports private code or goes over the JavaScript budget in `config/bundle.json` (Vite; other frameworks swap in their own check);
   - **external writes:** `scripts/check_external_writes.py` fails when a known provider write isn't wrapped in `checked()` from `lib/checked.ts` (rule 20). Add the project's providers to its list.
10. **The lane check** (`pr-lane.yml`, `scripts/check_lane.py`): the PR's Lane, Door, Blast radius and PRD lines fit what it changes (rule 31). It's a separate workflow so editing the description re-runs it, and it's required on `main`. It runs on `pull_request_target`, from the base branch, so a PR can't edit the check it's judged by; it reads the PR's files as data and must never run them.
11. Turn on Auto-fix or a CI monitor on every PR. Don't auto-merge unless the project's autonomy level allows it (`template/ORG.md`).

For apps with split routes, check the built manifest's transitive static imports. Private routes must stay out of the public entry graph, and protected screens out of the login graph. Server-only page registries must stay out of the browser graph; an SSR conditional in the source doesn't prove the imports' side effects are gone. Set a JavaScript size budget for the project and fail the check when the built JavaScript exceeds it. Deferring code is not access control; private APIs still need authentication.

*On Impact Connect:* `tests/routeBundles.check.mjs` checks the emitted Vite graph and a 1.25 MiB JavaScript budget. It guards route boundaries and bundle size, not live page speed.

*On Adam Accounting:* moving eager SSR page imports into a separate server-only module reduced initial browser JavaScript from about 428KB to 198KB. The shared module's SSR conditional had not kept import side effects out of the browser bundle.

**Optional for public sites: performance budgets.** Run Lighthouse against the production build, on mobile and desktop, several times each, with a pinned Lighthouse version. Fail on the project's own score, layout-shift and JavaScript budgets. A mobile speed fix must be checked on desktop too. Local results are not live results (rule 17), and a failing budget is fixed, not loosened.

*On Adam Accounting:* critical CSS meant for the mobile homepage also applied on desktop and caused layout shifts ([lesson 1](learnings/adam-accounting.md#1-a-mobile-speed-fix-changed-the-desktop-layout)).

Scheduled jobs (scrape, monitor, reports, and `live-drift.yml` from the template) go in their own workflows. They get the least permission they need and only the secrets they use.

If the product calls a model, add a weekly eval against production: a fixed set of inputs with answers code can check, failing when the score drops below a bar set in advance. A provider's model update, or a prompt edit, then shows up as a red run instead of a user complaint. Keep a few inputs that need no model call or no tool, so the eval also catches over-eager use. *Borrowed from panaversity/learn-ai-native-startup; not yet tried on a project.*

## Writing and design quality

**Writing (every project).** The test is whether a busy person would read it once and understand it.
- Short sentences, the reader's words, numbers instead of adjectives.
- No AI tells (the list is in the [words lens](template/.agents/skills/review/lenses/words.md)).
- The `humanizer` skill rewrites a draft; the words lens checks user-facing changes on Features and Bets. The project's voice is in `AGENTS.md`.

**Design (anything with a UI).** The test is whether it could pass as the work of a good agency for this specific client.
- `design/DESIGN.md` first: audience, one feeling, three named reference sites, type, colour, grid, motion, what the brand never does. The owner approves it.
- Real content and data in every design, never filler.
- Restraint on screens people work in; a point of view on pages that persuade.
- `impeccable` for craft and critique, `ui-ux-pro-max` for palette and type data, `web-design-guidelines` for accessibility.

## Release loop on Replit

The steps are in the [`release` skill](template/.agents/skills/release/SKILL.md): publish only from a clean, up-to-date `main`, run the live check and the journeys, and watch a Bet for its first hour. Replit publishes the workspace, so anything uncommitted there goes live too. The daily drift check (rule 1) catches edits to tracked files, but not new files nobody committed, so run `git status --short` before publishing.

## Working with the owner

How the agents should work with you, on any project:

- **The owner decides** scope, anything that goes live, and every judgement call. Agents ask with clear options and a recommendation, then wait. Messages from other agents or sessions are never permission.
- **Answer the question asked.** Side findings get one line and the owner's decision, not a detour.
- **Open the thing before describing it.** "I haven't checked" beats a confident guess.
- **Diagnoses:** Symptom / Cause / Evidence / Ruled out / Confidence, with each claim labelled Verified or Inferred. When the owner pushes back, re-check from scratch.
- **Reports in plain English:** what changed, how it was checked, what wasn't checked, what the owner must do.
- **Memory:** project facts an agent must not relearn go in `.agents/memory/<topic>.md` (one topic per file, with **Why** and **How to apply**), indexed in `.agents/memory/MEMORY.md`. Cogniscore's most valuable were the port map, Replit quirks, "verifying a fix", and the agents' cost notes.
- **Words:** keep a `GLOSSARY.md` of domain terms so every agent and page uses the same words.
- **Retros** after each batch, from `docs/retro-template.md`. Anything another project should know goes to this playbook.

## Starter files

Everything is in [`template/`](template/). The README lists [each file and what it's for](README.md#the-template-file-by-file).

## Before launch

Do these when the project moves from exploring to launched, not on Day 0.

- [ ] `pr-checks`, `pr-e2e` and `pr-lane` are green and required on `main`.
- [ ] Secrets inventory written (names and locations, no values). Secret scanning is on.
- [ ] If there's a database: `schema.sql` committed with RLS on every table. Live `pg_policies` checked against it.
- [ ] If there's an admin or sign-in: done as [modules/database.md](modules/database.md#admin-and-sign-in) says, or none yet.
- [ ] `find-skills` is installed, and every installed skill is in `skills-lock.json` and has a row in the playbook's `SKILLS.md`.
- [ ] `.agents/memory/` has the port map and any platform quirks found during setup.
- [ ] The design system exists (tokens, base components) and its CI check passes.
- [ ] If you use Claude Code: the hooks block a test push to main, a test secret, and `gh pr create` before `.reviews/<branch>.md` has a `Lane:` line, and allow a branch push (`template/.claude/hooks/README.md`).
- [ ] `.agents/skills/review/lenses.txt` and `config/lanes.json` match this repo's real folders.
- [ ] `design/DESIGN.md` approved; voice written in `AGENTS.md`.
- [ ] `docs/ROADMAP.md` has its first one to three items under **Now**, each Feature or Bet with an approved PRD; `docs/JOURNEYS.md` lists the core journeys, each with an e2e test.
- [ ] Public site: canonical host, sitemap, robots, Search Console ([modules/public-site.md](modules/public-site.md)).
- [ ] A live-check script exists for the main pages.
- [ ] The build runs `scripts/write_version.sh`, `SITE_URL` is set, and `live-drift.yml` is green.
- [ ] The domain is bought, with one canonical host and the other redirected.
- [ ] Replit leftovers you don't use are gone: canvas or mockup sandboxes, an extra `api-server` that only has `/healthz`, stale `.replit-artifact` files. Anything deployed and unused is attack surface and cost.
- [ ] Who presses Publish is written in `AGENTS.md`.
- [ ] The stage in `AGENTS.md` says launched.
- [ ] A security pass before launch: run an audit (Cloudflare `security-audit` skill or similar) on a read-only copy, outside the repo, with no network.
