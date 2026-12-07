# Photo Organizer - Product Requirements and Engineering Design

- Status: design and breakdown approved on 2026-12-04; review clarifications incorporated; application implementation not authorized.
- Prepared for: @toddysm.
- Updated: 2026-12-07 (UTC; publication-status reconciliation only).
- Feature: [#1](https://github.com/toddysm/picture-classification/issues/1).
- Required copy/move refinement: [#2](https://github.com/toddysm/picture-classification/issues/2).
- Design publication: [#9](https://github.com/toddysm/picture-classification/issues/9).
- Planning format: full, document-backed.
- Validation mode: GitHub-hosted continuous integration and hosted review.
- Publication: inventory [#10](https://github.com/toddysm/picture-classification/pull/10) merged; design [#11](https://github.com/toddysm/picture-classification/pull/11) merged on 2026-12-07 (UTC) at [4490b23](https://github.com/toddysm/picture-classification/commit/4490b2311f1379033898e5970292d7de8c72861defe6fc630a2c6d7fc196bb4a); no application implementation is authorized.
- Approval: [design and breakdown checkpoint](https://github.com/toddysm/picture-classification/issues/1#issuecomment-7419851828).
- Approved draft SHA-256 (256-bit Secure Hash Algorithm): `5eeae115947ee7c595b6e8f428a260b02a934fae84f0601a81bf64877c2c4681`, together with the path-independent catalog clarification captured in [#4](https://github.com/toddysm/picture-classification/issues/4).

This document publishes the approved requirements, technical choices, defaults, and work breakdown. It incorporates the approved catalog clarification and review details for the existing safety, privacy, validation, and documentation obligations; it does not add implementation features or rewrite captured work-item bodies. Design approval is not evidence that the application exists or its validation gates have passed. Both documentation publications are merged; moving photos, reading credentials, making location requests, and building the application remain separately gated.

## Part I - Product Requirements

### 1. Executive Overview

Build a small Python command-line application that organizes exported phone photos into date/location folders. It preserves originals by default, recognizes previously imported content, and avoids unnecessary location-service requests through a persistent proximity cache.

The intended operator is @toddysm, organizing recurring exports across machines. All photo history, cached coordinates, and recovery information remain outside the source-code repository.

### 2. Problem Statement and Customer Evidence

Phone exports place photos together without the desired date/location hierarchy. Repeated exports can contain already categorized pictures, and manually organizing them risks duplicate work or accidental deletion.

Evidence is the operator's November 30-December 1 requirements conversation, the recorded feature issue and comments, and a locally supplied HEIC example. Local inspection established that the example is readable, has indexed date/coordinate information, and can be hashed. Direct embedded-tag parsing has not yet been validated.

> NOTE: This is a personal utility, not a cloud-service business case. There is one identified operator, no evidence of three independent customers, no measured export volumes, and no measured manual time baseline. Do not invent those figures or infer market demand.

### 3. Customer Scenarios

**S1 - First safe import.** Todd exports phone photos into one folder. Today, manually deciding dates and places and moving originals is error-prone. With the tool, he supplies a source, library destination, and external catalog, previews the result, and runs the default copy operation. New photos appear in the requested hierarchy while every source original remains available for comparison.

**S2 - Repeated dump and another machine.** Todd exports a later dump containing old photos and new ones. He points the tool to the same current catalog, including on another machine. Known content is not recategorized: duplicates are copied into that dump's `Duplicates` folder. New photos are organized normally. The catalog shares identity/history, not photo storage; an unavailable original archive location does not authorize deleting an incoming file.

**S3 - Preview without spending credits.** Before importing a trip's photos, Todd wants to see destinations without using his service quota. An ordinary dry run uses existing cache entries and proximity matches, displays uncached locations as requiring a lookup, and transfers nothing. He can explicitly resolve locations during a second dry run; the actual import reuses those successful results.

**S4 - Finer location and fallback.** Todd requests street or house-number detail for a dump. The tool builds deeper folders when the provider supplies valid components. If a successful lookup lacks the requested detail, it uses the closest valid ancestor and reports the achieved fidelity. It does not disguise an authentication error or timeout as a coarse location.

**S5 - Opt-in move and interruption.** After checking the copy behavior, Todd explicitly chooses move mode. Originals are removed only after verified destination content and durable bookkeeping. If a transfer is interrupted or storage fails, the tool leaves unverified originals intact and uses its external journal to explain and reconcile pending operations. A later default-copy invocation must not silently finish old source deletions.

### 4. Outcomes, Goals, and Scope

**Outcomes:** a navigable photo collection; less repeated categorization; retained source originals unless removal is explicitly requested; predictable location-service use.

| ID | Agreed requirement |
| --- | --- |
| R1 | Python application using Click, with configurable source, destination, external catalog, and location fidelity. |
| R2 | Read original creation/capture date and coordinates, and calculate a content hash. |
| R3 | Organize by `[YYYY-MM-DD]/[Location]`, with deeper location folders when requested detail exists. |
| R4 | Detect known content across dumps and within a run; use each incoming dump's `Duplicates` folder. |
| R5 | Keep the persistent catalog and location cache outside the source repository; support use of the same current catalog on other machines. |
| R6 | Use Geoapify initially; obtain its key from `GEOAPIFY_API_KEY` in the ignored local environment file; make the provider replaceable. |
| R7 | Reuse original lookup anchors within a proximity determined by requested fidelity; no separate proximity flag initially. |
| R8 | Support dry runs; ordinary dry runs make no location requests, while explicit resolution can populate the cache. |
| R9 | Fidelity levels are country, state/province, city, neighborhood, street, and house-number, with closest-available-detail fallback. |
| R10 | Copy byte-identical photos by default; provide explicit copy and move selections. |
| R11 | Apply that same mode to duplicates: copy retains the incoming original; move safely relocates it into `Duplicates`. |
| R12 | Explain errors and preserve source originals when prerequisites for safe movement are not satisfied. |

Must: R1-R12 and final user documentation. Should: readable deterministic folder labels, bounded processing, and actionable run summaries.

Initial support scope: regular HEIC/HEIF, JPEG, and PNG photo files directly inside one export folder; macOS is the first platform to validate locally. Linux and Windows portability is a design goal, not certification already achieved.

Not included in the initial proposal: visual/perceptual deduplication, photo conversion or metadata editing, recursive scanning, video/Live Photo pairing, automatic Git/cloud synchronization, retrospective reorganization of existing imports, additional geocoder implementations, or a graphical interface. These were not requested as delivery obligations.

### 5. Existing Solutions

The repository has no application implementation to extend. Reuse existing tools for metadata and database storage rather than implementing HEIC parsing or a custom database.

### 6. Alternatives

ExifTool already offers metadata extraction and filename organization, but the requested Click interface, external identity catalog, provider-independent proximity policy, and copy/move recovery contract still need application logic. This design uses ExifTool read-only rather than reproducing its format parsers.

No market comparison is claimed. The design deliberately implements only the first requested geocoder, not a generic plugin platform.

### 7. Desired Customer Experience

Install a Python package exposing one `photo-organizer` command. The command accepts:

| Option | Approved design contract |
| --- | --- |
| `--source PATH` | Required existing export directory. |
| `--destination PATH` | Required library directory; create it only during a real transfer. |
| `--catalog PATH` | Required external SQLite file. Normal first use initializes it; a read-only dry run does not. |
| `--location-fidelity VALUE` | Default `city`; choices `country`, `state`, `city`, `neighborhood`, `street`, `house-number`. `state` represents state/province/region. |
| `--copy` | Explicit safe copy selection; also the default when neither transfer flag appears. |
| `--move` | Explicit opt-in to source removal. |
| `--dry-run` | Read-only preview, with no requests, transfers, folder creation, or imported-photo records. |
| `--resolve-locations` | Valid only with `--dry-run`; permits geocoding and location-cache writes, but no transfers/import records. |
| `--env-file PATH` | Default `./.env`; load this specific file, not an arbitrary parent-directory search. Existing process variables take precedence. |
| `--geocoder VALUE` | Default and initially only supported value `geoapify`; future adapters add supported choices. |
| `--language VALUE` | Default `en`; used for lookup and cache compatibility. |
| `--verbose` | Show per-file outcomes and sanitized diagnostic detail. |

Both `--copy` and `--move` together are a usage error, not "last flag wins." Implement explicit Click validation for one resulting transfer mode rather than relying on native paired-boolean ordering.

**Online consent:** during planning, if an uncached provider lookup is needed, show the coordinate-disclosure notice and require an affirmative Click confirmation before any network request, cache/import write, or transfer. The default answer is no. Acceptance applies only to this invocation and is held in memory; neither a configured API key nor an earlier run counts as consent. Declining, end-of-input, or a noninteractive invocation without a terminal is an explicit usage failure (exit 2) with no such effects. Cache-only processing and ordinary dry runs do not prompt. No persistent consent setting or additional flag is introduced in the initial command.

Examples, not executable commands until implementation exists:

```bash
photo-organizer --source /path/to/dump --destination /path/to/library \
  --catalog /path/to/photo-catalog.sqlite --location-fidelity city --dry-run

photo-organizer --source /path/to/dump --destination /path/to/library \
  --catalog /path/to/photo-catalog.sqlite --dry-run --resolve-locations

photo-organizer --source /path/to/dump --destination /path/to/library \
  --catalog /path/to/photo-catalog.sqlite

photo-organizer --source /path/to/dump --destination /path/to/library \
  --catalog /path/to/photo-catalog.sqlite --move --location-fidelity street
```

Graphical interface, hosted application interface, infrastructure-as-code, and Kubernetes packaging are not applicable: this is a local command-line package. The internal provider interface is specified in Part II.

### 7A. Sample Output

All names, coordinates implied by distances, and filenames in these samples are synthetic. This is the designed rendered output, not evidence of a completed run.

**Successful default copy:**

```text
Mode: COPY - source originals will be retained
Location fidelity: city - cache radius: 100 m
Privacy: uncached lookups send coordinates and lookup settings to Geoapify; photo bytes and paths stay local.
Send photo coordinates to Geoapify for this invocation? [y/N]: y

COPIED IMG_0001.HEIC -> 2025-06-14/Example City, Example State, Example Country/IMG_0001.HEIC
  Location: API lookup
COPIED IMG_0002.HEIC -> 2025-06-14/Example City, Example State, Example Country/IMG_0002.HEIC
  Location: cache proximity match, 24 m
DUPLICATE COPIED IMG_0003.HEIC -> source/Duplicates/IMG_0003.HEIC

Summary: 3 scanned; 2 new copies; 1 duplicate copy; 0 errors
Source files removed: 0
Geocoding requests: 1; exact cache hits: 0; proximity cache hits: 1
Powered by Geoapify. Location data attribution follows the provider's requirements.
```

**Successful explicit move, using cached locations:**

```text
Mode: MOVE - source removal requires verified targets and durable registration
Location fidelity: street - cache radius: 10 m

MOVED IMG_0010.HEIC -> 2025-06-14/Example City, Example State, Example Country/Example Street/IMG_0010.HEIC
DUPLICATE MOVED IMG_0011.HEIC -> source/Duplicates/IMG_0011.HEIC

Summary: 2 scanned; 1 new move; 1 duplicate move; 0 errors
Source files removed: 2
Geocoding requests: 0; exact cache hits: 1; proximity cache hits: 0
```

**Copy invocation finding registered but unfinished move cleanup:**

```text
Mode: COPY - source originals will be retained

PENDING MOVE CLEANUP IMG_0010.HEIC - target verified and registered; source retained
No additional transfer or import was recorded for this pending operation.
To request cleanup, rerun with --move and the same source, destination, and catalog.
Source and target identities will be checked again before any removal.

Summary: 1 scanned; 0 new copies; 0 duplicate copies; 1 pending move cleanup
Source files removed: 0
Geocoding requests: 0
Result: recovery incomplete (exit 1); no source deletion was attempted
```

**Coarser location from a cached successful street lookup:**

```text
Mode: COPY - source originals will be retained
Location fidelity: street - cache radius: 10 m

COPIED IMG_0020.HEIC -> 2025-06-14/Example City, Example State, Example Country/IMG_0020.HEIC
  Location: exact cache hit; requested: street; achieved: city
  Fallback: the successful street lookup supplied no usable street; using its valid city

Summary: 1 scanned; 1 new copy; 0 duplicate copies; 1 fidelity downgrade; 0 errors
Source files removed: 0
Geocoding requests: 0; exact cache hits: 1; proximity cache hits: 0
```

**Read-only preview with an unresolved location and missing coordinates:**

```text
Mode: COPY - DRY RUN
Network: disabled; catalog writes: disabled

WOULD COPY IMG_0001.HEIC -> 2025-06-14/Example City, Example State, Example Country/IMG_0001.HEIC
WOULD COPY DUPLICATE IMG_0002.HEIC -> source/Duplicates/IMG_0002.HEIC
LOOKUP REQUIRED IMG_0003.HEIC - no eligible cached location
ERROR IMG_0004.HEIC - capture coordinates are missing; source retained

Summary: 4 scanned; 1 planned new copy; 1 planned duplicate copy
Location lookups required: 1; errors: 1
Transfers: 0; imported-photo records added: 0; geocoding requests: 0
Resolve uncached locations with --dry-run --resolve-locations.
Files with missing metadata need review; no destination was guessed.
```

**Declined or unavailable online consent:**

```text
Error: Online geocoding was not authorized (default: no).
No coordinates were sent; no transfers, cache writes, or import records were made.
Run interactively to review and accept coordinate disclosure, or use --dry-run offline.
```

**Actionable configuration failure:**

```text
Error: GEOAPIFY_API_KEY is required for an uncached location lookup.
Set it in the process environment or the selected environment file.
Use --dry-run to preview cached locations without network access.
```

### 8. Goals and Success Measurements

Baseline: no implementation; manual effort, throughput, and export volume are unmeasured. Targets below are release correctness gates, not measured production results.

| Outcome | Release target | Milestone gate (section 14) | Evidence |
| --- | --- | --- | --- |
| Preserve originals by default | Zero source deletions or content/embedded-metadata modifications in all copy-mode cases. | M3 copy acceptance; recheck copy recovery at M4 and the full suite at M5. | Source bytes, existence, and operation records in tests; filesystem access-time changes are not a byte-identity violation. |
| Exact copies | Every completed target matches the source SHA-256 and byte size before its catalog registration. | M3 for copy; M4 for move; both again at M5. | Fresh destination reads and recorded verification. |
| Avoid repeats | Every byte-identical known input in acceptance fixtures is classified as duplicate; no new canonical row replaces its existing identity. | M2 classification; M3 copy and M4 move routing; all again at M5. | Catalog and repeated-run integration tests. |
| Avoid preview cost | Zero HTTP requests and transfer/import mutations in ordinary dry-run tests. | M2 read-only preview; regression gate at M3-M5. | Mock request counts, filesystem snapshots, table counts. |
| Safe explicit move | Zero source removals before destination verification and durable registration under injected failures. | M4 move acceptance; full failure/restart suite again at M5. | Failpoints around each state transition. |
| Reduce repeated lookups | Compatible exact/proximity hits make zero provider requests; misses respect request policy. | M2 resolver/preview acceptance; integrated regressions at M3-M5. | Request/hit counters and threshold tests. |

Guardrails: API requests, cache ambiguity, achieved-fidelity downgrade counts, per-file failures, source-removal count, bytes copied, and total duration. Geographic correctness is not guaranteed by a reuse radius; the tool reports approximation/fallback rather than claiming perfect address accuracy.

### 9. Pricing

No application monetization or billing system is proposed. Geoapify usage consumes the operator's provider quota. At design capture on 2026-12-01, its documented free tier offered 3,000 daily credits and up to five requests per second; one standard reverse request cost one credit. Provider terms may change. Other account usage and retries can also consume quota. Do not equate this run's request count with the account's remaining balance.

### 10. Performance and Scale

Use one processing worker, streamed file hashing/copying, bounded metadata/response reads, and transactional catalog writes. Do not decode full image pixels. Cache lookup initially filters compatible entries and measures great-circle distance; optimize further only after profiling.

Engineering defaults: 1 MiB transfer buffers, 1 MiB maximum metadata/provider response output, 30-second metadata timeout, 15-second network timeout, and one provider request per second. These are approved design defaults, not measured performance or operator-supplied throughput requirements.

Benchmark fixtures at 100, 1,000, and 10,000 catalog/cache records and record median/95th-percentile local lookup duration, hashing/copy throughput, peak memory, and request counts. No production latency or export-volume commitment is defensible before measuring representative data.

> NOTE: Production scale, throughput targets, and timing expectations were not supplied. Record measurements during implementation; agree any release performance gate before making performance claims. Provider throttling/credit exhaustion is handled explicitly, not through guessed local account balances.

### 11. Observability and Troubleshooting

Always print mode, requested/achieved fidelity when downgraded, summary counters, pending lookups, and explicit failures. Verbose output adds per-file decisions and timings, never credentials or raw credential-bearing request URLs.

Missing metadata: identify the field and retain the original. Uncached dry-run location: show lookup required, not a guessed folder. Authentication failure: identify the environment configuration, not the secret value. Catalog corruption/version/lock: stop mutations and identify the recovery action. Partial transfer: identify the journal operation and safe rerun conditions.

The external catalog records real-run summaries and operations for longitudinal local troubleshooting. Ordinary read-only previews do not persist history. No remote telemetry or analytics service is used.

### 12. Security and Privacy

Run as the existing operating-system user, without elevation. Source photos need read access; the library and catalog need write access for a real import. Routing duplicates in either copy or move mode also requires write access within `source/Duplicates` and permission to create it in the source directory if missing. Move additionally requires permission to remove original source entries. Ordinary dry runs require no write access; explicit location-resolution previews need catalog/cache write access only.

Photo bytes, hashes, metadata, run history, and cache remain local/external to the code repository. Only configured coordinates and lookup settings, authenticated with the selected provider's credential, go to that provider over certificate-verified HTTPS. Geography-service residency and retention are provider-controlled; no in-region-processing or compliance guarantee is made. Section 7's default-no, per-invocation confirmation captures the operator's acceptance before the first uncached request and before writes/transfers. Rejection, missing terminal, or end-of-input makes no request and starts no mutation; an API key alone is not consent.

Keep the environment file out of packaging/Git. Load `GEOAPIFY_API_KEY` only for Geoapify, never reuse it with another provider, and never log it, the complete request URL, or an unsanitized transport exception. Rotation is replacement in the process environment/selected file.

Protect paths and folder components, do not follow input symlinks, and invoke ExifTool without a shell or user configuration. Protect local catalog access with filesystem permissions; use operating-system disk encryption where required. The application does not introduce custom encryption or claim to be a backup service.

### 13. Risks and Approved Decisions

| Risk | Impact | Mitigation and owner |
| --- | --- | --- |
| Accidental source loss | High | Default copy; verified target and durable journal before explicit removal; failure-injection tests. Implementer. |
| Different locations inside the radius | Medium | Conservative approved radii; conflicting cache labels force lookup; exact-only house-number cache; disclose approximation. Implementer validates the approved policy. |
| Ambiguous capture time | Medium | Embedded original-time priority; explicit provenance/fallback; reject ambiguous QuickTime-only dates rather than guessing the computer's timezone. Implementer validates the approved date policy. |
| Concurrent/unsynchronized catalogs | High | One local writer; no concurrent cloud-file access; synchronize only closed, reconciled catalogs. Operator. |
| Provider unavailable or quota exceeded | Medium | Cached/duplicate paths avoid requests; bounded retry; explicit pending/error outcome. Implementer. |
| Filesystem interruption or external edits | High | Exclusive target creation, ownership journal, fresh hash checks, conservative recovery, no overwrites. Implementer/operator. |
| Credential or personal-history disclosure | High | No code-repository data, no raw URL/error logging, private external state. Implementer/operator. |

The operator approved the six canonical fidelity names, radius table, folder-label rules, initial support scope, SQLite/local-writer restriction, missing/ambiguous-metadata policy, and dependency/runtime design on 2026-12-04. Duplicate copy/move routing was already agreed. Support certification and implementation validation remain outstanding, not implied by that approval.

### 14. Rollout and Milestones

1. **M1 - Design review:** design and dependency-aware breakdown approved; publication accepted only after the authorized documentation merges. Implementation still needs its separate authorization.
2. **M2 - Read-only preview:** metadata, catalog lookup, fidelity, duplicate classification, and request-free dry-run checks pass.
3. **M3 - Copy acceptance:** new/duplicate byte-identical copying, repeated runs, and source-preservation gates pass.
4. **M4 - Move acceptance:** failpoints and restart tests prove ordering; test first against disposable copies.
5. **M5 - Release:** recheck every section 8 target in the integrated suite; require local HEIC validation, full chosen-mode checks, user documentation, and merged capability-inventory close-out.

No delivery dates, public launch, marketing event, commercial previews, or regional cloud rollout were requested. This personal CLI uses the above evidence gates rather than inventing a cloud-service launch schedule. Making the repository public remains a separate operator action.

## Part II - Engineering Design

### A. Abstract

The organizer is a local, single-worker Python package with a Click command, an external SQLite catalog, and a small replaceable geocoder interface. It hashes original file bytes before requesting metadata or locations, so previously cataloged content can go directly to the incoming dump's duplicate folder. New content is assigned a capture-date folder and a requested location hierarchy, using compatible cached lookup anchors whenever their original submitted coordinates are close enough. Fidelity determines both maximum folder detail and the reuse radius. Default dry runs avoid network and import writes; an explicit resolution preview may populate only cache state. Normal imports copy exact bytes by default and remove sources only in explicit move mode after verified targets and durable bookkeeping. A journal tracks incomplete transfers and prevents recovery from silently deleting originals during a later copy run. Only coordinates are sent to the configured provider; credentials and all photo history stay outside the repository. The initial adapter is Geoapify, with ExifTool used read-only for embedded metadata. Correctness and recoverability take priority over parallel throughput.

### B. Pre-requisites

Requirements come from [#1](https://github.com/toddysm/picture-classification/issues/1), its clarifications, and the required [#2](https://github.com/toddysm/picture-classification/issues/2). Copy/duplicate routing approval is recorded separately. The full design, default values, and seven-item breakdown are approved, and hosted validation is selected. Inventory [#10](https://github.com/toddysm/picture-classification/pull/10) is merged; the operator authorized fixing, replying to, and resolving design [#11](https://github.com/toddysm/picture-classification/pull/11) feedback and merging after its gates pass. Application implementation is not authorized.

The initial snapshot's independent proximity option and Git-tracked catalog proposal are superseded by later decisions. This document incorporates fidelity-derived proximity, external state, and path-independent historical duplicate identity without rewriting frozen issue bodies.

### C. Introduction

The implementation gap is the entire organizer, not a change to an existing product. Timing is operator-led: Todd requested help with recurring phone exports and supplied a concrete photo while defining the workflow. That current request motivates completing the design now; no external deadline, measured urgency, or launch commitment was supplied. Implementation begins only after its separate authorization. Reuse existing metadata/database libraries and one provider rather than designing a large extensibility platform.

### D. Design

#### D1. Components and boundaries

```text
Operator
   |
Click command / validated configuration
   |
Planner and run coordinator
   |-- Content hashing and within-run identity
   |-- ExifTool metadata reader (read-only subprocess)
   |-- Location resolver
   |      |-- External location cache
   |      `-- Geocoder interface -> Geoapify -> HTTPS service
   |-- Safe location/filename builder
   `-- Transfer executor and recovery
          `-- External SQLite catalog / operation journal

Source originals -> verified library targets or source/Duplicates targets
No photo bytes or catalog contents -> Git or the geocoding service
```

Planned package modules: `cli.py`, `models.py`, `metadata.py`, `geocoding.py`, `catalog.py`, `paths.py`, and `organizer.py`. These are planned files, not existing source. Keep the first interface and adapter together; no plugin discovery or dependency-injection framework.

Shared typed models cover validated configuration, photo metadata, normalized location, transfer plan, operation status, and run summary. Component effects are explicit: metadata/hash readers do not modify files; resolver writes only successful cache responses; executor owns transfers; catalog owns durable state.

#### D2. Capture date and coordinates

Read group-qualified original-time and coordinate tags with ExifTool JSON output, without writing metadata. Normalize numeric signed latitude/longitude and validate finite values in latitude [-90, 90] and longitude [-180, 180]. Zero coordinates are valid, not automatically missing.

Compatibility is capability-based, not an unverified numeric version floor. W2 records the executable version using `-config '' -ver`, then requires the actual read-only extraction argument vector to support `-config '' -j -G1 -n`, explicitly requested date/GPS tags, and `-FileType`. Invoke without a shell, with configuration disabled before other options and a safely delimited absolute input path. Within the 30-second/1 MiB bounds, classify explicit input-file errors first; for a readable supported file, require a successful subprocess result and a JSON array containing exactly one file object, `SourceFile`, and the family-1-qualified `File:FileType` field. Present date/GPS tags must use the requested group-qualified/numeric shape. Unsupported options, missing required output structure on a valid input, or invalid JSON fail the compatibility contract explicitly. A corrupt/unsupported input or absent photo metadata remains a per-file input error, not proof that the executable is incompatible.

W2's synthetic extraction fixtures exercise the required flags/output and record the actual tested ExifTool version; its separate private HEIC probe validates format support locally. No untested version range or HEIC certification is inferred merely from `-ver` succeeding.

Date policy:

1. Prefer a valid embedded original-capture timestamp, preserving its recorded offset and wall-clock date.
2. If original capture time is absent, accept a valid embedded EXIF creation/digitization date as an explicitly reported fallback.
3. Conflicting original dates, invalid values, or ambiguous QuickTime-only timestamps are unresolved. Do not substitute filesystem birth time or the current machine's timezone.
4. Without a usable date or coordinates, leave the source untouched and report a per-file failure.

ExifTool documents ambiguity in integer QuickTime timestamps: the format specifies UTC, but some cameras store local time. Direct parsing of the provided HEIC sample must be verified locally before claiming the metadata reader supports it.

#### D3. Folder fidelity and fallback

Approved radii:

| Fidelity | Reuse radius | Destination below the date |
| --- | --- | --- |
| `country` | 5,000 m | Country |
| `state` | 1,000 m | State, Country |
| `city` | 100 m | City, State, Country |
| `neighborhood` | 50 m | City label / Neighborhood |
| `street` | 10 m | City label / optional Neighborhood / Street |
| `house-number` | 0 m: exact coordinates only | City label / optional Neighborhood / Street / House number |

"City label" is one folder named `City, State, Country`, omitting unavailable context and duplicate text. This preserves the requested two-level date/city structure by default and adds sub-city folders only when requested.

Use the deepest valid level no more detailed than requested. Omit an absent intermediate neighborhood if city/street are available. House number requires a valid street parent; sub-city detail requires usable city context. Otherwise fall back to city, state, or country and report the downgrade. No guessed `Unknown Location` folder.

Normalize portable Unicode folder components, reject traversal/control characters, sanitize platform-invalid characters, handle reserved names, and preserve original filenames when valid. Bound component lengths with deterministic suffixes and validate actual filesystem limits. Record any necessary filename change. Do not silently collapse unsafe names into an empty component.

County/district, postal-code, and landmark fidelity are not added because their inclusion was not agreed.

#### D4. Content identity and catalog

Compute SHA-256, the 256-bit Secure Hash Algorithm, over the complete original bytes, plus byte size. Renaming an identical file preserves identity; re-encoding or changing embedded metadata changes it. This is not perceptual similarity detection. An unexpected identical hash with a different size is an integrity error, not a duplicate.

Use one external SQLite file:

| Entity | Principal fields and purpose |
| --- | --- |
| `catalog_meta` | Schema version, creation time, normalizer version. |
| `photos` | Hash primary key, byte size, capture-date provenance, achieved fidelity, successful-import information/time. One canonical row per identity; no destination path required. |
| `location_cache` | Original submitted coordinates, provider/adapter version, language, attempted detail, normalized available components, successful-lookup provenance. |
| `runs` | Originating machine/run identifiers, mode, fidelity, source/destination context, start/end, counters, duration, outcome. Local history only. |
| `operations` | Originating machine/run, source/target paths, expected identity, source fingerprint, target ownership, classification, selected mode, transition state, sanitized error. |

No raw API key or raw provider response is stored. Duplicate transfers never replace the existing canonical photo row.

Completed runs/operations remain as diagnostic history indefinitely; completion does not prune their paths or rows, and fully completed operations are not replayed. The initial command has no selective/age-based journal-pruning operation and does not support manual row deletion. The whole-catalog removal procedure and its loss of deduplication/cache history are explicit in H; pending recovery must be reconciled first. This lifecycle does not turn historical paths into identity or proof of a surviving archive.

Permanent content identity and imported-photo history are path-independent: renaming or reorganizing an archive does not invalidate duplicate detection. Source/target paths belong to machine/run-scoped operation records for safe transfer verification and recovery. Any retained archive location is only an optional last-known hint, never a duplicate identifier or proof of current archive availability. If paths change during unfinished work, report the mismatch rather than blindly resuming or deleting files.

Open read-only during ordinary dry runs. A missing catalog is an explicitly empty initial state for preview, not an error/corruption fallback. Existing corrupted or unsupported-version catalogs are fatal. Real first use initializes a versioned schema; explicit location-resolution previews may initialize/write cache tables without recording imports.

Use transactional schema changes, fail closed on newer schemas, and validate catalog integrity. Before an incompatible migration, reconcile pending operations, stop all writers, and back up the closed catalog. Do not migrate with unfinished recovery. Use the standard rollback journal, not a cloud-synchronized WAL deployment. A writer holds an operating-system-backed catalog lock; contention stops clearly. Read-only previews use a consistent database read snapshot.

One catalog describes one logical history. Use a closed, reconciled local copy on each machine or a properly supported local filesystem; do not concurrently operate directly on Dropbox/iCloud/NAS copies. Synchronizing the catalog while running, or copying it with pending recovery operations, is unsupported. This tool does not implement merge/sync. Foreign-machine pending operations are reported, never replayed against coincidentally matching local paths.

An offline or relocated archive file does not invalidate the historical hash: a duplicate is still preserved in `Duplicates`. Report unavailable original locations where a last-known hint is present and relevant, but do not require such a hint to classify a duplicate. Historical import proves only that content was imported previously, not that an archived copy still exists. Never discard input merely because its hash exists.

#### D5. Proximity cache algorithm

Check duplicate identity first. Then find provider/adapter/language-compatible anchors with sufficient available detail, or an actual attempted lookup at least as fine as requested that legitimately returned a fallback.

1. Prefer an eligible exact-coordinate match.
2. For a positive requested-fidelity radius, calculate great-circle distance to original submitted anchors.
3. Consider only anchors at distance less than or equal to that radius.
4. Compare the normalized folder result at the current requested fidelity. Conflicting eligible labels make the result ambiguous: perform a fresh lookup, or show lookup required in an ordinary preview.
5. Otherwise select the nearest compatible anchor with a stable tie-breaker.

Only successful provider requests establish/update authoritative anchors. A proximity hit does not create a new anchor at the incoming coordinates: this prevents chained geographic drift. Cache the returned structured information, not the provider's returned town-centre coordinates as the query anchor.

Keep requested/attempted and achieved/available detail distinct. A city-only request cannot prove that a street is absent; a real street request that fell back can avoid repeating the same missing-detail lookup. The radius remains that of the requested fidelity even after fallback.

A radius is an approximation and can cross boundaries. Exact house-number cache matching does not guarantee that the input coordinates or provider's nearest address are accurate.

#### D6. Replaceable geocoder

The conceptual interface accepts latitude, longitude, requested fidelity, and language, and returns normalized location components, attempted/available detail, and provider provenance. It raises typed authentication, quota, timeout, transport, invalid-response, or unresolved-location errors.

Geoapify owns credential handling, supported request parameters, response parsing, and error translation. Map country/state/city requests to supported coarse requests; use a detailed reverse request for finer fidelity and normalize only fields actually supplied. Do not assume `neighborhood` or `house-number` is a provider parameter merely because it is a tool fidelity value.

Normalize country, state, city, neighborhood, street, and house number. Only map a provider district to neighborhood when its semantics are demonstrably sub-city; missing/unrecognized finer fields trigger the legitimate ancestor fallback.

Core planning, cache policy, filenames, hashing, and transfer behavior never read Geoapify-specific field names. Provider identifiers and normalizer versions partition cache compatibility. A future adapter uses its own credentials; no Geoapify key is sent to an arbitrary configured host.

Use synchronous verified HTTPS, a 15-second timeout, a 1 MiB response cap, and at most three attempts for transient network/5xx/429 failures. Backoff is 1 then 2 seconds, respecting a valid `Retry-After` up to a bounded wait. Every attempt counts in the reported request total. Do not retry authentication errors. Stop new uncached requests on terminal authentication/quota failure and preserve affected sources.

#### D7. Planning, transfer, and recovery

Validate disjoint source/library roots; do not recursively scan, follow source symlinks, or process the reserved `Duplicates` folder. The only intentional source-tree target is its duplicate directory. The catalog is outside the incoming scan tree.

Iterate deterministically. Count examined regular files and separately report unsupported files; ignore directories and reserved duplicate contents. Hash eligible photos first; known inputs bypass metadata/geocoding. A within-run identity map distinguishes committed, valid planned, and unresolved canonical inputs. Failed/unresolved canonical work is never described as successfully imported; dependent same-dump duplicates remain pending with sources intact.

Planning identifies uncached requests before execution. If any are needed, validate provider configuration and obtain section 7's affirmative, in-memory consent before requests, cache/import writes, target creation, or source removal. Refusal/noninteractive input exits 2 without those effects. This preflight does not prompt for duplicate/cache-only work and never enables networking in an ordinary dry run.

For each real eligible operation:

1. Durably record the proposed operation and expected source identity before creating a target.
2. Reserve a non-overwriting regular target with exclusive creation, record its file identity, and stream original bytes into it.
3. Flush the target and required directory state; close and reread it to verify hash and size.
4. Atomically record the canonical import when new and the operation's verified/registered state.
5. In copy mode, complete without source deletion. In move mode, recheck source/target identity and remove the original only after the preceding durable prerequisites.
6. Persist completion. If a later bookkeeping step fails after permitted removal, the durable prior state still allows recovery to explain the successful archive.

Portable initial implementation does not promise an atomic rename on every filesystem. An exclusively reserved target may be visible while incomplete, but it is not registered as archived. The journal identifies such work.

If a chosen target already exists, compare its content safely: reuse a matching regular file, otherwise add `__<hash-prefix>` before its extension and extend the prefix if necessary. Never overwrite, follow an inner target symlink, or infer equality from filename alone.

Use the same rules under `source/Duplicates`. Reusing an already verified identical duplicate target avoids unbounded new copies on repeated copy runs. Move may remove the incoming original only after that duplicate target is verified.

Recovery never assumes the catalog transaction makes filesystem operations atomic. Reconcile prepared/copying/verified/registered states with actual file identity and bytes. Only restart or clean precisely identified tool-owned partial targets. Unknown ownership or changed source/target causes an explicit stop, not deletion or truncation of an unrelated file.

A copy invocation must never complete source deletions from a previous interrupted move. Report that pending cleanup, count it separately rather than as another transfer/import, and return exit 1 for incomplete recovery; require an explicit move invocation before deleting. Do not replay foreign-path operations automatically. Normal-user permissions, stable folders during a run, a supported filesystem, and independent backups remain necessary.

### PM-1. Requirements Traceability

| Requirements/scenarios | Design |
| --- | --- |
| R1; S1-S5 | CLI/configuration and D1 component model. |
| R2; S1, S4 | D2 metadata and D4 content identity. |
| R3, R9; S1, S4 | D3 hierarchy and explicit fallback. |
| R4, R11; S2 | D4 canonical identity and D7 duplicate executor. |
| R5; S2, S5 | D4 external state, locking/sync restrictions, D7 recovery. |
| R6; S3, S4 | D6 provider and credential boundary. |
| R7; S3, S4 | D3 radius policy and D5 cache compatibility/no drift. |
| R8; S3 | Section 7 dry-run contract and read-only catalog access. |
| R10, R12; S1, S5 | D7 copy/move ordering, verification, journal, errors. |
| Documentation | Final documentation work item and release gate. |

Safety, locking, bounded I/O, and versioning are directly supporting mechanisms, not independent product features. Additional providers, sync, and visual deduplication are not silently added.

### PM-2. Contracts and Versioning

Public contract is the command in section 7; there is no inbound web endpoint or queue. Internal provider errors and normalized fields are defined in D6. Preserve CLI defaults within a release series; changing the safe copy default would require an explicit breaking-version decision.

Catalog schema and adapter normalization start at version 1. Make schema upgrades transactional and back up a closed, reconciled catalog before an incompatible migration. Reject a newer schema rather than treating it as empty. Code rollback is supported only when the older package explicitly supports the current schema; incompatible schema downgrade is not supported. Retain the latest catalog and use a compatible package/fix-forward path after an incompatible migration, as detailed in N. Cache normalization changes invalidate incompatible entries, not historical photo identity.

Exit codes: 0 for successful processing/preview; an expected uncached offline-preview lookup is pending information, not a failure by itself. Code 1 indicates per-file/dependency/recovery failures, including pending move cleanup reported under copy, with a summary; 2 indicates invalid configuration/usage, including unavailable or declined online consent; and 130 interruption. Authentication failure before any operation is a configuration failure; a failure after successful operations reports partial completion without rolling them back.

### PM-3. Measurements and Cost

CLI emits run counters, source removals, bytes, latency totals, request attempts, exact/proximity hits, ambiguity, pending lookups, downgrades, and failures by category. External real-run history preserves frequency and outcomes over time for this single operator; no customer-account identifiers or remote adoption/churn analytics are introduced.

Use elapsed times/bytes for local CPU/I/O cost and actual request attempts as the provider-usage indicator. There is no hosted compute cost. Provider credit totals are approximate unless provider-side accounting confirms them; no account quota API is assumed.

### PM-4. Identity and Networking

Existing OS identity and filesystem permissions authorize local operations; no new privileged identities, roles, cloud firewall rules, or inbound listeners. Geoapify authentication uses only its configured key. Online egress is HTTPS port 443 to the supported provider; metadata subprocess/file operations are local. Offline preview has zero network egress.

### PM-5. Error Handling and Edge Cases

| Condition | Behavior |
| --- | --- |
| Missing/invalid date or coordinates | Leave original untouched; explain unusable field; per-file failure. |
| Valid response lacks finer detail | Use valid ancestor, report achieved fidelity, cache the actual attempted fallback. |
| No valid location at any level | Unresolved; no guessed destination; original retained. |
| Invalid credentials or exhausted quota | No semantic fallback; stop new uncached requests; report configuration/partial failure. |
| Transient network/5xx/429 | Bounded retry; then explicit pending/failure, no failed cache anchor. |
| Empty source | Successful zero-count summary; no unnecessary provider request. |
| Corrupt/newer catalog or active writer | Stop mutations; explain integrity/version/lock recovery. |
| Existing target | Verify matching content or choose a deterministic collision name; never overwrite. |
| Source/target changed during processing | Reject unsafe completion; retain original whenever removal has not already been safely permitted. |
| Disk full, permissions, hash mismatch | Journal failure, source retained, recover only owned targets. |
| Interrupted move recovered under copy | No source removal; explicitly require move for pending cleanup. |
| Duplicate with offline original archive | Preserve incoming bytes in duplicate target; do not assume local archive availability. |

### E. Risk Identification and Assessment

Identified risks: filesystem mutation, privacy, credentials/networking, dependency availability, schema/version skew, concurrent writers, and interrupted deployment. Mitigations are in D2-D7 and G-N. No existing runtime service, billing system, cloud infrastructure, or multi-tenant identity boundary is touched.

Assess each new component against the regression cases in PM-7: CLI defaults, metadata/time interpretation, path names, catalog transactions, proximity thresholds, HTTP error handling, and transfer ordering. The implementer owns mitigations; the operator owns approved defaults, stable input folders, backups, and catalog synchronization.

### F. Breaking Changes

No released application contract exists. This draft consolidates changed proposals, not a breaking production change. Future CLI/schema changes require versioning and documentation; never silently change source-removal behavior.

### G. Security

Validate finite coordinates, file/path types, field lengths, and bounded responses. Use parameterized SQL, structured HTTP construction, and a shell-free ExifTool subprocess with external configuration disabled. Sanitize provider labels and terminal-control characters before displaying or using them as paths.

Use maintained dependencies and test secret redaction, including exception/URL paths. No custom cryptography, customer-managed encryption service, or privilege elevation is introduced. SHA-256 is content identity, not an encryption/privacy mechanism.

### H. Privacy and Data Sovereignty

The external catalog contains personal location/date history and source-path journal information. Version 1 retains completed `runs` and `operations`, including paths, indefinitely; closing a run does not purge them. There is no selective or age-based prune command, automatic expiry, or supported manual row-deletion procedure in the initial scope. Backing up a catalog does not remove its data.

The supported erasure boundary is the whole external catalog: stop writers, reconcile every pending operation on its originating machine, close the database, and then remove the catalog and any backup/synchronized copies the operator controls. This also discards imported-photo identity and location-cache history; a new catalog cannot recognize prior imports. Keep photo backups independently and do not delete recovery data while work is pending. Selective pruning would be a separately designed capability, not a hidden v1 command. The tool does not auto-publish, sync, or upload the catalog.

Provider coordinate disclosure may cross regions and is governed by provider terms. The design does not promise a specific residency jurisdiction. Ordinary dry runs and cached processing avoid that disclosure. No secret-bearing request or raw photo is persisted in public documentation/test fixtures.

### I. Observability

CLI summary plus local run/operation history is the health surface. Metadata, cache, provider, catalog, and transfer failures each have a named category and operation/source context. Counters in section 8 are produced by the responsible component and aggregated by the coordinator; verbose timings support the section 10 benchmark.

Runbooks: inspect missing fields; configure the environment key; retry after dependency recovery; close competing catalog writers; restore/upgrade a compatible catalog; rerun identical paths to reconcile known pending work. No unsupported live service availability guarantee is advertised.

### J. Dependencies

| Dependency | Justification and failure posture |
| --- | --- |
| Python 3.11+ | Standard filesystem/hash/database/network primitives; minimum version is the approved design choice, not a claim that runtime support has already been tested. |
| Click | Required command-line library; explicit flag/configuration errors. |
| python-dotenv | Explicit environment-file loading without overriding existing process variables. |
| filelock | Cross-platform OS-backed single-writer coordination; not a distributed/cloud-sync lock. |
| ExifTool executable | Maintained HEIC/other metadata parser, read-only. D2 defines the bounded version/feature/output check; missing executables or failed required capabilities are explicit prerequisite errors when metadata is needed, distinct from bad/missing photo metadata. |
| SQLite/standard library | External durable identity/cache/journal without a server or Git binary-file merging. |
| Geoapify | Initial online provider; free quota/rate/attribution terms and private-coordinate disclosure assessed above. Cached/offline paths remain available. |
| pytest, Ruff, mypy, build | Proposed development tools for behavior, lint, type checks, and packaging; not required at runtime. |

Lock/test dependency versions during implementation, not from unverified assumptions in this design. No production server, image-decoding library, or generic plugin dependency is proposed.

### K. Deployment and Buildout

Use `pyproject.toml`, a source-layout package, and an installed console entry point. Build/install the package through Python packaging tools; ExifTool is an explicit platform prerequisite installed through the operator's normal package manager. That external tool install is a deliberate desktop-application setup step, not hidden automation or elevated execution.

No cloud-region rollout/backfill is applicable. Initialize the external catalog only when needed; migrate existing supported schemas transactionally. Publish/install only after the chosen validation mode and required checks pass. Never bundle an environment file, catalog, or private sample image.

### L. Multi-tenancy

Not applicable: one operator/local catalog, no hosted tenant service. Single-writer locking and the provider's account-wide quota still matter. Simultaneous or unsynchronized multi-machine writing is explicitly unsupported initially.

### M. Regression

There is no existing application behavior to regress. As components land, continuously validate interactions: safe defaults cannot be altered by flags/env loading; metadata fallback cannot trigger source deletion; cache misses cannot poison successful identity; schema changes cannot erase hashes; request errors cannot become guessed destinations; copy recovery cannot remove originals.

### N. Rollback

Default copy is the first safety boundary. Reinstall an older package only if it explicitly supports the current catalog schema; keep the latest catalog/journal and verify compatibility before running it. An incompatible migration is forward-only: preserve the current catalog, including all post-migration imports, and continue with a compatible package or fix forward. An older package must reject that newer schema; no automatic downgrade, catalog merge, or lossless post-migration rollback is promised.

A pre-migration backup is a disaster-recovery point, not a lossless rollback after more imports. If the operator must restore it, first preserve a separate closed copy of the latest catalog and all photo files; never overwrite the sole current catalog. The restored catalog lacks every later import/cache/run record. Reconcile those later files manually before further moves or relying on deduplication; do not automatically replay old operation paths. If preserving complete history is required, use the compatible-package/fix-forward path instead of restoring the older backup. D4 requires pending work to be reconciled before migration/backup.

Source removal in move mode is intentionally destructive and is not undone by rolling back code. Preserve verified target bytes and operation history for recovery; do not promise automatic reverse movement or use bulk deletion. Use disposable copies for first move validation and maintain independent backups.

### PM-6. Approved Work Breakdown and Estimates

Each source-producing item includes focused tests, type/lint validation, and the shared source-documentation contract for file purpose and every new/changed type/callable, including private code and test helpers. Final user documentation is a separate required item.

| Key | Deliverable and acceptance | Immediate prerequisites |
| --- | --- | --- |
| W1 - [#3](https://github.com/toddysm/picture-classification/issues/3) | Package/configuration foundation: typed models, validated Click options, environment precedence, safe copy default, conflicting flags rejected; packaging/parser tests and the application-check workflow/required-check setup specified in PM-7. | None. |
| W2 - [#5](https://github.com/toddysm/picture-classification/issues/5) | Read and normalize metadata/build paths: verify local HEIC extraction; date/coordinate validation; all six fidelity paths, fallback, safe names, and filename-change reporting. | [#3](https://github.com/toddysm/picture-classification/issues/3). |
| W3 - [#4](https://github.com/toddysm/picture-classification/issues/4) | External catalog/cache/journal: path-independent hash/import history, integrity/schema checks, machine/run-scoped operation transactions, writer lock, exact/proximity matching, boundaries/ambiguity/no drift. | [#3](https://github.com/toddysm/picture-classification/issues/3). |
| W4 - [#6](https://github.com/toddysm/picture-classification/issues/6) | Geoapify resolver behind provider contract: normalize valid data/fallback, enforce cache detail compatibility, redact credentials, bound requests/retries, and report provider failures. | [#3](https://github.com/toddysm/picture-classification/issues/3), [#4](https://github.com/toddysm/picture-classification/issues/4). |
| W5 - [#7](https://github.com/toddysm/picture-classification/issues/7) | Plan and preview complete exports: hash-first classification, within-run state, offline/explicit-resolution previews, summaries, exit codes, and no transfer/import writes during previews. | [#3](https://github.com/toddysm/picture-classification/issues/3), [#5](https://github.com/toddysm/picture-classification/issues/5), [#4](https://github.com/toddysm/picture-classification/issues/4), [#6](https://github.com/toddysm/picture-classification/issues/6). |
| W6 - [#2](https://github.com/toddysm/picture-classification/issues/2) | Exact-copy/default and explicit move executor, duplicate routing, no overwrites, verified ordering, restart recovery, end-to-end CLI wiring. | [#3](https://github.com/toddysm/picture-classification/issues/3), [#5](https://github.com/toddysm/picture-classification/issues/5), [#4](https://github.com/toddysm/picture-classification/issues/4), [#7](https://github.com/toddysm/picture-classification/issues/7). |
| W7 - [#8](https://github.com/toddysm/picture-classification/issues/8) | Exactly one final user-documentation item: install, every option, privacy, formats/defaults, catalog portability, duplicates, errors/recovery, example output, and link/command consistency. | [#3](https://github.com/toddysm/picture-classification/issues/3), [#5](https://github.com/toddysm/picture-classification/issues/5), [#4](https://github.com/toddysm/picture-classification/issues/4), [#6](https://github.com/toddysm/picture-classification/issues/6), [#7](https://github.com/toddysm/picture-classification/issues/7), [#2](https://github.com/toddysm/picture-classification/issues/2). |

All seven items are filed as native children of the feature, with 18 immediate prerequisite links. The existing copy/move issue was reused. Preserve their original acceptance bodies; mutable ownership, approval, validation, and dependency state belong in designated state comments. The separate [design-publication item](https://github.com/toddysm/picture-classification/issues/9) publishes this document; it does not add another application implementation slice.

Preliminary human-equivalent engineer-hour ranges, including implementation, focused validation, and integration/release work:

| Component/item | Implementation | Tests/checks | Integration/release |
| --- | --- | --- | --- |
| CLI/models/package W1 | 4-6 | 2-4 | 1-2 |
| Metadata/paths W2 | 6-10 | 4-6 | 1-2 |
| Catalog/cache/journal W3 | 8-12 | 6-10 | 1-2 |
| Provider/resolver W4 | 4-6 | 3-5 | 1-2 |
| Planner/reporting W5 | 4-6 | 3-5 | 1-2 |
| Transfers/recovery W6 | 6-10 | 6-10 | 2-3 |
| User docs W7 | 3-5 | 1-2 | 1 |

These are low-confidence planning estimates, not delivery dates or assistant execution-time promises. Metadata time semantics and filesystem recovery are the main uncertainties; adjust after local probes of the approved support scope. No partner-team dependency or budget is assumed.

### PM-7. Validation and Continuous Integration

Every implementation item runs the smallest relevant pytest selectors, lint/type checks, and packaging checks where affected. Planned combined gate: `python -m ruff check src tests`, `python -m mypy src`, `python -m pytest`, and `python -m build`. These are future application checks, not commands that can pass before the package exists. Plain Markdown publication uses structural/link/command consistency checks rather than introducing a documentation framework.

**Owner and merge enforcement:** W1 ([#3](https://github.com/toddysm/picture-classification/issues/3)) owns the repository-defined GitHub Actions workflow as part of its existing package/tooling/code-validation obligation. It runs on pull requests and pushes to `main`, without a paths filter that can leave a required check absent. A stable aggregate check named `application-checks` requires successful lint, type, unit/integration, and package-build jobs for the runtime scope actually declared and tested in W1; failed, skipped, cancelled, or missing constituent checks are not success. Later items extend those existing checks with their focused tests; W7 checks documentation/command consistency as well.

`application-checks` must be required by the `main` branch rule before merging W1 or later implementation items. The future Build authorization must explicitly preview and authorize that repository-setting change; it is not performed by this documentation pull request. Confirm a successful real workflow run and active enforcement before W1 merges, and do not bypass the rule. If the repository cannot enforce it, stop for an operator decision rather than silently making it advisory. macOS-specific/private-HEIC validation remains local and separately recorded; hosted jobs use synthetic fixtures without credentials or personal photos.

Focused scenarios:

- Default/explicit copy retains sources and verifies fresh target bytes; explicit move removes only after verification/registration.
- Missing/invalid/conflicting dates and coordinates, signed western/southern coordinates, zero values, offset/no-offset original times, and ambiguous QuickTime-only dates.
- Every fidelity and parent fallback; house number without street; portable Unicode/reserved-name collisions.
- Known and same-run duplicates; repeated copy runs; identical/different-content target collisions; offline original archive.
- Exact and near cache matches at inside/outside radius boundaries; antimeridian/high-latitude distances; conflicting labels; insufficient cached detail; attempted fallback reuse; no new anchors from proximity hits.
- Ordinary dry run: zero requests, transfers, directory creation, or import records. Explicit resolution: cache writes only.
- Online consent: a default-no prompt precedes every invocation's first uncached request and any writes/transfers; decline, end-of-input, and noninteractive input produce exit 2 with exactly zero such effects. Cache-only and ordinary previews do not prompt.
- ExifTool capability/output checks distinguish unsupported flags/JSON shape from corrupt inputs or absent metadata and record the actually tested executable version.
- Provider authentication, malformed/oversized responses, timeout/5xx/429 retry counts, and secret redaction.
- Corrupt/newer catalog, writer contention, transaction failures, disk-full/hash mismatch, source edits, and failpoints before/after each transfer transition.
- Restart under copy after an interrupted move never deletes the source; foreign/unknown target ownership never authorizes cleanup.
- Completed journal rows remain diagnostic history, never replayed; newer-schema rollback is rejected and migrations cannot bypass pending recovery or the closed-backup prerequisite.

Unit tests use synthetic metadata/provider objects. Integration tests use temporary directories, byte fixtures, and SQLite databases. Validate the provided HEIC locally with ExifTool and a fake geocoder; never commit the private image or send its coordinates during assistant validation. Real provider smoke tests, if later authorized, use public nonpersonal example coordinates and are not required for routine tests.

GitHub-hosted continuous integration and the hosted Copilot review loop are selected. Run normal checks without skip markers or Actions suppression; keep local self-review and applicable validation. No repository-defined application/test workflow exists at publication time; GitHub registered a dynamic Copilot workflow for the hosted reviews. These documentation pull requests therefore do not claim a hosted application-test run or passing application checks. W1 owns adding and enforcing the application check under future Build authorization, not as an unrelated documentation-publication change.

### O. Approval, Publication, and Next Actions

1. Complete: the operator approved this full design, its catalog clarification, and the seven-item breakdown on 2026-12-04, then selected hosted validation.
2. Authorized publication: inventory [#10](https://github.com/toddysm/picture-classification/pull/10) is merged. For this design [#11](https://github.com/toddysm/picture-classification/pull/11), address every review comment, push the fixes, reply with the fixing commit and resolve each thread, then merge only after applicable validation/review gates pass, as explicitly authorized by the operator.
3. Before implementation: verify both publication pull requests are merged. Design approval alone is not a merged design artifact, and neither publication authorization permits application implementation.
4. Request specific Build authorization covering the concrete implementation branches, one pull request per work item, review-fix replies/resolutions, permitted merges, and safe cleanup. Do not start implementation on the strength of publication approval.
5. Before closing the feature: complete every required implementation item and the final user-documentation item, then merge the capability-inventory close-out that records verified implementation.

No partner/legal launch collaboration is needed for this personal utility, but provider attribution/terms and data-disclosure documentation are required.

### P. References

- [Feature requirements and clarifications](https://github.com/toddysm/picture-classification/issues/1).
- [Copy/move requirement](https://github.com/toddysm/picture-classification/issues/2).
- [Design and breakdown approval](https://github.com/toddysm/picture-classification/issues/1#issuecomment-7419851828).
- [Path-independent catalog clarification](https://github.com/toddysm/picture-classification/issues/4).
- [Design publication](https://github.com/toddysm/picture-classification/issues/9).
- [Approved duplicate routing](https://github.com/toddysm/picture-classification/issues/2#issuecomment-7331547763).
- [ExifTool](https://exiftool.org/), [command-line option documentation](https://exiftool.org/exiftool_pod.html), and [HEIC/QuickTime timestamp documentation](https://exiftool.org/TagNames/QuickTime.html).
- [Geoapify reverse-geocoding documentation](https://apidocs.geoapify.com/docs/geocoding/reverse-geocoding/).
- [Geoapify pricing and attribution conditions](https://www.geoapify.com/pricing/).
