# AGENTS.md

1. `src/GIB2A/main.lua` is a validated functional reference.
2. Before changing `main.lua`, create an exact timestamped archive.
3. Calculate SHA-256 before and after any intervention.
4. Never change the validated version without explicit authorization.
5. Keep `storage.read()` and `storage.write()` keys in exactly the same order.
6. Keep the same number of read and write keys.
7. Never reintroduce PERF DEBUG into the public version.
8. Build archives only with `tools/build_release.py`.
9. Verify the extracted `main.lua` hash from every ZIP.
10. Never push or publish without explicit authorization.
11. Never track `archive/` or `release/`.
12. Never invent ECU compatibility.
13. Never invent an ETHOS Suite manifest.
14. Never automatically reformat the validated Lua file.
15. Report every anomaly before correcting it.

## PROJECT
GIB2A public publication repository

## ROLE
Validated release/publication source.

## DEFAULT MODE
READ ONLY

## WRITE AUTHORIZATION
Repository files may be modified only when the current task explicitly authorizes release preparation or publication work in this repository. Authorization applies only to the requested scope.

## PUBLICATION SAFETY
Never automatically:
- Import development changes or synchronize another working tree
- Change WIDGET_VERSION
- Change package identity or release metadata
- Commit or push
- Create or modify tags
- Create a GitHub release
- Change Git remotes

Before publication work:
1. Identify the validated source/version.
2. Inspect repository status.
3. Inspect the intended diff.
4. Verify package/release metadata.
5. Perform only explicitly authorized Git operations.

Do not commit, push, tag, create a release, or modify Git remotes unless the current user task explicitly authorizes that specific Git/publication action. Do not alter Git history.

## VALIDATION DISCIPLINE
Local inspection and ETHOS/radio validation are distinct.
Never claim ETHOS or radio validation unless real target evidence exists.

## SCOPE
Instructions in this file apply to this repository.
Do not reference external machine-specific paths.
