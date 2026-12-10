# Evidence index — 20261210T001348406322Z-epigraph-be843beb

| id | claim | label | source | notes |
| --- | --- | --- | --- | --- |
| E-001 | Repository is public jedisherpa/epigraph, default branch main, license null | SUPPORTED | connector get_repository | retrieved this run |
| E-002 | HEAD equals origin/main equals bce078057c4e9cdee1499531249c3a94d969eb87 | SUPPORTED | local git rev-parse and list_commits | clean porcelain before ledger writes |
| E-003 | GitHub tree for that commit is not truncated and has 122 blobs matching git ls-files | SUPPORTED | get_git_tree; git ls-files | |
| E-004 | Inventory coverage complete_with_declared_exclusions, 119 files, 0 errors | SUPPORTED | 02-inventory.json | fingerprint is not a commit |
| E-005 | Home view initial state is the record | SUPPORTED | src/routes/index.tsx | |
| E-006 | Player requests /fifth.mp3 and /song.mp3 | SUPPORTED | src/components/record.tsx | |
| E-007 | Both mp3 paths are gitignored and absent on disk and in the commit tree | SUPPORTED | .gitignore; directory listing; get_git_tree | |
| E-008 | Ten theorem modules are registered and carry formula and body text | SUPPORTED | src/viz/theorems/index.ts and module meta | draw math NOT_TESTED |
| E-009 | Studio mounts those theorems plus four scenes | SUPPORTED | src/components/studio.tsx; src/components/stage.tsx | |
| E-010 | drawRecord does not import or call drawTheorem | SUPPORTED | src/viz/record.ts imports and body | |
| E-011 | Second commit message says the second piece is on the same geometry | SUPPORTED | git log / list_commits | intent vs E-010 is open |
| E-012 | Document description names four studio scenes and omits the record | CONTRADICTED | src/routes/__root.tsx vs src/routes/index.tsx | sources disagree |
| E-013 | AuthProvider is a passthrough and views do not import db or P2PRoom | SUPPORTED | src/lib/auth/provider.tsx; import search | scaffold remains in tree |
| E-014 | npm test script does not list src/viz | SUPPORTED | package.json | tests NOT_RUN |
| E-015 | Audio playback, canvas runtime, and theorem correctness | NOT_TESTED | no product script, no browser | cost guardrail |
| E-016 | No README, docs/, or LICENSE in the tree | SUPPORTED | vision walk; connector license null | |
| E-017 | Package name is app-builder-workspace; visible title is Epigraph | SUPPORTED | package.json; src/lib/og/site.json; studio header | |
| E-018 | AGENTS.md is an app-builder sandbox contract | SUPPORTED | AGENTS.md opening | not treated as product vision |
| E-019 | Human attestation of the AIM | UNKNOWN | 12-aim.md | agent does not ratify |
