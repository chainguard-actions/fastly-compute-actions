<!-- markdownlint-disable -->

# Hardening Report: fastly--compute-actions/v14

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fastly--compute-actions/v14** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite action's steps reference actions by a mutable tag instead of a full 40-character commit SHA: 'uses: fastly/compute-actions/setup@v14', 'uses: fastly/compute-actions/build@v14', 'uses: fastly/compute-actions/deploy@v14'. Whoever controls the tag can move it to different code. Pin each reference to a commit SHA.

Locations:

- `action.yml:46`
- `action.yml:53`
- `action.yml:59`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

I pinned the three steps in action.yml that used fastly/compute-actions/{setup,build,deploy}@v14. They now point to commit a25cf83ef5c19ef7d86f1eebffcd8f6c02ddc786 with a '# v14' comment. I looked up that SHA with lookup_action_sha and it matches upstream_commit. I also pinned the setup@v14 reference in preview/action.yml to the same commit, which the finding didn't list. preview/action.yml also puts ${{ }} expressions, including the Fastly API token, directly into its run: commands. That is a script-injection risk the finding didn't cover, and I left it unchanged.

