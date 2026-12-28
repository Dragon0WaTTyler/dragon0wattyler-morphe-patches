# Dragon Smart Save — Project Roadmap

**Date:** 2026-12-28  
**Status:** Vision and requirements gathering; no implementation or compatibility testing yet.  
**Parent vision:** Dragon Tech Ecosystem 2027  
**Working names:** Dragon Smart Save / Dragon Rediscovery Engine (final name not selected)

## 1. Vision and philosophy

Transform years of random digital gathering into an organized, searchable, portable personal intellectual archive. The internet offers enormous access to information but creates overload and makes the origins of personal ideas difficult to trace. This project should preserve discovery, personal choice, and the context of intellectual development rather than simply automate categorization.

- Abundance without overload; discovery without distraction; organization without restriction.
- Capture anywhere, organize once, access everywhere.
- Make manual organization enjoyable through rediscovery, not a compulsory chore.
- Automate capture, metadata collection, synchronization and indexing; **do not automate or semi-automate classification**. The user explicitly rejected AI batch classification because revisiting and organizing saved content is part of the value.
- Preserve native account organization so unpatched devices remain useful.
- Notion is the initial central library; eventual migration to a personal server and local AI must remain possible.
- Related philosophical context: Dragon Journal Engine, Books Ecosystem, Dragon V3 Cinema and the broader 2027 personal tech ecosystem.

## 2. Target platforms and current baseline

From the user's Morphe Manager screenshots:

| App | Version | Existing patch source | Applied patches | Installed/target package |
|---|---|---|---:|---|
| Instagram Clone | 460.0.0.45.74 | HushGram 0.0.27 | 215 | com.instagram.android.hush |
| Facebook Clone | 591.1.0.61.56 | Hushfacebook 0.29.0 | 139 | com.facebook.katana.hush |
| Threads | 458.0.0.54.164 | HushThreads 0.0.20 | 34 | com.instagram.barcelona |
| Reddit Morphe | 2026.40.0 | Morphe Patches 2.0.0 | 32 | com.reddit.frontpage |

All four screenshots show arm64-v8a. Total reported applied patches: 420. Reddit screenshot shows an Install button; its currently installed status is not established. User estimates over 40,000 saved Instagram videos; the actual count is not verified.

Dragon must complement existing patches, not replace them or regress their functionality. Preserve existing package identities, preferences, native account behavior, and signing/update compatibility where feasible. Prefer building from clean original APKs with compatible upstream and Dragon patches rather than blindly applying patches to an already modified APK. Exact composition method requires an audit.

## 3. Functional requirements

### Saved content manager

- Inbox / Unprocessed, Organized, Archived, All; filter already processed items out of the main Saved organization view (configurable).
- Native collections/folders: create/select/move items into the official platform collections wherever supported; changes must be visible on other devices using the same account. Never imply that a platform supports native folders without verification.
- Dragon Smart Labels: multiple labels per item, default shared taxonomy, custom labels, rename, delete, optional hierarchy/sub-labels.
- Quick organization directly from content, with native collection selector, label selector, optional personal note and Save & Next / Skip; no obligation to organize before enjoying content.
- Search and filter by text, source, author, date, collection, label, processing state and content type where metadata is available.
- Bulk manual operations, undo, progress counters, duplicate detection, unavailable/deleted-content indicator.
- Optional reasons to save: Learn something, Project inspiration, Changed my perspective, Useful reference, Entertainment, Read later, Personal interest, To investigate; allow custom notes.
- Keep personal reflections append-only or versioned so revisits do not erase earlier thoughts.

### Default label taxonomy (proposed and editable)

Technology & AI; Science; Philosophy; History & Culture; Politics & Society; Business & Finance; Programming; Design & Creativity; Books & Literature; Cinema & Entertainment; Health & Sport; Food & Cooking; Travel & Geography; Education & Languages; Personal Development; Humor & Memes; Personal & Memories; Uncategorized (or an unclassified state). User may add or customize labels. Share taxonomy across platforms where feasible; separate native folder mappings from smart labels.

### Discovery engine

- Random shuffle without repetitions within a cycle (actual random ordering, not simply reverse order).
- Unorganized Discovery, Forgotten Treasures, Never Revisited, Time Machine, On This Day, Oldest First, Topic Discovery, Project Discovery, Surprise Me, optional Cross-Platform Discovery and Intellectual Journey.
- Use the user's existing saved library, not algorithmic recommendations, in replacement feeds.
- Optional local revisit history and counters; do not require sending watch/view history to the platform.
- Manual organization remains the centerpiece, even at 40k+ items. No AI-generated labels or automatic classification unless the user later changes this decision.

### Native feed replacement (explicit user requirements)

- Independent opt-in settings to replace Home with saved posts and Reels tab with saved reels only; retain native scrolling/playback where feasible.
- Explore/new-content discovery remains available; default app behavior can be restored by toggles.
- Optional shuffle, no-repeat cycle, unprocessed-only filter, show original save date.
- No mixing of recommended/new posts into a saved-only feed; define graceful empty/end-of-cycle behavior.
- Quick organize while viewing; maintain native folders and Dragon labels.
- For Facebook, Threads and Reddit, equivalent saved-content feeds only where supported by their architecture; audit individually.

## 4. Notion integration and portability

**User-approved V1 direction:** direct Notion API integration from the patch, no mandatory intermediary server. Enter token and database/data-source ID in settings; store token using Android Keystore-backed protection, never hardcode it in source/APK or publish it in GitHub. Give the integration only the necessary database access. Include Test Connection, Sync Now, Import Existing Saves, and Sync History.

- On successful native Save, capture metadata and enqueue automatic creation/upsert in Notion; mark Unprocessed. Update when the user changes collections/labels/status/notes.
- Offline durable queue, retries/backoff, idempotent source/account/content identity, deduplication, visible pending/failed/synced state, incremental synchronization, no silent data loss.
- Avoid exposing tokens or sensitive metadata in logs; user-controlled export, privacy boundaries, account separation and authorized access only.
- Notion is a central cross-platform knowledge library accessible to the user and, with appropriate connected access, ChatGPT. AI search, summaries, connections and intellectual history analysis are welcome; AI classification is not part of the workflow.
- Export all saved items, not only organized items. Support portable JSON and CSV independently of Notion; retain a local durable data store and schema versioning to make future home-server migration possible.
- Prefer links and permitted metadata; do not assume full media is available to export or permanently accessible. Preserve unavailable-item records where appropriate.

### Proposed record schema

`source`, `account_scope`, `platform_content_id`, `original_url`, `author`, `content_type`, `title`, `description`, `published_at`, `originally_saved_at`, `save_date_source`, `imported_at`, `organized_at`, `last_revisited_at`, `revisit_count`, `native_collections`, `labels`, `reason_to_save`, `personal_notes`, `reflection_history`, `status`, `sync_status`, optional permitted transcription/summary and related project references. Keep raw timestamp/provenance where useful.

### Historical save timestamps (explicit requirement)

- New saves: capture actual successful save event timestamp, not publication or Notion creation time.
- Existing saves: inspect platform metadata and official account export; support historical JSON import and match records using reliable IDs or canonical URLs.
- Instagram exports have been discussed as a possible source of saved-post timestamps (`saved_posts.json`, `Saved on`); actual user export format, coverage and semantics must be validated before promising recovery.
- Preserve 2024 as the original save date for an item saved in 2024 and revisited in 2027 if evidence supports it. Keep import, rediscovery, publication and organization dates separate.
- If the original date cannot be established, mark it unknown; never substitute today's date. Unsave/resave may affect which historical date is available.

## 5. Architecture and patch modules (proposed)

Shared Dragon Core with per-platform adapters. A shared codebase does not automatically imply shared runtime storage across Android packages; cross-app data synchronization requires an explicit design.

1. Dragon Core — configuration, durable storage, data model, account isolation.
2. Dragon Saved Manager — processing and manual organization.
3. Dragon Smart Labels — default/custom shared taxonomy.
4. Dragon Native Collections — official collection integration where supported.
5. Dragon Saved Shuffle — random non-repeating ordering.
6. Dragon Home Feed — opt-in saved-post replacement.
7. Dragon Reels Feed — opt-in saved-reels replacement.
8. Dragon Discovery Engine — rediscovery modes.
9. Dragon Notion Sync — direct V1 integration, durable queue.
10. Dragon Historical Import — old saves and date provenance.
11. Dragon Intellectual Timeline — optional rediscovery/reflection history.
12. Dragon Universal Export — JSON/CSV and migration readiness.

Each module should be independently configurable where practical, with explicit dependencies and compatibility checks. Names are proposals, not final release commitments.

## 6. Instagram compatibility inventory

User provided the HushGram 0.0.27 applied-patch list. Relevant candidates for reuse or inspection (names indicate potential, not verified implementation):

- Swipe through saved reels; Saved on your profile; Save in the post menu; Story rings on saved posts.
- Start Home on Following; Keep your place in Home; Tab bar layout; HushGram settings; Three-dot menu items.
- Show a post's exact time; Show a reel's exact time (publication time is not necessarily save time).
- Sanitize sharing links; Ask before a refresh; Hide reels you've seen.

Potential interactions to test: Skip the collections tray; Hide the home feed; Hide the Reels tab; Hide Reels in the feed; Hide reels you've seen; Start Home on Following; Stop Reels scrolling; Auto scroll in Home; Keep Reels auto scroll on; Don't send reel watch history; Don't send feed view history; clone package/signing and existing settings. Distinguish an applied patch from its runtime setting being enabled.

Do not remove upstream features indiscriminately. Inspect actual source, licenses, dependencies, hook order and settings, then reuse existing mechanisms where safe and compatible. All source-level claims and conflicts remain unverified.

## 7. Development roadmap

Current stage: **requirements and inventory only**. User wants to finish reviewing existing apps before starting development.

| Phase | Scope | Status |
|---|---|---|
| 0 | Vision, requirements, four-app baseline, Instagram patch inventory | In progress |
| 1 | Receive Facebook, Threads and Reddit applied-patch lists; audit upstream source, licensing and Morphe multi-source compatibility | Pending |
| 2 | Instagram feasibility spikes on exact baseline: save events, saved pagination, dates, native folders, existing saved-reels mechanism, Home/Reels replacement | Pending |
| 3 | Shared schema/local storage, manual organization and labels, portable export, Notion capture/sync and historical import | Proposed |
| 4 | Instagram shuffle/rediscovery and optional native saved-only feed replacement, regression/performance tests | Proposed |
| 5 | Extend compatible core to Facebook, Reddit and Threads; validate independently | Proposed |
| 6 | Cross-platform integration, intellectual history, backups, long-term local server and local AI migration | Future |

Proposed app order: Instagram first (reference implementation and greatest known saved-library need), then Facebook, Reddit, Threads. This order was suggested by the assistant, not explicitly confirmed. Phase order and module boundaries may be revised after feasibility audit.

## 8. Acceptance and unresolved questions

- Existing saves remain intact; native collection changes are visible on unpatched devices wherever supported.
- New saves appear in Notion without manually opening Notion, and retry safely after network interruptions without duplicate rows.
- Old dates remain accurate when evidence exists; unavailable dates remain unknown.
- Manual label/collection assignment; no automated/semi-automated categorization.
- Saved-only replacement feeds never silently fall back to recommendation feeds; toggles restore normal behavior.
- Shuffle avoids repeats over the chosen cycle and handles a large library without loading everything into UI memory.
- Verify historical import coverage, pagination and possible platform-side limits for 40k+ items; no claim of complete access before testing.
- Preserve local privacy preferences, account boundaries, stable package/signature behavior, and existing Hush/Morphe features; perform real-device testing before release.
- Determine which platforms actually support native folders and whether timestamps are accessible directly or through exports.
- Decide final project name, repository/build strategy, Notion schema/data-source limits, shared taxonomy sync, and per-platform feature parity after source audit.

**Next conversation step:** collect the Facebook, Threads and Reddit applied-patch lists, then finish the compatibility inventory. No coding, repository changes, Notion changes or tests have been performed at this stage.
