# Ada Style check

Pull requests run Ada Style against the merge base with their target
branch. The job reports introduced findings in Git-tracked Ada sources
under `src`, `cli/src`, `tests` and `examples`. The profile covers line
layout, alignment, separators, contract-comment placement and selected
block gaps. It permits compact parameter and argument lists.

The [pull-request workflow](../../.github/workflows/ada-style.yml) pins the
checker in its own checkout and installs its hash-pinned Libadalang wheel
in a virtual environment. The separate workflow runs for PRs so a push
cannot produce a skipped Ada Style job. The branch-protection template
lists the job alongside the build check. Applying the template is a
separate repository settings change.

The [development guide](../development.md#ada-style-check) documents local
checks in the workflow's Docker image from a clone or linked worktree.
The host fetches the PR target, and the container mounts the Git common
directory at its original path so a linked worktree can find its metadata.
The guide also covers version updates. Ada sources, the library and CLI
interfaces, and consumer builds are unchanged. This check is for
contributions, so the user-facing changelog has no entry.

## Validation

The public Ada Style release's annotated tag resolved to the exact
checker commit pinned in the workflow. Both checkout steps use the
existing GitHub checkout pin. The `python:3.13-trixie` image was pulled
and tested on Linux AMD64. Debian 13.8 provided Git 2.47.3, and Python
3.13.18 created a working virtual environment. The image digest was
`sha256:c755b9da2bbf247d2ee0b9ea65436657f28b6e16fe086a8f5a3db99eea1d46de`.
Both Libadalang wheel hashes in the checked-out requirements matched the
published PyPI metadata. Installing the downloaded AMD64 wheel with
`--require-hashes` succeeded.

The full check on `d9245afbd7f9bb76664274da77677ee531de4fdc` parsed all
42 Ada files without errors and reported 13 `colon-alignment` findings
and one `arrow-alignment` finding. The two block-gap rules run only when
a base is supplied.

Local controls used the same pin and profile with `--base`. A change to
documentation checked no Ada files and exited 0. Prepending a comment
to `cli/src/archive_cli-filesystem.ads` shifted its five existing colon
findings but reported none and exited 0. A newly staged Ada unit with a
misaligned declaration group produced one `colon-alignment` finding and
exited 1.

The documented local commands ran on candidate
`0591d125c0d542812aa2b9e1505165a69106035b` in an ordinary clone and a
linked worktree with Git's default absolute metadata path. After the host
fetch, both AMD64 containers ran as the invoking user and installed the
hash-verified wheel from PyPI. Both resolved the same merge base,
`d9245afbd7f9bb76664274da77677ee531de4fdc`, and exited 0 with no
findings.

The complete local CI chain passed on the same candidate. In a fresh
detached AMD64 Trixie worktree, coverage ran before `build/` existed
and reported all ten production bodies. The launcher checks, ordinary
checks, 54 cross-UID staging cases and strict documentation build passed.
Ahven passed all 19 cases in both ordinary and coverage modes.

The workflow harnesses passed on AMD64 Ubuntu 24.04 with 13 Claude
review and 19 PR record tests. Independent review of the same candidate
found no actionable issues.

Co-Authored-By: gpt-6.2-sol <noreply@openai.com>
