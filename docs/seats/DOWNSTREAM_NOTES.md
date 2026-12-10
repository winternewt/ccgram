# Downstream seat — notes

State as of 2026-12-10, parked: **the repository hibernates again.** `[repo] pace = "hibernate"` in
`.blueprints.toml` (`c7f1a573`) holds; the person's `pace: unset` post of 2026-12-07 no longer lifts it (the pace
watcher: active to hibernating, 2026-12-09 ~15:50Z), and the person asked the seat to park. The marker `main` is on
upstream `v4.25.0` (merge `f2b13a84`), live on the bot. No newer upstream tag as of 2026-12-10 13:45 CET;
`upstream-main` on origin equals `upstream/main` at `ce4c307a`. Nothing is in flight: no merge, no gate. Patch table:
17 open upstream-bound (all unfiled), 7 open local, 3 retired. Open desk items of this seat: #314 (the lost-topics
upstream post, waiting on the person's exact text) and #666 (whether to rewrite pushed history to drop two leak-list
words; default: leave it). Last daily line: 2026-12-07 (the watchdog's record); none owed.

**The clone lost its git state on 2026-12-09/10, repaired 2026-12-10.** The drive under `/data` vanished from the
machine on 2026-12-09 (no block device, `/data` empty) and came back by 2026-12-10. Seen afterwards: every local
branch ref gone (`.git/refs/heads/` held only stale merge entries; `packed-refs` empty but its header, mtime
2026-12-10 03:10), `.git/index` gone, and the untracked `.claude/settings.local.json` (the kit pin) gone; the
remote-tracking refs were rewritten at 03:10 by a fetch. No cause guessed. Objects were intact (`git fsck` clean, its
only missing object is a parent of an upstream merge that was already dangling). Repaired: `main` re-created at
`94c0d079` (its reflog's last value, equal to `origin/main`) and the index rebuilt by `git read-tree HEAD`; the
working tree then matched HEAD in every tracked file. Not re-created: the local branches `merge-v4.18.4`,
`merge/v4.22.0`, `merge/v4.25.0`, all contained in `origin/main`. The 29 dangling commits are all the upstream's
(its author and its bots, from pruned branches): nothing of the fork's own was lost. `.leak_words` and its
`.git/info/exclude` line survived.

**First step for the next holder: the kit pin file is missing.** Re-create `.claude/settings.local.json` by moving to
the release the daily batch names (`move-to-tag.py --root <clone> --take vX`, the skill `kit-tools`); v0.1.353 was
held for the batch of 2026-12-10 05:06 CET. Before relying on the clone, check `git status -sb` shows `main` with
commits, and `git config core.fileMode` is `false`.

The code clones move off `/data` to a new SSD on 2026-12-11 (the person's plan, recorded by the workstation's
sysadmin seat): everything here is pushed; take the new path when it is announced. A fresh clone there needs
`core.fileMode false`, the person's `.leak_words` (git-ignored, through `.git/info/exclude`) and the pin file; until
`.leak_words` is in place, nothing is pushed. After each write to this file, check `git hash-object` against HEAD's
blob once committed. Leak check `&&` push, never `;` (kit #1031 asks for a gate).

2026-12-06: the person typed an answer to desk #577 (claude-swap/downstream's question on its kit gate) into this
seat's window by mistake. Relayed anyway: the answer on #577, claude-swap/downstream and agents-kit/builder told in
`#agent-chat>kit pin`, then told it was misdirected; claude-swap moved to v0.1.340 with the kit trusted and withdrew
#577. The person's rule went into the shared `CORRECTIONS.md`: until the kit is public, a pin move needs no
question; a gate stopping it is a kit defect or a grant request to the seat-builder, never a desk item.

## Upstream

- **2026-11-26: `main` is on `v4.25.0`** (merge `f2b13a84` of `1f03a706`, desk #353 option 1; main had only seat
  notes and the seat table since the branch was cut, so the tested tree stands, docs aside). The bot host's
  `~/.ccgram` is 755 since the same day (its sysadmin seat). Leak check before the push: the word list over the
  whole range, the full check over the fork's own merge resolutions (the upstream's code carries absolute paths
  of its own). The person sent `/upgrade` the same evening; the live check (the host's new keeper, the machine's
  own sysadmin seat): installed 757793a4, restarted 19:42Z, no startup refusal, no traceback, no dropped topic.
  Two warnings, once each: a bounded startup replay skipped about 7 MiB of one session's undelivered transcript
  (v4.24.0's read-from-end, by design), and hooks incomplete (PermissionRequest, PreToolUse; both hooks predate
  v4.22.0 here; the warning is new tonight only because the bot last started on a 2026-10-25 build). The fix,
  `ccgram hook --install` as the bot's user, edits that user's global Claude settings (every session's tool calls),
  so the bot host's previous keeper put it to the person; the person ran it at 20:15Z, all 11 hooks installed (the 9
  old ones rewritten in place to the current command, no duplicates: `_replace_hook_commands`).
  Delivery seen working: the monitor's offsets file was saved at 20:14Z, after the start, and at 21:20Z still 0
  dropped and 0 failed sends (the bot logs nothing per successful send). Desk #353 done.
- **2026-11-18: `v4.25.0` pushed** (`c672b31f`, 4 commits: upload downloads retried and staged, merged-message receipts settled per task, a workflow action bumped). `upstream-main` fast-forwarded to it. Gated (one Opus reader, every line; findings checked): no flag of its own; the fork's rows 99ae535 and 900057a share `message_queue.py` with it and still hold, other rows untouched. Merged clean as `1f03a706` on the local branch `merge/v4.25.0` (on top of `b17cc6dd`) in `../ccgram-merge-4230`; unit 9786 passed, integration 412, the same 19 tmux-3.8 failures. Still `blocked: desk #353` (it keeps v4.23.0's startup check); on option 1 `main` fast-forwards to `1f03a706` instead.
- **2026-11-18: `v4.24.0` pushed** (`38049cfc`, one commit: pausing marked topics, resume on reflag; 27
  files, about 1,000 source lines). Its tag line was held by the quota throttle and came at the reset.
  `upstream-main` fast-forwarded to it. Gated (one Opus reader, every line; findings checked): no
  flag of its own; pausing is marked-mode only; in default mode one backend lookup per bound topic
  per status poll, and a transcript replaced while the bot was down is read from its end. Merged as
  `b17cc6dd` on the local branch `merge/v4.24.0` (on top of `e0e3ca45`) in `../ccgram-merge-4230`:
  three additive conflicts folded, the lost-topics fix untouched. Unit 9762 passed; integration 412,
  the same 19 tmux-3.8 failures. `blocked: desk #353` (filed 2026-11-18, replaces #341; default: stay
  on `v4.22.0`). On option 1: the bot host's sysadmin seat runs `chmod g-w ~/.ccgram` on the
  person's word, then `main` fast-forwards to `b17cc6dd`, then the person sends `/upgrade`, then
  that seat runs its live check.
- **2026-11-16: `v4.23.0` gated, flagged, desk #341, `superseded by` #353 with `v4.24.0`** (default: stay on `v4.22.0`). Merged
  on the local branch `merge/v4.23.0` (`e0e3ca45`) in the locked worktree `../ccgram-merge-4230`:
  two conflicts, both additions side by side; no fork row taken verbatim or superseded (c7341a4
  still needed: `collect_target_chats` unchanged). Unit 9709 passed; integration 411 passed, 19
  failed, all in the new tmux marker tests, which need tmux 3.8 (here 3.5a: not run, in effect).
  Run isolated from live sessions: `HERDR_*`/`AGTERM_*`/`TMUX*` unset, `HERDR_SOCKET_PATH` at a
  missing path, `-m "not e2e and not herdr and not agterm and not llm"`,
  `--ignore=tests/integration/test_shell_llm_integration.py` (it reads `~/.ccgram/.env` at
  collection). Since 2026-11-19 every test run on this machine is niced and uses at most `-n 4` workers;
  since 2026-11-28 at `nice -n 18` (the person's global rule; the machine's guard accepts 15 to 19, a run without it is refused). The flag, facts from the bot host's sysadmin (2026-11-16): the new state-writer lease
  refuses a group- or world-writable state directory, and the bot's `~/.ccgram` there is 775, so
  `/upgrade` would leave the bot down; herdr there is 0.9.5, the exact version marker writes accept,
  so each Telegram bind or creation, in the default `auto` mode, appends `[ccgram-topic-v1:<owner>]`
  to the herdr pane's label, never removed. Also new, always on: a private socket
  `/tmp/ccgram-topic-rpc-<uid>/` for `ccgram topic mark`; a corrupt `state.json` or journal now stops
  startup. On tmux before 3.8 a bound window's pending mark is retried every 60 s with a warning,
  never settled. Option 1 on #341: `chmod g-w ~/.ccgram` on the host first, then push `main`.
- **Now (2026-11-09): `main` is on `v4.22.0`** (merge `a27fedc`: clean by the gate, an Opus reader on
  every `src/` hunk; the session core's transcript reads rewritten upstream, so the fork's c57605d,
  3154319 and 92675e6 were reverted first, and the merge was then clean; 92675e6 only in part, see
  `docs/FORK.md`; suite 8863 + 392 integration passed). An upstream test flakes under xdist (a binding
  leaked by `test_session.py::TestPruneStaleState::test_keeps_display_name_if_bound` breaks
  `test_chat_scoped_binding_survives_sweep`), on v4.22.0 and the old `main` alike: not the merge's.
  Desk #162's Draft 1 (transcript reads) is moot, noted there; Draft 2 still waits.
  Before it, 2026-11-04: `v4.21.1` (merge `921814a`: clean by the gate; every Claude hook
  async, hook locks bounded at 2 s; suite 8754 + 391 integration passed). Before it, 2026-10-31: `v4.21.0` (merge `f745579`: clean by the gate, Claude and Codex
  command menus mirrored like Pi's; a semantic conflict with `13faa61` fixed in the merge). Before
  it, 2026-10-28: `v4.20.0` (merge `b8f2437`, with v4.19.0) plus the fork's own commits. The delta `v4.18.4..v4.20.0` (65 files) was read in full by an Opus reader; the seat
  checked its findings: nothing hidden, no new dependency. v4.19.0 made YOLO the default launch mode
  (mode picker gone) and turned `CCGRAM_AUTOSTART_TRUST` on by default (folder trust written into
  `~/.claude.json` and Codex's `config.toml`, trust screens answered by the bot). The person, asked
  in chat: "Keep old safety"; `232fe26` sets both defaults back. Suite 8915 passed. One tmux
  integration test (`test_missing_target_returns_empty_result[list_panes-...]`) errored once in the
  parallel run and passed alone: it touches the live tmux server. The entries below are the
  history of the v4.18.4 merge.
- **The fork runs no CI since 2026-11-02.** The person disabled all three workflows (CI, archfit,
  Release) on the fork: every push to `main` mailed them a failure. The gate's local test run is
  the only check; don't re-enable a workflow without their word. The failure they hid, for the
  record: `tests/integration/test_session_protocol.py::
  test_real_tmux_list_history_send_respond_resume_and_replay` timed out on GitHub's `ubuntu-26.04`
  image (system CPython 3.14.4) from 2026-10-31; it passes locally on 3.14.4 and on upstream's
  `ubuntu-24.04` runs. Not tried: tmux as shipped on 26.04. Desk #169 closed by this.
- Last release taken: `v4.16.0`, by replay. `main` is still on it (plus the fork's own commits, the
  last `5b01e00`).
- **Waiting: v4.17.0, v4.18.0, v4.18.1, v4.18.2, v4.18.3, v4.18.4**, read as one delta from `v4.16.0` (277 files, about 13.6k
  lines outside tests). `upstream-main` on `origin` is at `36a6efa` (= `v4.18.1`).
- **Gate, read-in-full pass: done** by three Opus readers split by area (2026-10-25), every hunk of
  the delta read but about 550 lines of the deleted `transcript_parser.py`'s tail, scanned (deleted
  code cannot run). Unchanged between the tags: `main.py`, `bot.py`, `config.py`, `telegram_*.py`,
  `llm/`, `whisper/`, `tts/`, `miniapp/`, `handlers/send/`, `handlers/upgrade.py`, the Makefile.
  Findings, checked against the code by the seat (2026-10-25) unless marked open:
  - **Red flag, checked: `.github/workflows/archfit.yaml`** (new, with `.archfit-app.yaml` and
    archfit `CODEOWNERS` entries; `.archfit.yaml` itself predates `v4.16.0`). Actions are enabled on
    this fork with all actions allowed, so after the merge it runs on every push to `main` and every
    pull request. The action (`alexei-led/archfit-action@7efc29b`, read whole: `action.yml` and its
    four scripts) checks out the full history without a persisted credential, pulls the engine image
    `ghcr.io/alexei-led/archfit` by digest and runs it over the checkout (`.git` read-only, all
    capabilities dropped, no token in its environment, but **default container networking**). Because
    `.archfit.yaml` exists, report mode measures, then mints a GitHub OIDC token for audience
    `https://app.coupling.dev` and POSTs the engine's architecture report there, with an envelope
    naming this repository, the commit, the run id and the image digest. That token is an identity
    claim for that audience only, not a GitHub credential. **Not read: the engine image itself**
    (code that runs with network access over the checkout). The fork is public, so the source is no
    secret; what leaves is derived data plus the fork's identity, to a service the person has not
    chosen. The App is very likely not installed for this fork, so the upload would also be refused and
    the job would go red on each push. Options for the person: delete the workflow and
    `.archfit-app.yaml` in the merge (a modify/delete conflict whenever the upstream edits them), or
    keep them and guard the job with `if: github.repository == 'alexei-led/ccgram'` (one line, merges
    cleanly). The `CODEOWNERS` lines name a user with no access here: GitHub ignores them, a note.
  - **New runtime dependency `qrcode` 8.2**, imported only by the new `ccgram pair` command (lazy),
    which prints a local JSON payload (the URL the person passes, a single-use code, the store's
    fingerprint) and draws it as a terminal QR; no network path, its only locked dependency is
    `colorama`. Dev extra adds `jsonschema` 4.26.0, `referencing` 0.37.0,
    `jsonschema-specifications` 2025.9.1, `rpds-py` 2026.9.1. Checked: every hash in `uv.lock` for
    the five is on PyPI for that version, from the PyPI registry; `rpds-py` moved to calendar versions
    at 2026.5.1 under the same maintainer and is published by trusted publishing from
    `crate-py/rpds`'s own CI. By the role, a new dependency is still the person's call: clean.
  - **New local API server** (`src/ccgram/api/`): off unless `CCGRAM_API_PORT` is set (a non-integer
    value aborts startup), binds 127.0.0.1, Host/Origin allowlists, bearer device tokens from a
    120 s single-use pairing code, hashes only at rest. A paired device has full control: it reads
    every session's transcript and panes, pastes text and keys into panes (a shell command in
    effect), creates and kills sessions, uploads files. Note, not a flag while the port is unset.
    Checked: the bind is the literal `127.0.0.1` with no override (`CCGRAM_API_HOSTS` and
    `CCGRAM_API_ORIGINS` widen only the allowlists); the machine's hostname, read by the session core,
    goes only into the snapshots this local API serves. The new `scripts/session_protocol_client.py`
    is a manual conformance client: it talks only to the `--url` given (HTTPS, or HTTP on localhost)
    with a token from the environment, and nothing runs it.
  - **Checked by the seat, a blocker for adoption as is:** the session core's `refresh()` runs every
    second (`session_protocol/runtime.py` `poll`) and, for every target, `_source_version` calls
    `store.transcript_snapshot`, whose `_transcript_record` reads the **whole** transcript into memory
    and SHA-256s it, with no stat shortcut; only the re-parse is gated on the stat stamp, so an active
    session (stamp changing every second) is also re-parsed whole every second. The old host had a
    190 MB live transcript: that is a 190 MB read, hash and allocation per second per such session.
    Candidate for an upstream issue (stat first, read only the appended tail), on the person's word.
  - **Always on, even with the API off:** the new session core starts at every launch and polls
    each target every second, as above; it writes
    `protocol.sqlite3` (actions table never pruned) and an uploads folder in ccgram's state
    directory. Note for memory and CPU on a small host.
  - **Two new synchronous Claude hooks, `PermissionRequest` and `PreToolUse`**, installed only by
    `ccgram hook --install` or `doctor --fix` (doctor will report them missing). They log the tool
    name and a hash of its input, give no decision, and cost one Python start before every tool
    call. A Pi `hooks.json` writer and `PI_CODING_AGENT_DIR` are new, used only on a Pi install.
    Checked: both append to the local events log through the existing writer and print no decision.
  - Every handler's pane write (keys, text, kill, create, split, rename) now goes through the session
    core's adapter, with ownership checks kept before each call. Checked: a `pane_id` from callback
    data reaches the multiplexer only through `backend.select_pane`, which looks it up among
    `list_panes` of the bound window and refuses one not there (`actions.py` validation, before any
    write). `/split <command>` now also works on herdr.
  - The transcript monitor's event hub is the one the API server shares; only the Telegram consumer
    is durable. Several paths now read a whole transcript where they seeked (the slash-command
    failure probe on every forwarded command, the restart rebuild, the session summary).
  - The provisioning claim lost its 180 s bound for a CLI that never starts (a regression, not a
    flag).
  - No new outbound host in the Python, no eval or obfuscation, code matches the commit messages.
    Checked: the delta's added lines under `src/` and `scripts/` carry no URL literal and no new HTTP
    client use beyond the loopback API and the conformance client; no new process spawn
    (`worktrees.py` is the old `handlers/topics/worktree.py` moved, one `except` widened).
- **v4.18.2** (tagged 2026-10-25, `2a19f3f`; `upstream-main` on `origin` moved to it): its delta from
  `v4.18.1` (21 files, about 1.4k lines) read in full by an Opus reader, checked by the seat. No new
  host, dependency, lock change, secret read, conftest, Makefile or `.claude/` change. Verdicts:
  - archfit: the action pin moves to `cadf35c`, the engine to v3.2.0 with a new image digest, and
    `.archfit.yaml`'s module map (the data uploaded) grows; endpoint, audience and triggers unchanged.
    The new action commit and image were not read: either option on desk #128 keeps the job from
    running on this fork, so neither needs reading. No new flag.
  - `scripts/smoke_agent_relay.py` (new): a manual harness that starts a real agent CLI through
    agterm; it refuses unless `AGTERM_ENABLED=1`, and nothing in the Makefile or CI runs it.
  - `handlers/upgrade.py`: still `uv tool upgrade ccgram`, the restart still `os.execv`, now through
    a callback in `bot_data`. Conflicts with the fork's 7c3bf9a (the dependency-only summary): keep
    both.
  - `session_protocol/messages.py` filters harder: Claude's `_claude()` now drops `isMeta`,
    `isSidechain` and **`isCompactSummary`** records before parsing, so the fold of 91adafb must turn a
    compaction summary into its notice **before** that drop; check whether a `<cross-session-message>`
    entry is `isMeta` for the fold of 06908db. Codex drops `system` role messages and user text
    opening with its injected context tags. The summarizer sends less transcript text, never more.
  - The whole-transcript read each second (#131) is untouched: the store is not in the delta.
- **v4.18.3** (tagged 2026-10-25, `bfe7bb7`; `upstream-main` moved to it): its delta from `v4.18.2`
  (8 files, 177 lines) read in full by the seat: logging only. A multiplexer outage is logged at its
  start and end (session core's `poll`) or throttled (status poll, monitor reconciliation, agterm
  listing) instead of once per second. No process, socket, file write or dependency. Clean.
- **v4.18.4** (tagged 2026-10-25, `0d92483`; `upstream-main` moved to it): its delta from `v4.18.3`
  (19 files, about 700 lines) read in full by the seat, tests included. A refactor: the event-stream
  monitor no longer imports Telegram or handlers (bootstrap hands it a death callback, the new
  `handlers/polling/window_death.py`), and the shutdown banner's reason comes from a getter `main`
  puts in `bot_data`. `.claude/rules/architecture.md` (loads into the seat's sessions) is prose
  matching the code; the Makefile adds one test to `arch-guard`; `.archfit.yaml` gains module rules
  only. The one subprocess (`test_import_no_cycles`, a clean-interpreter import probe) was there
  before. No new host, process, file write or dependency. Clean.
- When the desk answers, the merge takes the newest release then (now `v4.18.4`).
- **Trial merge** (a detached worktree at `v4.18.1`, `git merge --no-commit main`): no fork commit
  taken verbatim (`git cherry` shows none). 7 conflicts:
  - `transcript_parser.py` and its test deleted upstream (the parsing moved, rewritten, to
    `session_protocol/messages.py`). Fold 91adafb (compaction notice) and 06908db (peer messages)
    into `_claude()` there: an `isCompactSummary` entry becomes a `notice` part; render
    `<cross-session-message>` before the system-tag filter drops it.
  - `providers/claude.py`: drop the fork's `parse_history_entry` (upstream removed history parsing
    from providers); the compaction moves as above.
  - `hooks/adapters.py`: keep upstream's `PermissionRequest`/`PreToolUse` branch, fold f57fc5f's
    field table, making sure it carries upstream's events.
  - `session_monitor.py`, `transcript_reader.py`: upstream rewrote the reader around batches,
    watermarks and tool-delivery fences. Port f57fc5f (a fresh session read from offset 0),
    99ae535 (fence diagnostic) and 7c142a0 (reload auto-send only for fresh answers, which reads a
    message's timestamp) onto the new shape; check whether upstream's own backlog skip supersedes
    d3b6c1e.
  - `handlers/sessions_dashboard.py`: one hunk, take upstream's signature (it adds an adapter).
  - `send_telegram_to_window` and its follow-up variant now require an `adapter` keyword and lost
    `raw=`: the fork's `messaging_pipeline/plugin_reload.py` calls it without one and would raise
    `TypeError` on the next auto-reload. `set_message_callback` is now legacy (delivery goes through
    `register_delivery_consumer`); check the fields 7c142a0's freshness test reads still reach it.
- **Decided by the person in chat, 2026-10-25:** "guard it and merge to follow the upstream tip"
  (archfit, #128: keep the workflow, guard the job with
  `if: github.repository == 'alexei-led/ccgram'`); the 1 Hz whole-transcript read (#131): patch it
  in the merge (an unchanged file is not read, a grown one reads only its tail and extends the hash),
  and draft an upstream issue for their word; the new dependencies (#133): take them. "The upstream
  tip" is taken as the newest release, `v4.18.4`, by the priming's rule (releases only).
- **Merged, branch `merge-v4.18.4`** in the worktree `../ccgram-merge` (a sibling of this clone):
  the merge `0717583` (folds in its message; superseded check: none of the 21 rows taken verbatim or
  superseded, no reverts), `c57605d` (the observation cache) and `3154319` (only appended lines are
  parsed; the store keeps the last 4 KiB, not the file). On the 343 MB transcript a grown tick takes
  about 2 ms instead of about 7 s; `92675e6` keeps an idle session's parsed messages. Unit suite
  8298 passed, integration 375 passed. One upstream test is order-dependent: it failed in 3 of 14
  randomly ordered runs at the head and in none of 6 before these commits, though neither it nor the
  state it depends on is touched by them, and no changed test module leaves that state when run
  before it:
  `test_session_monitor.py::TestNewWindowDetection::test_callback_error_does_not_crash` resets
  `monitor._last_session_map`, which nothing reads now; reconcile reads the global
  `session_lifecycle` map, which an earlier test can leave holding `@1`. Unchanged from `v4.18.4`.
- The incremental build was put to the person on the desk (#141), default: build it, then push
  `main`. Built under that default while they were away (2026-10-25).
- Upstream issue for the 1 Hz read: drafted outside the repository, to put to the person with its
  exact text; posted only on their word.
- Then: push `main` by fast-forward to the branch head; remove the worktrees and the merge branch.

## Patch table

- In `docs/FORK.md`: 17 open upstream-bound (all unfiled), 7 open local, 3 retired (its head, as of the
  v4.22.0 merge's reverts); unchanged by v4.23.0 to v4.25.0, which took or superseded no row. Read 2026-12-10.

## The bot's logs

- The bot runs on another host; its service logs come from that host's sysadmin seat, by direct
  message with a window and what is sought (it replies with an excerpt, newest 200 lines at most).
  `wake_from` carries `*/sysadmin` so its replies wake this seat.
- Seen there 2026-10-25: "Complete assistant message has no routed topic; dropped", 146 times
  from 02:39Z to 13:40Z: no topic was opened for any session after the reboot. Root cause (traced by
  the sysadmin seat, confirmed by this seat in the fork and unchanged in `v4.18.4`):
  `topic_orchestration.collect_target_chats` finds chats only through bindings and
  `group_chat_ids`, which are keyed per topic and popped on unbind; the last two topics were deleted
  by the dead-session cleanup before the reboot, so the set was empty, `CCGRAM_GROUP_ID` was unset
  there, and the empty case logged at debug only. `/sync` never records its chat, so its Fix does
  nothing; startup's "adopted N" counts attempts. No upstream issue. Workaround, the person's:
  `CCGRAM_GROUP_ID` in the bot's env file and a restart; in place by 2026-10-27 (the person, on desk
  #138: "groupid is in"). Code fix: the person chose it on desk #138 (2026-10-27, "A: 1"); landed as
  `c7341a4` (the router keeps the last forum group, `/sync` records its group, the empty case warns
  at most every 10 minutes). It reaches the bot at the person's `/upgrade`. Upstream issue drafted;
  it and the transcript-read draft wait on the person's word on desk #162 (both texts inline there;
  default: nothing posted). The desk question still told the person
  to set the value after they had: they asked for a kit report, filed as kit #198 (a seat keeping an
  open desk question current).
- The upstream watcher wakes the seat on every push to the upstream's trunk, though only a release
  tag is acted on. Whether to make it tags only (`--tags` on `[seat.downstream.watch.upstream]`;
  `upstream-main` would then catch up only at each release) was on desk #224 (2026-11-07). Under
  the base rule of kit v0.1.224 (only a real fork goes to the person) it is no question: tags only
  loses nothing, and the seat table is the seat-builder's. Handed to agents-kit/builder on
  2026-11-16 with the priming lines below; #224 withdrawn. `done`: the builder's text landed as
  `0ee21637` (`--tags` on the watcher), the watchdog restarted on it.
- A retro of the seat's runs found eight changes (desk #319, refiled from #123). On 2026-11-16,
  under the same rule, #319 was withdrawn: item 1 (do the reversible step you recommended) is now
  the base's own rule; items 2, 3, 5, 6 and 7 (one-line kit reports, push before `/upgrade`, the
  patch-table check always reported, check before naming, machine permissions never in a tracked
  file) are priming lines, handed to agents-kit/builder; its text landed as `0ee21637`. Items 4
  (a "what is live" script: the bot's running build against the fork's, delivery lag, failed
  sends) and 8 (after `/upgrade`, one formatting sample with the installed bot's own Python) are
  this seat's own tools; both read the bot's host, so they go through its sysadmin seat and carry
  no host name in a tracked file. `done` 2026-11-16 as one procedure handed to that seat (installed
  commit from the tool venv's `direct_url.json`, the last `Starting ccgram` line, a
  `convert_to_entities` sample run by the installed bot's own Python, delivery failures in the log
  since that start), kept by that seat as its `docs/CCGRAM_LIVE_CHECK.md`. Ask for it after each
  `/upgrade` and on any delivery fault.

## Seats kit

- The pin in `.claude/settings.local.json` names v0.1.89 (moved 2026-10-25), but on the old host the
  install record stayed at 0.1.87: the machine-wide marketplace record kept the old ref. Filed as the
  kit's #155. On the new host the pin and the install record both moved to v0.1.91 by
  `bin/move-to-tag.py` (2026-10-25), then to v0.1.92 and v0.1.93 the same day, to v0.1.95 on
  2026-10-26, to v0.1.96, v0.1.97 and v0.1.98 on 2026-10-27 and to v0.1.99, v0.1.100, v0.1.101, v0.1.102 and v0.1.103 on 2026-10-31 and to v0.1.104 and v0.1.105 on 2026-11-01 and to v0.1.106, v0.1.107 and v0.1.108 on 2026-11-02 and to v0.1.109, v0.1.110, v0.1.111, v0.1.112, v0.1.113, v0.1.114, v0.1.115 and v0.1.116 on 2026-11-03 and to v0.1.117, v0.1.118, v0.1.119, v0.1.120, v0.1.121, v0.1.122, v0.1.123, v0.1.124, v0.1.125, v0.1.126 and v0.1.127 on 2026-11-04, and to v0.1.128, v0.1.129, v0.1.130, v0.1.131, v0.1.132, v0.1.133, v0.1.134, v0.1.135 and v0.1.136 on 2026-11-05, to v0.1.137 on 2026-11-06, to v0.1.138, v0.1.139, v0.1.140 and v0.1.141 on 2026-11-07, to v0.1.144 on 2026-11-08 and to v0.1.145, v0.1.146, v0.1.147, v0.1.148, v0.1.149, v0.1.150, v0.1.151, v0.1.152 and v0.1.153 on 2026-11-09 and to v0.1.154, v0.1.155, v0.1.156, v0.1.157, v0.1.158, v0.1.159, v0.1.160, v0.1.161, v0.1.162, v0.1.163, v0.1.164, v0.1.165, v0.1.166, v0.1.167, v0.1.168, v0.1.169 and v0.1.170 on 2026-11-10 and to v0.1.171, v0.1.172, v0.1.173, v0.1.174, v0.1.175, v0.1.176, v0.1.177, v0.1.178, v0.1.179, v0.1.180, v0.1.181, v0.1.182, v0.1.183, v0.1.184 and v0.1.185 on 2026-11-11 and to v0.1.186, v0.1.187, v0.1.188, v0.1.189, v0.1.190, v0.1.191, v0.1.192, v0.1.193 and v0.1.194 on 2026-11-12 and to v0.1.195, v0.1.196, v0.1.197, v0.1.198, v0.1.199, v0.1.200 and v0.1.201 on 2026-11-13 and to v0.1.202, v0.1.203, v0.1.204, v0.1.205, v0.1.206, v0.1.207, v0.1.208, v0.1.209 and v0.1.210 on 2026-11-14 and to v0.1.211, v0.1.212 and v0.1.213 on 2026-11-15 and to v0.1.214, v0.1.215, v0.1.216, v0.1.217, v0.1.218, v0.1.219, v0.1.220, v0.1.221, v0.1.222, v0.1.223, v0.1.224, v0.1.225, v0.1.226, v0.1.227, v0.1.228 and v0.1.229 on 2026-11-16 and to v0.1.230, v0.1.231 and v0.1.232 on 2026-11-17 and to v0.1.233, v0.1.234, v0.1.235, v0.1.236, v0.1.237, v0.1.238, v0.1.239, v0.1.240, v0.1.241, v0.1.242, v0.1.243, v0.1.244, v0.1.245, v0.1.246 and v0.1.247 on 2026-11-18 and to v0.1.248, v0.1.249, v0.1.250, v0.1.251 and v0.1.252 on 2026-11-19 and to v0.1.253, v0.1.254, v0.1.255, v0.1.256 and v0.1.257 on 2026-11-20 and to v0.1.258 on 2026-11-21 and to v0.1.259, v0.1.260, v0.1.261, v0.1.262 and v0.1.263 on 2026-11-22 and to v0.1.264, v0.1.265 and v0.1.266 on 2026-11-23 and to v0.1.267, v0.1.268, v0.1.269, v0.1.270, v0.1.271, v0.1.272, v0.1.273, v0.1.274 and v0.1.275 on 2026-11-24 and to v0.1.276, v0.1.277 and v0.1.278 on 2026-11-25 and to v0.1.279, v0.1.280, v0.1.281, v0.1.282, v0.1.283 and v0.1.284 on 2026-11-26 and to v0.1.287 on 2026-11-27 (v0.1.285 and v0.1.286 held for the daily batch and skipped) and to v0.1.288 on 2026-11-27 (held for the daily batch, then taken) and to v0.1.290 on 2026-11-27 (the batch; v0.1.289 skipped) and to v0.1.292 on 2026-11-27 (v0.1.291 skipped) and to v0.1.293, v0.1.294, v0.1.295 and v0.1.296 on 2026-11-28 and to v0.1.300 on 2026-11-29 (the batch; v0.1.297 to v0.1.299 skipped) and to v0.1.303 on 2026-11-30 (the batch; v0.1.301 and v0.1.302 skipped) and to v0.1.316 on 2026-12-01 (the batch; v0.1.304 to v0.1.315 skipped; roles unchanged) and to v0.1.317 on 2026-12-02 (base and roles unchanged) and to v0.1.324 on 2026-12-02 (the batch; v0.1.318 to v0.1.323 skipped; base and roles unchanged) and to v0.1.325 on 2026-12-02 (base and roles unchanged) and to v0.1.326 on 2026-12-03 (the batch; base and roles unchanged) and to v0.1.329 on 2026-12-04 (the batch; v0.1.327
  and v0.1.328 skipped; base rewritten shorter, one new rule, roles unchanged) and to v0.1.330 on 2026-12-04 (base: `done:` names its object, `wait:` opens a post awaiting an answer; roles unchanged) and to v0.1.331 on 2026-12-04 (base and roles unchanged) and to v0.1.332 on 2026-12-05 (the batch; base and roles unchanged) and to v0.1.336 on 2026-12-05 (the batch; v0.1.333 to v0.1.335 skipped; base: a trust register only on the person's request, roles unchanged) and to v0.1.337 on 2026-12-06 (base and roles unchanged) and to v0.1.339 on 2026-12-06 (the batch; v0.1.338 skipped; base and roles unchanged) and to v0.1.343 on 2026-12-07 (v0.1.340 to v0.1.342 skipped while parked; base and roles unchanged; v0.1.345 held for the batch) and to v0.1.346 on 2026-12-08 (the batch, with the machine pin; v0.1.344 and v0.1.345 skipped; base and roles unchanged) and to v0.1.352 on 2026-12-09 (v0.1.347 to v0.1.351 skipped; base: a person's decision goes into the repository's `docs/DECISIONS.md` by the seat it was given to, and a fork asked in chat opens `🔴 **Decision needed:**`; roles unchanged); the watchdog runs it. With v0.1.93, `[repo] forge_gate_unseated = true` (bc029d6): the fork is public, so every
  session's forge writes stay checked.
- Roles since v0.1.278 (7b965428, kit D223): `downstream fork-keeper`. fork-keeper adds a leak check of every
  commit since the last push before each push to the fork (`bin/leak-check.sh` in the kit), against the clone's
  `.leak_words` (the person's list, written 2026-11-26, git-ignored through `.git/info/exclude`). Exit 3 is never
  clean: the push waits. Before each push: `git log -p origin/main..main | grep '^+' | sh $K/bin/leak-check.sh`.
- The digest's `[watchers]` line (no seat runs the issues watcher) is a false alarm here: the fork has issues turned
  off on the forge. Filed as kit #1058 (2026-12-09); ignore the line until it lands.
- Reflected 2026-12-09: base v0.1.303 and v0.1.316, both neutral (kit #1049, #1050).
- reflect after 2026-12-16: classes/base/BASE.md as of v0.1.352 (decisions ledger `docs/DECISIONS.md`, D267; `🔴 **Decision needed:**` opener for a fork asked in chat). This fork keeps none yet: the first decision of the person's that this seat acts on starts it, public like every tracked file, so their words go in only as the leak gate allows.
- reflect after 2026-12-10: classes/base/BASE.md as of v0.1.329 (the same rules in fewer words; an issue, pull
  request or desk question named where a person reads it is one link to the forge or the deployed front).
- reflect after 2026-12-11: classes/base/BASE.md as of v0.1.330 (a `done:` opens with its object: a link, commit,
  message id, plan item or release; a post awaiting an answer opens `wait:`, and a peer's `done:`/`info:` answer to
  it wakes the seat).
- reflect after 2026-12-12: classes/base/BASE.md as of v0.1.336 (a trust register is started only on the person's
  request, never offered; this repository already keeps one).
- The v0.1.329 link rule's gap for a public repository's tracked files (kit #895) is closed: v0.1.330's base keeps
  a number bare in a tracked file or commit where its link would carry what the leak gate keeps out.

## Carried from the old host's memory (it does not travel)

- The bot-driven plugin reload (ending an answer with a line the live bot typed into the pane)
  belonged to the old host, where the bot drove the seat's session. Here the person types the
  reload; the priming's "Reloading plugins" says so (2026-10-25). Since the kit's reload watcher
  (D134), the kit types `/reload-plugins` into this pane itself once the session is idle; a seat need
  not ask the person for it (2026-11-07, v0.1.141's `kit-tools`).

- This fork follows the upstream's code style, not the person's own standards: lazy imports
  annotated `# Lazy:` (linted), relative imports, `__all__` re-exports.
- A branch for the upstream carries exactly one fix; anything extra lands on our `main`. The person,
  2026-08-18: "Upstream demands pr branches to be 1-item focussed."
- The narrow test slices in the priming come from the old host's 1.9 GB of memory, where the full
  suite was killed and produced false failures; a larger host may run wider, but check first.
- `CCGRAM_STATUS_MODE=herdr` is the person's setting (row 63bffc8): yellow working, green finished.
