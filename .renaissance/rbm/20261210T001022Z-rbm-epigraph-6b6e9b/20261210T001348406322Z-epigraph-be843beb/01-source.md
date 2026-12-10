# Source identity

- source_kind: local-git, corroborated by a connector read of the same commit
- not_a_clone: this run did not clone the repository. The checkout was already present. The connector read is not a clone.
- owner/repo: jedisherpa/epigraph
- requested_ref: none. The dispatch names the repository. The verified ref is the default branch tip.
- resolved_commit: `bce078057c4e9cdee1499531249c3a94d969eb87`
- resolved_tree: `904250b1e8cc8670b3767267529b7c74bca34e13`
- default_branch: main
- connector_tree: `get_git_tree` of that commit, `truncated: false`
- local_HEAD_equals_connector_main: yes, both `bce078057c4e9cdee1499531249c3a94d969eb87`
- dirty_at_inspection: no. `git -c core.fsmonitor=false status --porcelain=v1 --untracked-files=all` was empty, and `git diff --stat HEAD` was empty, before this run created `.renaissance/`.
- tracked_files: 122 (`git ls-files`)
- later_dirt: this run's ledger directory only. It is not a pre-existing product edit.

## Binding statement

G1 binds the research to commit `bce078057c4e9cdee1499531249c3a94d969eb87` on `jedisherpa/epigraph`. The inventory fingerprint in `02-inventory.json` is not this commit. The helper field `git_ref_verified` is hardcoded false inside `inventory.py`; it does not undo the git checks in this page.

## Remote URL

The local `origin` host is github.com and the path is `jedisherpa/epigraph`. The credential portion of the remote URL is omitted.
