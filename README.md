# my-lc

An intuitive front-end for `launchctl`.

Written for people who know Linux and have never quite got to grips with
macOS launch items. If `systemctl` and `/etc/init.d` are second nature but
`bootout`, `kickstart` and `gui/501` are not, this tool is for you: it
gives launchd the vocabulary and the single overview list you already
expect, and `-V` shows you the raw `launchctl` line behind every action, so
you learn the native tool while using this one.

## LaunchDaemon vs LaunchAgent — the whole distinction

A **LaunchDaemon** is a system daemon. It exists from boot, belongs to no
user session, and is started by launchd running as **root** — so it runs as
root unless the plist sets `UserName` / `GroupName`. Its domain is
`system`, and its plists live in `/Library/LaunchDaemons`.

A **LaunchAgent** is simply a per-user, per-GUI-session daemon. It starts
when that user logs in, dies when they log out, runs **as that user**, and
is the only kind that may talk to the window server. Its domain is
`gui/<uid>`, and its plists live in `~/Library/LaunchAgents` (that one
user) or `/Library/LaunchAgents` (every user gets a copy in their own
session).

That is the entire difference: **who owns it, and when it exists.**

Coming from systemd:

| systemd / init.d | my-lc |
|---|---|
| `systemctl list-units` | `my-lc` |
| `systemctl status X` | `my-lc X status` |
| `systemctl start` / `stop` X | `my-lc X start` / `stop` |
| `systemctl restart X` | `my-lc X restart` |
| `systemctl enable X` | `my-lc X enable` |
| `systemctl enable --now X` | `my-lc X enable --now` |
| `systemctl disable X` | `my-lc X disable` |
| `systemctl disable --now X` | `my-lc X disable --now` |
| `systemctl --user ...` | `my-lc --agents ...` |
| `journalctl -u X` | `my-lc X status` — launchd has no journal, so this is the service's own stderr/stdout |
| `/etc/systemd/system` | `/Library/LaunchDaemons` |
| `~/.config/systemd/user` | `~/Library/LaunchAgents` |

`enable` / `disable` / `--now` mean exactly what they mean in systemd:
bare `enable` only arms a service for boot, bare `disable` only stops it
coming back and leaves a running instance alone, and `--now` additionally
starts or stops it. Nothing to relearn.

One genuine difference, in launchd rather than in my-lc: **a disabled
launchd service cannot be started at all.** In systemd, `disable` only
removes the autostart links — you can still `systemctl start` the unit by
hand; refusing that needs `mask`. launchd has no such split: its disabled
flag also blocks `bootstrap`, so `my-lc X start` on a disabled service
fails until you `enable` it. In strength, launchd's `disable` sits between
systemd's `disable` and `mask`, and my-lc says so when you hit it rather
than passing on launchctl's `Could not find service`.

## Why

`launchctl` is precise and almost unusable. Four concrete faults, and what
my-lc does about each:

**1. There is no list.** `launchctl list` shows *loaded* jobs only — so a
disabled or never-bootstrapped service, exactly the thing you are looking
for when something is not running, is invisible. The plist directories,
`launchctl print-disabled` and the running domain are three separate
sources you have to join by hand.
→ my-lc walks the plist dirs first and joins all three into **one table**.

**2. "Enabled" is two orthogonal things sharing one word.** `disable`
writes a flag that survives reboot; `bootout` unloads the current session.
They can disagree, and `launchctl` gives you no way to see that without
diffing two commands.
→ my-lc's **STATE** column names the disagreement directly: `@on` = off
now but on after reload, `@off` = on now but off after reload.

**3. It never tells you *why* a service would run.** RunAtLoad vs
WatchPaths vs StartInterval vs a socket trigger is only in the plist —
which is often mode 0600. Yet it is the first thing you need to know when
a daemon "is not running", because socket- and path-triggered daemons are
*supposed* not to be running.
→ my-lc's **TRIGGER** column, and a STATUS that says what happened to the
run instead of a blank.

**4. Errors are offstage.** `StandardErrorPath` is a plist key launchd
writes to and never mentions again.
→ my-lc's **ERR** column, and `my-lc <service> status` showing the log
lines added since that service last started.

**5. A daemon has no login session, and nothing says so.** A job in
`/Library/LaunchDaemons` gets the uid its `UserName` asks for, but not that
user's GUI session — so anything that talks to a per-user helper
(`automator`, `open`, an app) fails there while the identical command works
when you type it in Terminal. launchd's only comment is an exit code.
→ my-lc marks the row **`!!`** and, in the record, names it: either from the
plist alone (a daemon whose program is `automator` or `open`), or from the
service's own stderr.

### What my-lc does *not* claim

launchctl's verb set is badly named, not badly designed. `bootout` really
does mean something different from `kill`, and collapsing everything to
"stop" would lose that. my-lc keeps all three levels but names them so the
difference is visible — see *Verbs* below.

## Verbs — the full launchctl mapping

launchctl is granular and the granularity is real — it is the *names* that
are wrong. `bootout` is a compound of two words, neither of which means
what the compound does. my-lc keeps every distinction and renames it to
what an init.d user already expects.

### Service lifecycle

`<d>` is `system` or `gui/<uid>`. The legacy column is the launchd-1 name
you will find in most existing documentation.

| launchctl | legacy | my-lc | what it actually does |
|---|---|---|---|
| `bootstrap <d> <plist>` | `load <plist>` | `start` | the service becomes active in this boot session |
| `bootout <d>/<L>` | `unload <plist>`, `remove <L>` | `stop` | it becomes inactive and **stays** stopped — until the next reboot |
| `bootout` + `bootstrap` | — | `restart` | stop, then start |
| `enable <d>/<L>` | — | `enable` | arm it for boot — does **not** start it now (→ `@on`) |
| `disable <d>/<L>` | — | `disable` | stop it coming back at boot — leaves it running (→ `@off`) |
| `enable <d>/<L>` + `bootstrap` | `load -w <plist>` | `enable --now` | arm it for boot **and** start it |
| `bootout` + `disable <d>/<L>` | `unload -w <plist>` | `disable --now` | stop it coming back **and** stop it now |
| `kickstart -k <d>/<L>` | `start <L>` | `run` (alias `runnow`) | execute the program **now**, without waiting for its trigger |
| `kill <sig> <d>/<L>` | `stop <L>` | `kill [SIG]` | signal the running process — a KeepAlive service comes straight back |
| — | — | `edit` | open the plist in `$EDITOR`, then check it is still a valid launchd job |
| — | — | `delete` | stop it, disable it, and move its plist to a dated backup (always confirms) |
| — | — | `truncate [err\|out]` | empty its logs to 0 bytes in place (launchd holds them open), both streams by default (always confirms) |
| — | — | `undelete` | put a deleted plist back and re-enable it; with no filter, list what can be restored |
| — | `submit ...` | — | write a plist and `start` it instead |

Three levels of permanence: `kill` touches the **process** only ·
`start` / `stop` / `restart` touch **this boot session**, and a stopped
service returns after a reboot · `enable` / `disable` touch the
**persistent flag**, and `--now` applies it to the session as well.

### Two traps in the legacy column

**`launchctl stop` does not stop a service.** Look at the last two rows:
legacy `start` is `kickstart` and legacy `stop` is `kill` — it sends
SIGTERM to the process, so a KeepAlive job is back a second later. That is
my-lc's `kill`. my-lc's `stop` is `unload`.

**`load` / `unload` mean two different things**, depending entirely on
whether whoever wrote the instructions remembered `-w`. `launchctl help`
now says so itself, pointing `load` at "bootstrap | enable" and `unload`
at "bootout | disable". my-lc therefore does **not** accept them as verbs;
typing one is recognised and redirected rather than guessed at:

```
* 'load' is launchd's legacy name and means two different things. Do you mean:
    > 'start'          (launchctl load)      start it now, not enabled at boot
    > 'enable --now'   (launchctl load -w)   start it now, and enable at boot

* 'unload' is launchd's legacy name and means two different things. Do you mean:
    > 'stop'           (launchctl unload)    stop it now, still enabled at boot
    > 'disable --now'  (launchctl unload -w) stop it now, and disable at boot
```

### Inspection — folded into my-lc's two views

| launchctl | my-lc |
|---|---|
| `print <d>/<L>` | `status <service>` — the record view |
| `print-disabled <d>` | feeds the STATE column of my-lc `status` |
| `list` | superseded by plist-first discovery; `my-lc list` |
| `blame <d>/<L>` | folded into `status` |
| `plist <binary>` | read automatically for embedded-plist services |
| `managerpid` / `manageruid` / `managername` | folded into the header when the domain is ambiguous |
| `error <code>` | folded in — launchctl's numeric errors are translated in place |

my-lc adds two verbs of its own, which wrap nothing: `install` and
`uninstall`, for the run recorder described below.

### Not wrapped — use launchctl directly

These are diagnostics, global knobs or debugger plumbing rather than
service management, and wrapping them would add a name without adding
clarity: `attach`, `debug`, `print-cache`, `print-token`, `procinfo`,
`hostinfo`, `resolveport`, `limit`, `examine`, `config`, `dumpstate`,
`dump-xsc`, `dumpjpcategory`, `reboot`, `bootshell`, `setenv`, `unsetenv`,
`getenv`, `bsexec`, `asuser`, `reload-atf`, `variant`, `version`, `help`.

`-V` echoes the exact launchctl line before running it, so my-lc doubles as
a way to learn the raw commands.

## Where my-lc is smart

- **`start` on a disabled service** fails in launchctl with
  `Could not find service`. my-lc says: it is disabled, `enable` it first.
- **`start` on an already-started service** is a no-op that launchctl
  reports as an error. my-lc names the trigger it is waiting on and points
  at `run`.
- **`kill` on a KeepAlive service** comes straight back — my-lc says so
  before you wonder why nothing happened, and names `stop` as the verb
  that makes it stay down.
- **launchctl's numeric errors** (`Bootstrap failed: 5: Input/output
  error`) are translated to their actual causes, with launchctl's own words
  and exit code beside them.
- **stderr is in the default listing, highlighted** — the volume of it
  (`386463L`). The *time* lives in STATUS as `LAST-WROTE:`, because the same
  timestamp in two columns of one row is noise.
  The one exception is a service whose stdout is the same file: an error
  cannot be told from ordinary output there, so it reads
  `merged with stdout: 90L` and is left plain rather than raising a false
  alarm. On a failed row an empty ERR is spelled out — `no path set`,
  `no file yet` or `empty` — because that decides whether you can see why.
- **`status <one service>`** shows the log lines added since that service
  last started, not a blind tail.
- **File-system triggers are verified, not just listed.** A `WatchPaths`
  daemon that never fires usually has a watched path that is not there;
  my-lc shows `watch!` in the trigger and names the dead path in the
  record view. It distinguishes *missing* from *cannot tell* — a path
  under an unreadable directory is `?`, never a false `MISSING`. For a
  watched **directory** it states the trap: WatchPaths fires on the
  directory's own contents changing, not on a file inside being edited.
  A watch launchd is not actually watching never fires and otherwise looks
  exactly like a healthy one, so STATUS says `NOT-ARMED` and marks the row
  `!!`. Whether each path is readable by the service's user is shown in the
  record view.
- **Each watched path says when it last changed, and what changed** —
  that change is the event which would have fired the service, so it is
  the first thing you want when asking "why did this run?" or "why
  didn't it?". Every watched path gets its own block:

```
  watches:  /var/spool/incoming/scans/                          ok dir
              last change 3h12m ago (2026-09-01 17:24:06)
              newest entry: scan_0042.pdf (3h12m ago)
            /some/gone/path                                      MISSING
```

  Nothing in macOS records which path fired a run, or when: the paths carry
  their change times and the runs (with the recorder) their own, and
  lining them up is left to you rather than guessed.
- **The program is checked, not assumed.** A launch item whose program is
  missing, empty, non-executable or unreachable fails with 126/127 and
  launchd says nothing about why. my-lc reports it in the table and explains
  it in the record view — and judges executability for the user the service
  **runs as** (`UserName`, else root for a daemon, else the session user),
  not for whoever happens to be running my-lc. `start` refuses such a
  service: `launchctl bootstrap` would accept it and report success.
- **`run` reports what the run did.** `kickstart` returns as soon as the
  program is spawned, so my-lc waits up to `RUN_WAIT` seconds for launchd to
  record an outcome and says `exited N`, `still running as pid N`, or that
  no outcome appeared yet.
- **Exit codes are translated** — `FAIL 78 config error`, and in the record
  view `exit 78 = EX_CONFIG: the program rejected its own configuration`.
  `128+N` is reported as death by signal N.
- **"dead since"** — in the record of a failed service, when it last did
  anything.
  Normally the newest of its log files; for a service with no logs at all,
  launchd records no timestamp, but a `boot`-triggered service that ran and
  is not running failed **at boot**, so the date is recovered from
  `kern.boottime`. "It is broken" and "it has been broken since August" are
  different problems.
- **Moments are timestamps by default** (`2026-08-17_1334`), because a
  timestamp can be lined up against other logs and an age cannot.
  `TIME_FORMAT=relative` switches to `15d9h`; `TIME_FMT` sets the format.
- **Who it runs as** is merged into the status text, and shown only when it
  is *not* the default — a daemon that runs as root and an agent that runs
  as its session user say nothing, but `run 2d1h as _www` tells you the
  plist set `UserName`. `-V` shows it always.
- **Verbs chain**, in the order typed, with a single combined plan and one
  confirmation for the lot: `my-lc <service> truncate restart` empties the
  logs and then restarts, so what you read afterwards is only the new run.
  Declining the prompt cancels the whole chain, not just the verb that
  asked.
- **`delete` is reversible.** The plist is moved to a dated backup with a
  note of where it came from, so `undelete` puts it back exactly there and
  clears the disable that `delete` set. A plist in the Trash that my-lc did
  *not* delete is never offered — installing a launch daemon from a guessed
  location would be reckless.
- **`status` says whether the RUNNING service still matches its plist.**
  launchd keeps the definition it was given at bootstrap; editing the file
  changes nothing until a restart, and nothing tells you they have
  diverged. my-lc diffs the two and shows which side says what:

```
  loaded:    DIFFERS from the plist on disk - restart to apply
             running: argument sleep 300
             on disk: argument sleep 999
```

  The same holds for the logs: while a service is loaded, its log paths are
  taken from the loaded definition, because that is where launchd is still
  writing. A path that differs from the plist is marked `as loaded`.

  `edit` re-reads the plist after you save, so a change to the program is
  acted on with the NEW value, and shows the same diff on leaving the editor and then offers exactly
  the steps that service needs — restart to apply it now, enable so every
  boot picks it up, or both — doing nothing without the word `go`.
- **The plist itself is checked.** launchd refuses a plist that is group- or
  world-writable, or that a system daemon does not own as root, and reports
  only `Input/output error` when it does. `status` names the actual problem
  and gives the `chmod`/`chown` to fix it, and also flags invalid XML, a
  missing `Label`, no `Program` at all, and a `Label` that disagrees with
  the filename.
- **Each log says how big it is**, behind its path — `(315L, 25KB)`, or
  just the size once it is too large to count cheaply, or `empty` /
  `does not exist yet`. A log the caller cannot read is marked `?` in the
  table and `not readable as <user>` in its record and log section. A log
  that is not a regular file (`/dev/console`) is named, never read.
- **`status` shows the command line, not just the program** — every
  argument as launchd would run it, quoted where needed:
  `/bin/sh -c "echo hi there"`. `program: /bin/sh` on its own says almost
  nothing.
- **Every stop waits for launchd to let go.** `bootout` returns before
  launchd has released the label, so an immediate `bootstrap` can fail with
  `Input/output error` — leaving the service stopped, the opposite of what
  a restart is for. my-lc waits until the label is gone (`RELEASE_WAIT`,
  10s). If a start still fails, my-lc says the service is now stopped and
  exits non-zero.
- **`status` dates the plist itself** — when it was written and whether it
  has changed since. An old plist edited yesterday is a different story
  from one untouched since it was installed.
- **The plan before a destructive action is in plain words**, one bullet per
  step, not launchctl's vocabulary — `- stop it`, `- disable it, so it stays
  off even if its plist comes back`. `-V` adds the exact `launchctl` line
  underneath for anyone who wants it.
- **Every mutating command narrates itself** — `* stopping X ... done` —
  and a step already in the wanted state says `* X is already stopped`
  rather than pretending it did something. `done` means the result was
  checked, not merely that launchctl returned 0. `-Q` silences the narration;
  errors and the multi-target plan are never silenced.

## Usage

```
usage: my-lc [OPTIONS] [FILTER ...] [VERB]
```

`my-lc list` shows every **enabled** daemon — the ones that could run or
are running; `enable` alone looks at **every** state, since it acts on a
disabled service and, with `--now`, starts an enabled one that is not
running; "nothing matched" names the state option that would show a hidden match
(`1 disabled service matches: add --disabled`). With no arguments at all, my-lc runs whatever `DEFAULT_COMMAND`
in the config says, which ships as `status` (and `status` with no filter
renders that same list). Any word that is not a verb or an option is a case-insensitive
filter over label, plist path and program; several words are ANDed — but
several *exact labels* are acted on together, since no service is two labels
at once (mixed with a substring, they narrow again). A verb
after a filter acts on everything the filter matched, and on more than one
service it prints the plan and stops until you answer `go` or add `--go`.
A bare `go` among the arguments is refused rather than taken as a filter.

Apple's own services — a plist under `/System/Library` or a `com.apple.*`
label, some 400 of them — are left out unless you ask for `--with-apple` or
`--apple`; skipping them is also what keeps the default listing fast.

Service names, `system/<label>`, and absolute `.plist` paths are
interchangeable everywhere.

`--agents` switches from LaunchDaemons to your LaunchAgents. Run as root it
acts on the session of the user logged in at the screen (`$SUDO_UID`, else
the console user) and says which one in the header; `--uid N` overrides.

See `my-lc -h` for the option list and `my-lc --help` for the background.

## What STATUS says

STATUS answers what happened to the **run**. What would start it next is the
TRIGGER column's answer, and saying it twice told you nothing:

| | |
|---|---|
| `RUNNING SINCE:2026-07-06_1216 [58d5h] pid 864` | with its uptime |
| `RUNNING pid 864` | its start could not be read, or `ps` gave one in the future |
| `OK LAST:2026-09-02_1732[0]` | the raw exit code beside the word derived from it |
| `FAILED LAST:2026-09-02_1732[1 general error]` | so a wrong reading is visible here |
| `NOT-RUN` / `NOT-STARTED` | loaded with no run yet / unloaded with no evidence of activity since boot |
| `STOPPED` | unloaded, with a recorded run or a log write since boot |
| `!! CANNOT-WORK no-GUI-session` | it cannot work where it is, and why |
| `!! ... NOT-ARMED` | a watch launchd is not watching: it will never fire |
| `DUE-WAS:<when>` | a calendar job whose recorded run is more than `CAL_SKEW` from its schedule: late, run by hand, or the schedule changed |

Four kinds of time, each named for exactly what it is:

- **`LAST:`** — a real run time, from the run recorder below
- **`LAST~:`** — an estimate shown when launchd has an exit code. It uses
  boot time or the previous calendar occurrence. A newer log write suppresses
  the estimate
- **`LAST-WROTE:`** — when its log was last written, which is **not** when it
  last ran: a service can run every minute and speak once an hour
- **`NEXT:`** computed from the plist for calendar jobs, **`NEXT~:`** an ETA
  for interval ones (the last run plus the interval, so only as good as that
  run). Both appear only for enabled jobs. An ETA in the past means overdue.
  Omitted calendar keys are wildcards,
  as launchd treats them (`Hour 3` alone is every minute from 03:00 to
  03:59), and the current UTC offset is used, so across a DST change a
  `NEXT:` can be an hour out

## The run recorder — `my-lc install`

launchd records **no run times at all**. `launchctl print` gives a run
*count* and the last exit code, nothing dated, and all of it is per load: a
`bootout` discards even the count. The unified log has the times, but reading
them on demand costs ~2.3s for a five-minute window and the store only
reaches back about sixteen hours.

So `my-lc install` writes a LaunchDaemon — generated by my-lc, there is no
file to ship — that reads a window of the log every minute (`RUNLOG_POLL`)
and reduces each
event to one line under `<data>/<user>/my-lc/runs.tsv` (`<data>`: see
[Install](#install)). A run time
then costs a file read, and `status <service>` can list the recent runs,
which is the only run history that exists anywhere.

One root daemon serves every domain: reading the log is admin-only, so a
per-user agent could not do it — but launchd's events name their domain, so
each user's records land in that user's own directory.

An ERR is launchd's own error about the service. launchd also logs a
refused request under the service it named (`Caller not allowed to perform
action: launchctl.<pid>, action = service print, ...`, a non-root
`status`). That one is the caller's error, not the job's, so it is not
recorded.

Windows **overlap**, and each read reaches back to the newest record already
held, so a boot, a crash or a deliberate stop is read back rather than lost
(launchd has no start ordering for daemons, so the recorder can never be
first at boot). How far back it reaches is capped by `RUNLOG_BACKFILL`, and
each file keeps at most `RUNLOG_MAX_LINES` records. Duplicates are dropped
by timestamp.

It runs inside my-load's CPU budget: its plist runs
`<MY_LOAD> run --cores 0 --priority 9 "my-lc run recorder" -- my-lc
--runlog-collect`, so it waits only while the budget is overrun or a
priority-9+ run is ahead, never behind a test suite that merely asked first.
With `MY_LOAD` empty, or naming no program, it runs outside any budget and
`install` says so.

`my-lc install` again reports whether it is running, how much it has
collected, and whether it is running code older than what is deployed —
offering the restart. A plist that differs from what this copy writes
(`MY_LOAD` set since it was installed, say) is written again by root, and
the restart offered. `my-lc uninstall` removes it; `--purge` removes
everything my-lc ever wrote, naming first the plists `delete` set aside.
The `fpath=(...)` line in your `~/.zshrc` is left alone: it is your file,
and harmless once the completion is gone.

## Limits

- The `user/<uid>` domain is not modelled — only `system` and `gui/<uid>`.
- A service's run count and last exit code are per load: a restart resets
  them, and my-lc says so rather than showing a blank.
- STATE needs launchctl to read the domain (`print`, `print-disabled`). A
  caller it refuses — a sandboxed shell gets `Operation not permitted` —
  gets that message as an error, never a table in which every service
  reads `@on NOT-STARTED`.

## Install

Drop `my-lc` in the path. It installs its own zsh completion on first run.

Every tunable (`RUN_WAIT`, `RELEASE_WAIT`, `CAL_SKEW`, the recorder's
`RUNLOG_*` and `MY_LOAD`, `TIME_FORMAT`, ...) is in the config; `my-lc --create-config`
prints it, annotated. None is needed: without one, the built-in defaults
apply. The search order is `$MY_LC_CONFIG`, `--config <FILE>`,
`$CONFIG_SEARCH_DIR/my-lc.conf` (then `$CONFIG_SEARCH_DIR/my-lc`),
`~/.my-lc.conf`, `/etc/my-lc.conf`, `/usr/local/etc/my-lc.conf`.

`/LINKS/default/site.conf`, when it exists, is read before the config:
plain `KEY="value"` lines naming the site's directories for every tool.
my-lc takes `DATA_BASE_DIR` (`<data>`; `/var/db` without the file) for its
state — the log watermarks and the run records under `<data>/<user>/my-lc`
— `LOG_BASE_DIR` (`/var/log` without it) for the recorder's own
`<log>/root/my-lc-runlog.err|.out`, and `CONFIG_SEARCH_DIR` for the search
above. There but unreadable is an error, never the fallback. A key the config
sets (`STATE_DIR`, `RUNLOG_STATE`) still wins. `my-lc --version` names the exact build: a hash of the
file itself, beside the release it is based on. In a checkout git counts from the release commit -- the
last commit that changed the `SCRIPT_VERSION` line, never a tag (`v1.0.6+2 (f96e310..6f0cfe9: 2 commit(s)
past the v1.0.6 release, unreleased, ...)`), only commits touching my-lc's folder; a copy with no git shows
the commit it was stamped from.

`my-lc --run-tests [agents|daemons] [NAME]` (NAME: only the tests whose title contains it) runs the built-in suite against the
real launchd — never mocked — on throwaway services labelled
`eu.no-panic.my-lc-selftest-<test>-*`, removed again on exit; `daemons` needs root.
Each test works in a world of its own — its labels, its temp dir, its config,
plain output — and never reads what is installed for real, so the tests run in
parallel, one lane per core (ada: 39 s one after another, 9 s in lanes). Each
reports `ok K - title` (K is its place in the list, whatever order the lanes
finish in) and then `# <N>s title`, its time.
It leaves four `=> enabled` entries in launchd's override database, the
labels its tests switch off (`SELFTEST_OFF`): launchctl has no verb that
removes an entry, and the next run writes them again. Any other selftest entry
there it removes when run as root, and otherwise names, with the commands
that remove it as root.

`my-lc --run-tests --list` prints the run list, one `<title> TAB <its
function>` per test, and runs nothing; `my-lc --run-tests [agents|daemons]
--titles FILE` runs exactly the tests whose titles FILE lists, one per line — a
title no test has is said and fails the run. These are the two calls through
which my-rollout's commit gate runs only the tests a change needs (py/my-rollout's
README, "A tool adopts the commit gate"). `the suite: static` (shellcheck, the
run list's guard) reads the source only, so the gate runs it with every change.
`my-lc.sh.tests.links` ties the tests that run my-lc as a program to the
dispatch and to the verb each drives, which their text does not name. With it
in the tree, every commit of this folder needs `my-rollout gate sh/my-lc` first.

## Learned

### 2027-01-01 10:09  #FROM:`stat -Lf '%HT' -- <path>` on macOS

For a dangling symlink, BSD `stat -L` reports the link type. For a symlink
whose target crosses an inaccessible directory, it reports `Permission denied`.
