# Project State

Capability inventory updated on 2026-12-07 (UTC). The initial inventory was merged
through [#10](https://github.com/toddysm/picture-classification/pull/10).
The approved design and its inventory reconciliation were merged through
[#11](https://github.com/toddysm/picture-classification/pull/11) on 2026-12-07 (UTC)
at [4490b23](https://github.com/toddysm/picture-classification/commit/4490b2311f1379033898e5970292d7de8c72861defe6fc630a2c6d7fc196bb4a).

The repository contains its introductory [README](../README.md),
Python [ignore rules](../.gitignore), and the approved
[requirements and engineering design](architecture/requirements/photo-organizer.md).
No application source, package
manifest, tests, release, or application/test workflow exists. Tracking is
issues-only because no GitHub Project is configured.

## Implemented

None. Design approval is not implementation or release evidence.

| Capability | Feature slug | Tracking issue | PRD doc | Docs (arch/dev) | Docs (user) | Landed |
| --- | --- | --- | --- | --- | --- | --- |

## In progress

No application capability is being implemented. Design publication
[#9](https://github.com/toddysm/picture-classification/issues/9) is complete and
closed following the merge of
[#11](https://github.com/toddysm/picture-classification/pull/11).
Documentation delivery does not authorize application implementation.

The open feature [#1](https://github.com/toddysm/picture-classification/issues/1)
retains its seven required implementation/documentation items.
Resumable state and checkpoint references live in the existing
[feature ledger](https://github.com/toddysm/picture-classification/issues/1#issuecomment-7300826879)
and [publication ledger](https://github.com/toddysm/picture-classification/issues/9#issuecomment-7420059792);
historical issue-body snapshots are not the current state.

| Capability | Feature slug | Tracking issue | PRD doc | Docs |
| --- | --- | --- | --- | --- |

## Planned

| Capability | Feature slug | Tracking issue | PRD doc |
| --- | --- | --- | --- |
| Organize phone photos by capture date and location, with byte-identical copy by default, opt-in move, content-hash deduplication, and an external location cache/catalog. | `photo-organizer` | [#1](https://github.com/toddysm/picture-classification/issues/1) | [Approved requirements and design](architecture/requirements/photo-organizer.md) |

The operator approved the full design, path-independent catalog clarification,
and seven-item delivery breakdown on 2026-12-04. The
[approval checkpoint](https://github.com/toddysm/picture-classification/issues/1#issuecomment-7419851828)
records that scope. Hosted validation is selected; the implementation items
remain unclaimed and require a separately authorized build.

The [design document](architecture/requirements/photo-organizer.md) records
the reviewed safety, privacy, output, rollback, and validation details.
Its presence is documentation delivery, not proof of application behavior,
successful application tests, or certified platform support.

## Deferred / Won't do

No deferred capability has been filed. Initial design non-goals are not
implemented features or an inferred follow-up backlog.

| Capability | Feature slug | Tracking issue | Reason |
| --- | --- | --- | --- |

## Known gaps & debt

| Gap | Notes |
| --- | --- |
| Application not implemented | The [package/command foundation](https://github.com/toddysm/picture-classification/issues/3) and its dependent items are open; no application behavior or platform support has been certified. |
| No hosted test workflow yet | Hosted mode is selected, but no repository-defined application/test workflow exists. GitHub's dynamically registered Copilot review workflow is separate from application validation. [W1](https://github.com/toddysm/picture-classification/issues/3) owns the application workflow and required `application-checks` setup under future Build authorization; this documentation publication does not configure it or claim a passing application-test run. |
| User documentation pending | The required [user-documentation item](https://github.com/toddysm/picture-classification/issues/8) is open. The introductory README is not a completed installation or usage guide. |
| Embedded metadata validation pending | The [metadata/path item](https://github.com/toddysm/picture-classification/issues/5) must validate embedded HEIC metadata locally. Preliminary indexed metadata inspection is not proof of parser support. |
| Application build and close-out gates remain | Documentation merges do not authorize application implementation. A concrete Build authorization, passing required application checks, completion of all required delivery items, and the final inventory close-out remain separate gates. |
