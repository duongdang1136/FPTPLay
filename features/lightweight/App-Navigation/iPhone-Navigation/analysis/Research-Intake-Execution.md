# Research Intake & Execution — iPhone Navigation

## Document Header

```text
Project:          FPT Play
Feature:          iPhone Navigation
Version:          v1.0
Date:             2026-12-10
BA:               Dylan (AI)
Status:           Draft / Blocked by Product decisions
Research Report:  ../research/iphone-navigation-analysis.md
```

## Research Intake

**Research status:** Complete for research scope; Product decisions pending

**Research confidence:** Medium
**Researcher output:** `../research/iphone-navigation-analysis.md`

> Intake note: Research recommendations are not approved requirements by default. Rules marked `Needs Clarification` or `Assumption` must not be treated as implementation-ready.

### Source Inventory

| Source ID | Source | Type | Used For | Confidence |
|---|---|---|---|---|
| SRC-001 | Current request: `/ba iphone-navigation-analysis` | User | Start BA intake for the existing iPhone navigation analysis | High |
| SRC-002 | `../research/iphone-navigation-analysis.md` | Research Report | Proposed navigation model, scope, routing, playback, restoration, errors, QA matrix and open questions | Medium |
| SRC-003 | `../../../VOD/Detail-VOD/research/detail-vod-iphone-app-analysis.md` | Project Source | iPhone Detail/Player, lifecycle, gesture and accessibility constraints | Medium; draft for review |
| SRC-004 | `../../../../final-docs/Video-Player/Gesture-Video-Player/product/Gesture-Video-Player-Spec.md` | Project Source | Existing Full Player ↔ Mini View ↔ Detail behavior and system-gesture constraints | High for approved rows; document still has pending items |
| SRC-005 | `../../../../final-docs/Sport-Zone/Live-Activity/product/Live-Activity.md` | Project Source | External entry from Live Activity/deeplink to selected match | High; final implementation handoff |
| SRC-006 | Apple HIG — Navigation and search / Tab bars / Modality / Going full screen | External authoritative reference cited by research | Platform conventions and accessibility constraints | High for platform guidance; not FPT Play business approval |
| SRC-007 | Apple Developer — Universal Links / SwiftUI state restoration | External authoritative reference cited by research | Link routing and restoration capabilities | High for platform capability; not FPT Play business approval |

### Key Findings For BA

| Finding ID | Finding | Source ID | Impact on BA Document |
|---|---|---|---|
| F-001 | Research proposes four ownership layers: primary navigation, per-area stack, playback presentation and shared external router. | SRC-002 | Executive Summary, global business rules, use cases |
| F-002 | Each top-level area should preserve an independent valid stack; Back should return to the nearest valid context rather than Home. | SRC-002 | Primary navigation and Back acceptance criteria |
| F-003 | Playback state and navigation state should be separate but linked by content context; Mini View is proposed as app-level playback state, not a stack route. | SRC-002, SRC-004 | Playback-navigation state machine; Product decision still required for Mini View tap and Full Player ownership |
| F-004 | Existing Gesture Video Player spec already confirms limited transitions: Full Player → Mini View, Mini View → current Detail, Detail player → Full Player, while preserving playback. | SRC-004 | Partial baseline for playback navigation |
| F-005 | All internal/external entries should use one routing pipeline with validation, eligibility gates, context construction, fallback, deduplication and final-result tracking. | SRC-002 | Route inventory, router contract, errors, metrics |
| F-006 | External routing must cover at least Universal Link, push, Live Activity and internal CTA; Spotlight/Siri/widget/shortcut remain undecided. | SRC-002, SRC-005 | Entry Points and release scope |
| F-007 | Navigation restoration must distinguish primary, screen, playback and pending-route state; a new cold-start route takes priority over restoring an old stack. | SRC-002, SRC-003 | Restoration use case and acceptance criteria |
| F-008 | Route, API, entitlement and content failures must keep a valid context and deterministic fallback; duplicate routes must not duplicate screens/playback sessions. | SRC-002 | Error handling and QA scenarios |
| F-009 | Accessibility must preserve system edge-back, meaningful VoiceOver focus and safe-area behavior. | SRC-002, SRC-003, SRC-006 | Non-functional acceptance criteria / UI behavior |
| F-010 | Five P0 Product decisions block a complete BA handoff: top-level areas/reselection, Mini View tap destination, Full Player ownership/context, route taxonomy/fallback and pending-route TTL/resume policy. | SRC-002 | Ambiguity log and blocked BA sections |

## Task Brief

### User Request Summary

Run the BA stage for the existing `iphone-navigation-analysis` research artifact and prepare the intake/execution baseline for a later BA document. — SRC-001

### Feature Objective

Establish an evidence-traceable, app-level navigation contract for FPT Play on iPhone so Product, BA, iOS Dev and QA can align primary navigation, per-area stacks, playback surfaces, external routing, lifecycle restoration, failures and tracking. This objective is derived from the Research Report and remains a draft until Product resolves the P0 items. — SRC-002

### Actors & Stakeholders

| Actor / Stakeholder | Role | Evidence |
|---|---|---|
| iPhone user | Navigates areas/content, uses Back/dismiss and enters from internal or external sources | SRC-002 |
| Guest user | May encounter Login before a protected destination | SRC-002 |
| Logged-in user without entitlement | May enter entitlement flow before reaching/playing destination | SRC-002 |
| Logged-in entitled user | Reaches eligible destination and playback surface | SRC-002 |
| Product Owner | Owns unresolved navigation, route and restoration policies | SRC-002 (open questions) |
| ITBA | Converts approved decisions and evidence into use cases, rules and acceptance criteria | SRC-001, SRC-002 |
| iOS Dev | Implements navigation/router/playback integration after requirements are approved | SRC-002 |
| QA/QC | Validates route, state, lifecycle, playback and accessibility matrices | SRC-002 |
| Feature owner | Owns destination eligibility/business rules for each content type | SRC-002 |
| Analytics owner | Confirms event names, payloads and reporting semantics | ASSUMPTION; owner not identified in sources |

## Business Rules Extracted

| Rule ID | Business Rule | Source ID | Status |
|---|---|---|---|
| BR-001 | Each top-level area preserves its own valid navigation stack, selection and recoverable screen state. | SRC-002 | Needs Clarification — proposed model; area inventory is not approved |
| BR-002 | Back pops one stack level and returns to the nearest valid prior context; it must not default to Home. | SRC-002 | Needs Clarification — proposed app-level rule |
| BR-003 | Selecting another top-level area opens its latest valid state. | SRC-002 | Needs Clarification |
| BR-004 | Selecting the active area while on a child screen returns to that area's root. | SRC-002 | Needs Clarification — root reselection behavior is part of OQ-01/OQ-06 |
| BR-005 | A destination identical to the currently displayed destination/content must not be pushed again. | SRC-002 | Needs Clarification — deduplication key/window are undefined |
| BR-006 | Full Player preserves content, item/channel, progress, play/pause, subtitle/audio and entitlement state when opened from Detail. | SRC-002, SRC-003, SRC-004 | Confirmed for Detail ↔ Full Player baseline; broader external-entry behavior needs clarification |
| BR-007 | Full Player → Mini View and Mini View → current Detail preserve the playback session/state. | SRC-004 | Confirmed in existing Gesture Video Player spec |
| BR-008 | Closing Mini View ends playback according to the Player contract without modifying the current navigation stack. | SRC-002 | Needs Clarification — Player contract reference is not identified |
| BR-009 | The app supports only one active playback session; opening new content must not create duplicate Player/audio sessions. | SRC-002, SRC-003 | Needs Clarification — replace vs confirmation remains open |
| BR-010 | All route sources use one validation and eligibility pipeline before opening a destination or fallback. | SRC-002 | Needs Clarification — architecture recommendation, not approved requirement |
| BR-011 | A route requiring Login or entitlement resumes the original pending destination once after successful completion; cancel/failure must not loop. | SRC-002 | Needs Clarification — TTL and resumable cases are blocked |
| BR-012 | Invalid, expired, unavailable or unsupported destinations use a declared fallback and never remain in infinite loading or crash. | SRC-002 | Needs Clarification — fallback taxonomy is blocked |
| BR-013 | Repeated receipt of the same route must not create duplicate destinations, playback sessions or completion events. | SRC-002 | Needs Clarification — deduplication contract missing |
| BR-014 | On cold start caused by a new external route, the new route takes precedence over old stack restoration. | SRC-002 | Needs Clarification — Product restoration policy not approved |
| BR-015 | Restoration must not persist secrets; expired data/state is reconciled or replaced with a valid fallback. | SRC-002, SRC-003 | Confirmed as security/data-safety constraint; exact retained state remains open |
| BR-016 | Navigation/Player custom gestures must not override the iOS system edge gesture; cancelled navigation must not be logged as completed. | SRC-002, SRC-003, SRC-004 | Confirmed platform/feature constraint |
| BR-017 | Telemetry must not contain tokens, sensitive URLs or raw PII, and telemetry failure must not block navigation. | SRC-002 | Needs Clarification for final analytics schema; security constraint accepted as baseline |
| BR-018 | Live Activity entry routes to the selected match through the app's routing/deeplink behavior. | SRC-005 | Confirmed for Live Activity feature; integration contract still requires route taxonomy |

## Ambiguity Log

| ID | Description | Type | Owner | Impact | Status |
|---|---|---|---|---|---|
| AMB-001 | Top-level area inventory, order and active-area reselection behavior are not decided. | Blocker / P0 | Product | Primary navigation, entry points, use cases, QA | Open |
| AMB-002 | Mini View tap destination is not decided: Full Player or current Content Detail. Existing Gesture spec defines swipe-down to Detail, not tap. | Blocker / P0 | Product / Player owner | Playback navigation and acceptance criteria | Open |
| AMB-003 | Full Player ownership is not decided: presentation over Detail or independent route; external-entry context beneath it is also undefined. | Blocker / P0 | Product / iOS / Player owner | Back, dismiss, route construction, restoration | Open |
| AMB-004 | Official route taxonomy and fallback for VOD, Live Channel, Event, Sport Match and Playlist are absent. | Blocker / P0 | Product / Feature owners / iOS | Router contract, errors, QA, analytics | Open |
| AMB-005 | Pending route TTL and resumable Login/entitlement states are undefined. | Blocker / P0 | Product / Auth / Entitlement owners | Gate flows, security, restoration, QA | Open |
| AMB-006 | At active-area root, reselection may keep position, scroll to top or refresh. | Risk / P1 | Product | Primary navigation consistency | Open |
| AMB-007 | Normal cold-launch restoration depth and auto-resume playback policy are undefined. | Risk / P1 | Product / Player owner | Restoration and privacy expectations | Open |
| AMB-008 | Opening new content while Mini View/PiP is active may replace immediately or ask for confirmation. | Risk / P1 | Product / Player owner | Single-session behavior | Open |
| AMB-009 | Minimum iOS version and supported iPhone/device matrix are undefined for this feature. | Risk / P1 | Product / iOS / QA | Capability and regression scope | Open |
| AMB-010 | Spotlight, Siri, widget and shortcut scope for the first release is undefined. | Risk / P2 | Product | Entry-point inventory and release scope | Open |
| AMB-011 | Research report contains recommendations rather than stakeholder-approved requirements. | Risk | Product / BA | All implementation-facing sections | Open |
| AMB-012 | Exact user-facing copy, analytics event schema, API ownership and technical route format are not supplied. | Risk | Product / Analytics / iOS / Backend | Error copy, metrics, API/schema sections | Open |
| AMB-013 | UI/prototype is explicitly excluded; final visual components, transitions and layouts must come from Design or existing design system. | Assumption / boundary | Product / Design | UI Specific | Open |

## Scope

### In Scope

- Top-level area switching and per-area navigation state — SRC-002.
- Landing/List → Detail → child navigation; Back, close and dismiss semantics — SRC-002.
- Player inline, Full Player, Mini View and PiP navigation integration — SRC-002, SRC-003, SRC-004.
- Universal Link, push notification, Live Activity and internal CTA routing — SRC-002, SRC-005.
- Login and entitlement gates during routing — SRC-002.
- Cold/warm start, background/foreground and safe process restoration — SRC-002, SRC-003.
- Invalid route, unavailable content, network/API failure and unsupported destination fallbacks — SRC-002.
- Navigation-related accessibility, safe area and system gesture constraints — SRC-002, SRC-003.
- Intent/result-level tracking requirements and QA behavior matrix — SRC-002.

### Out Of Scope

- Exact count, names, order and icons of top-level areas until Product decision — SRC-002; currently also AMB-001.
- Tab bar/navigation bar visual design, transition animation and styling — SRC-002.
- Competitor benchmark — SRC-002.
- Detailed Swift/UIKit/SwiftUI implementation — SRC-002.
- Detailed API schema before route ownership and taxonomy are confirmed — SRC-002, AMB-004.
- Content-specific business rules already owned by individual feature specs — SRC-002.
- iPad, Android, Web, Smart TV and Box navigation — SRC-002.
- New UI/prototype/wireframe — SRC-002, SRC-001 does not request design.
- CMS and database changes unless later evidence identifies them — no supporting source.

### Assumptions

- `/ba iphone-navigation-analysis` means perform Research Intake & Execution first, not skip directly to a final BA document — required workflow ordering; SRC-001 plus workflow contract.
- The Research Report is the current analysis baseline, but its recommendations need Product confirmation before they become implementation requirements — SRC-002.
- Existing approved behavior in feature-owned specs remains authoritative where it conflicts with a research recommendation — source-priority rule; SRC-004, SRC-005.
- Navigation is app-level scope, while each feature owner remains responsible for destination eligibility and content-specific rules — SRC-002.
- No API, CMS or database change can be declared from current evidence — missing source contract.

## BA Execution Plan

| Task ID | BA Output Section | Action | Depends On | Status |
|---|---|---|---|---|
| BA-001 | Executive Summary | Draft scope, ownership model, platform and evidence disclaimer | Research Intake | Ready |
| BA-002 | Entry Points | Build confirmed entry inventory for internal CTA, Universal Link, push and Live Activity; hold optional sources | AMB-010; SRC-005 | Partially Ready |
| BA-003 | Use Case Summary | Define capability-level UCs for area navigation, stack navigation, playback surfaces, external route/gates and restoration | AMB-001 to AMB-005 | Blocked |
| BA-004 | Business Rule Global | Promote confirmed project rules; retain research recommendations as proposals until approved | AMB-001 to AMB-008, AMB-011 | Partially Ready |
| BA-005 | Use Case List | Write detailed paths/scenarios and Given/When/Then acceptance criteria | AMB-001 to AMB-005 | Blocked |
| BA-006 | Error Handling & User-Facing Copy | Define behavior now; obtain approved copy and route fallback per destination | AMB-004, AMB-005, AMB-012 | Blocked |
| BA-007 | UI Specific | Document behavior/state only; do not create UI or wireframes | AMB-013; Design input if later required | Blocked / Not requested |
| BA-008 | Logging & Analyzing | Convert intent/result list into events, payload privacy rules and deduplication semantics | AMB-004, AMB-005, AMB-012 | Blocked |
| BA-009 | API Reference / Schema | Identify owning route contracts and reference existing feature APIs; do not invent endpoints/schema | AMB-004, AMB-012 | Blocked |
| BA-010 | CMS Tools | Confirm not applicable unless route/fallback configuration is CMS-managed | Product/architecture clarification | Not Applicable for current evidence |
| BA-011 | Database | Confirm no DB change unless route/restoration/pending-route persistence requires backend storage | AMB-005, technical design | Not Applicable for current evidence |
| BA-012 | QA Coverage | Convert research matrix into traceable AC/test coverage after rules are approved | BA-003 to BA-009 | Blocked |

### Proposed Use Case Set After P0 Decisions

| Proposed UC ID | Capability | Readiness |
|---|---|---|
| NAV-UC-001 | Switch top-level area and restore its valid state | Blocked by AMB-001/006 |
| NAV-UC-002 | Navigate within an area's stack and return with Back | Partially ready; requires approval of BR-002/005 |
| NAV-UC-003 | Open/close modal or sheet without corrupting underlying stack | Partially ready; feature-specific unsaved-data rules needed |
| NAV-UC-004 | Move among Detail, Full Player and Mini View | Blocked by AMB-002/003/008 |
| NAV-UC-005 | Continue/restore playback through PiP and app lifecycle | Blocked by AMB-007/008/009 |
| NAV-UC-006 | Open an eligible destination from internal/external route | Blocked by AMB-004 |
| NAV-UC-007 | Pass Login/entitlement gate and resume a pending route | Blocked by AMB-005 |
| NAV-UC-008 | Recover from invalid, unavailable, unsupported or duplicate route | Blocked by AMB-004/005 |
| NAV-UC-009 | Restore safe navigation state after background/process termination | Blocked by AMB-005/007 |
| NAV-UC-010 | Navigate with VoiceOver/system edge gesture constraints | Partially ready; device/iOS matrix needed |

### BA Section Skill Routing

| BA Output Section | Skill |
|---|---|
| Executive Summary | `research-intake-execution.md` |
| Entry Points / Use Cases | `usecase.md`; optional `bpmn.md` only if a shared flow is requested |
| Business Rules | `business-rules.md` |
| Acceptance Criteria | `acceptance-criteria.md` |
| Error Handling / User-Facing Copy | `screen.md` + `api-doc.md` + `acceptance-criteria.md` |
| UI Specific | `wireframe-text.md` + `screen.md` only after Design/Product input |
| Logging & Analytics | `metrics.md` |
| API Reference / Schema | `api-doc.md` after route contract exists |
| CMS Tools | `cms-tools.md` only if configurability is confirmed |
| Database | `db-schema.md` only if persistence changes are confirmed |

## Execution Readiness Summary

### Confirmed

- Research input exists and covers the declared iPhone app-navigation scope.
- Existing Gesture Video Player spec confirms Full Player → Mini View, Mini View → current Detail, and Detail player → Full Player transitions while preserving playback state.
- Existing Live Activity spec confirms an external entry/deeplink back to the selected match.
- iPhone-only scope, no competitor benchmark, no UI/prototype and no low-level implementation are explicit boundaries.
- System gesture/accessibility and sensitive-data constraints must be preserved.

### Out Of Scope

- Other platforms, visual design, competitor benchmark, low-level iOS implementation, and unsupported API/CMS/DB invention.

### Assumed

- Research recommendations remain proposals until approved.
- Feature-owned approved specs override generalized research proposals.
- This artifact is the prerequisite intake, not the final implementation handoff.

### Blocked

- Final primary-navigation model.
- Playback-navigation ownership and Mini View tap behavior.
- Route taxonomy/fallback contract.
- Pending-route TTL/resume policy.
- Complete use cases, acceptance criteria, user-facing copy, telemetry schema and release-ready QA matrix.

### BA Sections That Can Be Produced Now

- Draft Executive Summary.
- Source/evidence inventory.
- Draft scope and actor inventory.
- Proposed use-case index.
- Confirmed constraints from existing feature specs.

### BA Sections Requiring Clarification

- Detailed Entry Points and Use Cases.
- Approved global business rules.
- Error/fallback copy.
- Logging payloads/metrics.
- API/route schema.
- UI-specific behavior beyond existing constraints.
- Final QA acceptance matrix.

## Clarification Questions

| Question ID | Question | Why Needed | Blocks |
|---|---|---|---|
| Q-001 | Top-level areas của iPhone gồm những khu vực nào, thứ tự ra sao; chọn lại khu vực active khi đang ở màn con và khi đã ở root thì xử lý thế nào? | Establishes the primary navigation contract and per-area state behavior | BA-002 to BA-005, BA-012 |
| Q-002 | Khi user chạm Mini View, destination chuẩn là Full Player hay Detail hiện tại? Có giữ nguyên rule vuốt xuống Mini View → Detail trong Gesture Player spec không? | Avoids conflicting tap/swipe outcomes on the same playback surface | BA-003 to BA-005, BA-012 |
| Q-003 | Full Player là presentation trên Detail hay route độc lập? Nếu mở trực tiếp từ external link thì app phải dựng Detail/context nào bên dưới trước khi present Player? | Defines Back/dismiss, restoration and external-route stack construction | BA-003 to BA-006, BA-009, BA-012 |
| Q-004 | Product chốt giúp route taxonomy và fallback cho từng loại `VOD`, `Live Channel`, `Event`, `Sport Match`, `Playlist` (view/play/resume; invalid/expired/unsupported) được không? | Required for deterministic route, fallback, errors, analytics and QA | BA-002 to BA-006, BA-008, BA-009, BA-012 |
| Q-005 | Pending route sau Login/entitlement tồn tại bao lâu; case nào resume, case nào discard; route có được persist qua process termination không? | Prevents stale/unsafe resume and Login loops | BA-003 to BA-006, BA-008, BA-009, BA-012 |

> After Q-001 to Q-005 are resolved, BA can produce the first complete BA Document draft. P1/P2 questions remain required before release approval but do not all need to block the initial draft.
