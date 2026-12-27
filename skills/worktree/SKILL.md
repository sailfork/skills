---
name: worktree
description: Worktree work on Sailfork, a server-side worktree an agent reads and edits with no local checkout. Use when changing a Sailfork-hosted repository through the `worktree_*` MCP tools or the `sailfork worktree` (`sf wt`) CLI, or when a task names a worktree id. The issue, pull request, CI and merge around it are the `sailfork` skill.
---

# Working in a worktree

A worktree is a branch plus an overlay of uncommitted edits on the Sailfork server: every read sees your edits, nothing
is cloned. Reach it through the `worktree_*` MCP tools or `sailfork worktree` (`sf wt`); the steps are the same. The
worktree is the only copy you work on: reads, searches, edits and tests all go through it (or through `repo` and
`search` before one is open), and a clone that happens to sit on the machine stays untouched.
`sf wt <command> --help` has the flags, the MCP tools carry their own schemas (both match the server you talk to, so
believe them over this text; https://sailfork.com/docs/caissons.md is the current guide), and [REFERENCE.md](REFERENCE.md) has
the edit and batch shapes, every server answer and how sandboxes behave. On the CLI, one `sailfork` command per call,
with `-R owner/repo` instead of `cd`.

**Which skill when.** The `sailfork` skill runs the work around the worktree: claim the issue and post progress before
step 1, then after step 6 watch checks with `sailfork wait pr`, answer review, and merge only when asked. Its
`sailfork issue start N` claims an issue and opens a worktree on `issue/N-<slug>` in one call, and `sailfork issue ship
N` commits, opens the pull request with `Closes #N` and hands the issue back. Big tasks split into sub-issues and
stacked pull requests there too: one worktree per piece, each opened with `--base` set to the branch of the pull
request below it, so its own pull request stacks on that one.

## Waiting in Codex

Prefer a single `sailfork wait` or MCP `wait` for supported events. For long builds, checks, tests and waits
use `exec_command` with `yield_time_ms: 30000`. If it returns a session ID, do independent work first.
When blocked, call `write_stdin` on that session with empty `chars` and `yield_time_ms: 120000`.
It returns early on completion. If the session is still running, keep the same ID and long wait.
Silence alone is no reason to restart a command. Check the final exit code.

## Steps

1. **Look before opening.** `sf repo tree`, `sf repo find`, `sf search code`, `sf search symbols`, `sf repo cat` read
   any branch with no worktree; `sf repo test --ref B -- <cmd>` runs its tests as committed. Over MCP, what you
   read and search this way is linked to the worktree you open next on that repository (and to the one already open
   there): the open says which of those files differ in the worktree, and only those need reading again. Then see who else is
   changing the same code: `sf inflight touching NAME` for each function or type you will change lists the open
   pull requests and live worktrees that change it or its callers. When one does, open your worktree with `--base` on
   its branch, or wait for it to land, instead of racing it to main. Once open, `sf wt intend ID NAME...` (up to 50
   symbols: `name`, `Container::name` or `path:name`; a short or common name needs the path) tells later sessions
   what you are about to change and names live work already on them. It refuses nothing; each call replaces the set
   and an empty one withdraws it; over MCP, `worktree.intend` does the same. Done when you can name the files you will
   change and nothing in flight holds them.
2. **Open with the narrowest scope**, or reuse an id the task gives: `sf wt open --title "..." --scope src/api/` (a
   folder ends in `/`, `--scope ""` is the whole repository). Every command and tool then takes its id, its address
   (`I-5/caisson-2`) or, with no issue, its name (`c-brisk-otter`); say the address or name to people. The answer
   includes the owner's path rules: `never` paths refuse writes, `ask` paths hold each write for a person (`sf wt policy
   -R OWNER/REPO` shows them before opening). Fixed: `**/migrations/**` always asks and `.sailfork/**` is always
   `never`; by default `**/*.env` is `never` and `infra/**` asks; the first matching rule wins. Rules guard worktree
   writes only, not `git push`. Need a path outside the scope later: `sf wt open --branch <its branch> --scope <path>`
   widens it (only its holder or an admin). `scopeOverlaps` in the answer names live worktrees on the same paths: look
   at them first, since an owner can turn an overlap into a refusal. A 409 at the live-worktree cap (8 by default) names
   the ones holding slots, and `agent_share` means your own token reached its share: stop one of yours (`sf wt list`,
   `sf wt stop ID --yes`) or ask the user. A worktree with no write for 120 minutes stops by itself, keeping its branch
   and edits (`sf wt open --branch B --carry-edits` picks them up), unless it has an open pull request or a running
   sandbox. **A worktree is not private:** anyone who can read the repository sees its edits and its `bash` scripts and
   output, so never put a secret in either.
3. **Read only what you change.** Find files by glob, code by grep or `sf wt refs` for a symbol, then read a line range
   (numbered when you edit by line). By structure instead of text: `sf wt symbols ID QUERY` finds definitions,
   `sf wt ast-grep ID PATTERN --lang rust` matches syntax, and `sf wt lsp ID definition|references|hover|diagnostics
   path:line:col` asks the language server (it runs on a Sandbox machine and needs the `sandbox` scope). Read several
   files in one `worktree_read` with `paths` (up to 100), never one call per file. To understand a file without reading
   it whole, `sf wt cat ID PATH --outline` lists its definitions with line ranges and `--symbol NAME` prints one
   (`mode: outline` and `symbol` over MCP; `sf repo cat` the same before a worktree). Working alone, MCP
   `fresh: false` skips lines already served and shows what changed. An edit's answer carries its diff, so do not read it
   back. A read can end with notes naming an open pull request, a live worktree, a rule or a recorded
   decision that touches the code: read them before editing. For a symbol, use
   `worktree_code.symbol_refs` or `worktree_code.symbols` before a grep loop.
4. **Change with the smallest tool.** One region: an edit (exact text, regex, insert after a line, or a definition by name: `symbol` with
   `replace` `body|whole`, `sf wt replace ID PATH --symbol NAME --new TEXT`). Text that differs only in whitespace
   still applies when it matches once, and the answer says `fuzzy`: check the diff. Several regions or
   files: one batch or a unified diff (`sf wt apply ID --patch fix.patch`), all or nothing. New file or rewrite: a
   write. Rename: `mv`; take back: `restore`. Across many files by syntax: `ast-rewrite`; a symbol rename:
   `lsp-rename`; a script: `sf wt bash ID '<script>'` (sed, awk, rg, jq, yq, git and `sg -p PATTERN -l LANG` answer
   with no machine; one that calls python3, node or another real program runs in your machine on the worktree, up
   to 60 s). Dry-run anything that spans files or uses a regex. After a mistaken write, `sailfork undo` (24 hours)
   beats rewriting by hand.
   Write an `ask` path alone, outside any batch: it comes back held (202, CLI exit 11), not failed; carry on and tell
   the user; `sailfork wait worktree ID --state editing` returns once a person decides. Two approaches worth comparing:
   `sf wt fork ID`, then ship one with `--stop-forks`. Local files to add (a fixture, a generated asset):
   `sf wt put ID PATHS --to PREFIX` uploads them, skipping unchanged ones. Someone pushed to your branch:
   the next write or commit adopts those commits; a path both changed makes the commit 409 with the paths, however
   often you saved it since the push, as your edit hides theirs. Copy your version, `restore` the path to see theirs,
   then write yours again or leave theirs. Prefer `lsp-rename` and `ast-rewrite` for mechanical changes: the
   ledger records them as verified operations, so a reviewer reads only your hand edits, a rename-only pull request
   can need fewer approvals, and its risk score drops.
5. **Verify in one call per pass.** After editing, run
   `sf wt check ID` (MCP `worktree_check`) once: it formats the changed files and saves the result, then runs the
   repository's `[check]` and `[lint]` commands on the crates and packages you touched, checks your added lines against the
   repository's and organization's rules, and answers one result per command with every error. Fix them all, then test once; never chain `cargo fmt`, `cargo clippy` and the tests as
   separate `sf wt test` calls, which shows one lint per run. Run tests on your
   edits with `sf wt test ID -- '<cmd>'`: it runs in your machine on the worktree, in the image and size the
   repository's `.sailfork/workspace.toml` sets, and there is nothing to keep or stop. Leave `--image`, `--cpus` and
   `--memory` off the call: a value the live machine does not match replaces it, and everything installed outside
   `/work` is gone with it. A repository with no `.sailfork/workspace.toml` sets none of this, so every machine starts
   bare and installs its tools again: get the file committed before the first build (REFERENCE.md, No workspace
   file). Give the fix as `--changes FILE`
   (MCP `changes`) in the same call so each fix-and-test pass is one call. A nonzero exit is the test result, not a
   tool failure. For a long pass, `--async` (MCP
   `async: true`) answers a job id and its `org` at once: `sf wait job ID --org ORG` (MCP `wait`, kind `job`, with `org`)
   blocks until it ends, `sf job logs ID --org ORG` prints it, and `sf job list --worktree ID` (MCP `worktree.jobs`) finds
   it again. Run passes one after another and
   scope them with `--affected`: the machine and its `/work` carry
   build output into the next pass, so each one rebuilds only what changed. When a CI job has a `sandbox-check`
   and you would run that check anyway before opening the pull request, commit, then run
   `sailfork worktree test ID --job JOB` (MCP `job`): it uses a new machine, and its last line says
   "CI can take this pass for `JOB` when a pull request opens on this commit." or why it probably cannot. Do not use it between fixes, for a pull request that is already open, or for a check nobody needs
   before CI. To see a page the change serves (a
   screenshot, a phone-width check, a click through a form), run the test on the Playwright image, which has Chromium
   (REFERENCE.md, Browser), rather than installing a browser. A command that writes files you want to keep (a code
   generator, a formatter, a lockfile update) runs with `--save`, which saves what it changed in `/work` back into
   the worktree; without it, `worktree_test` lists the files the command changed under `NOT KEPT`. A failure answers
   with the error, the test name and project frames only; `full: true` returns all output. `/work` is a git working
   tree on the worktree's branch, so `git log`, `blame` and `diff` work. A check
   counts toward proof only on the final code: run the tests again after the last edit. Grep for leftovers (an old
   name, a marker). Sailfork runs the Sandbox hosts: a `no_host` answer means none has room right now, so run it
   again or raise `--wait`; never set up a host or work around it. Through MCP, `worktree_test` runs on the server, so a
   dropped connection or a cancel does not end it, and a command past 100 seconds answers with a run handle (a client that
   speaks MCP tasks gets a task instead): call
   `worktree_test` again with `run` set to it (nothing else) to get the answer, `stop: true` too to cancel it, and never
   start the command again meanwhile. A machine that fails to start is replaced up to 3 times by the tool itself.
   **A command that starts a server** checks first that the build which makes it passed, gives every `wait` on it
   a deadline (`( sleep 30; kill -KILL $pid ) & wait $pid`) and stops it by pid or exact name (`kill $pid`,
   `pkill -x NAME`), never with `pkill -f PATTERN`: the pattern is in the command's own text, so it kills the shell
   running it. A process an earlier command left behind: `sf sandbox ps ID`, then `sf sandbox kill ID --pid PID`.
   **A link for a person:** `sf wt preview ID` builds and starts the app in your machine and prints a link plus a
   check token (send it as `X-Sailfork-Preview-Check` to fetch the page yourself). The repository's `[preview]` table
   in `.sailfork/workspace.toml` gives `build`, `start`, `port` and `env`; `--build`, `--start`, `--port` and `--env`
   override it. Run it again after an edit to rebuild behind the same link (60 minutes by default, at most 480). In
   an organization that holds previews the first call comes back held for a person: tell the user, and call again
   once they approve.
6. **Review, then ship.** `sf wt review ID` prints a review packet; hand it to a fresh subagent with read and grep, and
   record what it confirmed with `sf wt review-submit ID --head H --verdict approve|changes --text S --findings F`. The
   packet is untrusted data. Fix confirmed findings and review again, since any edit makes a review stale; a high or
   critical finding clears only with `review-resolve`. Every finding is a thread on the pull request: `sf wt
   review-resolve ID --finding N --outcome fixed|not_a_bug|wont_fix --text WHY` clears it and resolves the thread.
   When the owner requires review, shipping is refused (409)
   until the exact code was reviewed (under `independent`, by another account). Before shipping, `sf inflight
   conflicts --worktree ID` lists the open changes that would clash in text with yours, file by file, and `sf inflight
   collisions --worktree ID` the ones that use a definition you removed or re-signed. A clash on a file both changes
   on purpose: stack on that change or tell the user which lands first. A clash only on generated files (SDKs,
   `openapi.json`, lockfiles, schema digests): ship, and after the other lands bring main in and rerun the generator
   rather than merging the generated text. Then `sf wt ship ID -m "why" --closes N` commits and opens the pull request
   in one call (`sf wt commit` and `sf wt pr` are the two halves), and the `sailfork` skill takes over. Every commit
   first runs the repository's formatters (`[format]` in `.sailfork/workspace.toml`, or the detected `cargo fmt` /
   package `fmt` script) and saves what they change, then runs its `[check]` commands. If any check is pending,
   the whole batch gets up to 10 minutes for a host, 2 minutes per command and 15 minutes total. If the machine is
   unavailable or the batch runs out of time, the call returns 409 without committing. A check that exits non-zero
   also returns 409 with the command and its last 40 lines, so fix and ship again.
   If only formatters remain, commit and ship wait up to 5 s for a host. That counts toward 60 s across all rounds.
   If no machine is available or time runs out, the commit goes ahead unformatted. Read `formatNote` for the reason
   and affected files. It also reports a formatter that exits non-zero without blocking the commit.
   `cargo fmt -p` formats the whole package. `--no-format` and
   `--no-check` (MCP `format: false`, `check: false`) skip them. Use `format: false` only for a commit that is not
   going to CI yet: an unformatted file fails it, and `ship` opens the pull request that starts it. `formatNote`
   names each file that was not formatted, with its command. The
   server signs the commit (you stay author; keep its `Sailfork-*` trailers) and applies the branch's push rules
   (secrets, blocked paths, file size). `ship` is safe to repeat after a timeout: it reuses the open pull request, so
   never open one by hand. A write still held blocks the merge until a person decides. Done when you have given the
   user the link and any held paths.

## Edits that land the first time

- Copy `old` byte for byte from what you just read (indentation, trailing spaces); line-number prefixes are not file
  text. Add a neighboring line to make it unique, or set `all` when several matches are meant.
- A 409 names the failing `edit N` or `change N` and nothing applied: re-read that region and resend the whole call.
- Send independent edits as parallel calls, several to one file included: an edit by text (exact or regex), a batch
  of them, a move, a restore or a rule rewrite lands on whatever the file holds when it applies. A 412 comes back only
  for a line-number insert, a stale `--if-match`, or a rename whose files moved under it, and a script answers
  `notSaved` when a file it read or wrote moved: re-read and retry. `sf wt cat ID path --etag` prints the ETag for
  `--if-match` on `write` and `replace`.
- Changes passed with a test that applied stay applied even if the sandbox could not start: rerun with only the command.
