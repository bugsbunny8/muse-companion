# Changelog

All notable changes to this project are documented here.

## [1.0.0] - 2026-12-30

### Added
- **Version upgrade support**: `version` (`1.0.0`) & `schema_version` (`2`) in `skill.yaml`, release tag/version consistency check in `.github/workflows/release.yml`, and `check-update / incremental migration / rollback` protocol (`schema 1 → 2`) in `prompts/character-init.md`.
- **GitHub Release workflow**: packages `SKILL.md`, `skill.yaml`, and `prompts/` into `muse-companion.zip` on `v*` tag push or manual dispatch.
- **3 new spaces** (10 total, with sidebar grouping & progressive 3-core onboarding):
  - **Moments (`动态`)**: WeChat Moments-style feed, up to 10 photos/post, optional caption (photo-only allowed), date precision to day, likes/emoji reactions, text & image comments, sorting (`Latest`, `Favorites`, `Most Liked`, `Most Commented`, `Oldest`).
  - **Usage (`用量`)**: core 4-column table (`date`, `category`, `usage`, `output`), weekly remaining & runway forecast (strictly distinguishes `null` vs `0`, never infers total quota), stacked daily bar chart with last-week avg reference line, CSV export, 15-min auto-refresh cache + manual force refresh, origin attribution, anomaly spikes, error self-check, alert thresholds & optional economy mode, weekly summaries.
  - **Journal & Wishlist (`日记与心愿`)**: private journal/goodnight notes, shared wishlist, "On This Day / Last Week" real-history callback, non-numeric reflections.
- **Companion loop & mutual understanding**: extracted on-demand `prompts/companion-loop.md` (`routine`, `openThreads`, `specialDates`, `weatherSnapshot` ≥2h cache, `routineAutoSync`, `statusOverrideUntil`, `quietModeUntil`, `userProfile`, unified status strip).
- **Multi-character isolation & Self-Check**: `characterId` scoping, 6-item read-only health check, `linkedIds` cross-space keys.
- **Bilingual UI & docs**: `中 / EN` switching across all 10 panels; `README-en.md`; detached `demo/` gallery (`demo/README.md`, `demo/README-en.md`, `demo/screens/`).

### Changed
- **Performance**: 24-item initial batch + scroll auto-load and ~60KB thumbnails (`thumbUrl`) for image/list grids; full-res originals on detail/zoom/cover/download.
- **Token efficiency**: slimmed always-loaded `SKILL.md` by ~54%, deduplicated `style-guide.md` and shared panel boilerplate, extracted `migration-existing.md` & `companion-loop.md`, added parallel read-only & proactive early-exit rules.

### Fixed
- **Proactive contact**: owner-bound 5-min cron check, Active Hours semantics (fixed `Quiet Hours` mistranslation) & cross-midnight timezone handling, unique `taskId` for `requestproactivenow`, persistent `deferUntil` / `lastUserMessageAt`, and self-healing `nextProactiveAt`.
