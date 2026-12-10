# Preflight

- retrieval_utc: 2026-12-10, before the local clock check at 2026-12-10T00:13:11Z
- access_method: authenticated GitHub read (`get_repository`, `list_commits` on `main`, `get_git_tree` of the resolved commit) plus read-only local git inspection
- normalizer: `scripts/normalize_target.py jedisherpa/epigraph` returned kind `github`, full_name `jedisherpa/epigraph`, url `https://github.com/jedisherpa/epigraph`, with the helper's own `access_verified: false` and `ref_verified: false`. Those flags mean the normalizer does not prove access. Access was checked separately below.

## Connector result

| Field | Value |
| --- | --- |
| full_name | jedisherpa/epigraph |
| visibility | public |
| default_branch | main |
| description | Interactive relational geometry: theorem drawings and a single-frame piece timed to music. |
| license | null |
| language (GitHub) | TypeScript |
| created_at | 2026-10-14T04:29:17Z |
| pushed_at | 2026-10-14T04:33:20Z |
| open_issues_count | 0 |
| has_discussions | false |
| archived | false |
| private | false |

The connector returned the repository object. This was not a 404. No neighboring repository was substituted.

## Local checkout

| Check | Result |
| --- | --- |
| path | `/workspace` |
| HEAD | `bce078057c4e9cdee1499531249c3a94d969eb87` |
| origin/main | `bce078057c4e9cdee1499531249c3a94d969eb87` |
| branch at inspection | `renaissance/rbm/20261210T001022Z-rbm-epigraph-6b6e9b` |
| porcelain before ledger writes | empty |
| commits on the branch vs main | none; merge-base equals HEAD |

HEAD matches the first commit returned for `main`. That commit message is `Add a second piece, Echoes of the Fifth, on the same geometry.` Parent is `39edbfda179a907d24d57aa0144f2c368bd17a96`, message `Publish Epigraph, the relational-geometry studio and the leverage record.` Both commits are unsigned (`verification.reason: unsigned`).

## Skill bytes

`PACKAGE_MANIFEST.json` at the pinned tree lists `SKILL.md` sha256 `9964141ec0302ca74062b2e16f4c2a05831f889cc71c06d57d355d3cf9bbcf52`, which matches the dispatch prefix `9964141ec030`. The five helper scripts used here were hash-checked against that manifest before execution and matched. An unauthenticated clone of `renaissance-skills` returned 404; the skill files were read through the authenticated connector, not by cloning into this repository.

## Blockers

None for read access. Runtime behavior of the app was not exercised (see later NOT_TESTED claims).
