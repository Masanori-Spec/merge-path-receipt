# MergePathReceipt

[配布ZIPをダウンロード](./MergePathReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline audit of Git's path-limited history membership and minimum common profile migration.** MIT · Python 3.10+ standard library · no repository edits, network or hosted service. Optional bounded, read-only local Git metadata capture.

日本語（配布ZIP内: `README.ja.md`） · Primary sources and validation（配布ZIP内: `VALIDATION.md`）

## Why

A commit that changed a particular file can disappear from a path-limited Git history. Default simplification can walk only one TREESAME parent of a merge and never visit the other side. A commit visited on a path may still be hidden because its projected tree matches another parent. Changing to --full-history may reveal a discarded branch but also surface merges that did not change the first parent's version. --show-pulls can surface first-introducing merge commits without reopening all pruned branches.

This tool distinguishes visible, walked-hidden, pruned, and outside-tip commits; compares old and candidate path/tip/profile queries; and chooses the smallest common profile change among explicitly permitted modes while maintaining protected membership/trace states. It works on declared commit parent order plus file mode/blob equality, not commit messages or contents. It neither changes history nor decides which commit represents the cause of a business change.

## Quick start

    python merge_path.py plan examples/pull-merge/contract.json --output reviewed.json > receipt.json
    python merge_path.py check examples/pull-merge/contract.json reviewed.json > checked.json

In the synthetic pull-merge example, merge M retains the path state of its second parent B but differs from the first. Default mode follows B and omits M. --show-pulls displays M without reopening unrelated branches. In the pruned-branch example, --full-history can make the discarded side's B visible, but also makes merge M visible under this profile; the contract explicitly allows M to change.

Return code 0 ready (including no-op), 2 hold (no authorized common profile satisfies all constraints), 1 invalid input/capture/IO/proposal. Hold creates no proposal; reviewed mode is diagnostic only. Use a new output filename: --output exclusively creates; redirection itself may overwrite a pre-existing file. Check re-derives the exact deterministic plan and verifies the contract hash. No Git command from the proposal is automatically executed.

## Input graph

See the examples for full contracts. A graph contains:

    {
      "paths":["data/a.txt"],
      "commits":[
        {"id":"R","parents":[],"files":{"data/a.txt":null}},
        {"id":"A","parents":["R"],"files":{"data/a.txt":{"mode":"100644","blob":"one"}}}
      ]
    }

Commit IDs and blob tokens are stable symbolic IDs or actual object IDs, not guessed content. Parent list is ordered exactly as the commit object's parents, and all parents appear earlier. Root has no parent; multiple roots and up to four parents are supported. Each commit lists every modeled path, either null (absent) or regular file mode 100644/100755 and blob token. Equal blob tokens must mean equal file content; mode differences and absence are significant. Up to 8 non-overlapping literal paths and 64 ancestor-complete commits. Paths use simple ASCII alphanumeric-starting components with dot/underscore/hyphen, no glob, pathspec magic, directory path, hidden component or prefix overlap.

Contract structure:

    {
      "graph":{...},
      "old_profile":"pulls",
      "candidate_profile":"default",
      "allowed_profiles":["pulls","full"],
      "scenarios":[{
        "id":"release",
        "old":{"tip":"M","paths":["data/a.txt"]},
        "candidate":{"tip":"M","paths":["data/a.txt"]},
        "restore":{"M":"visible"},
        "free":[],
        "protect_trace":[]
      }]
    }

Global old/candidate mode applies to every scenario; old and candidate endpoints can differ in tip or paths. The changed plan uses **one** reviewed mode for every candidate query. Candidate mode is always allowed; only listed alternatives are eligible. Multiple paths are a single OR-filter; tree state equality requires equality at all selected paths.

- Restore selected commit's old visible membership (visible) or its old four-state trace classification (trace). IDs can be anywhere in graph, so outside-tip changes can veto.
- Free explicitly allows a commit to change.
- protect_trace preserves the candidate's four-state classification rather than only visibility. All remaining unselected IDs preserve candidate visibility. These policies must be disjoint and refer to modeled commit IDs. At least one restore across scenarios. Trace means status category, not exact list of traversal edges.
- 1..6 scenarios, input ≤1 MB, max 4 parent IDs, unique ASCII identifiers and no duplicate JSON keys/unrecognized fields.

## Profiles

All flags are for plain membership-only, literal-path, single-tip rev-list without --parents/--children/--graph or parent rewriting.

| Profile | Flags | Walk | Inclusion |
|---|---|---|---|
| default | none | one first TREESAME parent at a merge if available; otherwise all | non-TREESAME relative to every parent |
| pulls | --show-pulls | same as default | default plus merge different from first, equal to later parent |
| full | --full-history | all | ordinary changes; merge omitted only if equal to **all** parents |
| sparse | --sparse | default walk | all walked |
| full-sparse | --full-history --sparse | all | all walked |
| first | --first-parent | only first-parent chain | differences from first parent |
| first-sparse | --first-parent --sparse | only first-parent chain | all walked |
| full-pulls | --full-history --show-pulls | all | full plus pull rule (redundant in this bounded non-rewriting profile) |

Root compares with an empty projected tree. If selected path states equal all relevant parents under the profile, commit is hidden unless sparse. Distinguish default merge behavior (any TREESAME parent prunes other branches) from full history without parent rewriting (a merge differing from at least one parent is included). The manual's example P/Q and native probes support this distinction.

Receipt gives every commit's projected per-parent TREESAME evidence, followed/skipped original parent IDs and inclusion reason. A pruned commit includes cut edges whose skipped parent's unrestricted ancestry contains it; these are evidence of possible cut paths, not a unique reason or causal proof. Visible/walked lists are in input graph order **for deterministic review only**, not Git log order or rewritten parent graph.

Selection tests every allowed mode. Cost minimizes symmetric flag additions/removals relative to candidate, then total changed visible membership cells across all scenarios, then documented profile order. On hold minimize number of policy violations before these costs. Only mode flags can be changed; no tip, paths, parent order, files or commits rewritten.

## Optional real metadata capture

For a trusted local **non-shallow** repository on Linux with /usr/bin/git installed, supply a capture request with one to six exact full commit object IDs and literal regular-file paths:

    {"tips":["<40 or 64 lowercase hex commit id>"],"paths":["data/a.txt"]}

    python merge_path.py capture /path/to/repo request.json > graph.json

Paste graph.json into graph in the contract. Use full commit IDs (not branch names, rev ranges, abbreviated IDs or options); the scanner captures the complete union of their ancestors and their requested file states, or refuses if >64 commits. It uses fixed read-only rev-list/cat-file -t/ls-tree/rev-parse with literal paths, sanitized environment, no replacement objects / no lazy fetch or network protocol. It captures only commit IDs, ordered parent IDs, path modes and blob IDs, not blob content, commit message, author or credentials. A directory, symlink, submodule or unsupported file mode at any requested path is refused. The scanner requires SHA-1 or SHA-256 Git repository format. No repository data is written by this CLI. A trusted repository's local configuration is still read by Git; use only your reviewed local repo. The app never invokes a user-provided shell command. Captured object identifiers and paths may still be sensitive, so keep output private as appropriate.

The example captured-graph/captured-contract files were obtained from actual isolated synthetic bare repositories; they are not a repository archive. The fixture harness recreates those repositories. For an actual ready query, apply its flags yourself to the same captured graph/tip and literal paths:

    git --literal-pathspecs rev-list --show-pulls FULL_COMMIT_ID -- data/a.txt

Substitute flags/profile and exact tip from proposal, not blind copying for a different repo.

## Reproduce tests

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Native harness requires installed Git at /usr/local/bin/git by default (MERGEPATH_TEST_GIT=/usr/bin/git for the second tested version); capture always uses /usr/bin/git. Move examples aside in a fresh copy before regenerating. Independent parent-edge closure and mode scoring, dense synthetic graphs, actual bare Git history construction and plain rev-list membership/walk evidence, actual CLI metadata acquisition and plan/check, input/output refusal tests. No user repository tested.

## Limits

No path rename-following, glob/prefix pathspecs, tree directories, symlinks/submodules, shallow/graft/replacement histories, revision ranges/exclusions, tags/decoration, --simplify-merges, parent rewriting, cherry-pick equivalence, date filters, commit ordering or merge patch/diff interpretation. Complete literal file-state snapshots must be truthful. Git's default path history is not a complete change log; visibility is not proof of authorship, responsibility, semantic content or causal change. Only synthetic tests on the listed Git versions are claimed.
