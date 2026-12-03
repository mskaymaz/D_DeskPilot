# DESKPILOT ROADMAP

<!-- AI NOTE: This roadmap is structured for automated AI processing. Each phase should be checked sequentially, marking status symbols (✅, 🔍, ⚠️, ✏️, ❌) after verification. -->

## Status Legend

- `[x]` Completed
- `[~]` In progress
- `[ ]` Not started
- `[!]` Blocked / requires decision

---

# MASTER ROADMAP

## Desktop foundation and modules

- [ ] Phase 0 — Flutter project and Windows entry point
- [ ] Phase 1 — Design system, localization and desktop window foundation
- [ ] Phase 2 — Clock
- [ ] Phase 3 — Gregorian and Hijri date
- [ ] Phase 4 — Battery

## [ ] Phase 5 — Layout System and Quick Actions

Deliver grouped and independent module placement, persistent coordinates per mode, monitor clamping, scale, spacing, layout lock and stable hover actions. Acceptance includes moving between monitors, reopening after a restart and crossing from a module into the action strip. See [CORE.md](CORE.md).

## [ ] Phase 6 — Settings System

**Goal:** Build a professional, versioned settings architecture and polished settings UI.

### Tasks

- [ ] Settings domain/schema (typed snapshot)
- [ ] Versioned settings storage (schema version)
- [ ] Safe defaults and bounded values
- [ ] Migration mechanism
- [ ] Corruption recovery
- [ ] Separate user/shared vs device-specific settings
- [ ] Clock, Date, Battery settings UI
- [ ] Layout settings UI
- [ ] Quick Actions settings UI
- [ ] Notification settings UI
- [ ] Silent mode, always-on-top, startup
- [ ] Global and per-module scale
- [ ] Live visual updates
- [ ] Reset-to-default

### Completion Criteria

- All modules configurable through one coherent UI
- Settings survive restart safely

---

## [ ] Phase 7 — Todo V1

**Goal:** Build the Todo module as a lightweight professional task manager with Flutter.

### Data and Domain

- [ ] Todo data model (UUID, title, description, priority, state, timestamps, subtasks, tags)
- [ ] drift SQLite repository
- [ ] Schema migrations
- [ ] Priority model
- [ ] State transitions
- [ ] Due/overdue rules
- [ ] Ordering rules
- [ ] Retention policy
- [ ] Trash/restore/permanent-delete

### UI

- [ ] Todo panel/page
- [ ] Task cards (priority color strip, status watermark)
- [ ] New Task dialog
- [ ] Edit Task dialog
- [ ] Description, date/time, priority
- [ ] Search with Turkish normalization
- [ ] Today/Tomorrow/Week/Completed filters
- [ ] Empty states
- [ ] Stable scrolling
- [ ] Visual customization
- [ ] Subtask/checklist support

### Completion Criteria

- Todo reaches functional parity
- Sorting and state transitions tested
- UI polished and professional

---

## [ ] Phase 8 — Reminder V1 Completion

**Goal:** Implement the reminder workflow in Flutter.

### Core

- [ ] Reminder model and repository
- [ ] Scheduler (Dart Timer-based)
- [ ] One-time, daily, weekly recurrence
- [ ] Missed recovery, duplicate prevention
- [ ] Snooze (5/10/60 min)
- [ ] Remaining-time formatting (Turkish)
- [ ] Malformed-data handling
- [ ] Application-restart recovery

### UI

- [ ] Reminder list, add/edit dialog
- [ ] Reminder cards
- [ ] Active/completed/missed states
- [ ] Validation
- [ ] Non-disruptive popup

### TTS

- [ ] Native TTS (flutter_tts)
- [ ] Voice selection, spoken-text preview
- [ ] Non-blocking execution
- [ ] Silent mode respect

### Completion Criteria

- Reminder V1 complete and reliable across restarts
- Recurrence and snooze tested
- No duplicate notifications

---

## [ ] Phase 9 — Advanced Todo Features & UI Redesign

- [ ] Drag-and-drop reordering
- [ ] Task tags/labels, project grouping
- [ ] Archiving, quick-add command bar
- [ ] UI redesign: left color strip, status icons, watermarks
- [ ] Cancelled state grays out and moves to bottom
- [ ] Action buttons with hover tooltips
- [ ] Subtask list input with free formatting
- [ ] Quick Actions visual redesign
- [ ] Icon assets

### Completion Criteria

- Professional, modern Todo experience
- Data integrity maintained

---

## [ ] Phase 10 — Alarm Module

- [ ] Alarm domain model, repository, scheduler
- [ ] Daily recurrence
- [ ] Alarm sounds, popup
- [ ] Enable/disable
- [ ] Reminder vs Alarm semantics

---

## [ ] Phase 11 — Unified Notifications, Tray, and Lifecycle

- [ ] Notification coordinator
- [ ] Visual notifications, sound, TTS routing
- [ ] Silent mode, cooldown, duplicate suppression
- [ ] System tray integration
- [ ] Show/hide, new Reminder/Todo/Settings actions
- [ ] Single-instance, startup registration
- [ ] Clean shutdown and state persistence

---

## [ ] Phase 12 — Localization Foundation

- [ ] Central localization architecture (flutter_localizations + intl)
- [ ] All strings in translation resources
- [ ] Turkish V1 review
- [ ] English foundation
- [ ] Arabic/RTL architecture check

---

## [ ] Phase 13 — UI/UX Visual Overhaul

- [ ] Modern color palettes (light/dark modes)
- [ ] Enhanced typography hierarchy
- [ ] Glassmorphism/Acrylic effects
- [ ] Component polish (buttons, textfields, checkboxes)
- [ ] Golden ratio spacing
- [ ] Elegant scrollbars
- [ ] Micro-animations and transitions
- [ ] Spring/bounce animations

### Completion Criteria

- Application looks like a premium desktop product

---

## [ ] Phase 14 — Performance, Stability, Quality Gate

- [ ] Startup, idle CPU/memory benchmarks
- [ ] Multi-monitor, DPI, sleep/wake tests
- [ ] Corrupted settings/record tests
- [ ] Unit and integration tests
- [ ] License review, dead code removal

### Completion Criteria

- No known critical V1 defects
- Core workflows covered by automated tests

---

## [ ] Phase 15 — Desktop V1 Release

- [ ] Feature freeze, final polish
- [ ] Packaging, installer
- [ ] Versioning, release notes
- [ ] Clean install test, upgrade test
- [ ] Desktop V1 tagged

### Completion Criteria

- Desktop V1 can be installed, used, upgraded, and removed predictably

---

# POST-V1 PRODUCT EVOLUTION

These phases must not block Desktop V1.

## Phase 16 — Shared Account and Sync Architecture
- [ ] Identity/account, device identity
- [ ] Authentication, API contracts
- [ ] Sync protocol, conflict resolution
- [ ] Encryption, offline queue
- [ ] Sync domains: Todo, Reminder, preferences

## Phase 17 — Mobile Client
- **Reference:** Flutter/Dart (same codebase!)
- [ ] Android, iOS
- [ ] Offline-first local cache
- [ ] Todo and Reminder sync
- [ ] Mobile-native alert actions

## Phase 18 — Web Client
- **Reference:** Evaluate TypeScript/React/Next.js and Flutter Web at the web milestone against the shared API contracts.
- [ ] Web authentication, Todo/Reminder access
- [ ] Responsive UI, PWA evaluation

## Phase 19 — Cross-Platform Product Maturity
- [ ] Cross-device notification routing
- [ ] macOS/Linux desktop clients
- [ ] Performance and security audits

---

# Current position

The rebuild starts at Phase 0. All implementation phases are pending. [TASK.md](TASK.md) owns actionable checklists and [STATE.md](STATE.md) records observed implementation and verification gaps.
