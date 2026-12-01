# Go reserve exposure review, 2026-12-02

The Codex review checked retained CheckWash development and measurement records
for the identities of the four prospective reserve sources. The search used
only records held by the project. No candidate repository was opened.

| Repository | Public revision | Record paths searched through that revision | Commits touching those paths |
|---|---|---|---:|
| CheckWash | [f4829bd5](https://github.com/taipei49314/checkwash/commit/f4829bd5ec3581ddd533d323a9d45563666682a2) | `benchmarks/`, `docs/`, `STATE.md`, `DECISIONS*.md` | 1,426 |
| CheckWash Corpus | [86ffe156](https://github.com/taipei49314/checkwash-corpus/commit/86ffe1560d72356f6e59a032d1c84c061753c06a) | `catalog/`, `records/`, `adjudication/`, `docs/`, `REPORT.md` | 21 |
| CheckWash Prove | [582f1339](https://github.com/taipei49314/checkwash-prove/commit/582f1339ea48f4db48b4414648ca21316aeb0713) | `README.md`, `CHANGELOG.md`, `THREATMODEL.md` | 7 |

Two internal project record sets and one local research history were also
checked. Their selected paths covered 17, 2,772 and 275 commits respectively.
An additional search covered 36 retained run-parameter, selection and driver
files in eight local sweep directories. Counts in the table come from
`git rev-list --count <tip> -- <paths>` in full clones. They count commits
touching the selected paths and have no relationship to the proposed sample
of 30 candidate commits per repository.

The history search used `git log --full-history -m --no-renames --no-ext-diff
--no-textconv -G <pattern> <tip> -- <paths>` to find added or removed lines.
In the histories, it checked the four registered owner/repository strings,
the pinned head IDs and distinctive spellings such as `fsnotify`, `logr`,
`go-form` and `cpuid`. The local sweep files were searched for the four
owner/repository strings. No matching record was found. The generic word
`form` alone cannot identify a repository. Separate retained tip checks
also found no matching owner/repository identifiers.

| Reserve candidate | Retained records | Prior human or external exposure | Catalogue disposition |
|---|---|---|---|
| `fsnotify/fsnotify` | No matching record found | Unconfirmed | Unverified |
| `go-logr/logr` | No matching record found | Unconfirmed | Unverified |
| `go-playground/form` | No matching record found | Unconfirmed | Unverified |
| `klauspost/cpuid` | No matching record found | Unconfirmed | Unverified |

These checks cover the named histories and surviving local files. They cannot
recover deleted working directories, unrecorded outside runs, private
conversations or an earlier inspection by a person who shaped the detector.
People with knowledge of that work must record any previous use of each
source for development or measurement and identify the scope of their
disclosure. Known exposure excludes the repository across pins. An unresolved
source remains outside the eligible pool.

The eligible Go count is zero at this revision. A human merger can combine
the disclosures and all four final dispositions in this PR or in a later
frame PR. The seed becomes knowable when the final audited frame lands on
`main`. The [draw contract](../../holdout/README.md) then requires a
Go-capable released engine and a merged draw before measurement.
