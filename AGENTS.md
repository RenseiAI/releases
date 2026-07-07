# releases — RenseiAI/releases

Binary release host for the closed-source Rensei CLI tools. The working tree is
intentionally empty (README only); artifacts live in GitHub Releases, published
by `rensei-tui`'s release workflow (GoReleaser on a `v*` tag).

## Iron rules

- Nothing is committed here by hand — releases arrive via CI from the shipping
  repo. To change what ships, change `rensei-tui/.goreleaser.yaml`.
- Never create a release tag from a branch name (`$GITHUB_REF_NAME` on
  workflow_dispatch names the branch and blocks future dispatches with a 422)
  -> instead: `gh release create v<X> --target <sha>`.
- Version numbers increment by the smallest step from the latest existing tag —
  check `gh release list --limit 3` first; never leap.
