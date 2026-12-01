# Go frontend corpus registration for CheckWash #671

This is a prospective source registration for the bounded Go frontend.
The tuning and reserve groups have separate owners. The sample is purposive
and describes these libraries only.

| Group | Preregistered repositories | Intended use |
|---|---|---|
| Tuning | `go-chi/chi`, `spf13/pflag` | Development and in-sample qualification |
| Prospective reserve | `fsnotify/fsnotify`, `go-logr/logr`, `go-playground/form`, `klauspost/cpuid` | Keep source, history and findings unopened pending eligibility review |

Record only repository identity, main language, license, default branch and
the branch target's full object ID. Freeze the newest 30 non-merge commits
with a parent reachable from each pin, comparing each to its first parent.
Apply the same window rule to both groups. A short history or an unavailable
pin is recorded as a shortfall without substitution.

Proposed eventual draw: two of the four reserve candidates, leaving two in
reserve. Use `corpus.holdout.draw` with the sorted eligible catalogue IDs and
the full lower-case merge commit SHA of this registration PR as the public
prior seed. Freeze the eligible frame before calculating the draw. Exclude
the tuning repositories permanently from this draw. If fewer than two
candidates qualify, record the shortfall and stop without replacement.

Before recording a held-out draw, reconcile earlier sweeps, field runs,
prior draws, external measurements and disclosures from people who shaped
the detector. Record who checked which evidence. Absence from one catalogue
does not establish that nobody inspected a diff. The intended comparison is
the raw block rate versus the same engine's tuning sample. Based on the
project's historical prior, the predicted held-out direction is higher.
Keep errors and analysed denominators separate. Stop at raw counters.

The official draw requires the qualifying pool, resolved seed, selected IDs
and pinned windows, and an identified Go-capable release engine. Its
`records/holdout/<date>/DRAW.json` must be merged before measurement.
The corpus maintainer merges PRs and authorizes each release repin.
See the [draw contract](../../holdout/README.md), [corpus contract](../../../SPEC.md)
and [repository instructions](../../../AGENTS.md).

## Metadata and review status

The source plan was committed as `3822bebee1e991620904f604a318c0c2aaf9cc2a`
before the metadata query. The [catalogue](../../../catalog/CATALOG.json)
holds the language, license, default branch and full head ID for each source.
These came from the GitHub repository and reference metadata. No tree, file,
commit message, parent chain or diff from a candidate was opened. The tuning
repository `spf13/pflag` is a fork of `ogier/pflag`. All four reserve entries
were non-forks in the metadata reviewed. Test paths and available window
sizes remain uninspected.

A December 2 search for these repository identifiers found no match in the
catalogue or records at corpus revision `86ffe156` or in the CheckWash
benchmark and documentation records examined. This search does not cover
all prior developers, sessions or external measurements. The four
`prior_exposure` entries therefore start as `unverified`. Record the
review and its scope for each source before marking it eligible. Newly
found exposure excludes that repository, even if the pin changes.

Run `python -m corpus holdout --wave wave3-go-reserve --verbose` to inspect
eligibility without reading candidate histories. This registration yields
two designated tuning sources, four reserve candidates and zero eligible
Go sources. Both waves start with `include: false`, so default corpus
operations skip them. No selection seed has been resolved, no draw has
been made and no engine has run on either group for this registration.
