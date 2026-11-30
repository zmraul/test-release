---
myst:
  html_meta:
    description: "Test Release revision 20 release notes."
---

<!--
AUTOPILOT STATUS: BLOCKED
Scope: components file .github/release-notes/components.txt (exhaustive): Test Release | zmraul/test-release. No inline list.
Range: rev14 (ec6d9da) .. rev20 (5fa43d6, peeled), branch main, 5 commits, non-empty, from is ancestor. Title revision 20 pinned by the request. Auto-sort off; no exclusions.
Blockers:
- Compatibility: rev19 and rev20 both peel to 5fa43d6 (a pair), but the mapping to ubuntu@22.04 / ubuntu@24.04 is unverified. The row lists both revisions for both bases.
- docs check: docs/ has no Makefile, so make spelling/linkcheck could not be run.
TODO: Verify which of revision 19 and 20 corresponds to each base in the Compatibility table.
TODO: Run the docs spelling and link checks once docs tooling is available.
TODO: Review category placement (builder labels only: "test: integration..." is in Features; "update workflow" and "switch token" are in Bug fixes) and approve the text.
Not published; human review required.
-->

(reference-release-notes-revision-20)=
# Revision 20

Revision 20 of Test Release adds base support and integration with the release-notes builder, fixes the release workflow and token handling, and updates the promote-by-revision process.

[Charmhub](https://charmhub.io/test-release)

## Features

This release includes the following features:

* adds base ([PR #18](https://github.com/zmraul/test-release/pull/18)) ([0838176](https://github.com/zmraul/test-release/commit/0838176c2d6fe829b39ddb2def1362885cb0f80e))
* test: integration with release-notes-builder ([PR #19](https://github.com/zmraul/test-release/pull/19)) ([d9e7750](https://github.com/zmraul/test-release/commit/d9e77500c942c3bb2e3133e7a6331ab7f818f2c6))

## Bug fixes

This release includes the following bug fixes:

* update workflow ([PR #20](https://github.com/zmraul/test-release/pull/20)) ([fdb85d4](https://github.com/zmraul/test-release/commit/fdb85d477a073c8a19f00f43328dc789782ac946))
* switch token ([PR #21](https://github.com/zmraul/test-release/pull/21)) ([a556425](https://github.com/zmraul/test-release/commit/a5564258d518b6559b7baaeb8971f667d6da59e2))

## Other improvements

This release includes the following other improvements:

* \[[DPE-11554](https://warthogs.atlassian.net/browse/DPE-11554)\] update promote by revision ([PR #22](https://github.com/zmraul/test-release/pull/22)) ([5fa43d6](https://github.com/zmraul/test-release/commit/5fa43d65d58f0f7616e07dd52a266e2039f71486))

## Compatibility

This release is compatible with the following platforms:

| Charm | Revision | Hardware architecture | Base |
| :--- | :--- | :--- | :--- |
| Test Release | 19, 20 | AMD64 | ubuntu@22.04, ubuntu@24.04 |

