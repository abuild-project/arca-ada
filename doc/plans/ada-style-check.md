# Ada Style check

Status: In progress.

Base revision: `d9245afbd7f9bb76664274da77677ee531de4fdc`.

## Decisions on 2026-12-23

- Compare the PR head with the merge base using the Arca profile. Report
  introduced findings and leave existing Ada sources as they are.
- Keep compact parameter and argument lists available. Check alignment
  and clear block boundaries according to the Arca profile.
- Run the check in a dedicated pull-request workflow, with the Ada Style
  commit pin in that workflow and Libadalang hashes in the checker's
  requirements. Push validation remains the responsibility of the
  existing build workflow.
- List `Ada Style` in the branch-protection template. Applying the template
  requires separate maintainer authorization after the workflow merges.

## Implementation and acceptance

1. Add the Arca profile, the pull-request job and matching contributor
   instructions. Keep the library and CLI source and release scope intact.
2. Measure the baseline with the full-tree checker. Check that a
   documentation-only change and a comment-only change to a file with an
   existing finding are clean, and that a new misaligned declaration
   group fails with `colon-alignment`.
3. Validate the candidate through the local Trixie CI chain and independent
   review. Confirm that GitHub runs the Ada Style job on the draft PR.
