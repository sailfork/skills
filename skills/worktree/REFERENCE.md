# Worktree reference

Flags: `sf wt <command> --help`; MCP tools carry their own schemas. This file holds what neither shows. Every
`worktree_*` tool that takes `id` also takes an optional `org`, found from the id when left out.

## Multiple writers

Normally one key writes in a worktree and another gets `caisson_held_by`. To let several write on one new branch:

1. `sf wt open --shared --title "..." --scope src/` (MCP `worktree_open` with `shared: true`). The opener joins by itself.
2. Each other writer, with its own key: `sf wt join ID [--scope src/api/]` (MCP `worktree.join`), and `sf wt leave ID` when
   done.
3. Every write is one commit at once, and names what it expects: `sf wt write ID PATH --create` for a new file, else
   `--if-match ETAG` from `sf wt cat ID PATH --etag`. On `412 path_changed` read again and reapply.

`edit`, `commit` and `ship` are refused there: open the pull request with `sf pr create --head BRANCH`. For batches and
sandbox saves use a normal worktree each.

To hand one worktree to the next worker instead, uncommitted edits included: `sf issue release N --handoff --note "..."`.

## Following unfinished work

When your change needs one that has not landed, track it instead of copying it: `sf wt follow ID SOURCE`, where SOURCE is
`main` or a worktree id. Main is followed, another worktree only notifies you, and `--verified` takes a revision only after
a check passed on it. `sf wt dependencies ID` lists them, `adopt` takes the latest revision (or `--revision R`), `verify`
checks one first, `pin ID SOURCE@REV` holds one, `unfollow` ends it. Over MCP: `worktree.dependencies` lists them and
`worktree.dependencies_change` takes the other verbs as its `action`.

## Every command

`sf wt` is `sailfork worktree`. Over MCP, `worktree_open`, `worktree_read`, `worktree_grep`, `worktree_edit`,
`worktree_test`, `worktree_check` and `worktree_ship` are tools of their own. The rest are actions: `worktree` (`list`,
`jobs`, `status`, `diff`, `commit`, `create_pull`, `stop`, `join`, `leave`, `intend`, `scope`, `dependencies`,
`dependencies_change`, `review`, `review_submit`; with the `worktrees` toolset also `fork`, `preview`, `review_resolve`, `lsp_stop`), `worktree_code`
(`glob`, `tree`, `symbols`, `symbol_refs`, `ast_grep`, `lsp`) and `worktree_change` (`write`, `batch`, `patch`, `delete`;
with the toolset `bash`, `ast_rewrite`, `lsp_rename`).

- **Open and find:** `open` (`--scope`, repeatable; `--base`, `--branch`, `--carry-edits` takes over a stopped
  worktree's uncommitted edits; MCP `widen_scope` widens the live worktree on `branch`), `list` (`--state`), `view ID
  [--log]` (MCP `worktree.status`: diff, commits, session log, held write), `locate ID` (which repository and branch
  an id is), `policy -R OWNER/REPO` (path rules and limits without opening one).
- **Read:** `cat` (`--outline` lists a file's definitions with line ranges, `--symbol NAME|Container::name` prints one;
  one file, not with `--lines`, `--head`, `--tail` or `-n`), `ls`, `find GLOB`, `grep PATTERN [--full]`, `tree`,
  `refs NAME`, `symbols QUERY [--kind]`, `ast-grep PATTERN --lang L`, `lsp ID status|definition|references|hover|diagnostics [path:line:col]`, `lsp-stop`
  (ends the language server sandbox, to restart one that failed), `diff` (everything against the base).
- **Change:** `edit PATH` (opens your editor and writes the file back), `replace --old A --new B` (repeat for several; `--regex`, `--all`; `--symbol NAME [--replace body|whole] --new
  TEXT` swaps a definition, not with `--old`, `--regex` or `--all`), `insert --after N`, `write PATH` (`--create`, `--if-match ETAG`, `--executable`), `mv`, `delete` (alias `rm`), `restore PATH|.`, `apply
  --file F` or `apply --patch F` (same as `apply-patch`), `bash SCRIPT` (no build; `--dry-run`), `ast-rewrite` and
  `lsp-rename` (both a dry run until `--apply`), `put PATHS --to PREFIX` (local files up), `sync ID [DIR] --open
  zed|code` (a local folder kept in step both ways: a save in the editor changes the worktree).
- **Your person's own clone:** `attach` in a clone keeps it on Sailfork as they work, read by them alone; there `test`,
  `fork --share`, `ship -m` and `pull FORK` take no id and save first. `attached` lists them, `attach --take ID` moves one
  to this machine or into a new clone of a deleted one, `detach` ends it. An `a-` id is held by that folder: edit the files there, or edit a fork
  (MCP: `worktree` with action `attached`, `attached_diff` or `attached_fork`, which needs `share: true`).
- **Coordinate:** `intend ID NAME...`, `fork ID`, `scope ID --add PATH...` (widens the live worktree's scope; never
  shrinks it; its holder or an admin).
- **Run:** `test` (`--affected`, `--compare`, `--changes`, `--save`, `--output`, `--env`, `--sparse`), `preview`.
- **Finish:** `review` (`--full`), `review-submit`, `review-resolve ID --finding N --outcome
  fixed|not_a_bug|wont_fix --text WHY` (clears a finding and resolves its thread; under `independent` review your own
  clearing never counts), `commit`, `pr`, `ship`, `stop ID --yes` (`--reason`, `--delete-branch`).

## Edit shapes

Each edit in `edits` is exactly one of, applied in order, each to the result of the one before:

- `{old, new, all?}`: exact text; must match once unless `all`.
- `{regex, new, all?}`: Rust regex, `^`/`$` at line ends; `new` may use `$1` or `${name}`.
- `{insert_after, text}` (MCP) / `{insertAfter, text}` (CLI JSON, REST): after that line, 0 = the top.
- `{symbol, replace?, new}`: the definition `name` or `Container::name`; `replace` `body` (default) swaps the lines
  inside its braces or after its colon, `whole` swaps it from its first line to its last.

An `old` that is not in the file is retried once ignoring trailing whitespace and indentation, and applies only on
one match; the answer's `fuzzy` lists those edits (`FUZZY MATCH` on the CLI), so check the diff.

`worktree_read` (and `repo_read`) take `mode: outline` or `symbol` with one `path`, not with `start_line`, `end_line`
or `tail`. `worktree_read` returns the requested range by default. When working alone, set `fresh: false` to skip
lines already served to anyone in the worktree and show only changed hunks after an edit. Up to 3
lines at its end name an open pull request or live worktree that changes a definition served, or a rule or recorded
decision that covers the file.

## Batch changes

For `worktree_change.batch`, `sf wt apply ID --file F`, and `changes` / `--changes F` on a test. Each change is `path` plus
exactly one of `edits`, `content`, `delete: true`, `move_to` / `moveTo` (optional `overwrite`), `restore: true` or
`executable`. `executable: true` (mode 755) or `false` also goes along with `edits` or `content`; left out, the mode stays.
`delete`, `move_to` and `restore` take folders; `restore` on `""` undoes everything, and on a held path withdraws it.
Changes apply in order, then all land or none do. CLI JSON is `{"changes": [...]}` or a bare array, with REST names:

```json
[{"path": "src/lib.rs", "edits": [{"old": "fn old_name(", "new": "fn new_name(", "all": true}]},
 {"path": "src/util.rs", "moveTo": "src/helpers.rs"},
 {"path": "docs/old.md", "delete": true}]
```

## Answers

| Answer | Meaning | Do |
| --- | --- | --- |
| 202 `HELD FOR A PERSON`, CLI exit 11 | `ask` path; nothing applied, worktree `waiting`; one held write at a time | Work on other paths, tell the user |
| 403 `REFUSED BY RULE` | `never` path | Another path or tell the user; retrying cannot work |
| 403 `REFUSED` | Outside the scope, or the token lacks it | `scope ID --add PATH` as the holder, or open a worktree with a wider scope |
| 403 `caisson_held_by` | Another key or person opened this worktree | Open your own |
| 403 `agent_policy`, 402 `agent_change_cap`, 429 | The org set agents read-only or stopped, or a too-old token; its monthly change cap (a batch over it is refused whole); its per-minute limit | Tell the user; for 429 wait `Retry-After` |
| 403 on a test, review or language server, or `--- sailfork:hidden ---` in a file | Your access is limited to some folders or regions; edits apply inside your regions only | Work within them; a missing file can be hidden, not absent |
| 403 on `sync` or `open --local` | The organization does not allow local worktrees | Go on with the server tools, or tell the user: an owner can allow them in the Agents settings |
| 404 | No such file | Find it by glob |
| 409 `edit N` / `change N` | Matched nothing, several times, or the destination exists; nothing applied | Re-read, resend the whole call |
| 409 `needs a person's approval` | A batch touched an `ask` path | Send that path alone |
| 409 merged or stopped | Worktree takes no more changes | Merged: open a new one. Stopped: MCP reopens it with its edits and sends the write again, so use the new id in the answer; on the CLI, `open --branch B --carry-edits` |
| 412 | `--if-match` stale, or a line-number insert or an LSP rename whose file moved under it | Re-read (`--etag`), retry |
| 409 on commit or ship naming a command | A `[check]` command failed; nothing was committed, the formatters' changes are saved | Fix the files, run it again |
| 409 on commit naming paths | Commits pushed to the branch changed the same paths; the edits are kept, and hide the pushed version until you restore | Copy your version, `restore` the path to see theirs, then write yours again or leave theirs |
| `bash`: changed while the script ran | A file moved under the script; nothing was saved | Run it again |
| 413 | A file over 64 MiB, or over 12 GiB of uncommitted edits in the worktree | Leave it out, or commit and continue |
| 422 | Bad range, pattern, regex, glob or shape | Fix the call |

## Sandboxes (`worktree test`, `repo test`)

- They run on Sailfork's Sandbox hosts; nobody registers or sets up a host. Until billing starts, a new account
  asks once under Settings, CI, Request hosted compute. `sailfork sandbox hosts --org ORG` shows each host's state and free room.
- `worktree test` runs the base plus your uncommitted edits in `/work` of your machine on the worktree, which Sailfork
  finds or starts; the next run reuses it, re-synced to the worktree first. It goes 2 minutes after its last command
  (10 on a host you enrolled; one idle minute when another of your requests waits for room) and `/work` stays for the
  next one. A machine still waiting for room keeps its place: run the same command again. `repo test` runs a ref as committed, once.
- The repository's `.sailfork/workspace.toml` sets `image`, `cpus`, `memory_mb`, `disk_gb`, `timeout_seconds`, a
  `setup` command (at most 7 minutes, run only with the file's image) and `sparse` folders (or `"auto"`: the folders the
  worktree's scope needs, by its package graph); a flag on the call wins,
  and a value your machine does not match replaces it. Its `[format]` and `[check]` tables (glob of changed paths =
  command, with `{files}` and `{crates}` filled in) run on every `commit`, `ship` and `issue ship`; `format = false`
  turns formatting off. Its `[preview]` table (`build`, `start`, `port`, `env`) is what `worktree preview` runs. A
  worktree cannot write `.sailfork/**`: change it through a reviewed pull request. Code over the
  sandbox limits ("the code is too large for a sandbox") needs `--sparse FOLDER` (MCP `sparse`, repeatable) or the
  `sparse` list: only those folders, the files at the top of the tree and of their parent folders go in `/work`.
- `--compare` (MCP `compare: true`) runs the command on the worktree's base commit and on its edits at once, in two
  sandboxes it destroys, so one call answers whether the edits broke or fixed it. The answer is a verdict line
  (`the edits fixed it`, `the edits broke it`, `same exit`), the output lines only the base and only the edits printed
  (stdout then stderr, 40 lines each), then each run's output tail. Base is the commit the worktree started from, so
  commits the worktree made since count as edits. CLI exit code is the edits run's. `--changes` apply first; `save`,
  `affected` and `outputs` are refused with it.
- Exit: the command's own code (MCP: `exit N`), 124 on timeout (`--timeout`, default the repository's, else 120 s, at
  most 3600), 127 not found, 137 out of memory (on some hosts only the process ends, on others the whole machine
  does and the next call starts another on the same `/work`), 3 when `--affected` found nothing to run (`NO TESTS
  RAN` over MCP, which is not a pass).
- A failure answers compactly: `exit N`, the error line, the test name and project frames as `path:line function`;
  MCP `full: true` returns all output. Without `save`, a command that changed files in `/work` is answered with
  them under `NOT KEPT`: the next sync from the worktree replaces them, so rerun with `save` to keep them.
- `--save` saves what the command changed in `/work` back into the worktree when it exits 0 (`--save-on-failure` also
  after a nonzero exit, never after a timeout); ignored files and build output stay out. A save writes a file only when
  the worktree still has the version the machine got; otherwise it saves nothing and names the files. An edit in
  `/work` that a save could not take (a conflict, a file written while it ran) stays there and every answer names it,
  and a command that would run on such a conflict is refused (`workspace_unsaved_changes`): copy what you need, then run with
  `--discard` (MCP `discard`), which puts the worktree's files back. `--env KEY=VALUE` sets a
  variable for the command, `--on HOST` and `--label L` (MCP `host`, `labels`) pick where it runs, `--dry-run` prints the request.
- A shell chain goes after `--` as one quoted string, or `--cmd '...'`; MCP `command` runs under `/bin/sh -c`, `argv`
  without a shell.
- With no `.sailfork/workspace.toml`, the image is `buildpack-deps:noble-scm`: git, curl, python3 without pip; no node,
  compilers or apt index (`apt-get update` first). Pick `--image` by stack: `python:3.12-slim`, `node:22`, `rust:1`,
  `golang:1.23` for a one-off run; for real work commit the file first (No workspace file, below).
- `/work` is a git working tree on the worktree's branch (blobless history, a read-only token for this repository),
  except with `--sparse` or no network.
- One sandbox may use at most half of a shared host's vCPUs; a bigger request is refused or placed elsewhere.
- Waits up to `--wait` (default 60, at most 600; MCP `wait_seconds`, 15 minutes when left out) for room; a machine still waiting keeps its place for the next call.
  Answers from the host side: `no_host` (503, none has room: retry), `host_offline` (its host dropped: retried within
  the grace period), `quota_exceeded` (429 too many at once, 422 over the size or minutes the org allows),
  `image_not_allowed` and `egress_blocked` (an owner's `sandbox settings`: tell the user).
- `outputs` (MCP) / `--output PATH` (CLI, repeatable) brings back files the command wrote: paths under `/work` or
  absolute, `*`, `?` and `[..]` within one folder (no `**`). They are read after the command ends, whatever its exit
  code. MCP inlines each text file up to 16 KiB (64 KiB in all, at most 100 files) and gives binaries by size; the
  rest stays in your machine's `/work` for a later command. The CLI writes them under
  `--output-dir` (default: here) with their `/work` paths and prints each on stderr. Paths that matched nothing are
  named.
- Per-repo dependency cache (pip, uv, npm, pnpm, bun, Go, cargo) and a per-worktree `/work` volume on the host that
  keeps sources and build output (`target/`, `node_modules`) from one machine to the next: a second
  `cargo check -p` of one crate went from 55 s with nothing reused to 10 s with every crate Fresh. One sandbox holds
  the volume at a time; another on the same worktree (a parallel test, `--compare`'s base run) starts without it and
  builds from the warm image or from nothing. `--fresh-workspace` discards it; stopping the worktree drops it.
- With no `.sailfork/workspace.toml`, a machine is small (2 vCPU, 2 GB). A build that needs more passes `--cpus N
  --memory MB` once (the machine is replaced at that size, same `/work`), or the repository commits the size. Size it
  to the room `sailfork sandbox hosts --org ORG` shows free: a request bigger than that queues. Hosted compute
  on the included allowance stops at 8 running vCPUs, so ask for 4 or fewer unless a measured build needs more: a
  machine of 8 holds the whole allowance and the next one waits `queued (policy)`. Once billing starts, a Free account
  past its included minutes is answered `plan_required` unless it has a Sandbox host of its own.
- In a `rust:1` sandbox whose image lacks the toolchain the repository pins, the first `cargo` call installs it with
  rustup. Let that call finish before starting a second one; two installs at once fail with `detected conflict`.

## No workspace file

A repository with no `.sailfork/workspace.toml` gives every machine the bare default image at 2 vCPU and 2 GB, and
each way around that on the call costs time again on every machine.

- A machine's root disk is new on every start. What a command installs outside `/work` (apt packages, rustup, bun, a
  database server) goes with the machine; only `/work` and the dependency cache stay. `setup` and `[runner]` are the
  only places an install is kept or redone for you.
- `--image`, `--cpus` or `--memory` that the live machine does not match replaces it. Alternating two images (a build
  image, then Playwright) replaces the machine on each switch.
- Commit formatters and checks run in the worktree's machine. In an image without the toolchain they exit 127: a
  formatter lets the commit in unformatted (`formatNote`), a check refuses it.
- A machine sized by guess is usually too big: 8 vCPUs is all of the included allowance, so a second worktree, a
  browser pass or another session queues behind it.

So check before the first build (`sf repo cat .sailfork/workspace.toml -R OWNER/REPO`), and when it is missing make
the file the first change:

- `image`: the one that carries the main toolchain (`rust:1`, `node:22`, `python:3.12-slim`).
- `cpus`, `memory_mb`: what the build measurably needs; 4 vCPUs lets two machines run under the free cap.
- `setup`: every other install, each guarded so a warm machine skips it (`command -v bun >/dev/null || ...`), then
  the dependency install (`bun install --frozen-lockfile`). It runs on every machine start and gets 7 minutes.
- `[runner]`: the same installs baked into an image built once per host, for `rust:1` machines.
- `[format]`, `[check]`: the repository's formatter and fast checks, so a commit runs them in an image that has them.

A worktree cannot write `.sailfork/**`. The file lands through a branch pushed with git and a pull request, or the
user adds it; with no clone to push from, give the user the file's text and say that runs stay slow until it is on
the default branch. Until then keep one image and one size for the whole task, and put tools under `/work` (for
example `CARGO_HOME=/work/target/.cargo`), where the next machine finds them.

## Browser

- No image has a browser unless you pick one. For screenshots, a viewport check or a scripted click-through of a page
  your change serves, pass `--image mcr.microsoft.com/playwright:v1.65.1-noble` (MCP `image`) to `worktree test`: it
  ships Chromium and node. Do not install Chromium into the repository's image yourself.
- That image replaces your machine, and `setup` runs only with the repository's image, so the tools `setup` installs
  are not there. Build in the repository's image first, so `/work` already holds the output, then do the browser
  passes in one stretch; each switch back and forth starts a new machine.
- Start the app on `localhost` and drive it in the same command, so the server is still up: Playwright directly, or
  `browse shot URL out.png --full --width 390` and `browse run script.mjs` after its setup line. Bring results back
  with `outputs` (binaries come back by size; attach a screenshot to a pull request with `issue.attach_sandbox_file`).
  Setup, options and errors: https://sailfork.com/docs/sandbox-browser.
- The image is about 3.7 GB and pulled once per host. An org or host that restricts images refuses it until an owner
  allows `mcr.microsoft.com/playwright:*` (`sailfork sandbox settings set --allowed-images`); tell the user, do not
  work around it.
- A person who wants to look at the page needs a link instead: `sf wt preview ID` (MCP `worktree.preview`).

## Limits

Files up to 64 MiB. A read takes up to 100 files; a batch or patch touches up to 100,000. Grep answers from the search
index on big repositories, which leaves out vendored folders, generated files and files over 1 MiB (`--full`, MCP
`full`, reads every file); it skips binary files and files over 16 MiB and returns up to `limit` (default 50,
at most 2000, context at most 20 lines). `sf wt grep` and `sf wt find` with no match exit 1. `wt intend` takes up to 50
symbols. A family of forks holds at most 24 worktrees.
