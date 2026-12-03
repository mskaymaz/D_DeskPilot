# DESKPILOT TASK

## Status Legend
- `[x]` Completed
- `[~]` In progress
- `[ ]` Not started
- `[!]` Blocked / decision required

## Project: D_DeskPilot
## Technology Stack: Flutter/Dart + Riverpod + platform adapters
## Platform: Windows (initial), macOS/Linux (future)

---

## Faz 0–4 · Sıfırdan geliştirme

- [ ] Faz 0 — Flutter/Dart proje temelini ve Windows giriş noktasını oluştur. Temiz derleme ve varlık kurulumunu doğrula.
- [ ] Faz 1 — Bağımsız modül pencerelerinin temelini, tasarım belirteçlerini ve yerelleştirme kaynaklarını oluştur.
- [ ] Faz 2 — Saat modelini, servisini, sağlayıcısını ve ekranını geliştir.
- [ ] Faz 3 — Miladi/Hicri tarih modelini, servisini, sağlayıcısını ve ekranını geliştir.
- [ ] Faz 4 — Pil modelini, Windows veri servisini, sağlayıcısını ve ekranını geliştir.
- [ ] Saat için 12/24 saat, saniye ölçeği, gömülü font seçimi, titreşimsiz görünüm ve yeniden açılışta tercihler doğrulanmalı.
- [ ] Tarih sırası, noktalı/eğik/ISO biçimler, yıl sınırında ISO hafta numarası ve gün/dil değişiminde yeniden hesaplama doğrulanmalı.
- [ ] Pil okumalarını tek uçuşla ve hedeflenen 30 saniye aralıkla çalıştır. Geçici hatadan kurtulmayı, değişmeyen durumu bastırmayı ve aboneliklerin kapanmasını doğrula.
- [ ] Pil düşük/dolu eşikleri, ses, tekrar aralığı ve sessiz mod ayarlarını bildirim akışına bağla. Pil bulunmayan cihazı ayrıca doğrula.
- [ ] Her üç modülde görünürlük, yazı tipi, kalınlık, renk ve ölçek için grup/serbest düzende kalıcılığı doğrula.
- [ ] Global ölçek, DPI, odak ve pencere kenarlığı için Windows kabulünü tamamla. Açık geçmiş gözlemleri [STATE.md](STATE.md) içinde izle.

Bu liste aktif Flutter istemcisine aittir. Eski sürümlerin senaryoları ve kaynak karşılıkları [CORE.md](CORE.md) içindedir.

## Phase 5 — Layout System and Quick Actions

### Layout System
- [ ] Final grouped-layout behavior
- [ ] Final free-layout behavior
- [ ] Independent Clock/Date/Battery positioning
- [ ] Position persistence (per module)
- [ ] Layout lock/unlock
- [ ] Configurable inter-module spacing
- [ ] Scale interactions (global and per-module)
- [ ] Multi-monitor verification
- [ ] Position clamping to active window bounds

### Quick Actions
- [ ] Contextual Quick Actions component
- [ ] Settings action
- [ ] Reminder action (connect to the reminder flow in Phase 8)
- [ ] Todo action (opens Todo panel)
- [ ] Content-aware positioning
- [ ] Stable hover transition with bridge zone
- [ ] Delayed hide (250ms timer)
- [ ] Suppression during window movement
- [ ] Independent icon-size property
- [ ] Smooth opacity/scale animations
- [ ] No-flicker behavior

### Completion Criteria
- Main desktop surface reaches polished daily-usable state
- Quick Actions stable as frozen Python reference
- Layout behavior predictable after restart

---

## Phase 6 — Settings System

### Tasks
- [ ] Settings domain/schema (typed snapshot)
- [ ] Versioned settings storage (schema version tracking)
- [ ] Safe defaults for all settings
- [ ] Migration mechanism (v1→v2→v3)
- [ ] Corruption recovery (`.corrupt` backup)
- [ ] Separate user preferences vs device-specific settings
- [ ] Clock settings UI (visibility, font, color, bold, scale)
- [ ] Date settings UI
- [ ] Battery settings UI
- [ ] Layout settings UI
- [ ] Quick Actions settings UI
- [ ] Notification settings UI (visual, sound, TTS, cooldown)
- [ ] Global silent mode
- [ ] Always-on-top setting
- [ ] Startup registration (Windows Run key)
- [ ] Global scale (75%–150%)
- [ ] Per-module scale controls
- [ ] Live visual updates
- [ ] Reset-to-default behavior
- [ ] Verify the versioned settings round-trip, backup recovery and rejection of future schemas

### Completion Criteria
- All modules configurable through one coherent UI
- Settings survive restart safely
- UI changes apply immediately

---

## Phase 7 — Todo V1

### Data and Domain
- [ ] Finalize Todo V1 data model
- [ ] SQLite repository via `drift`
- [ ] Schema migrations
- [ ] Priority model (Low/Normal/High)
- [ ] Import custom priority keys and colors. Keep unresolved keys readable after import.
- [ ] Task state transitions (Active/Completed/Cancelled/Trashed)
- [ ] Due/overdue rules
- [ ] Ordering rules
- [ ] Retention policy
- [ ] Trash/restore/permanent-delete

### UI
- [ ] Todo panel/page
- [ ] Task cards (with priority color strip, status watermark)
- [ ] New Task dialog
- [ ] Edit Task dialog
- [ ] Description support
- [ ] Date/time input
- [ ] Priority selection
- [ ] Completed state
- [ ] Overdue state
- [ ] Cancelled state
- [ ] Trash state
- [ ] Search (title/description)
- [ ] Turkish search normalization
- [ ] Today/Tomorrow/Week/Completed filters
- [ ] Useful empty states
- [ ] Stable scrolling and model updates
- [ ] Visual customization
- [ ] TodoModel–SQLite–UI integration
- [ ] Subtask/checklist support

### Completion Criteria
- Todo reaches functional parity with intended scope
- Sorting and state transitions covered by tests
- UI polished and professional

---

## Phase 8 — Reminder V1 Completion

### Core
- [ ] Reminder model finalized
- [ ] SQLite repository via `drift`
- [ ] Reminder scheduler (Dart Timer-based)
- [ ] One-time reminders
- [ ] Daily recurrence
- [ ] Weekly recurrence
- [ ] Missed reminder recovery
- [ ] Duplicate firing prevention
- [ ] Application-restart recovery
- [ ] Enable/disable behavior
- [ ] Snooze (5/10/60 minutes)
- [ ] Remaining-time formatting (Turkish)
- [ ] Safe malformed-data handling

### UI
- [ ] Reminder list UI
- [ ] Add Reminder dialog
- [ ] Edit Reminder dialog
- [ ] Reminder cards
- [ ] Active/completed/missed states
- [ ] Validation
- [ ] Non-disruptive popup behavior
- [ ] Upcoming and daily summaries, batch snooze and enable/disable. On restart, report missed occurrences once.

### Voice / TTS
- [ ] Native/offline TTS strategy (flutter_tts)
- [ ] Optional TTS
- [ ] Voice selection
- [ ] Spoken-text preview
- [ ] Non-blocking execution
- [ ] Respect silent mode

### Completion Criteria
- Reminder V1 complete and reliable across restarts
- Recurrence and snooze tested
- No duplicate notifications

---

## Phase 9 — Advanced Todo Features & UI Redesign

### Tasks
- [ ] Drag-and-drop reordering
- [ ] Task tags/labels
- [ ] Project/category grouping
- [ ] Archiving old tasks
- [ ] Quick-add command bar
- [ ] UI redesign: left vertical color strip with priority text
- [ ] UI redesign: dynamic status icons (!, hourglass, check)
- [ ] UI redesign: title + truncated description with tooltip
- [ ] UI redesign: diagonal watermarks ("SÜRESİ GEÇTİ", etc.)
- [ ] UI redesign: cancelled state grays out and moves to bottom
- [ ] UI redesign: right action buttons with hover tooltips
- [ ] UI redesign: gray rounded input fields
- [ ] UI redesign: subtask list input with free formatting
- [ ] Quick Actions visual redesign (horizontal icons above modules)
- [ ] Quick Actions icon assets

### Completion Criteria
- Professional, modern Todo experience
- Data integrity maintained during complex transitions

---

## Phase 10 — Alarm Module
- [ ] Alarm domain model
- [ ] Alarm repository
- [ ] Alarm scheduling
- [ ] Daily recurrence
- [ ] Alarm sounds
- [ ] Alarm popup
- [ ] Enable/disable behavior
- [ ] Reminder vs Alarm semantics defined

---

## Phase 11 — Unified Notifications, Tray, and Lifecycle
- [ ] Notification coordinator
- [ ] Visual notifications
- [ ] Sound and TTS routing
- [ ] Silent mode
- [ ] Cooldown and duplicate suppression
- [ ] Battery/Reminder/Alarm alert integration
- [ ] System tray icon
- [ ] Show/hide DeskPilot
- [ ] New Reminder/Todo/Settings actions
- [ ] Single-instance behavior
- [ ] Run at startup
- [ ] Clean shutdown and state persistence

---

## Phase 12 — Localization Foundation
- [ ] Central localization architecture
- [ ] All user-facing strings in translation resources
- [ ] Turkish V1 text review
- [ ] English foundation
- [ ] Arabic/RTL architecture check

---

## Phase 13 — UI/UX Visual Overhaul
- [ ] Modern color palettes (light/dark modes)
- [ ] Enhanced typography hierarchy
- [ ] Glassmorphism/Acrylic effects
- [ ] Component-level polish (buttons, textfields, checkboxes)
- [ ] Golden ratio spacing in cards
- [ ] Elegant scrollbars
- [ ] Micro-animations
- [ ] Smooth transitions
- [ ] Spring/bounce animations

---

## Phase 14 — Performance, Stability, Quality Gate
- [ ] Repair the stale widget test entry point. Verify module views with fake services and temporary storage.
- [ ] Exercise missing battery, slow WMI, offline TTS failure, missing tray and damaged settings independently.
- [ ] Verify repository ordering, trash/restore, future schema rejection and reminder transitions against the archived scenarios in [CORE.md](CORE.md).
- [ ] Cold/warm startup measurement
- [ ] Idle CPU/memory benchmarks
- [ ] Multi-monitor/DPI/sleep tests
- [ ] Corrupted settings/record tests
- [ ] Unit tests for critical domain logic
- [ ] Integration tests for persistence
- [ ] License review
- [ ] Dead code removal

---

## Phase 15 — Desktop V1 Release
- [ ] Feature freeze
- [ ] Final UI/UX polish
- [ ] Packaging and installer
- [ ] Versioning and release notes
- [ ] Clean installation test
- [ ] Desktop V1 tagged

---

## Post-V1 (Must not block V1)
- Phase 16: Shared Account and Sync Architecture
- Phase 17: Mobile Client (Flutter + Dart)
- Phase 18: Web Client (TypeScript + React)
- Phase 19: Cross-Platform Product Maturity

---

## Immediate Next Task
1. Faz 0 — Flutter/Dart proje temelini ve Windows giriş noktasını oluştur.
