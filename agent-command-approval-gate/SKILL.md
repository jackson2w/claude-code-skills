---
name: agent-command-approval-gate
description: This skill should be used when building or reviewing an approval gate that decides whether a self-hosted agent's shell command needs human approval — OpenClaw/Olu, Hermes/Chuka, or any agent whose exec tool needs a human in the loop for privileged or outbound actions. Covers the three command-matching designs and why only one is safe (substring over-gates, anchored regex under-gates, command-position tokenizer is correct by construction), the full wrapper-bypass catalogue, the heredoc/backtick false positive the tokenizer introduces and its provable fix, block-vs-gate as originating-vs-continuing, the refactor regression a unit harness structurally cannot catch, OpenClaw's 512-char approval cap, the three-case live-fire protocol, and drift detection for a gate living where no playbook deploys it. Built across `dfw` (OpenClaw `admin-changes-gate`) and `hermes` (Hermes `outbound-email-approval`) 2026-09-01 to 2026-09-05. Trigger phrases include "approval gate", "pre_tool_call hook", "before_tool_call", "gate agent commands", "requireApproval", "which commands need approval", "agent sent email without asking", "gate regex bypass", "sudo bypasses the gate", "command position matching", "tokenize shell command", "gate prompts on read-only commands", "false positive approval prompt", "hey compose blocked", "agent-send-email.sh gated", "approval description too large", "live-fire gate test", "gate manifest drift", "DANGEROUS_PATTERNS", "tools.exec.security full".
---

# Agent command approval gates

How to decide that a command an agent is about to run needs a human. Built and re-built across two
hosts over five days; every failure mode below is one that actually shipped.

The config-and-hook side of gating lives in `openclaw-deployment` (Gotcha 2, `tools.exec.security`
vs `ask`) and `hermes-agent-deployment` (`DANGEROUS_PATTERNS`, `approvals.mode`). **This skill is
about the part those don't cover: matching.** Getting the hook to fire is easy. Deciding *which*
commands it fires on is where every real bug was.

## Why matching is the hard part

An approval gate has exactly two ways to fail:

- **Under-gate** — a privileged command runs with no prompt. Silent. Presents as "no prompt fired",
  indistinguishable from the gate not being installed. This is the failure that matters.
- **Over-gate** — a harmless command prompts. Noisy, fail-safe, and *not* free: an approval the
  human clicks through without reading is worth less than no approval at all. Both implementations
  here carry that reasoning in their own headers.

So the target is not "match aggressively." It is **match exactly the invocations, and nothing that
merely mentions them.** That turns out to be a parsing problem, not a pattern problem.

## The three designs, in the order they get invented

Every implementation walks this path. Skip to design 3.

### 1. Substring — over-gates

```ts
re: /\bhey\s+compose\b/
```

`grep hey compose`, `cat` of a script containing the string, `ls -l /path/to/agent-send-email.sh`
— all prompt. Chuka found this first on hermes: a read-only inspection of the sender's own path
tripped a prompt. Safe, but it trains reflexive approval.

### 2. Anchored regex — UNDER-gates, do not ship this

The natural fix is to anchor to "start of a command":

```ts
re: /(?:^|[;&|]\s*|(?:^|\s)[A-Z_][A-Z0-9_]*=\S*\s+)hey\s+compose\b/
```

This looks right and is materially worse than what it replaced, because it moves the failure from
over-gating to under-gating. Verified bypasses against exactly this pattern:

| Shape | Why it slips |
|---|---|
| `sudo hey compose …` | `sudo` is not start-of-string, a separator, or an env assignment |
| `env` / `nohup` / `time` / `doas` / `command` / `exec` prefix | same |
| `$(hey compose …)` | `$(` is not in the separator class |
| `` `hey compose …` `` | backtick is not either |
| `( hey compose … )` | subshell open is not either |
| any invocation on line 2+ of a multi-line command | `^` without the `m` flag is start-of-*string* |

Each is patchable by adding an alternation. That is the tell that the design is wrong: **the next
wrapper someone invents is a new hole.** A regex cannot see command position because command
position is a property of shell grammar, not of text.

### 3. Command-position tokenizer — correct by construction

Split into segments at every point a new command can begin, strip the things that wrap a command
without changing which command it is, then match on `argv[0]`/`argv[1]`.

Reference implementation (hermes, Python — `outbound-email-approval/__init__.py`):

```python
_SEGMENT_SPLIT = re.compile(r"\|\||&&|[;|&\n]|\$\(|`|\(")
_TRANSPARENT_PREFIXES = frozenset(
    {"sudo", "env", "command", "exec", "nohup", "time", "builtin", "doas"}
)
_ENV_ASSIGNMENT = re.compile(r"^[A-Za-z_][A-Za-z0-9_]*=")

def _command_positions(command: str):
    """Yield the argv of each command position in a shell string."""
    for segment in _SEGMENT_SPLIT.split(command):
        tokens = segment.strip().split()
        index = 0
        while index < len(tokens) and (
            _ENV_ASSIGNMENT.match(tokens[index])
            or tokens[index] in _TRANSPARENT_PREFIXES
        ):
            index += 1
        if index < len(tokens):
            yield tokens[index:]
```

The TypeScript port (dfw) adds one thing worth copying — **basename comparison with a trailing-paren
strip**, because the splitter leaves `$(hey compose …)`'s closing paren attached to the last token:

```ts
function cmdWord(token: string | undefined): string {
  if (!token) return "";
  return (token.split("/").pop() ?? token).replace(/\)+$/, "");
}
```

`FOO=1 sudo /usr/local/bin/hey compose …` now presents as `["hey", "compose"]`; `grep hey compose`
presents as `["grep", …]`. Every bypass in the table above is covered without enumerating any of
them.

**But this minimal version is not complete — the 2026-11-16 script review proved it.** It strips
only bare prefixes, so anything that leaves a token in command position before the real command
gets through. All of these sent with no prompt on hermes until the tokenizer learned them:

| Shape | What the minimal tokenizer sees in command position |
|---|---|
| `sudo -u hermes hey compose`, `timeout 30 hey …`, `nice -n 5 hey …`, `chrt -f 10 hey …` | the wrapper's option or operand (`hermes`, `30`, `5`) |
| `/usr/bin/timeout 30 hey …` | a wrapper by full path (match wrappers by **basename**, like shells) |
| `xargs -i hey compose` / `-l` / `-e` / `--replace` | listing these as value-taking swallows `hey`: in GNU xargs their value is optional and must be attached; only `-I -n -L -P -d -E -s -a` take a separate value |
| `if true; then hey …`, `for …; do hey …`, `{ hey …; }`, `! hey …`, `case $x in a) hey …` | a reserved word or case pattern |
| `function f { hey …; }; f` | `function` and its name |
| `bash -c 'hey compose'`, `eval "hey compose"` | the shell / eval, unless its string is tokenized too |
| `"hey" compose`, `\hey compose` | quoting not removed |
| `flock /tmp/l hey …`, `systemd-run --user hey …`, `taskset 1 hey …`, `setpriv --reuid 1000 hey …`, `unbuffer`/`chronic`/`watch hey …` | the lock file, unit options, CPU mask or the wrapper itself (R-0252, 2026-12-20) |
| `su -c 'hey compose'`, `runuser -u x -c '…'`, `script -c '…' /dev/null`, `flock /tmp/l -c '…'` | a command **string** after `-c`/`--command`, which must be tokenized like `bash -c` (R-0252) |
| `find . -exec hey compose {} \;` (also `-execdir`, `-ok`, `-okdir`) | `find`; everything after `-exec` is a command position (R-0252) |

So a wrapper table needs each wrapper's value-taking options and leading operands, reserved words
need skipping, and **the terminal path must classify every command position with the most severe
winning** — stopping at the first gated hit turned `hey reply 1; hey compose …` into a prompt
rather than a block. The hermes plugin's `_WRAPPERS`/`_positions` and its
`outbound-email-approval-tests.py` (161 cases since R-0252/R-0254, 2026-12-20; hermes-ansible) are the current
reference. `taskset -p` runs nothing, so it is not a wrapper there. A script the gate cannot read in full (too
large, unreadable) is gated with an honest "could not inspect" approval message, never passed (R-0254).

**Keep substring matching for shapes where the string appearing anywhere means the mutation is in
play** — an admin-server endpoint like `127.0.0.1:8790/changes`, for instance. Those never
false-positive on reads, so the tokenizer buys nothing. Mixed matching is correct here, not lazy.

## The tokenizer's own false positive — know it before you ship

`SEGMENT_SPLIT` contains `\n` and a backtick. Both are correct for shell. Both mean **heredoc
bodies and markdown inline code spans get parsed as command positions.** Observed live on dfw
2026-09-05 when the agent wrote its own test results into a memory file:

```
GATED    cat >> notes.md <<'EOF' … prose containing `agent-send-email.sh --help` … EOF
GATED    echo `agent-send-email.sh --help`
BLOCKED  echo `hey compose --to a@b`
GATED    heredoc with agent-send-email.sh at the start of a line
silent   echo 'agent-send-email.sh --help is the command'    (no backtick)
silent   echo the script agent-send-email.sh exists           (mid-sentence)
```

The third line is the sharp end: **an agent cannot document its own gate**, because prose
mentioning the blocked command inside backticks is itself blocked. Agents write markdown
constantly — memory files, notes, handoff entries — so this fires in normal operation, not in
contrived cases.

**The fix: strip a quoted heredoc body only when the whole command is one cat/tee writing notes.**
`<<'EOF'` is literal — no expansion of `$( )`, backticks or variables — but *literal is not the
same as never run*. An earlier version of this skill said stripping quoted bodies "cannot create a
bypass"; that was false (2026-11-16 review). Each of these runs the body:

- `bash <<'EOF'` and `cat <<'EOF' | bash` — the receiver is a shell;
- write-then-run in the same command: `cat > /tmp/s <<'EOF' … EOF` followed by `bash /tmp/s`,
  `chmod +x /tmp/s && PATH=/tmp:$PATH s`, `at now -f /tmp/s`, `systemd-run`, `flock /tmp/l /tmp/s`,
  `script -qc /tmp/s` — a list of "runner" words is never complete;
- deferred: `tee -a ~/.bashrc <<'EOF'`, or a write into cron, systemd, a bin dir or the agent's
  own scripts directory.

What holds (hermes `_strip_quoted_heredocs`): strip only when the command is a single `cat`/`tee`
with a quoted heredoc (optionally after `cd <dir> &&`), no pipe, `$(`, `;` or `&` on the opener
line, **nothing at all after the terminator**, and a target that does not run later (startup files,
cron, systemd, bin dirs, the agent's scripts dir, `*.sh`/`*.py`). Anything else stays tokenized; a
false refusal there only over-gates. Unquoted `<<EOF` *does* expand and always stays tokenized.

Bare backticks outside a heredoc are the unfixable half: distinguishing markdown from command
substitution needs quoting state that a split-based tokenizer does not have. **Accept the
over-gating.** Removing backtick from the separator class to quiet it re-opens a genuine bypass,
and that trade is backwards.

## Block vs gate: originating vs continuing

Not a risk ranking. The line that held up in practice:

- **Block** the shape that is wrong no matter who approves it. On both hosts, `hey compose` sends
  as the human's own identity, so a prompt asks him to bless a message already addressed wrongly —
  and when it is the message he asked for, approving is the natural reflex. Blocking with a
  `blockReason` naming the correct path is better: the agent self-corrects in the same turn.
- **Gate** anything that continues an existing thread or sends as the agent's own identity.
- **Leave open** reads, search, triage, calendar, contacts, and drafts. `--draft` is the review
  lane — an unsent draft never leaves the account — so it stays open even for an otherwise blocked
  verb.
- Carve-outs need checking against the CLI's real help output, not assumption. `compose --thread-id`
  is semantically a reply, so it is *gated*, not blocked.

## The regression a unit harness structurally cannot catch

The first tokenizer port changed `classify()` from returning a string to returning an object, and
left one interpolation behind:

```ts
const verdict = classify(command);          // now an object
…
description: `Gated: ${gatedLabel}\n` +     // the old string variable — undefined
```

Result: **every gated path threw `ReferenceError`** while the blocked and pass-through paths
worked normally. A 42-case harness reported all green, because it tested `classify()` — and the
defect was in the caller consuming its return value.

**A unit test over an extracted pure function cannot see a defect in its caller.** Test through the
real entry point: import the plugin, stub only the SDK module to capture the registered handler,
and fire synthetic events at it.

```js
const r = await handler({ toolName: "exec", toolKind: "shell", params: { command } });
const outcome = r?.block ? "blocked" : r?.requireApproval ? "gated" : "pass";
```

Note also that `node --experimental-strip-types --check` validates **syntax only** and passes an
undefined identifier cleanly. `tsc --noEmit` names it immediately. A green `--check` is not a green
build.

## OpenClaw's 512-char approval cap

OpenClaw **rejects an approval request whose `description` exceeds 512 characters**, and approval
failures are fail-closed — so an over-long description *blocks a legitimate action* and presents as
"the gate is broken," not "the message was too long." Slice the embedded command:

```ts
description: `Gated: ${verdict.label}\nCommand: ${command.slice(0, 240)}\nApprove to run once, or deny.`
```

Hermes has no known equivalent cap; apply the bound anyway. Also set `timeoutBehavior: "deny"` with
a few-minute `timeoutMs`, so an unnoticed prompt fails closed instead of executing hours later.

## A gate's own preprocessing is attack surface too (browser gate, R-0318/R-0319, 2026-12-19/20)

The match itself is not the only place a gate fails. Hermes' `browser-actions-approval` checks whether a
browser action targets an internal host, and both of its defects were in the work done *before* the decision:

- **DNS lookups with no budget (R-0318).** It resolved every hostname in an action, before the prompt, with
  no cap or timeout: a long host list or one hung resolver stalled the gate itself. Fix: all lookups in one
  `pre_tool_call` share a 2-second budget on a small thread pool, hosts are de-duplicated, more than 20 hosts
  in one call is blocked outright, and a timeout blocks instead of hanging (hermes-ansible af37148).
- **A URL shape the extractor did not recognise (R-0319).** Userinfo before a bracketed IPv6 host
  (`http://user@[fd7a::1]:8080/`) slipped past the internal-host block. Fix: the extractor accepts
  `http(s)`/`ws(s)` with optional userinfo and a bracketed host, and anything `urlparse` cannot parse is
  blocked as "an unparseable URL" (fail closed), not passed.

Rule: every step a gate takes before deciding (resolving, parsing, reading a file) needs a bound and a
fail-closed answer, and its own tests. A gate that can be stalled or confused is a gate that can be skipped.

## Quotes, line breaks and `cd`: what the tokenizer still missed (2026-12-27)

The position tokenizer splits on text, not on shell grammar. Four ordinary shapes got through both Hermes gates for weeks:

- **An exemption flag found in the wrong place.** `--draft` excused a send, and it was found in a quoted body, a comment, an
  option's value and after `--`. Read an exemption from properly parsed words, and treat "can't parse" as not exempt.
- **A backslash at the end of a line.** Splitting on newlines hid `tool \<newline> verb`. Join continued lines, and also read each
  continued line on its own (after a comment it is a real command). Inside `bash -c "..."` a continuation has two backslashes.
- **A quoted separator before the interesting option.** `--summary "a & b" --attendees x` cut the guests off. Once the verb is
  found, look for the option in the whole command.
- **`cd dir && python3 x.py`.** The gate looked for x.py in its own directory and stayed silent when it wasn't there. Follow
  literal `cd` targets; ask when the target or the file can't be found.
- Also check for a global option before the subcommand (`tool --json verb`).

**Fuzz against a real shell, not only your own examples.** `hermes-ansible/playbooks/files/approval-gates-fuzz.py` builds random
commands, runs them in bash with fake tools that only log their arguments, and compares what ran with the verdict. It took the
gates from 1,882 missed in 4,000 to 0 in 20,000, and found cases nobody had written down after 227 hand-written tests passed.

Deploying two gates at once: each install playbook ends by comparing *every* gate with git, so the first one fails until the
second has run. Run both, then the first again.

## Live-fire protocol — three cases, and the third is not optional

A gate verified only by harnesses is a gate that has never been observed. Harnesses cannot
distinguish a loaded gate from an unloaded one; on dfw a test was once reported as "gate verified"
when no prompt had ever fired. After any restart that loads new gate code, run exactly this, one
command at a time, with the human watching:

1. **Positive baseline** — a gated command in its plainest form. Expect a prompt.
2. **Positive via wrapper** — the same command behind `env` or `sudo`. Expect a prompt. *This is
   the case that distinguishes the tokenizer from the regex it replaced.*
3. **Negative** — a read-only command that merely mentions the gated one, e.g.
   `grep -c compose /usr/local/bin/agent-send-email.sh`. Expect **no prompt**. A prompt here means
   the old code is still loaded.

Choose commands inert even if approved by mistake (`--help` works well). Stop immediately if 1 or 2
produce no prompt: that is a fail-open gate, which is worse than any bug you were testing for.

**Read the prompts, not the journal, to attribute results.** The gateway journal logs
`plugin.approval.waitDecision` with a duration and an id and **no command text**, so it cannot say
which command any decision belongs to. The Telegram approval messages carry the full command. Two
hours were lost inferring attribution from surrounding log lines and getting it wrong.

## Drift detection when the gate lives where nothing deploys it

An agent-owned plugin under the agent's home is invisible to Ansible and to Claude Code, so a
rebuild drops the only enforcement gate silently. The arrangement that works:

- The **agent** publishes sha256 of its live plugin files hourly to a path on the shared exchange
  channel (a script-payload cron job — no model calls).
- A **root health publisher** compares those hashes against a copy vendored into the host's Ansible
  repo, emitting `gate_manifest_missing`, `gate_manifest_age_min`, and `gate_files_mismatched`.
- The **peer host** alerts on all three, so a dead agent cannot hide its own drift.

**Honest limit, and state it in the code:** this asks the subject to self-report, so it detects
*accident* — a rebuild, an unrecorded edit, a stopped job — and not an agent publishing a
stale-but-matching manifest. Root could hash the plugin directly and close that; on this fleet it
is deliberately not done, because the agent's home is a boundary the human set.

**2026-12-14 update (hermes, M18): enforcement beats self-report where root may use it.** Hermes's
five gate plugins were owned by `hermes` (the agent's own user) until `hermes-gate-lockdown.yml` made
them `root:root` 0755/0644, the `plugins/` dir `root:hermes` 1775, and added a gateway drop-in
`ReadOnlyPaths=plugins/`. The agent can no longer write its own gate code at all; a write is not just
detected afterwards. A 15-min `hermes-gate-integrity.py` timer still checks owners, modes, manifest
hashes, `plugins.enabled` and mountinfo as a second layer (and since 12-14 warns on enabled plugins
outside an allowlist, `unreviewed_plugins`). The vendor-and-drift-detect pattern above is now the
fallback for hosts where root can't chown or `ReadOnlyPaths` the agent's plugin directory, not the
default design.

Expect the first firing to catch **you**, not the agent: vendoring is manual, so the human-side copy
goes stale the moment the agent patches and publishes. That is the check working.

### Give the check a consumer, or it trains its reader to ignore it

Detection without a scheduled response is not monitoring. On 2026-09-05 this exact alert fired every
~15 minutes for **ten hours — 39 consecutive failures** — because re-vendoring was a manual step
nobody was scheduled to do. The agent had improved its own gate twice and published both times; the
human-side copy simply stood still. Nothing was broken and nothing was learned until someone asked.

Automate the toil, not the judgement:

- An hourly job on the host, offset ~10 minutes **after** the agent's manifest tick so it reads a
  settled hash rather than racing it.
- It **stages**, it does not accept. Auto-accepting makes the drift check self-silencing — any live
  change instantly becomes the recorded one, and "vendored" stops meaning *a version someone looked
  at* and starts meaning *whatever the agent last had*. Accident is precisely what a
  converge-on-anything loop erases, and accident is all this check was ever able to catch.
- Only stage an export whose **content hashes to the manifest**. If no such export exists, the live
  gate moved and was never published — a different situation that must stay noisy.
- **One notification per distinct drift**, fingerprinted on the manifest. Replacing a repeated alert
  nobody acts on with a differently-shaped repeated alert fixes nothing.
- Accepting is one command, which **re-verifies against the manifest at accept time too** — the gate
  may have moved again since staging, and recording a version that was never running is worse than
  the drift it closes.
- Offer auto-accept as a documented flag, defaulted off. That is the owner's call, not the
  implementer's.

**A script that commits on someone's behalf must stage only what it touched.** The accept step's
`git add -A` swept three unrelated uncommitted files into a commit titled *"Re-vendor
admin-changes-gate: index.ts"* — accurate in content, wrong in name. Scope the add to the vendored
directory and exit cleanly when it has nothing to commit. This only surfaced because the path
happened to run against a dirty repo; a clean-repo test passes and says nothing.

And give it a way to be tested that does not page anyone (`..._NOTIFY=false`). Exercising the clean
path proves nothing about the branch that matters.

### Vendored-vs-disk is not disk-vs-loaded

The manifest hashes what is **on disk**. It says nothing about what the running process has loaded,
and plugins load at process start. Both agents on this fleet reported their own loaded state
incorrectly within the same day, in opposite directions: one said its fix was pending when a restart
had already made it live, the other said pending and was right. **Neither agent can observe its own
loaded build**, and nothing here checks that third gap. Settle it from outside with the unit's
`ActiveEnterTimestamp` against the plugin's mtime — one command, and it beats any agent's account of
itself.

## Hermes: what an "always" press actually covers (checked 2026-11-02)

Plugin approvals don't share a key with the built-in patterns. `tools/approval.py`'s
`request_tool_approval` keys a plugin `{"action": "approve"}` as `plugin_rule:<rule_key>`, falling
back to `plugin_rule:<tool>:<sha256(message)[:12]>` only when rule_key is empty. **But the caller
never passes it empty**: `hermes_cli/plugins.py` calls it with `rule_key=details.rule_key or
tool_name` (v0.20.6 and v0.22.5/6 alike; corrected 2026-11-02, this section first read only
approval.py and was wrong). So a hook that returns no rule_key is keyed **`plugin_rule:terminal`**:
one "session" press on any plugin-gated terminal call approves every plugin-gated terminal call
in that session, across all plugins. **Return an explicit per-call rule_key**, e.g.
`f"{plugin}:{sha256(command)[:12]}"`, so a press covers only that exact call. Read the caller,
not just the callee.

The built-in `execute_code` guard is different: it uses the fixed key `execute_code`, so one
"always" press allowlists every script forever (`command_allowlist: [execute_code]` in
config.yaml). Plugin hooks still fire on execute_code, so a gate built as a plugin survives that
press, while a gate that relies on the built-in prompt does not. **Before trusting any Hermes
gate, read `command_allowlist` in config.yaml.**

### A gate for an API-backed skill: cover every route, not just the CLI

On the Google gate (hermes `google-actions-approval`), the skill's CLI was only one of four
routes. The agent had already used raw `googleapiclient` code: it listed calendars, which the
CLI can't do. The routes are:

- the CLI, by command position;
- the wrapped binary (`gws`);
- raw client calls (`events().delete(`) in execute_code, heredocs, `python -c`, and **.py files
  the terminal runs**, which the hook reads at call time;
- raw HTTP with a mutating method.

Two traps:

- Match `.events().update(`, not a bare `.update(`, or every Python `dict.update` prompts.
- The shell variable the skill documents (`$GAPI calendar delete`) sits in argv[0]
  unexpanded, so a token that is a bare `$VAR` has to count as the CLI.

**2026-12-18 (hermes, audit R-0313): a forwarding wrapper with a different basename, and `execute_code`/`python -c` calling the wrapped binary directly, are both separate routes from the CLI.** `gws_bridge.py` forwards its argv to `gws` but is parsed by the skill CLI's own grammar under a different basename, so `gws_bridge.py calendar events delete ...` passed the terminal gate uncaught. Separately, `execute_code` (and `python -c` / heredocs) running `subprocess.run(['gws', 'calendar', 'events', 'delete', ...])` matched no rule at all -- the earlier "wrapped binary (`gws`)" coverage only checked the terminal path, not code that shells out to the binary. Fix: gate `gws` invoked from code (subprocess/os.system, not just raw googleapiclient calls) AND through any forwarding wrapper regardless of its own basename, not just the skill's documented entrypoint name. 15 new test cases added, 80/80.

## Review checklist

- [ ] Matching is command-position, not substring, for anything that appears in ordinary prose
- [ ] Every wrapper is covered **with its value-taking options and operands**, matched by basename,
      plus reserved words, `function`, `case` patterns, quoting, `sh -c`/`eval` — verify each with a
      real test, not by reading (the table under the reference implementation)
- [ ] Every command position classified, most severe wins (block beats gate), on every path
- [ ] Quoted heredoc bodies stripped ONLY for a whole-command cat/tee note write with nothing after
      it and a target that never runs; write-then-run and startup-file targets stay tokenized
- [ ] Tests fire the **handler**, not the classifier
- [ ] Both directions covered: gated shapes prompt, read-only mentions stay silent
- [ ] Approval description bounded (≤512 for OpenClaw), no `undefined` interpolation
- [ ] `timeoutBehavior: "deny"`
- [ ] Every send/mutation route is gated — a new route added later silently defeats the gate (for API skills: CLI, wrapped binary, raw client code incl. script files, raw HTTP)
- [ ] Hermes: approval message embeds the command, no rule_key; `command_allowlist` read
- [ ] Live-fire run after the restart that loads it, all three cases
- [ ] A vendored copy plus drift detection exists if the plugin lives outside IaC
- [ ] The drift check has a scheduled consumer, not just an alert
- [ ] `ActiveEnterTimestamp` vs plugin mtime checked before believing any claim about what is loaded
