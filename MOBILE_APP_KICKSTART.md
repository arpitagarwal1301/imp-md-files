# Reusable mobile product kickoff — Android-first / Compose Multiplatform

This is the detailed Android-first companion to the general [Hackathon Master Playbook](./hackathon-master-playbook-v3.md). Use it to start a portfolio-quality mobile product such as a gallery, SMS client, notes app, file organizer, personal tracker, or other local-first/mobile-native product.

The output should be a small, complete, verifiable product journey—not a large collection of disconnected screens.

> **Last accuracy review: 2026-07-24.** Architecture heuristics are relatively stable; Android/KMP toolchains, platform APIs, permissions, distribution requirements, and Google Play policies are time-sensitive. Recheck the official references at the end before implementation and release.

## How to use this file

1. Copy this file into the root of a new repository as `PROJECT_KICKSTART.md`.
2. Send the agent one of the two short prompts below. You do not need to fill the card or copy the long master prompt manually.
3. Answer the focused questions the agent asks.
4. Approve research, product contract, architecture, and roadmap before implementation begins.
5. Use the embedded implementation and continuation prompts for later sessions.

With an idea:

```text
Use @PROJECT_KICKSTART.md to kick off a new mobile product.
Idea: A private photo gallery that helps people organize selected photos into meaningful moments.
```

Without an idea:

```text
Use @PROJECT_KICKSTART.md to kick off a new mobile product.
```

When no idea is supplied, the agent must ask what mobile application you want to create before doing product research or scaffolding.

Do not copy library versions, permissions, product scope, package names, or data models from another app without revalidating them for the new idea.

---

## Agent bootstrap contract — execute automatically

Whenever the user references this file as the kickoff instruction, the agent must execute this contract without asking the user to paste another prompt:

1. Read this file completely.
2. Look for the product idea in the user's message and any filled values in the Project Input Card.
3. If no idea is present, ask exactly one first question and wait:

   **“What mobile application would you like to create? Describe the idea in one or two sentences. If you are unsure, tell me the problem or audience and I will propose a few options.”**

4. When an idea is present, do not ask for it again. Start Pass 0 from the Embedded Master Prompt in Section 13.
5. Ask no more than three focused questions at a time. Prefer concrete options with a recommendation when a choice is unfamiliar.
6. Infer answers that can be researched or inspected. Ask the user only about product preference, audience, scope, platform intent, release target, deadline, and materially different trade-offs.
7. Populate the Project Input Card as a working brief from the answers. Show assumptions explicitly and let the user correct them.
8. Pause at every approval gate. Never scaffold or write product code merely because the idea was provided.
9. Keep planned behavior separate from verified behavior and use current official sources for platform, permission, policy, and toolchain claims.

---

## 1. Project input card

The agent fills this card through the discovery interview. The user may prefill any known value; use `DECIDE WITH ME` for recommendations.

```text
WORKING NAME:
ONE-SENTENCE IDEA:
PRIMARY USER:
ONE JOB THE USER MUST COMPLETE:
PROBLEM / CURRENT PAIN:
10-SECOND DEMO MOMENT:
POSSIBLE SIGNATURE INTERACTION:

TARGET PLATFORMS:
- Android required? Yes / No / Decide
- iOS required now? Yes / No / Decide
- Desktop/web later? Yes / No / Decide

DEVICE CAPABILITIES NEEDED:
- Photos/media/files:
- SMS/calls/contacts:
- Camera/microphone:
- Location/maps:
- Notifications/background work:
- Sharing/intents/widgets:
- Other:

DATA:
- Data created/read:
- Personal or sensitive data:
- Local persistence:
- Network/backend/sync:
- Import/export/deletion:

DEMO MODE:
- Real platform data, safe fixtures, or both:
- Must work offline? Yes / No / Partly
- Failure/recovery to demonstrate:

VISUAL DIRECTION / REFERENCES:
COMPETITORS OR APPS TO STUDY:
DEADLINE:
REPOSITORY HOST + VISIBILITY:
RELEASE TARGET: source / APK / store / internal test / other
HARD SCOPE CUTS:
OWNER DECISIONS ALREADY MADE:
```

---

## 2. The gates — do not skip ahead

### Gate 0 — Define the product

Produce:

- A one-sentence promise.
- One primary user and one primary job.
- A 5–8 step golden path.
- One signature interaction that improves the golden path.
- A clear list of non-goals.
- The single state/failure that proves the app is trustworthy.

Exit signal: a stranger can understand the app and its demo moment in ten seconds.

### Gate 1 — Research the category and platform

Research current information using primary/official sources where possible:

1. Three to six leading products or open-source references.
2. Their core flow, strongest behavior, monetization, and common complaints/failure modes.
3. The unserved wedge for this product.
4. Current Android/iOS platform APIs needed by the idea.
5. Permissions, roles, store policies, privacy disclosures, and device/API compatibility.
6. Safer alternatives that reduce sensitive access.
7. Whether the idea should be Android-only, Android-first CMP, or shared logic with native UI.

Write `RESEARCH.md` with dated links and separate stable facts from time-sensitive policy/API details.

Exit signal: the platform can legally/technically support the core job, and the riskiest capability has an official implementation path or a clearly defined spike to prove it after architecture approval.

### Gate 2 — Approve the product contract

Write `SPEC.md` containing:

- Promise, audience, golden path, signature interaction.
- Feature behavior and all visible states.
- Data model and persistence semantics.
- Permission/role request timing, denial, revocation, and recovery.
- Privacy/security boundaries.
- Accessibility/adaptive requirements.
- Exact out-of-scope list.
- Acceptance criteria and verification commands.

Exit signal: every golden-path step has observable acceptance and no unresolved policy/platform blocker.

### Gate 3 — Approve architecture and toolchain

Define module/source-set ownership, state and data flow, platform gateways, persistence ownership, and toolchain constraints. Record the design in `SPEC.md`; create `ARCHITECTURE.md` and `DECISIONS.md` only when the Section 10 triggers apply. Verify compatible version constraints from current official documentation; do not choose versions from memory or copy another repository blindly.

Write the high-risk spike plan: hypothesis, smallest scaffold, device/emulator and data prerequisites, pass/fail evidence, time box, and fallback. Do not scaffold, compile, or run the spike in this gate.

Exit signal: the architecture, module/source-set ownership, toolchain constraints, and written spike plan are approved; no compilation or spike evidence is required yet.

### Gate 4 — Scaffold, prove the risk, and build one vertical slice

After approval, scaffold the smallest compatible app and compile it. Run the approved high-risk API/permission/role spike on the required device or emulator and record the evidence before broad UI work.

Build the smallest real path:

```text
entry → one meaningful input/platform source → immutable UI state
      → repository/gateway → persistence or platform result → visible output
```

Use safe fixtures only when explicitly labeled demo/fallback. Do not build the entire navigation shell before proving the risky capability.

Exit signal: the scaffold compiles, the spike has recorded pass/fail evidence and a chosen fallback, and the core action works end to end on a device/emulator and survives the required lifecycle event.

### Gate 5 — Complete, harden, and hand off

Add remaining golden-path screens, loading/empty/permission-denied/error/retry/success states, accessibility, responsive layouts, proportional tests, visual README, demo script, and any release notes or handoff files triggered by Section 10.

Exit signal: a clean checkout can run the journey twice, verification passes, and a new session needs no chat history.

---

## 3. Choose the correct mobile architecture

Do not use CMP merely because another project did.

| Choice | Use when | Typical structure |
|---|---|---|
| Android-only Compose | The product is dominated by Android-only roles, providers, services, widgets, or background components and no second target is credible | `app` plus optional feature/core modules |
| Android-first Compose Multiplatform | Android ships first, but UI/domain/data are broadly portable and platform capabilities can sit behind gateways | `androidApp` entry module + `shared` KMP UI/domain/data + platform source sets |
| KMP shared logic + native UI | Business/data logic is portable but each platform needs strongly native UI/integration | platform app modules + `sharedLogic`; add `sharedUI` only where useful |

For KMP projects using AGP 9+, keep Android application entry points in a separate app module from shared code and use the Android-KMP plugin for Android targets in shared library modules, after checking its current limitations. A single shared module is sufficient for a small app when all targets share Compose UI; split `sharedLogic`/`sharedUI` only when it reduces real coupling.

### Default layer contract

Adapt names to the product, but preserve the direction:

```text
Screen
  ↕ immutable UiState + explicit user Action
ViewModel / state holder
  ↓ domain use case when rules are reusable/complex
Repository contract
  ↓
Platform gateway | local store | remote data source
```

Rules:

- UI never reads a content provider, database, filesystem, sensor, or network client directly.
- Platform APIs are wrapped in narrow interfaces implemented in platform source sets.
- Repositories expose observed data with Flow and writes with suspend functions where appropriate.
- ViewModels do not hold Activity, Context, or platform UI objects.
- Navigation carries stable IDs/keys, not large mutable objects.
- Sensitive permission state is modeled as product state, not hidden in an Activity callback.
- Add a domain layer only for meaningful reusable rules; do not create empty ceremony.

### Suggested small-project layout

```text
androidApp/                     Android application/manifest/entry/components
shared/
  src/commonMain/
    app/                        shared app entry and container
    navigation/                 typed routes and back policy
    feature/                    screen + state holder per feature
    designsystem/               semantic tokens and reusable components
    domain/                     models and pure rules/use cases
    data/repository/            contracts and implementations
    data/local/                 portable database/store declarations
    platform/                   expected/narrow capability contracts
    resources/                  strings/fonts/art/fixtures
  src/androidMain/              Android platform gateway implementations
  src/iosMain/                  only when iOS is an approved target
  src/commonTest/               domain/state/repository tests
docs/                           product images and supporting design material
```

For an Android-only app, use the same conceptual packages inside `app` rather than manufacturing KMP source sets.

---

## 4. Platform capability dossier

Create this table before implementing any sensitive/device feature.

| Capability | User value | Official API/role | Permission/data | Ask timing | Denied/revoked behavior | Emulator/fixture path | Device test |
|---|---|---|---|---|---|---|---|
| Example | Why core | API/link | Sensitivity | After user action | Useful fallback | Deterministic demo | Exact check |

For each capability answer:

- Is it central to the product or merely convenient?
- Can a system picker/intent avoid broad permission access?
- Does the app need to be a default handler or hold a platform role?
- Is the permission accepted by the target app store for this core use case?
- What happens before permission, after denial, after permanent denial, and after revocation?
- What data can be shown in screenshots/logs/tests?
- Which behavior needs a physical device, SIM, real media library, or account?
- Can the demo remain useful with safe fixtures when platform data is absent?

Never request a sensitive permission at startup without first explaining the user action it unlocks.

---

## 5. Data, privacy, and security contract

Inventory each data class before schema/code:

| Data | Source | Sensitive? | Stored where | Retention | Shared/exported? | Delete/reset behavior |
|---|---|---|---|---|---|---|

Define:

- Source of truth and cache ownership.
- Stable identifiers and snapshot semantics.
- Import, edit, delete, restore, and conflict behavior.
- Encryption/authentication need based on threat model—not as decoration.
- Backup policy and whether system backups are appropriate.
- Logging/redaction rules.
- Export/share intent behavior.
- App-data clear/uninstall behavior.
- Privacy policy and in-app disclosure requirements.
- Fixture/demo data boundaries.

If the app handles photos, messages, contacts, location, health, financial, identity, or children’s data, create `PRIVACY.md`, `SECURITY.md`, and a threat/data-flow review before release.

---

## 6. Product states that every feature must consider

For each screen/capability, explicitly choose applicable states:

- Initial/first-run education.
- Loading/scanning/importing/syncing.
- Content success.
- Empty and reset action.
- Search/filter no match.
- Validation error.
- Permission/role not requested.
- Permission denied and permanently denied.
- Access revoked or source removed.
- Partial/corrupt/unsupported content.
- Recoverable platform/storage/network error.
- Destructive confirmation and undo.
- In-flight duplicate-action prevention.
- Success/confirmation.
- Offline/stale/fallback state when networking exists.

State must be understandable without relying only on color, animation, toast, or transient snackbar.

---

## 7. Design-system and accessibility baseline

Create semantic tokens before feature polish:

- Colors: background, surface, primary, on-primary, secondary, ink, muted, divider, error, success, soft accents, dark-mode roles.
- Typography: display, title, body, metadata, label, price/numeric where relevant.
- Shape/spacing/elevation/motion tokens.
- Button, card, chip, icon button, text field, app bar/navigation, empty/error/loading/permission components.
- One signature interaction tied to the core job.

Verify:

- Minimum 48 dp interactive targets on Android.
- Roles, labels, selected/checked/error/state descriptions.
- Logical TalkBack/focus order and keyboard support where applicable.
- Light/dark and color-independent meaning.
- Font scale 1.0 and at least 1.3.
- Compact phone and medium/landscape/tablet window.
- Reduced/disabled motion with immediately visible final state.
- Large lists/media use lazy rendering, stable keys, cancellation, thumbnailing, and bounded memory.

---

## 8. Demo and fixture strategy

A platform app still needs a reliable demo path.

Choose one:

1. **Real data only** — appropriate only when setup is fast, safe, and guaranteed.
2. **Fixture mode only** — appropriate for a concept demo; label it clearly.
3. **Real + fixture fallback** — best for galleries, SMS, files, sensors, and account-bound apps.

Fixture rules:

- Use original/licensed safe sample content.
- Never include real private photos, messages, phone numbers, EXIF location, contacts, or credentials.
- Keep IDs/timestamps/failures deterministic.
- Exercise empty, permission-denied, error, recovery, and success states.
- Make reset/reseed explicit and idempotent.
- Ensure fixture mode uses the same repository/UI contracts as the real platform gateway.

---

## 9. Testing strategy

Define a risk-based ladder in `SPEC.md`. Create a separate `TESTING.md` only when the Section 10 trigger applies.

### Host tests

- Domain transformations, sorting/search/grouping.
- Validation and destructive-operation rules.
- Repository merge/cache/idempotency behavior.
- ViewModel state/action/effect sequences.
- Fixture validation and duplicate/reference checks.

### Platform/integration tests

- Permission/role grant, denial, permanent denial, and revocation.
- Content provider/MediaStore/SMS/filesystem gateway behavior.
- Database round trips and migrations.
- Process recreation and background/foreground transitions.
- Import/export/share intents.
- Large/corrupt/unsupported input.

### UI/device journeys

- First run and golden path.
- Empty/no-content path.
- Permission-denied recovery.
- Destructive confirmation/undo.
- Failure/retry and duplicate-action prevention.
- Restart persistence.
- Accessibility and responsive matrix.

### Release checks

- Clean build and lint/static checks.
- Manifest/permission/component inspection.
- Privacy/data-safety declarations match behavior.
- No secret, private fixture, local path, debug endpoint, or unsigned artifact presented as production.
- Store-policy requirements rechecked near submission.

---

## 10. Project documents — core and conditional

Generate a document only after its decisions are known, and keep each focused. Core documents are required for this kickoff; conditional documents are created only when an objective trigger applies. Select exactly one canonical agent-instruction file supported by the chosen agent/runtime (for example `AGENTS.md` or `CLAUDE.md`), record that choice in the README, and do not create overlapping instruction files.

| File | Policy | Purpose or objective trigger |
|---|---|---|
| `README.md` | **Core** | Product-first explanation, shortest run path, demo, and architecture summary |
| One canonical agent-instruction file | **Core** | Invariants, source-of-truth order, protected boundaries, and verification for the selected agent/runtime |
| `HACKATHON_BRIEF.md` or `PRODUCT_BRIEF.md` | **Core** | Promise, user, job, demo moment, platform, cuts, and risks; choose one filename |
| `RESEARCH.md` | **Core** | Competitors, failures, platform/policy research, review dates, and primary sources |
| `SPEC.md` | **Core** | Product behavior, applicable states, data contract, and observable acceptance |
| `ROADMAP.md` | **Core** | Prioritized risk proof, vertical slices, features, and owner decision gates |
| `DEMO_SCRIPT.md` | **Core** | Short/long paths, reset, fallback, limitations, and what not to imply |
| `ARCHITECTURE.md` / `DECISIONS.md` | **Conditional** | Create for nontrivial module/platform/data boundaries, KMP, parallel lanes, a high-risk platform capability, or durable trade-offs that do not fit clearly in `SPEC.md` |
| `TESTING.md` | **Conditional** | Create when device/permission/persistence/lifecycle risk or public/store release needs a matrix and evidence beyond the checks in `SPEC.md` |
| `PRIVACY.md` / `SECURITY.md` | **Conditional** | Required when the app handles sensitive/personal data, dangerous or restricted permissions, credentials/remote services, or public/store release risk |
| `HANDOFF.md` and one session-start file | **Conditional** | Create when work spans multiple sessions, agents, or contributors; use the session-start filename supported by the selected workflow |
| `CHANGELOG.md` | **Conditional** | Create when versioned builds, releases, or public change history are in scope |
| `.env.example` | **Conditional** | Create when runtime environment values are required; list names/purpose only, never real values |
| `LICENSE` | **Conditional** | Create before a public release or whenever reuse terms must be explicit |

Also decide before public release:

- Root software license.
- Repository visibility and contribution policy.
- CI gate.
- Versioning/tag/release convention.
- Signing/distribution/store ownership.
- Name/trademark clearance.

---

## 11. Example adaptation — photo gallery

First decide which product you mean:

### A. Curated/imported gallery

The user explicitly selects photos/videos to organize inside the app. Prefer Android’s system Photo Picker for selected-media access; it provides a narrower privacy surface than requesting the whole library. Model selected URI access, unavailable/revoked content, metadata caching, thumbnail generation, and removal from the app without deleting the original unless explicitly supported.

Possible golden path:

1. First-run value explanation.
2. Pick several safe images through the system picker.
3. Show a performant date/album grid.
4. Open detail, favorite/tag/album an item.
5. Search/filter and share/export.
6. Revoke/remove a source and show recovery.
7. Restart and retain organization metadata.

Potential signature interaction: a “Memory Ribbon” that morphs selected items into a named moment/album with immediate undo.

### B. Full device-library gallery

The app discovers and manages the device media library. Research current MediaStore/scoped-storage/read-media behavior, partial grants, deletion confirmation, cloud-provider items, EXIF/location handling, and Play policy. Broad media access must be central to the product, requested contextually, and tested on real devices/API levels.

Architecture seam:

```text
shared GalleryRepository
  ↳ AndroidMediaGateway (Photo Picker or MediaStore)
  ↳ ThumbnailLoader/cache
  ↳ LocalMetadataStore (albums, favorites, tags, hidden state)
```

Do not put Android `Uri`, `ContentResolver`, cursors, or bitmap objects in common domain models. Use stable app media IDs and platform handles behind the gateway.

Gallery-specific risks:

- Huge libraries and memory pressure.
- URI grant revocation or deleted/moved media.
- EXIF location/privacy leakage.
- Duplicate/hash policy and expensive scans.
- Unsupported/corrupt media.
- Destructive delete semantics versus removing only app metadata.
- Screenshot/demo fixtures accidentally containing private images.

---

## 12. Example adaptation — SMS application

First choose between two fundamentally different products:

### A. Message composer/assistant

The app prepares a message and hands it to the user’s existing SMS application through a system intent. This can avoid broad SMS read/write permissions. It is not a full inbox/client and must not claim to be one.

### B. Full SMS client

The app reads, receives, sends, and manages conversations. On Android/Google Play, restricted SMS permissions generally require the app to qualify as and become the user’s default SMS handler before requesting the associated permissions, with clear core functionality, privacy policy, disclosure, and policy declaration. Recheck current requirements immediately before implementation and release.

A true SMS client is Android-dominant. Prefer Android-only Compose unless there is a concrete cross-device target whose shared domain/sync/UI justifies KMP. CMP cannot make telephony APIs portable; it can only isolate them behind an Android gateway.

Possible golden path for a safe prototype:

1. Explain default-handler/fixture mode before requesting anything.
2. Show deterministic fixture threads when no role is granted.
3. User explicitly requests the SMS role.
4. After role/permission grant, show conversations through a repository.
5. Open thread, compose, send, and show pending/sent/failed state.
6. Search/archive/block/delete with confirmation/undo as appropriate.
7. Revoke default role and show a safe locked/fallback state without reading new data.

Architecture seam:

```text
Conversation UI/ViewModel
  → MessageRepository
      → AndroidSmsGateway (role, provider, send/receive components)
      → Local conversation/index store
      → FixtureSmsGateway for tests/demo
```

SMS-specific risks:

- Default-handler eligibility and store review.
- Highly sensitive message content and metadata.
- Role loss/permission revocation while running.
- Multipart/MMS/group/attachment complexity.
- Delivery status, SIM/subscription selection, offline/failure behavior.
- Export/backup/encryption/privacy policy.
- Notifications, receivers/services, background limits, and device-only tests.
- Real messages/phone numbers leaking into logs, fixtures, screenshots, or bug reports.

Do not request SMS permissions for OTP autofill, invitations, or simple compose/share flows when a safer platform alternative exists.

---

## 13. Embedded master prompt

The user does not need to paste this block. The agent must execute it automatically after this file is referenced and an idea is known.

```text
You are kicking off the mobile product described by the user's idea and PROJECT_KICKSTART.md.

IDEA RESOLUTION
- Read PROJECT_KICKSTART.md completely.
- Look for an idea in the user's message or a prefilled Project Input Card.
- If no idea exists, ask: “What mobile application would you like to create? Describe the idea in one or two sentences. If you are unsure, tell me the problem or audience and I will propose a few options.” Then stop and wait.
- If an idea exists, do not ask for it again.
- Ask up to three focused discovery questions at a time until primary user/job, platform intent, sensitive capabilities/data, demo/release target, deadline, and hard cuts are clear enough to plan.
- Populate the Project Input Card from the answers, mark assumptions, and request correction at Pass 0's approval point.

Work as a product/architecture/implementation partner in six staged passes (Pass 0 through Pass 5), with approval gates before product code. Do not write product code until I approve Pass 3.

PASS 0 — ORIENT
- Read PROJECT_KICKSTART.md completely.
- Inspect the repository and report its current files, git state, toolchain, and any existing conventions.
- Restate the one-sentence product, primary user/job, 5–8 step golden path, possible signature interaction, hard scope cuts, and unresolved decisions.
- Ask only the focused product choices that materially change platform, permissions, privacy, architecture, or demo scope.
- Show the completed Project Input Card and pause for approval/correction before Pass 1.

PASS 1 — RESEARCH
- Browse current official platform/toolchain/store-policy documentation and primary product/open-source references.
- Compare 3–6 relevant products: golden flow, strongest behavior, complaints/failure modes, monetization, and product whitespace.
- Build a platform capability dossier for every media/SMS/files/contact/camera/location/notification/background capability.
- Recommend Android-only Compose, Android-first Compose Multiplatform, or KMP shared logic with native UI. Explain why and what stays platform-specific.
- Verify a currently compatible Kotlin/Compose/AGP/Gradle/SDK/library matrix from official sources; do not copy versions from another project.
- Write RESEARCH.md and pause for approval.

PASS 2 — PRODUCT CONTRACT
- Write PRODUCT_BRIEF.md (or HACKATHON_BRIEF.md) and SPEC.md.
- Include all golden-path states, permission/role request timing, denial/revocation recovery, data inventory, privacy/security boundaries, demo fixtures, accessibility/adaptive rules, explicit non-goals, acceptance criteria, and verification commands.
- Define one signature interaction that improves the core job and works with reduced motion.
- Pause for approval.

PASS 3 — ARCHITECTURE AND ROADMAP
- Complete the core Section 10 set: update the chosen brief, RESEARCH.md, and SPEC.md; write ROADMAP.md and DEMO_SCRIPT.md; create a product-first README outline; and create or update exactly one canonical agent-instruction file supported by the selected agent/runtime.
- Apply the Section 10 triggers to conditional documents: create ARCHITECTURE.md/DECISIONS.md, TESTING.md, PRIVACY.md/SECURITY.md, HANDOFF.md plus one session-start file, CHANGELOG.md, .env.example, and LICENSE only when their stated triggers apply. State which files were omitted and why.
- If an instruction file already exists, use it as the canonical source unless I approve a replacement. Do not create duplicate agent-instruction files with conflicting rules.
- Keep platform app entry points separate from shared code when using KMP.
- Use unidirectional state, screen-level ViewModels/state holders, repository boundaries, narrow platform gateways, and explicit persistence ownership.
- Propose a vertical-slice-first file plan and a spike for the riskiest platform capability.
- Identify decisions that require my authority: license, repository visibility, signing/distribution, secrets, store declarations, and real user data.
- Pause for approval. Do not scaffold or implement yet.

PASS 4 — SCAFFOLD AND RISK SPIKE
- After approval, scaffold the smallest compatible project.
- Compile after each dependency group.
- Prove the riskiest platform API/permission/role on a device or emulator before broad UI work.
- Add safe deterministic fixture mode through the same repository contracts.
- Establish one standard verification task and document exact commands.
- Stop and report evidence before building the remaining product.

PASS 5 — IMPLEMENT AND HAND OFF
- Build the golden path as vertical slices, preserving a runnable demo after each slice.
- Implement loading, empty, permission-denied, revoked, validation, error/retry, destructive confirmation/undo, and success states where applicable.
- Add host, platform/integration, UI/device, accessibility, responsive, lifecycle, and release checks proportional to risk.
- Capture real screenshots and complete the product-first README and demo script. If multi-session work triggered HANDOFF.md, update it with verified evidence, gaps, git state, and one next task.
- Do not commit, push, create repositories/releases, change visibility, or publish artifacts unless I explicitly authorize it.

At every pass, distinguish planned behavior from verified behavior and cite current official sources for platform/policy claims.
```

---

## 14. Exact implementation prompt after approval

Use this for each vertical slice:

```text
Implement the next approved vertical slice from @SPEC.md and @ROADMAP.md.

Before editing:
1. Read the repository's one canonical agent-instruction file, the core product documents, and any applicable HANDOFF, architecture, decisions, privacy/security, and testing documents that exist. Do not invent or duplicate missing conditional files.
2. Inspect the actual implementation files and git state.
3. State the user-visible acceptance, files/areas expected to change, protected platform/data/privacy invariants, and smallest verification ladder.

Implementation rules:
- Keep UI driven by immutable state and explicit actions.
- Keep platform APIs behind the approved gateway; no provider/database/filesystem/network calls from composables.
- Handle applicable loading, empty, denied, revoked, error/retry, destructive, in-flight, and success states.
- Use safe deterministic fixtures for tests/demo, never private real content.
- Add tests at domain/state/repository/platform/UI levels proportional to the risk.
- Do not add dependencies, permissions, roles, background components, schema changes, or remote services without matching approved decisions/docs.
- Do not commit or push unless explicitly asked.

Run the relevant checks, fix root causes, and finish by updating ROADMAP.md plus only the applicable conditional documents that already exist or whose Section 10 trigger became true. Report outcome, evidence, remaining risk, git state, and the single next task.
```

---

## 15. Exact prompt for a later fresh session

```text
Continue this mobile project from the repository state, not from prior chat memory.

First identify and read exactly one canonical agent-instruction file selected by the repository. Then read SPEC.md, ROADMAP.md, the chosen brief, RESEARCH.md, and any applicable conditional documents that exist (for example HANDOFF.md, ARCHITECTURE.md, DECISIONS.md, PRIVACY.md, SECURITY.md, or TESTING.md). Do not create a second instruction file. Then run git status --short --branch and git log -5 --oneline --decorate. Inspect the files relevant to the requested task.

Before changing anything, report:
- Current shipped/working product state.
- Dirty files or external state.
- What is verified versus only planned.
- Platform permissions/roles/data invariants involved.
- The smallest safe plan and verification ladder.

Task: [INSERT NEXT TASK]

Do not commit, push, publish, change visibility, or request/handle real sensitive data unless I explicitly authorize it.
```

---

## 16. Final project-start checklist

### Product

- [ ] One user, one job, one sentence, one signature interaction.
- [ ] Golden path is 5–8 steps and understandable in ten seconds.
- [ ] Demo failure/recovery and fallback are deterministic.
- [ ] Non-goals protect the schedule.

### Platform

- [ ] Android-only vs CMP vs native-UI KMP is justified.
- [ ] Every sensitive capability has an official API/policy link.
- [ ] Permission/role denial and revocation are product states.
- [ ] Risky API proven before broad implementation.

### Data and trust

- [ ] Data inventory, source of truth, retention, deletion, backup, and logging defined.
- [ ] Fixture content is safe and original/licensed.
- [ ] Destructive and duplicate actions are explicit/idempotent where required.
- [ ] Privacy/security documents exist and match behavior whenever sensitive data, permissions, credentials/services, or release risk triggers them.

### Engineering

- [ ] Entry modules and shared/platform ownership are explicit.
- [ ] State/action/repository/platform-gateway contracts are testable.
- [ ] Toolchain versions are officially compatible and pinned.
- [ ] One standard verification task exists.
- [ ] Host, platform, UI, lifecycle, accessibility, and release checks are planned in `SPEC.md` or conditional `TESTING.md`, proportional to risk.

### Project continuity

- [ ] README is product-first and visual.
- [ ] Exactly one canonical agent-instruction file is selected; session-start and handoff files can bootstrap a fresh session when work is multi-session.
- [ ] Architecture and decision records exist and describe reality when their Section 10 triggers apply.
- [ ] Roadmap separates next work from product direction gates.
- [ ] License and changelog exist when public/versioned release triggers them; CI, versioning, signing/distribution, repository visibility, and name clearance are decided or explicitly blocked for owner input.

---

## Current official starting references — reviewed 2026-07-24

Recheck these near implementation because platform guidance and store policies change:

- [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations)
- [Recommended Kotlin Multiplatform project structure](https://kotlinlang.org/docs/multiplatform/multiplatform-project-recommended-structure.html)
- [Android-KMP Gradle plugin](https://developer.android.com/kotlin/multiplatform/plugin)
- [Compose accessibility API defaults and 48 dp touch targets](https://developer.android.com/develop/ui/compose/accessibility/api-defaults)
- [Android Photo Picker](https://developer.android.com/training/data-storage/shared/photo-picker)
- [Android default-handler permissions](https://developer.android.com/guide/topics/permissions/default-handlers)
- [Google Play SMS and Call Log permissions policy](https://support.google.com/googleplay/android-developer/answer/10208820)
