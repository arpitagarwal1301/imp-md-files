# The Hackathon Master Playbook v3 — Claude Code, 2–3 days (solo-tuned)

> Consolidated master flow. Every hackathon: run the **Research pass** (Part 1) → fill the **Idea Brief** (Part 11) → paste the **Kickoff Prompt** (Part 12) → run the loop. Optimized for the winning signals: *creative, instantly understandable, great UI, fast + accurate, reliably demoable.*
>
> **What's new in v3:** ideation starts with a competitive + market validation pass, the scaffold step collects your deploy/repo target, a curated UI/UX sources section (Part 9), plus an always-demoable operating discipline — clean-checkout definition-of-done, a recurring checkpoint (Part 14), `.env.example` + README as core deliverables, and parallel-lane rules (Part 5).
>
> **Last accuracy review: 2026-07-24.** Workflow advice is intended to be durable; tool commands, SDK support, distribution paths, agent permissions, and store policies are time-sensitive. Revalidate them against current primary documentation before each event and release.

---

## Part 0 — The principle that makes everything else optional

The durable base approach is one loop: **Research → Plan → Execute → Review → Ship**, with *you* as oversight at each gate. Many named methods are variations on it. **Bet on the pattern, not on any specific tool, agent pack, or trick.**

Four observations that reshape how you spend your hours:

1. **You own product intent and acceptance; the agent owns only the bounded work you delegate.** You decide *what*, the flows, and what "done" means; the agent proposes and implements *how* within those constraints. Your edge is the spec, the UI direction, and the demo.
2. **Validate before you build.** Ideation opens with a research pass (Part 1) — you stand on what already worked instead of guessing.
3. **A hackathon is one undeniable demo moment, not a product.** Everything off that path is waste.
4. **Stand out with one signature mechanic — not more features.** A single magical interaction beats ten half-features.

**Your roles:** product director, UX judge, final reviewer, demo storyteller.
**Agent's roles:** research analyst, implementation engine, boilerplate remover, test/debug + integration + review + docs helper.

---

## Part 1 — Pre-build research (the validation pass)

Run this first, before any spec. Claude does the legwork via web search (~45–60 min). Two outputs land in `RESEARCH.md`.

### A. Competitive teardown
Have Claude search the idea's category for the top apps, sites, repos, and articles, then for the leading **3–6 contenders** extract:
- core feature set + the one thing each does best,
- pricing / monetization,
- **adoption or failure signals** — app-store & Product Hunt reviews, retention complaints, shutdown post-mortems, pricing backlash, "why I churned" threads.

Then have it synthesize:
1. a **consolidated feature set + golden flow** that takes the best and cuts the bloat,
2. the **whitespace** nobody serves well (your wedge),
3. a **"things to avoid" list grounded in why others stalled or failed** — not opinion, historic data.

This becomes the spine of your `SPEC.md`. It's also your edge on the "creative / easy-to-understand" score: you're remixing proven patterns, not reinventing them.

### B. Target-platform recommendation (adoption × revenue × feasibility)
Distinct from the *build* platform. For each candidate (web/SaaS, iOS, Android, desktop, Chrome extension, API), Claude assesses: where the audience already is, the realistic **revenue model** and willingness to pay, distribution friction, and **solo feasibility**. Output: a ranked recommendation with its monetization model — then **reconcile it with the demo-per-hour build platform** (Part 6). You often *build web* for the hackathon demo even when the long-term home is mobile; go native/Expo only when the magic needs it.

> If your Claude Code has a competitive-intel / web-research skill or plugin installed, invoke it to accelerate this. Plain web search works fine otherwise.

---

## Part 2 — The 5 gates (what "done" means at each)

| Gate | You own | Agent supports | Exit signal |
|------|------------------|----------------------|-------------|
| **0. Research** | Pick idea, user, demo moment, signature mechanic | Competitive teardown + target-platform analysis → `RESEARCH.md` | You know the consolidated feature set, the whitespace, and what to avoid |
| **1. Plan** | Approve/edit spec; cut scope; pick visual system | Write `SPEC.md` + build order in plan mode | Self-contained `SPEC.md` with a verification step |
| **2. Execute** | Spot-check, redirect early | Implement smallest version that passes acceptance | Golden path runs end-to-end (seeded data OK) |
| **3. Review** | Read evidence, not code | Run a check, show output | A check *passes* — Claude proved it, not you |
| **4. Ship** | Demo script, fallback video, and authorization for any external action | Prepare README/release evidence; commit, push, or open a PR only when explicitly authorized | Demo path runs repeatably under the tested conditions; code frozen |

Most leveraged move: **time spent making the spec precise pays off more than time spent watching the implementation.**

---

## Part 3 — Time-boxed flow for 48–72 hours

**T-0 (night before):** Fill the **Idea Brief** (Part 11). ~15 min.

**Hour 0–1 — Research pass.** Run Part 1 → `RESEARCH.md` (consolidated features, whitespace, things-to-avoid, target-platform rec).

**Hour 1–2 — Spec + scaffold.** Kickoff interview → approve `SPEC.md` (built on the research). Pick the build platform (Part 6). **Answer the scaffold deploy questions** (repo host, deploy target, env). Run `/init`, trim `CLAUDE.md`.

**Hour 2–4 — Visual direction (don't skip).** UI is a winning signal: **lock the visual system now** — one component library + one inspiration reference (Part 9). Define loading/empty/error states up front. Confirm the deploy target works *today*.

**Hour 4–10 — Build the ugly spine.** One screen, end-to-end: real data path, a real model call *or* reliable mock fallback, seeded demo data, first deploy. Definition of done: **a stranger can run it from a clean checkout, the core action does something visible, and it has a name + icon placeholder.** Never fake integrations — use stubs only where explicitly marked demo/stub. **If it's not on the demo flow, don't build it.**

**Hour 10–18 — Make the core smart.** Make the AI/model behavior fast, accurate, understandable (Part 7 reliability loop).

**Hour 18–28 — Make it beautiful.** **The first screen should *be* the product, not a landing page** — judges decide in 10 seconds. One polished flow, fast perceived speed, real states, sample data. (Prompt 4.)

**Final 6–8 hours — Freeze.** Stop building. Bug-bash, clean deploy, **backup video**, `DEMO_SCRIPT.md` (3-min + 60-sec), fallback data, test from a clean device, Q&A prep.

---

## Part 4 — Minimum effective Claude Code setup

**Docs you actually need — keep it to 6.** Each must reduce decisions during the build or judging risk.
- **`README.md`** — install-first and pitch-first; judges read it and submission needs it. What it is → how to run it → demo flow → stack. No bloat, smoothest path first.
- **`RESEARCH.md`** — the validation pass output (Part 1).
- **`HACKATHON_BRIEF.md`** — the filled brief.
- **`SPEC.md`** — the contract: files/interfaces, golden path as numbered acceptance steps, model adapter + reliability, **out of scope**, end-to-end verification. *Fold architecture + data model in here.*
- **`CLAUDE.md`** — loaded every session, so short. Per line ask *"would removing this cause a mistake?"* If not, cut it. (Add: *"keep the main demo flow stable."*)
- **`DEMO_SCRIPT.md`** — written at freeze.

Plus one required *file*: **`.env.example`** — every env var the project needs, with no real values. Commit it; keep actual secrets in your local `.env` / the host dashboard.

> Conditional docs, only if relevant: **`PRIVACY.md` / `SECURITY.md`** when the idea touches user data, API keys, voice, camera, or files; **`PROMOTION.md`** (gitignored) for launch copy. A standalone **`ARCHITECTURE.md`** is over-documentation for a solo build — break it out *only* when you run parallel lanes (it holds the integration contracts that stop merge hell) or the idea is backend-heavy. `TASKS.md` (P0/P1/P2) is optional and cheap.

**Also:** establish **one run command and one test command early** (`make dev` / `make test`, or npm scripts) — it's the check Claude iterates against and proof a stranger can run it · plan mode for multi-file changes (skip for one-liners) · **one verification check** Claude can run, always with *evidence* · `/clear` between tasks; `/clear` + sharper prompt after two failed corrections · optionally use the `gh` CLI and a small number of relevant integrations when they save time. Have the agent inspect and explain Git state, but explicitly authorize each commit, repository creation, push, pull request, release, or visibility change before it happens.

---

## Part 5 — Parallelism, solo-calibrated

Don't run a fleet. Parallelism only helps when it saves *your attention*, and **only after interfaces are stable** — split when the vertical slice works and the contracts (routes, models, props) are fixed, never before. Default:
- **1 main session** — product + implementation.
- **1 review/debug session** — only when stuck or near final polish.
- **1 optional UI/design session.**

**If you do parallelize, run bounded lanes** (each = its own worktree):

| Lane | Owns | Stays out of |
|---|---|---|
| Product/UX | flows, copy, UI states | the data layer |
| Frontend | screens, components, styling | API internals |
| Backend/API | endpoints, adapters, storage | visual polish |
| QA/Release | tests, docs, packaging, deploy | feature design |
| Research | API docs, constraints, examples | mutating code |

**Lane rules:** narrow file boundary per lane · each lane returns *a summary + the files it changed* · **merge every 2–4 hours and run the app after every merge** · keep one human-owned product source of truth (your `SPEC.md`).

**Worktree mechanics:** reserve them for lanes or for risky experiments (new provider, major redesign, perf refactor). [Claude Code worktrees](https://code.claude.com/docs/en/worktrees) use `claude --worktree feat-x` (or `claude -w feat-x`) to create an isolated directory under `.claude/worktrees/` with its own branch. Add `.claude/worktrees/` to `.gitignore` and initialize dependencies in each worktree. Keep a sanitized, tracked `.env.example`; create a separate least-privilege local secret file or test credential for each lane. If a worktree truly needs a gitignored local config, review and copy only the required non-secret settings (manually or with a narrowly scoped `.worktreeinclude`) rather than duplicating a real `.env` or broad secrets file. Use different ports/databases, and stop sessions that no longer make observable progress. For a solo event, 2–4 active sessions is usually the practical ceiling.

---

## Part 6 — Platform pick: two layers

**Layer 1 — Target platform (from Part 1):** where the product lives long-term and how it makes money — judged by adoption × revenue × feasibility.

**Layer 2 — Build platform (for the demo):** the fastest credible demo of that target — judged by demo-per-hour. Decision test: *does the wow moment lose its punch on the web?* If no → build web and save 10+ hours, even if the target is mobile.

| Build platform | When | Default stack | Deploy target |
|---|---|---|---|
| **Web / PWA (default)** | Judges open instantly; shareable; speed/UI matter | Next.js + TS + Tailwind/shadcn + Supabase/Firebase | Vercel / Netlify / Cloudflare / Render / Fly |
| **Expo / React Native** | Cross-platform UI and device features supported by the selected Expo SDK; Expo Go only for a compatible prototype | Expo React Native + TS + Expo Router | Expo Go for compatible prototypes; use an [Expo development build](https://docs.expo.dev/develop/development-builds/faq/) and internal distribution when native code or configuration, app identity, push, deep links, or store-like behavior is involved |
| **Android native / Compose or CMP** | Android roles, providers, services, restricted permissions, or policy-heavy/device-specific behavior | Kotlin + Jetpack Compose; Compose Multiplatform only when shared targets justify it | Device/emulator + APK or Play internal testing; use the detailed [`MOBILE_APP_KICKSTART.md`](./MOBILE_APP_KICKSTART.md) flow |
| **macOS / desktop** | Local files, clipboard, menu-bar, local models, power-user tool | Web UI + Tauri/Electron, **or native Swift** (real option for you) | Tauri/Electron release, signed build |

**First vertical slice by platform** (your hour 4–10 target):
- **Web:** one route, one input, one meaningful output, one live deploy URL (demo mode backed by local JSON fixtures).
- **iOS/Android:** one core screen, local or stubbed data, runs on device/simulator, permissions handled.
- **macOS/desktop:** the window/panel opens, one core interaction works, permissions explicit, a build script exists (decide packaging — bundle/DMG/PKG — early).

**Scaffold deploy questions (Claude asks these before generating code):**
- Repo host: **GitHub or GitLab**, public or private?
- Deploy target (from the table)?
- Project name / region?
- Which **env vars / secrets** will the project need?

> Security: agent access depends on the runtime and the permissions you grant; do not assume logged-in sessions, credential stores, or local files are inaccessible. **Never expose API keys/tokens in chat, logs, screenshots, generated output, or the repository.** Prefer placeholders and `.env.example`, supply values through the host dashboard or a gitignored least-privilege local file, and review the exact diff/staged set before any authorized Git action. Repository creation, commit, push, pull-request creation, release, and visibility changes each require explicit authorization.

---

## Part 7 — The AI / model layer

Use an **adapter pattern from day one** so the app never depends on a provider:
```
app → modelService → provider adapter → API | BYOK | CLI | local model
```
**Mode by idea:** **API** (fastest, best quality; needs key + net) · **BYOK** (good when that's the pitch; validate keys early) · **CLI** (dev-tool/macOS apps; harder on web) · **local** (unique, private, higher demo risk; only if offline/private is core).

**Reliability checklist:** timeouts · cache repeated results · structured/JSON output · **validate before showing** · fallback message/result · 3–5 golden test prompts · visible progress · **pre-seed demo examples in case net/model fails.**

**Accuracy quality loop:** constrain inputs → schema output → validate → retry/repair → show the user what happened → keep golden cases. Judges need *thoughtful and reliable*, not production-perfect.

**Avoid in a demo:** giant open prompts, unvalidated output, many providers at once, **live scraping during the demo**, heavy auth unless central.

---

## Part 8 — The signature mechanic (your "creative" score)

Decide the *one* thing that makes this not-a-generic-app, informed by the whitespace from Part 1:
```
Suggest 10 creative standout mechanics for this idea, informed by the gaps in RESEARCH.md.
Each must be buildable solo in <6 hours, improve the demo, be understandable in seconds, and
feel different from a generic app/chatbot. Rank by impact vs implementation risk.
```
Pick the highest impact-to-risk one, fold it into `SPEC.md`, protect its build time.

---

## Part 9 — UI/UX sources (lock one set early)

Pick **one component system + one inspiration reference** in hour 2–4. Don't keep shopping.

**Component libraries (React + Tailwind; recheck current maintenance, licensing, and install guidance):**
- **shadcn/ui** — an optional source-owned component approach using accessibility-oriented primitives; useful when direct control of component code fits the project.
- **Chakra UI** — fastest for hackathons/MVPs; TypeScript-first, accessible defaults, prop-driven.
- **HeroUI** (formerly NextUI) — modern, Tailwind-native, good-looking defaults.
- **MUI** — when you need enterprise data grids / heavy tables.

**Motion + landing flair (premium feel fast):** Magic UI, Aceternity UI.
**Blocks / kits:** Tailwind Plus (ex-Tailwind UI), Origin UI, shadcn registries / 21st.dev.
**Icons & type:** Lucide (icons); Inter / Geist (fonts).

**Real-app inspiration — steal patterns, not pixels:**
- **Mobbin** — searchable library of real iOS/Android/web flows; the fastest way to copy proven UX.
- **Dribbble / Behance** — visual direction.
- **Land-book / Godly** — landing-page inspiration.

**Build design taste fast:**
- **Refactoring UI** (Wathan & Schoger) — the developer's shortcut to looking designed.
- **Laws of UX** (Yablonski) — UX heuristics in one place.

**AI-assisted:**
- **v0** (Vercel) — generate React/Tailwind UI from a prompt, then refine in Claude Code.
- If the selected agent/runtime offers a relevant design skill or plugin, confirm and invoke it explicitly. Otherwise, provide a licensed screenshot/reference and ask the agent to match the intended system rather than assuming environment-specific capabilities.

---

## Part 10 — Anti-patterns (the traps)

- **Skipping the research pass** — building blind when an hour of teardown would have handed you the feature set and the failure modes.
- **Orchestration theater** — agent fleets before a working slice.
- **Tool-of-the-week chasing** — connectors/plugins from reels that bloat context.
- **Vague prompts → wandering.**
- **Context hoarding** — `/clear` between tasks.
- **Building off the demo path.**
- **Trusting "looks done"** — no check Claude can run.
- **Reviewer over-engineering** — flag only gaps that break correctness or the spec.
- **Discovering deployment at hour 60** — wire deploy + seed data on day one.
- **Leaving UI and model-reliability to the end** — both are scored; do them mid-build.

---

## Part 11 — The Idea Brief (fill before every hackathon)

```
HACKATHON IDEA BRIEF

1.  ONE-SENTENCE PROMISE
    For [user] who [problem], we build [thing] so that [what changes].

2.  THE DEMO MOMENT (the 10-sec "whoa")  →

3.  SIGNATURE MECHANIC (the one creative thing)  →

4.  PRIMARY USER + THE ONE JOB  →

5.  CATEGORY + 3–6 COMPETITORS/SOURCES TO STUDY  (for the research pass)
    →

6.  GOLDEN PATH (open → wow, 5–8 steps MAX)
    1.  2.  3.  4.  5.

7.  TARGET PLATFORM + MONETIZATION HYPOTHESIS (adoption / revenue / feasibility)
    →

8.  BUILD PLATFORM (for the demo) + WHY  →

9.  MODEL LAYER   Mode: API / BYOK / CLI / local   Input → output: →   Model/logic: →

10. DATA   Source: __   Real / seeded / mocked: __   Dataset to prep before kickoff? →

11. INTEGRATIONS / APIs / MCP  (mark risky with ⚠)  →

12. DEPLOY TARGET + REPO HOST  (Vercel/EAS/etc. · GitHub or GitLab · public/private)  →

13. HARD SCOPE CUTS — what I will NOT build  →

14. DEMO ENVIRONMENT   Live URL / localhost / recorded fallback  →

15. SUCCESS CRITERIA — what MUST work for the demo to land  →

16. TOP 1–2 RISKS / UNKNOWNS  →

17. REUSABLE ASSETS (prior code, components, designs, repos)  →

18. FLAGS   Auth required? Y/N   Payments? Y/N   Offline / local-first? Y/N

19. SUBMISSION REQUIREMENTS + PRESENTATION DEADLINE
    (Devpost / repo-public / video length · when I present)  →

20. PERSONAL FOCUS
    Agent fully handles: →
    I personally decide: →
    I'm worried about: →
```

---

## Part 12 — The Kickoff Prompt (runs research first)

Open Claude Code at the repo root, paste with the filled brief:

```
Here is my hackathon brief:

[PASTE FILLED BRIEF]

Work in THREE passes, pausing for my approval between each.

PASS 1 — RESEARCH. Web-search this idea's category. Identify the top 3–6 apps/sites/repos/
articles. For each, extract: core features, what it does best, pricing/monetization, and
adoption or failure signals (app-store/Product Hunt reviews, retention complaints, shutdown
post-mortems, pricing backlash). Then write RESEARCH.md with: (a) a consolidated feature set +
golden flow that takes the best and cuts the bloat, (b) the whitespace nobody serves well,
(c) a "things to avoid" list grounded in why others stalled or failed, and (d) a target-platform
recommendation ranked by audience reach × revenue model × solo feasibility, reconciled with the
fastest build platform for a demo.

PASS 2 — SPEC. Interview me with the AskUserQuestion tool on the hard parts only (golden path,
signature mechanic, scope cuts, model layer, riskiest unknowns) — don't ask obvious questions.
Then write a self-contained SPEC.md: stack + key files/interfaces (fold in data model and
architecture), golden path as numbered acceptance steps, the model adapter + reliability
handling, what is OUT OF SCOPE, and an end-to-end verification command I can run.

PASS 3 — SCAFFOLD SETUP. Before generating code, ask me: repo host (GitHub or GitLab) and
visibility; deploy target; project name/region; and the list of env vars/secrets the project
will need. I will set secrets myself in the platform — do NOT ask me to paste keys here. Then
scaffold, init the repo and CLAUDE.md, wire the deploy config (without secrets), and lock the
visual direction early. Propose a build order that front-loads an end-to-end skeleton.

Do not create a remote repository, commit, push, open a pull request, publish a release, or
change repository visibility unless I explicitly authorize that specific action.

Do not start implementing until I approve PASS 2.
```

After approval: `/clear` and start a fresh session with `SPEC.md` + `RESEARCH.md` as references.

---

## Part 13 — The copy-paste Prompt Pack

**A · Competitive teardown** *(standalone)*
```
Web-search the category for "<idea / category>". Find the top 3–6 apps/sites/repos/articles.
For each, give: core features, the one thing it does best, pricing/monetization, and adoption
or failure signals (reviews, retention complaints, shutdown post-mortems, pricing backlash).
Then synthesize: a consolidated feature set + golden flow (best parts, no bloat), the unserved
whitespace, and a "things to avoid" list grounded in why others failed. Write it to RESEARCH.md.
```

**B · Market + target-platform research**
```
For <idea>, rank target platforms (web/SaaS, iOS, Android, desktop, Chrome extension, API) by:
audience reach, realistic revenue model + willingness to pay, distribution friction, and solo
feasibility. Recommend one with its monetization model, then reconcile it with the fastest
platform to demo in a 2–3 day hackathon.
```

**C · Scaffold + deploy setup**
```
Before writing code, ask me: repo host (GitHub/GitLab) + visibility, deploy target, project
name/region, and the env vars/secrets needed. I'll set secrets myself — don't ask for keys.
Then scaffold the project, init the local repo and CLAUDE.md, and wire the deploy config (no
secrets). Do not create a remote repository, commit, push, open a pull request, release, or
change visibility without explicit authorization for that action.
```

**1 · Plan a feature** *(plan mode)*
```
[plan mode] Read @<files> and the relevant part of @SPEC.md. I want to build <feature>. What
files change, what's the data flow, what edge cases exist ON THE GOLDEN PATH ONLY? Create a plan.
```

**2 · Implement + verify**
```
Implement <feature> from your plan. Before editing, restate the exact files/areas you expect to
touch. Follow patterns in @<example file>. Build the smallest version that satisfies the golden-path
acceptance steps in SPEC.md. Keep the main demo flow stable, add no new libraries unless necessary,
and don't fake integrations — use stubs only where marked demo/stub. Write a check, run it, show the
output, fix failures, address root causes. Afterward report: changed files, verification result,
remaining risks.
```

**3 · Git review, commit + PR**
```
Inspect `git status --short --branch`, the current branch, configured remotes, the unstaged diff,
and the staged diff. Report the exact staged scope and any unrelated or suspicious files. Propose
clean commit grouping and concise messages, but do not stage or commit until I approve.

Treat repository creation, push, pull-request creation, release, and visibility changes as
separate external actions. Ask for my explicit approval immediately before each action; never
infer approval for one from approval for another. Do not expose or commit secrets, private data,
machine-specific files, or generated junk. After an authorized action, verify the resulting Git
and remote state and report evidence.
```

**4 · Judge-review the UI** *(mid-build)*
```
Review this app like a hackathon judge. Prioritize fixes that make it understandable in 10 seconds,
more visually premium, faster-feeling, more trustworthy, more memorable. Give the top 7, then
implement the top 3 that fit in 90 minutes. Keep the current structure.
```

**5 · Harden the demo** *(a few hours before)*
```
We're <N> hours from demo. Walk the golden path end-to-end exactly as a judge would. Seed any data
so it never hits an empty/error state. List every place it could crash or look broken on the happy
path, then fix them. Add NO new features. Show me a screenshot/run of the full path.
```

**6 · Debug**
```
This is failing: <symptom>. Expected: __ Actual: __ Logs: __ Files: @__
Find the root cause, implement the smallest fix, run verification, explain briefly. Don't suppress.
```

**7 · Stuck → reset** *(after two corrections)*
```
/clear
```
```
We tried <X> and it failed because <Y>. Goal: <Z>. Constraint: <C>. Files: @<files>.
Propose a DIFFERENT approach before writing any code.
```

**8 · Parallel lane task** *(only after interfaces are stable)*
```
You're working one bounded lane. Lane: <Frontend / Backend / QA / Docs / Research>.
Allowed files/areas: <paths> — don't edit outside these without asking.
Goal: <task>. Integration contract: <routes / models / events>. Validation: <command/check>.
Return: what changed, files changed, how to test, blockers.
```

---

## Part 14 — Checkpoints & final checklist

**Before coding:** Did the research pass surface the consolidated features + what to avoid? · Can I explain it in one sentence? · Do I know the wow moment *and* the signature mechanic? · Target platform + revenue model clear? · Is P0 small enough for one person? · Model/API fallback ready? · Deploy target wired?

**Every 3–4 hours (the always-demoable check):** Does the happy path run? · **What would I demo if time ended right now?** · What's broken? · Which feature should I cut? · Which task can an agent do without my taste? · Which decision needs my judgement? · Are the install/run instructions still true? · Is the API fallback still working?

**Before the demo (submission-grade):** Runs from a **clean checkout / install path** · Demo flow works **without private local state** · Main flow works **twice in a row** · Secrets not committed · Sample data + API fallback exist · States don't look broken · **Backup video exists** · Pitch <30s · Demo <90s · Limitations stated honestly · **Repo state verified; pushed only when required and explicitly authorized** · **You know what NOT to click live.**

---

### The 10-second version
**Research pass** (teardown + target-platform) → fill the **Brief** → paste the **3-pass Kickoff Prompt** → approve `SPEC.md` → lock the visual system early → loop **plan → implement → verify → authorized commit** → make the **one mechanic** smart and reliable → harden the golden path → **freeze and record.**

> **One-line principle:** Ship a beautiful, reliable slice of the future — not a large unfinished product.
