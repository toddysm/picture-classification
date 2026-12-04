# Project State

Capability inventory captured on 2026-12-04 from the default branch at
`fd115254552a2a58dc160985a61a63a25562138ba843d5a20bb51453df3c17e1`
and the open tracking issues. This initial inventory is under review; it is
not canonical on the default branch until its bootstrap pull request is merged.

The repository currently contains only its introductory [README](../README.md)
and Python [ignore rules](../.gitignore). No application source, package
manifest, tests, release, or application/test workflow exists. Tracking is
issues-only because no GitHub Project is configured.

## Implemented

None. Design approval is not implementation or release evidence.

| Capability | Feature slug | Tracking issue | PRD doc | Docs (arch/dev) | Docs (user) | Landed |
| --- | --- | --- | --- | --- | --- | --- |

## In progress

No application capability is being implemented. Documentation publication is
in progress under [#9](https://github.com/toddysm/picture-classification/issues/9);
the approved design and this inventory are being published in separate
ready-for-review pull requests. Neither merge nor application implementation
is authorized by that publication work.

| Capability | Feature slug | Tracking issue | PRD doc | Docs |
| --- | --- | --- | --- | --- |

## Planned

| Capability | Feature slug | Tracking issue | PRD doc |
| --- | --- | --- | --- |
| Organize phone photos by capture date and location, with byte-identical copy by default, opt-in move, content-hash deduplication, and an external location cache/catalog. | `photo-organizer` | [#1](https://github.com/toddysm/picture-classification/issues/1) | [Approved design publication, not yet merged](https://github.com/toddysm/picture-classification/issues/9) |

The operator approved the full design, path-independent catalog clarification,
and seven-item delivery breakdown on 2026-12-04. The
[approval checkpoint](https://github.com/toddysm/picture-classification/issues/1#issuecomment-7419851828)
records that scope. Hosted validation is selected; the implementation items
remain unclaimed and require a separately authorized build.

The eventual design document will be published at
`docs/architecture/requirements/photo-organizer.md`. Until that publication
merges, the linked design issue and approval checkpoint distinguish approved
intent from delivered documentation.

## Deferred / Won't do

No deferred capability has been filed. Initial design non-goals are not
implemented features or an inferred follow-up backlog.

| Capability | Feature slug | Tracking issue | Reason |
| --- | --- | --- | --- |

## Known gaps & debt

| Gap | Notes |
| --- | --- |
| Application not implemented | The [package/command foundation](https://github.com/toddysm/picture-classification/issues/3) and its dependent items are open; no application behavior or platform support has been certified. |
| No hosted test workflow yet | Hosted mode is selected, but no repository-defined application/test workflow exists. GitHub's dynamically registered Copilot review workflow is separate from application validation. Automated application checks belong to the subsequently authorized implementation work; this documentation-only bootstrap does not add a test workflow or claim a passing application-test run. |
| User documentation pending | The required [user-documentation item](https://github.com/toddysm/picture-classification/issues/8) is open. The introductory README is not a completed installation or usage guide. |
| Embedded metadata validation pending | The [metadata/path item](https://github.com/toddysm/picture-classification/issues/5) must validate embedded HEIC metadata locally. Preliminary indexed metadata inspection is not proof of parser support. |
| Publication and build gates remain | The bootstrap and design pull requests must be reviewed and explicitly authorized for merge. Application implementation and final inventory close-out remain separate gates. |
