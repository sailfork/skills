# sailfork CLI reference

Flags: `sailfork <command> --help`, `sailfork schema <command>` for its JSON output, `sailfork commands --json` for
every command. `sf` is the same binary; for `pr` commands `N` defaults to the current branch's pull request.

## Basics

- Every command: `-R OWNER/REPO` (env `SAILFORK_REPO`), `--host URL`, `--json[=a,b]`, `--jq EXPR`, `-r`,
  `--format table|tsv|json|ndjson`, `--summary`, `--no-color`; agent output stops at 64 KiB (`--max-bytes 0`).
- Exit codes: 0 ok, 1 failed, 2 usage, 3 signed out, 4 not found, 5 forbidden, 6 conflict, 7 network, 8 rejected
  input, 9 retry later, 10 precondition, 11 held for a person, 12 pending or timed out. `sandbox exec`, `worktree
  test` and `repo test` exit with the command's own code. Under `--json` a failure is one stderr object with `code`,
  `hint` and `retryable`.
- `sailfork api PATH` (`-X`, `-f`, `-F`, `--input`, `--paginate`) reaches any REST route without a command.
- `sailfork batch` runs one command per line (MCP `batch`: one tool call per item), eight at a time, results in
  order; not atomic, and a long call holds the batch.

## Refusals and what to do

Retrying the same call, or another route to the same change, never works for these.

| Answer | Meaning | Do |
| --- | --- | --- |
| exit 11, 202 `HELD FOR A PERSON` | A merge, preview or `ask` write waits for a person | Tell the user, with `approvalUrl` when the answer has one. A merge or preview: `wait held ID`, and run it again on 0. A worktree write: the approval applies it, so wait and never send it again |
| 403 `held_declined` | A person declined it; holds 24 hours on every head | Tell the user |
| 403 `bypass_needs_person` | Merging past the queue or a code owner | Only a person in the browser |
| 403 `agent_policy` | The org set agents read-only or stopped, or the token is older than its limit | Tell the user |
| 402 `agent_change_cap` | The org's monthly agent change cap | Tell the user |
| 403 `insufficient_scope` | The token lacks the scope (over MCP: the person did not tick it) | Ask for a token or connection with it |
| "needs a browser session" | Approving held requests, agent controls, merging past the queue, transfers, account deletion | A person does it |
| 409 merge rules not met | Lists every unmet rule: approvals, threads, a required check, owners, a held write | Fix what it lists |
| exit 10 on `pr merge` | Local commits the pull request lacks | `git push`, or `--force` to merge without them |
| 409 `idempotency_in_progress` | The same request is still running | Wait a second, retry once |
| 429 `Retry-After` | Writes: 30 comments, issues, PRs or reviews a minute and 200 mentions, assignments or review asks an hour, per person; MCP a minute per token: 600 on Free, 6,000 on Team, 60,000 on Enterprise; code search 120 a minute | Wait, retry once, then double the wait; never in parallel |
| 503 on a search | A query over 2 seconds | Narrow it |

## Context and coordination

- **Start on one item:** `brief N` (MCP `account.work_context`): body, comments, threads with their code and failed checks in
  one call. `issue view N` (MCP `issue_get`) adds relations and the timeline.
- **Issue context**, the handoff the next worker reads first: `issue context N` reads it; `--state`, `--decision`,
  `--tried`, `--file PATH`, `--next`, `--question` / `--answered`, `--branch`, `--visibility
  private|team|repo` write it, `--clear` starts over. Update it at each milestone, not only at the end.
- **What earlier work found:** `issue related --paths P --query Q`, ranked decisions, dead ends and proofs.
- **Work graph:** `/<owner>/<repo>/graph?focus=issue-7` (or `focus=pull-12`) draws parents, sub-issues, blockers, what
  it blocks and the stacked pull requests that close them; give a person the link. The same data: `issue view N`,
  `issue list --parent N`, `pr stack PR`.
- **Who else is changing this code** (open pull requests and live worktrees of everyone):
  - `inflight touching NAME [--path P]`: changes to a symbol or its callers, before you start.
  - `inflight symbols --pull N|--worktree ID`: the definitions a change adds, removes or rewrites.
  - `inflight conflicts --pull N|--worktree ID`: changes that would conflict in text, file by file.
  - `inflight collisions --pull N|--worktree ID`: changes that still use a definition this one removes or re-signs;
    they merge cleanly and break the build.
  - `inflight risk --pull N`: a score from sensitive paths, symbol churn, collisions and checks.
  - `inflight affected --pull N`: the test and build steps the change reaches.
  - `worktree intend ID NAME...`: declare what you will change so the others see it.
- **Conflicts with the base:** `pr conflicts N` lists files, `--path P --merged > F` prints one with markers, `pr
  resolve N --file P=F` or `--take head|base` resolves in one merge commit; `pr update-branch N` when clean.
- **Notifications:** `inbox --unread --tab for-you|following [--follow]`, `inbox read` once handled; `events --types
  review,comment,ci,mention,merge,push,issue,pull,worktree --follow`, saved with `events subscription
  create|list|view|advance|delete`.

## Not obvious from `--help`

**Issues and notes**
- `issue claim --minutes` takes 5 to 1440; claiming again renews.
- `issue next --preview` shows what you would get without taking it (it needs an agent token that can write);
  `--delegated` takes a ready issue under the organization's delegation rules, one at a time, for 5 to 60 minutes.
- `issue create --batch FILE` files many at once, all or none; `{{ref}}` placeholders link them.
- `issue close --reason done|wont-do|duplicate` (`--duplicate-of N`); `issue reopen` undoes it.
- `issue ask N --kind single|multi|text --text Q --options a --options b --recommended a` (2 to 10 options, `--other
  true` adds free text); the answer comes back in the issue's context (`asks`); `issue unask N ID` withdraws it.
- Notes: 400 characters each, 30 per repository, 4,000 in all; credential-shaped text is refused. With `--path GLOB` a
  note is a rule for those paths, and `--check REGEX --level blocking` fails `worktree check` and the pull request's
  `rules` check when an added line matches. `org rule add` does the same across an organization's repositories (owners).

**Pull requests and merging**
- `pr create --onto` excludes `--base`; `pr merge --stack` excludes `--keep-branch` and lands every open level
  together; `--match-head-commit` pins the top one.
- `pr merge --method merge|squash|rebase|fast-forward` (`repo edit --merge-method` sets the default);
  `--match-head-commit SHA` refuses when the branch moved; `--cancel-auto` drops a pending `--auto`.
- Held for a person: anyone with write access decides a merge, an org member a preview, never an agent. An approval
  covers that request at that exact head for 24 hours (a moved head is held again unless the org set
  `mergeApprovalFollowsPull`). Personal repositories, browser sessions and a workflow's `GITHUB_TOKEN` are never
  held. `held list` is what waits on you, `held org --org ORG` the org's.
- Merge queue: batches tested at their tip; a red batch reruns its failed jobs once, then the queue finds the culprit
  and lands a revert pull request as whoever queued it. A stack queues as one unit, bottom first. Risk never changes
  the order.
- `--method rebase` refuses a branch with merge commits or conflicts; `fast-forward` refuses when the base moved.
  `--match-head-commit` takes 7 or more hex characters.
- Owners: `OWNERS` or `CODEOWNERS` (`.github/`, the root, then `docs/`) read from the base branch, so a pull request
  cannot change who approves it; a direct push to an owned path is refused unless the pusher owns it.
- `stack submit` pushes each commit above the base to its own branch and opens or updates one pull request per commit,
  bottom-up (for Jujutsu, Sapling or one local branch).
- `pr standing N` says whether each passing check still holds on the tree that would land.
- Stacks: after the bottom merges, its branch is deleted and the next retargets; one that does not carry over cleanly
  needs `pr edit N --base B`. A push to any level, or closing one, cancels a pending stack merge.
- `pr revert N [--also M] --yes` opens one revert pull request (`repo:write` is enough); 409 when later changes touch the
  same files. `undo` cannot reverse a merge the base moved past: use `pr revert`.
- `pr github send N` opens it on a push-mirrored GitHub repository; the body gets a footer (`mirror pulls edit`).
- `attachment upload PATH...` prints one `![name](url)` per file; `--sandbox ID` takes the files from a sandbox.

**Waiting**
- `wait issue N --state open|closed|triage|ready|in-progress|in-review|done|canceled|duplicate|handoff`, `wait worktree
  ID --state editing|waiting|review|merged|stopped`, `wait job ID --org OWNER` (a check started with `--async`), `wait ask N ID` (exit
  1 when the question is taken back); every `wait` takes `--timeout` (default 10m) and `--interval` (5s).
- `listen --for ... [--pr N | --issue N] [--until first]` prints one line per event, for a hook or a monitor.

**CI**
- `ci list --pr N|--branch B --status pass|fail|running --workflow W`; `ci view ID --exit-status`; `ci logs ID --job J
  --step S --tail N --grep T --follow`; `ci rerun ID --failed` or `--job J` (that job and what needs it).
- `ci seen TEXT [--limit N]` (3 characters or more) lists past failed runs whose error or failed test message holds
  the text, newest first, each with `fixedBy`: the first later green run of that job and the pull requests between.
- `ci open RUN --job J --command 'cmd'` opens the failed commit in a sandbox and runs a command there; with no
  room yet it answers the sandbox id and has run nothing, so `sandbox exec` once it starts. `ci tests ID` lists
  the tests that disappeared, got skipped or started failing against the base; `ci test --name N` shows one test's history
  and whether it is flaky; `ci suspects ID` names the merges a red default branch could blame.
- `ci run WORKFLOW --ref R -f key=value` starts a `workflow_dispatch` workflow (`--json` gives the id for `wait run`). `run start ISSUE` starts a cloud run and `run start --milestone NAME` works a whole milestone (`run view mr-ID` is its board, `run pause|resume|stop mr-ID` control it); `run` or `run list` finds it, `run view ID --watch` follows it, `run attach ID` joins its terminal, and `run stop ID` ends it. `wait run r-... --needs-person` returns when it needs an answer or sign-in.
- `ci artifacts ID --download NAME -o PATH`; `ci caches --key PREFIX --ref R`, `ci caches delete ID|--all --yes`.
- `ci secret set NAME --value -`: `--environment NAME` limits it to jobs declaring it, on default-branch runs and tags
  on a default-branch commit; `--org ORG` or `--user` with `--scope all|private|selected` and `--select OWNER/NAME`
  share one. No `GITHUB_` prefix, 48 KiB per value, 100 per repository; names only in `ci secret list`.
- Workflows are GitHub Actions files. Never start a run: `release`, `pull_request_target`, `workflow_run`, `issues`,
  `issue_comment` (build releases on a tag push). `services:` needs a host running with `--ci-services`.
  Unsupported: `vars.*`, `container:`, Windows and
  macOS runners, job-level `concurrency`, `gh` and `api.github.com`. `GITHUB_TOKEN` covers contents, issues, pull
  requests and actions only, and what it pushes starts no run.
- `ci rerun` replays the original workflow text and commit: a fixed workflow needs a new push or `ci run`. A job with
  `environment:` is not retried after a host loss unless `retry-on-host-loss: true`. Test results come from
  `**/junit*.xml` and `**/TEST-*.xml`; artifacts need `upload-artifact@v4`.
- No run at all: the owner's email is unverified (only they can fix it), or the push missed the workflow's filters.
  An outside contributor pushes only `contrib/<handle>/...`; those runs wait for a person with write access and get
  no secrets.

**Env files**
- End to end encrypted; the server cannot read them. `env init` starts the owner's device chain and a recovery key
  (`--recovery-file`); `env push|pull` sync untracked `.env` files key by key (`--theirs` / `--ours` on a clash); `env
  status`, `env log PATH`.
- An agent needs names, not values: `env keys`; `env run -- CMD` puts values in the process only; `env set KEY=-`.
- A new device waits for an owner: `env devices` shows its code, `env approve CODE`, `env grant HANDLE`, `env remove
  HANDLE|DEVICE --yes` (re-encrypts without them); `env export DIR` writes what the `age` tool reads.

**Sandboxes (`sandbox`, `sb`)**
- `sandbox create`: `--image`, `--cpus`, `--memory MB` (with both left out, it starts small and grows with use),
  `--disk GB` (5), `--minutes` (1 to 1440, 60),
  `--network outbound|none`, `--env K=V`, `-R OWNER/REPO --ref R` or `--worktree ID` for `/work` (`--sparse FOLDER`),
  `--wait SECS` (0 fails at once; past it the sandbox stays queued), `--class borrow` (cheaper, can be taken back),
  `--dry-run`.
- `--stop files|checkpoint --keep PATH` (up to 16) keeps files, or memory too, past a stop or expiry; `sandbox start
  ID` (a checkpoint needs the same gVisor release); `sandbox stop ID --mode`; `sandbox delete ID --yes`.
- `sandbox exec ID -- CMD`: 124 on `--timeout` (120, at most 3600); one argument runs under a shell; `--cwd`, `--env`,
  `--stdin-file`. `sandbox cat ID PATH`, `sandbox put ID LOCAL REMOTE --mode 755` (16 MiB), `sandbox extend ID MIN`,
  `sandbox checkout ID --ref R` (keeps `node_modules` and `target/`).
- `sandbox service start ID --name N --command C [--cwd --env JSON]`: restarted on a crash (1 to 30 s backoff,
  `failed` on the sixth quick exit in a row); starting the name again restarts it. `sandbox ps ID`, `sandbox kill ID --pid
  P|--port N`.
- `sandbox expose ID PORT --minutes M` (1 to 480) prints a check token once (header `X-Sailfork-Preview-Check`); three
  links per sandbox; can be held for a person. `sandbox previews ID`, `sandbox unexpose ID PREVIEW`.
- `sandbox resize ID --cpus N --memory MB` changes a running one in place; `sandbox persist ID` keeps it until a person
  runs `sandbox release ID --force`.
- Sailfork runs the hosts. Until billing starts, a new account asks once under Settings, CI, Request hosted compute.
  `sandbox hosts --org ORG` shows state and
  free room; `no_host` (503) means none has room now.
- `sandbox secret set NAME --value - --grant OWNER/REPO --org ORG`: an env var in sandboxes started from a granted
  repository (`-R` or `--worktree`); `--grant` replaces the list.
- Owners: `sandbox settings view|set|export` (`--max-per-member`, `--max-per-org`, `--max-vcpus`, `--max-memory-mb`,
  `--max-minutes`, `--allowed-images`, `--egress none|outbound|host`; with `-R`, `--queue-weight`,
  `--ci-max-running`); `sandbox log --org ORG` lists every command run.

**Dependency alerts**
- `dependency alert list [--state open|fixed|dismissed --severity S]`, `dependency alert packages`, `dependency
  alert org --org ORG`; `dependency alert dismiss ID --reason R` and `dependency alert reopen ID`; `dependency advisory view CODE` looks up a CVE, GHSA or RUSTSEC code. All
  need write access. MCP: the `dependency_*` tools, in `context`.

**Repositories, mirrors, releases, account**
- `repo transfer --to ORG` moves the person's own repository into an organization they belong to; ask them first. A
  repository that an organization owns answers 403 with the page where a person moves it.
- `repo delete` schedules deletion in 14 days (`repo restore`). `repo purge` by a token deletes nothing: the
  repository stays hidden and restorable for at least 30 days (only a browser session purges at once). `repo
  commit-file PATH -m MSG --file F --branch B` writes one file to a branch with no worktree, under the push rules.
- Push rules refuse a `git push` with a named reason (`! [remote rejected] BRANCH (reason)`): secrets, unsigned commits
  where required, unverified author emails, blocked paths or extensions, file size. Worktree commits are server-signed.
- Search: branch heads only (up to 256), text files under 1 MiB, no vendored, lockfile or minified files, so a
  worktree's uncommitted edits are not in `search code`. A query is literal (a space is not AND), 256 characters;
  regex is Rust (no backreferences); issue and pull request search need `-R`.
- `search code --mode name` (default) adds the definitions of a one-identifier query and marks uses; `text` is lines
  only; `semantic` and `hybrid` need `-R` and a semantic index an admin turned on (`search semantic-index
  on|off|status`, `repo:admin`). File hits carry `definitions` (the enclosing function), a result past `--limit` a
  per-folder `summary`, and an empty one `suggestions` (case, naming style, near names, other branches) with
  `suggested` files. `search tests NAME [--path P --ref R --limit N]` lists tests that cover a symbol, each with a
  run command, plus package commands and CI jobs. `repo cat --outline|--symbol NAME` reads definitions only.
- In flight: `touching` takes an exact name and scans the newest 100 pull requests and 100 worktrees; a collision is a
  likely break, not a built one; `conflicts` with `checked: 0` is still working. Risk adds 25 per sensitive path
  (`auth`, `billing`, `migrations`, `payments`, `secrets`, `permissions`; `.sailfork/risk-paths` replaces them), takes
  40 off a verified rename, and is advice only. A push workflow with `# sailfork: integration` builds overlapping pull
  requests together and reports `breaks`.
- Provenance: `pr ledger N` and `commit ledger SHA` split a change into verified operations and hand-edit residue;
  contract breaks list removed routes, non-additive migrations and removed `pub` items. Every merge writes a signed
  attestation (`commit attestation SHA`; a reader with hidden paths gets an unsigned, redacted copy).
- Mirrors: a pull mirror makes the repository, its issues and pull requests read-only, and pauses itself when a fifth
  of the remote's refs vanish. A push mirror that takes pushes made on GitHub lands them here past branch protection,
  with CI and this repository's secrets: protect the same branches on both sides. Diverged refs are held until an
  admin resolves them (Fix a stuck mirror, below).
- `repo access show`, `repo access rules set`, `repo access grants set|add|remove` limit people to folders or to
  `sailfork:region NAME` regions of a file.
- `mirror add OWNER/NAME` pushes to a GitHub copy; `--pull` follows a remote and makes this repository read-only
  (`--forge`, `--user`, `--token -`, `--branch`, `--include`, `--exclude`, `--prune`); `mirror pulls view|edit` sets
  the footer on pull requests sent to GitHub.
- `release create TAG FILES... --title --notes-file --draft --prerelease`, `release upload TAG FILES --clobber`.
- `key add --signing|--gpg`; `usage --org ORG --month YYYY-MM`; `undo --list` (kept 7 days), `undo ID --yes`.
- Notices: `inbox --follow` leaves out what your own agents caused and issues another session holds, and a notice
  names what happened, never someone's words. Events are kept 30 days; `events subscription advance` never moves
  back.
- `X-Sailfork-Agent` and the attribution labels are labels, not proof of identity; a plain `git push` is unmarked.
  With the org's "Track agent work" off there are no leases or agent marks.

## Agent keys

`sailfork agent start NAME [flags] -- COMMAND` runs the command with a new key and removes it when the command ends,
also after Ctrl-C. After `SIGKILL` the key stays live until its end time.

| Flag | Default |
| --- | --- |
| `--repo OWNER/NAME` (repeatable, up to 100) | The current repository |
| `--issue N` (in the first repository) | None |
| `--branches GLOB` (repeatable) | `issue/N` and `issue/N-*` with `--issue`, else `agent/**`; a helper gets its parent's |
| `--paths GLOB` (repeatable) | Any path; a helper gets its parent's |
| `--machine-minutes N` (each UTC day, its helpers included) | No machines, for a helper too; at most its parent's |
| `--for` (`2h`, an RFC 3339 time or `YYYY-MM-DD`; at most 30 days) | 8 hours; a helper, its parent's end |

- `agent list` shows your live agents, or for an agent itself and its helpers. `agent remove NAME|ID --yes` also removes the
  agent's helpers. An organization's owner adds `--org ORG` to both, and can remove an agent whose repositories all
  belong to the organization.
- With machine minutes an agent runs `worktree test`, and runs in and reads the sandboxes it started; it ends one with
  `sandbox delete ID --yes`, not `sandbox stop`. It cannot create or list others, publish a port, use saved secrets or
  run a test in the background. A minute is one on 2 vCPUs with 4 GiB, so a larger machine uses them faster. For a new
  start, each machine that is already on counts for at least five minutes. At the limit a start is refused with 429
  `agent_limit` until 00:00 UTC and its machines stop, up to about 15 seconds late.
- The command's environment holds `SAILFORK_CHARTER` (the name), `SAILFORK_TOKEN` (the key), `SAILFORK_HOST` and,
  when Git has its own host, `SAILFORK_CHARTER_GIT_ORIGIN`. With `SAILFORK_CHARTER` set and no usable key, `sailfork`
  stops instead of using a saved sign-in. A tool that drops all of them falls back to that sign-in, so pass them on.
  Codex, in `~/.codex/config.toml`:

  ```toml
  [mcp_servers.sailfork]
  command = "sailfork"
  args = ["mcp"]
  env_vars = ["SAILFORK_CHARTER", "SAILFORK_TOKEN", "SAILFORK_HOST", "SAILFORK_CHARTER_GIT_ORIGIN"]
  ```

- The key is not a sandbox: the command still runs as the person on their machine.
- For an agent with no `sailfork` on its machine, `POST /api/charters` answers the key once, `GET /api/charters` lists
  and `DELETE /api/charters/{id}` removes.

## Fix a stuck mirror

Needs admin on the repository and a token with `repo:admin`, which the default `auth login` leaves out and a hosted MCP
connection never gets: on `insufficient_scope`, ask the user to sign in with it. `MIRROR` is the remote as `mirror list`
shows it. The public version is https://sailfork.com/docs/mirrors.md.

1. `mirror list`, then `mirror held MIRROR`: every held ref with its state and the other side's words.
2. `rejected`, `without workflows permission`: the GitHub App's new permission is not accepted on that account or
   organization. Only its owner can accept it on GitHub: tell the user, then `mirror sync MIRROR`. Any other reason
   (protected branch, file size) is fixed on the other side.
3. `diverged`: syncing again never helps. `mirror held MIRROR REF` lists the newest 50 commits only the other side
   has; `HERE` is a commit with the same author, time and message, which a rewritten history can hide and which says
   nothing about the files. Unsure: `mirror import MIRROR REF` makes `<host>-diverged/REF` here; compare its files
   with the matching commit, then `branch delete` it.
4. Keep the other side's work: merge the imported branch, and the next run fast-forwards. Drop it:
   `mirror overwrite MIRROR REF --dry-run`, show the user what goes, and run it with `--confirm REPO --yes` **only after
   they say yes to that overwrite**: it is a force-push to another host.
5. Before an overwrite to GitHub, or the first push that carries `.github/workflows`, ask the user whether GitHub
   Actions is off there. If it is on, a push to `main` can start deploy and release workflows on GitHub as well.
6. Done when `mirror list` says `synced` and `mirror held MIRROR` is empty. To go back: `mirror overwritten MIRROR`,
   then `mirror restore MIRROR SAVED` makes the old commits a branch here; the other side does not change.

## Scopes

`repo:read`, `repo:write`, `repo:admin`, `user`, `org:read`, `org:admin`, `sandbox`, `sandbox:expose`, `repo:merge`,
`repo:purge`. `auth login` grants all but `repo:admin`, `org:admin` and `repo:purge`. A merge needs `repo:merge`, a
sandbox or language server `sandbox`, a preview link `sandbox:expose`; `repo:write` never merges and `repo:admin`
never purges. An MCP connection has merge, sandbox and preview scopes only if the person ticked them, and never
`repo:purge`, `repo:admin` or `org:admin`. Approving a sign-in that asks for an admin or purge scope needs two-factor
on that account. A narrower token for an agent: `token create NAME --scopes repo:read,repo:write --repos acme/app
--expires 8h` (the secret prints once); a token can also be limited to branches (Settings), and then moves only
those.

## MCP toolsets

The working loop has its own tools: `worktree_open`, `worktree_read`, `worktree_grep`, `worktree_edit`, `worktree_test`,
`worktree_check`, `worktree_ship`, `repo_read`, `search_code`, `issue_get`, `wait`, `batch`, `undo`, `doctor`, and so do
patch series (`series_get`, `series_apply`, `series_reply`, `series_send`). Almost everything else is one tool per noun that takes an `action`, written `tool.action` here: `issue` (`next`, `list`, `search`, `related`, `create`,
`create_batch`, `update`, `claim`, `release`, `start`, `ship`, `close`, `comment`, `comment_update`, `comment_delete`,
`context`, `ask`, `answer`, `unask`, `promote`, `react`, `attach`, `attach_sandbox_file`), `worktree` (`list`, `jobs`,
`status`, `diff`, `commit`, `create_pull`, `stop`, `fork`, `join`, `leave`, `intend`, `scope`, `dependencies`,
`dependencies_change`, `preview`, `review`, `review_submit`, `review_resolve`, `lsp_stop`), `worktree_code`
(`glob`, `tree`, `symbols`, `symbol_refs`, `ast_grep`, `lsp`), `worktree_change` (`write`, `batch`, `patch`, `delete`,
`bash`, `ast_rewrite`, `lsp_rename`), `pull`, `ci`, `repo`, `label`, `milestone`, `sandbox`, `inflight`, `feed`,
`held` (held requests and the inbox) and `account`. Each grouped tool's description lists its actions, and every action with a one-line description is in the action
catalog at https://sailfork.com/docs/mcp-tools#action-catalog. The old one-tool-per-action names
(`issue_close`, `pull_merge`) still answer when called directly or inside `batch`, but are no longer listed.

`sailfork mcp` and the hosted `/mcp` serve `core` (the working loop). For more, start `sailfork mcp --toolsets
core,worktrees,issues,pulls,ci,repos,sandboxes,context` with the ones you need, or `all`; hosted, connect at
`/mcp/x/core,sandboxes` or `/mcp/x/all`. `--read-only` drops every action that changes something. A grouped tool offers
only the actions the toolsets serve, so an action missing from its list needs another toolset: the Toolset column of the
action catalog says which. Most often that is `sandbox`, `feed`, `held` and the dependency and organization move tools;
`worktree.preview` and `worktree.fork`; `pull.review`, `pull.revert` and `pull.stack`; `ci.seen`, `ci.dispatch`,
`ci.cancel` and `ci.artifacts`; and `inflight.risk`, `inflight.symbols` and `inflight.affected`.

With a default repository (`-R owner/repo`, or started inside a clone) `org` and `repo` can be left out.

CLI only: `env` (MCP `repo.env_keys` lists names), `mirror`, `release`, `org` (its rules are `repo.org_rule_*`), `migrate`
(an organization's move is `migrate_org_*`), `token`, `key`, `usage`, `auth`, `ci secret`, `ci caches`, `sandbox secret`,
`repo access|restore`, `branch`. `repo.update` changes one of the about line, visibility and default branch per call, and
needs `confirm: "owner/repo"` to go public.

## CLI and MCP names

An MCP tool or action takes the same fields as its command's flags.

| MCP tool | CLI |
| --- | --- |
| `account.work_context` | `brief N` |
| `issue.next`, `issue_get`, `issue.list`, `issue.create`, `issue.update`, `issue.close` | `issue next`, `issue view`, `issue list`, `issue create`, `issue edit`, `issue close` |
| `issue.claim`, `issue.release`, `issue.start`, `issue.ship` | `issue claim`, `issue release`, `issue start`, `issue ship` |
| `issue.comment`, `issue.context`, `issue.related` | `issue comment`, `issue context`, `issue related` |
| `issue.ask`, `issue.answer`, `issue.unask` | `issue ask`, `issue answer`, `issue unask` |
| `label.list`, `label.create`, `label.update`, `label.delete` | `label list`, `label create`, `label edit`, `label delete` |
| `milestone.list`, `milestone.create`, `milestone.update`, `milestone.delete` | `milestone list`, `milestone create`, `milestone edit`, `milestone delete` |
| `pull.list`, `pull.get`, `pull.diff`, `pull.checks` | `pr list`, `pr view`, `pr diff`, `pr checks` |
| `pull.create`, `pull.update`, `pull.review`, `pull.comment`, `pull.feedback`, `pull.resolve`, `pull.thread_issue`, `pull.merge` | `pr create`, `pr edit`, `pr review`, `pr comment`, `pr feedback`, `pr thread resolve`, `pr thread issue`, `pr merge` |
| `pull.react` | `pr react N +1 --thread THREAD --index 0 --at TIME`, add `--remove` (or `remove: true` over MCP) to take it back. Copy the comment’s exact `at` from `pr threads N --json`. |
| `pull.update_branch`, `pull.conflicts`, `pull.resolve_conflicts` | `pr update-branch`, `pr conflicts`, `pr resolve` |
| `ci.runs`, `ci.failures`, `ci.logs`, `ci.open` | `ci list`, `ci failures`, `ci logs`, `ci open` |
| `ci.tests`, `ci.pull_tests`, `ci.test`, `ci.suspects` | `ci tests`, `ci pull-tests`, `ci test`, `ci suspects` |
| `ci.pull_unopened` | `ci pull-unopened` |
| `ci.pull_coverage` | `ci pull-coverage` |
| `search_code`, `repo.symbols`, `repo.symbol_refs`, `issue.search` | `search code`, `search symbols`, `repo refs`, `search issues` / `search prs` |
| `repo.tests` | `search tests` |
| `repo.semantic_index`, `repo.semantic_index_update` | `search semantic-index` |
| `ci.seen` | `ci seen` |
| `repo.list`, `repo.get`, `repo.create`, `repo.tree`, `repo.glob`, `repo_read`, `repo.log`, `repo.contributors` | `repo list`, `repo view`, `repo create`, `repo tree`, `repo find`, `repo cat`, `repo log`, `repo contributors` |
| `repo.commit`, `repo.commit_pulls` | `commit view`, `commit prs` |
| `pull.github_settings`, `pull.github_settings_update` | `mirror pulls view`, `mirror pulls edit` |
| `repo.github_mark`, `repo.github_mark_update` | `mirror list`, `mirror edit --mark` / `--no-mark` |
| `account.feedback`, `doctor`, `undo`, `wait`, `batch` | `feedback`, `doctor`, `undo`, `wait`, `batch --file` |

## Every other command

- `auth login|logout|status|list|switch|token|setup-git`, `whoami`; `key list|add|delete`; `token list|create|delete`.
- `org list|view|members`, `org invites list|revoke|accept|decline`.
- `migrate repos|start|status|retry|bring|cancel|switch`; `migrate installations|orgs` list the GitHub App
  installations Sailfork can read and the accounts and organizations under each.
- `repo create|list|view|clone|edit|fork|forks|delete|restore|purge`, `repo tree`, `repo find GLOB`, `repo compare`,
  `repo archive [FOLDER]` (one `tar.gz` or `zip`);
  `branch list|delete`; `commit view|prs|ledger SHA`.
- `pr checkout N` (a local branch), `pr draft|ready`, `pr close|reopen`, `pr threads [--unresolved]`, `pr thread
  resolve|unresolve`, `pr ledger N` (the operations and checks behind each commit), `pr github view|send N`,
  `queue status`, `queue leave N`.
- `issue react N REACTION`, `issue subscribe|unsubscribe N`, `issue reopen N`; `note list|add|edit|delete`; `label
  create|edit|delete`; `milestone create|edit|close|reopen|delete`.
- `ci watch ID` (each job as it changes), `ci secret list|set|delete`; `attachment upload|download`; `release
  list|view|create|upload|edit|delete`; `env unset KEY`.
- `sandbox usage ID [--minutes N --points]`: peak and average CPU and memory and peak disk beside what it reserves; read
  it before sizing the next `sandbox create`. `sandbox advice`: sizes and idle sandboxes that would cost less.
- `sandbox list [--all --kind]`, `sandbox view ID`, `sandbox settings view|set|export`, `sandbox secret
  list|set|rm`, `sandbox service start|list|logs|stop`.
- `mirror list|add|edit|pause|resume|sync|remove|footer`, `mirror held|import|overwrite|overwritten|restore`, `mirror pulls
  view|edit`.
- `skill install [--project]` writes these skills into a project or agent folder; `setup pi|omp`, `hook
  session-start|session-end` wire Sailfork into an agent; `mcp doctor` checks the Codex connection; `upgrade [--check|--rollback]`, `uninstall`, `completion
  SHELL`, `help TOPIC` (`exit-codes`, `environment`, `formatting`), `changelog`, `browse`.
