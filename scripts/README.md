# Domain Check Scripts

This directory contains utility scripts for the domain-check project.

## Pre-flight Health Check (`preflight-health-check.sh`)

**Purpose:** Prevent agent crashes from external service failures and resource exhaustion by verifying system health before starting tasks.

**Quick Start:**
```bash
# Standard health check (fails if any check fails)
./scripts/preflight-health-check.sh

# Verbose mode with detailed output
./scripts/preflight-health-check.sh --verbose

# Monitoring mode (exit 0 even if checks fail)
./scripts/preflight-health-check.sh --warn-only
```

**What It Checks:**
1. **Inference Gateway Availability** - Verifies external AI service is reachable
2. **Memory Availability** - Ensures minimum RAM available (default: 10GB)
3. **Disk Space** - Checks sufficient free space (default: 20GB)
4. **CPU Load** - Verifies system load is acceptable (default: <10 on 1min average)
5. **Git Repository Health** - Validates repository integrity
6. **Dispatch Scope Cgroup Headroom** - Verifies the caller's own cgroup tree has room (see below)

**Exit Codes:**
- `0` - All checks passed (or `--warn-only` mode)
- `1` - One or more checks failed
- `2` - Invalid arguments

**Environment Variables:**
```bash
# Inference gateway health endpoint
export INFERENCE_GATEWAY_URL="https://traefik-ardenone-cluster.tail1b1987.ts.net:8444/health"

# Minimum available memory in GB
export MIN_AVAILABLE_MEM_GB=10

# Minimum disk space in GB
export MIN_DISK_FREE_GB=20

# Maximum CPU load (1-minute average)
export MAX_CPU_LOAD=10

# HTTP timeout for gateway check
export CURL_TIMEOUT=5
```

**Usage Pattern:**
```bash
# Before starting any agent task
if ! ./scripts/preflight-health-check.sh; then
  echo "System not healthy - deferring task"
  exit 1
fi

# Task proceeds knowing resources are sufficient
./run-agent-task.sh
```

**Documentation:** See `docs/crash-mitigation-strategies.md` (Proposal 1.3)

## Cgroup Memory Guard (`cgroup-memory-guard.sh`)

**Purpose:** Closes the one gap every other memory check misses — **cgroup-scoped headroom**. The signal -1 crash root cause (bf-4x12ec, bf-173o7e; see `docs/research/root-cause-analysis-signal-minus-one-crashes.md`) is a **memcg OOM kill against a cgroup limit**, not system-wide memory exhaustion. A NEEDLE worker runs in a `run-*.scope` capped at **12G MemoryMax** under `needle.slice` (**32G**, shared with every concurrent worker). The kernel kills when the *tightest bounded cgroup in the ancestry* runs out of headroom — `free -g` and `/proc/pressure/memory` can look perfectly healthy while that happens.

**Quick Start:**
```bash
# Report headroom for every bounded cgroup in this scope's ancestry
./scripts/cgroup-memory-guard.sh --check

# Machine-readable (for automation)
./scripts/cgroup-memory-guard.sh --json

# Gate a memory-heavy command behind the check (refuses instead of running)
./scripts/cgroup-memory-guard.sh -- git gc --auto

# Refuse (instead of warn) when cgroup state is unreadable
./scripts/cgroup-memory-guard.sh --strict --check
```

**Decision Model:**
- Walks the caller's cgroup v2 ancestry (leaf → root) and evaluates **every** bounded level
- The **binding level** is the bounded ancestor with the least headroom — an ancestor's `memory.current` includes every sibling worker, so a nearly-full `needle.slice` kills this scope even when the scope itself is nearly empty
- `pass` → `warn` → `refuse` thresholds: ≥2G headroom required at every bounded level (warn below 4G); leaf usage refusable at ≥85%, warnable at ≥70%
- Unbounded tree falls back to system-wide `MemAvailable` (10G floor, matching the CLAUDE.md pre-task check)
- Also reports lifetime `memory.events` `oom_kill` counts as a diagnostic

**Exit Codes:** `0` pass · `1` warn · `2` refuse (command NOT run) · `3` unknown state (fail-open; `--strict` makes it refuse)

**Environment Overrides:** `MEMGUARD_MIN_HEADROOM` (default `2g`), `MEMGUARD_WARN_PCT` (70), `MEMGUARD_MAX_USED_PCT` (85), `MEMGUARD_CGROUP_ROOT` / `MEMGUARD_PROC_CGROUP` (fixture injection for tests), `MEMGUARD_SYS_AVAIL_MIN` (10g)

**Tests:** `./scripts/test-cgroup-memory-guard.sh` — fixture-tree decision matrix plus two live checks, including running the guard inside a real `systemd-run --scope -p MemoryMax=64M` to prove the actual crash mechanism is caught.

**Documentation:** See `docs/notes/cgroup-memory-guard.md`

## Work Completion Verification (`verify-work-completion.sh`)

**Purpose:** The last step before `bead close` — verifies the work actually landed
and records a durable marker so crash triage can tell "crashed after verified
completion" apart from "crashed mid-task". This closes both failure directions of
the exit-code -1 incidents: agents closing beads whose work never got pushed, and
agents crashing after successful work with no record that it was done.

**Quick Start:**
```bash
# After committing and pushing, before closing the bead
./scripts/verify-work-completion.sh <bead-id> \
  --require-path docs/plan/plan.md \
  --summary "implemented X, committed in <sha>"

# On success (exit 0):
bead close <bead-id> --reason "work verified via verify-work-completion.sh"
```

**What It Checks:**
1. **Pushed commits** — HEAD must be on its upstream/origin ref (FAIL if ahead; `--allow-unpushed` downgrades to WARN). Falls back to the last known origin ref with a warning when offline.
2. **Uncommitted changes** — WARN by default (this workspace is shared; other agents' dirty files are normal), FAIL with `--strict-clean`
3. **Bead state** — bead exists in the store; completion notes present (WARN if empty, `--fail-on-empty-notes` to fail); already-closed beads verify as post-hoc WARN
4. **Expected artifacts** — `--require-path`, `--require-grep FILE:PATTERN`, `--require-command` (all repeatable)
5. **Box health** — memory/disk/1-min load, same limits as the pre-flight check, env-overridable (`VWC_MIN_AVAIL_MEM_GB`, `VWC_MIN_DISK_FREE_GB`, `VWC_MAX_CPU_LOAD`); `--skip-health` to omit

**Result Recording:** Every run writes `.beads/state/work-completion/<bead-id>.json`
(VERIFIED/FAILED, timestamp, per-check detail) and appends to
`.beads/logs/work-completion.log`. The marker is what crash triage should consult
when a worker died with exit code -1: a VERIFIED marker means the task itself was
complete and the crash is post-completion.

**Exit Codes:**
- `0` — work verified, safe to close
- `1` — verification failed, do NOT close the bead
- `2` — usage error

**Tests:** `./scripts/test-verify-work-completion.sh` (self-contained; fixture repos with local bare origins, no network or live bead mutation needed)

## Git Maintenance

### Safe Git GC (`safe-git-gc.sh`)

A memory-efficient, resumable git garbage collection system that prevents OOM issues through staged operations.

**Quick Start:**
```bash
# Check if gc is needed
./scripts/safe-git-gc.sh --check-only

# Run standard gc (stages 1-2, ~10-30 minutes)
./scripts/safe-git-gc.sh

# Run full gc with deep compression (all stages, ~1-2 hours)
./scripts/safe-git-gc.sh --full

# Resume from last checkpoint if interrupted
./scripts/safe-git-gc.sh --resume
```

**Features:**
- ✅ Three-stage gc strategy (standard → incremental → deep compression)
- ✅ Memory-limited operations (configurable via `SAFE_GC_MEMORY_MAX`)
- ✅ Checkpoint/resume capability after each stage
- ✅ Pre-flight integrity checks
- ✅ Progress logging to `.git/safe-gc.log`

**Environment Variables:**
```bash
# Maximum memory for git operations (default: 2g)
export SAFE_GC_MEMORY_MAX=2g

# Custom checkpoint file location
export SAFE_GC_CHECKPOINT=.git/safe-gc-checkpoint.json
```

**Documentation:**
- Strategy overview: `docs/safer-git-gc-strategy.md`
- Implementation guide: `docs/safe-git-gc-implementation.md`

### Safe Git GC Monitor (`safe-git-gc-monitor.sh`)

Monitor progress and resource usage of git gc operations.

**Usage:**
```bash
# One-time status check
./scripts/safe-git-gc-monitor.sh

# Watch mode (auto-refresh every 2 seconds)
./scripts/safe-git-gc-monitor.sh --watch
```

**Features:**
- ✅ Real-time status display
- ✅ Checkpoint state inspection
- ✅ Running process detection
- ✅ Repository statistics
- ✅ Recent log entries

### Pre-Repack Verification (`verify-pre-repack.sh`)

Gate script to run immediately before any `git repack`. Verifies the
repository is in a consistent post-gc state and that resources are
sufficient.

**Usage:**
```bash
./scripts/verify-pre-repack.sh            # full output
./scripts/verify-pre-repack.sh --quiet    # suppress statistics
```

**Checks (any failure exits 1):**
- Parent git gc operation is complete (no `gc.pid`, no gc process)
- `git fsck --full` validation passes (dangling objects are informational)
- At least 2GB free disk space (`MIN_DISK_GB`, default 2)
- No git processes running and no git-internal lock files held

Exit codes: `0` ready for repack, `1` checks failed, `2` invalid arguments.

**Documentation:**
- Verified baseline: `docs/maintenance/pre-repack-verification-2026-09-02.md`

### Unpushed Commit Backlog Monitor (`check-unpushed-backlog.sh`)

Report-only commit-ahead check — the gap-analysis M-1 detection rule for the
bf-1ea4g crash shape (56 kills in `git push` over a silently-grown 422-commit
unpushed backlog that nothing measured).

**Usage:**
```bash
./scripts/check-unpushed-backlog.sh [repo-path]   # default: current directory
```

**Thresholds** (spec: `docs/crash-prevention-gaps-bf-1ea4g.md` §4 M-1):
- `BACKLOG_WARN_THRESHOLD` (default 50) — `⚠️  WARN` line, exit 0
- `BACKLOG_CRITICAL_THRESHOLD` (default 200) — `🚨 CRITICAL` line, exit 1
  (a push would materialize the whole backlog in one pack-objects run)

Comparison point is the branch's upstream, falling back to `origin/main`;
unmeasurable cases (fresh clone, no upstream) fail open with CLEAR.

**Exit codes:** `0` clear / warn / not measurable · `1` CRITICAL · `2` usage error.

**Report-only by design** — never creates alert beads, never gc's, never blocks;
remediation belongs to the unconditional bounded nightly gc (G-2 correction).
Wired into `check-repo-health.sh` (§9) and the daily 02:00
`auto-gc-trigger.sh --dry-run` run (which surfaces its output in
`.beads/logs/git-gc-check.log`).

**Tests:** `./scripts/test-check-unpushed-backlog.sh` — replays the historical
422-commit backlog (→ CRITICAL) plus threshold boundaries, WIP false-positive
cases, and the fails-open paths. Details:
[Repository Maintenance Guide](../docs/maintenance/repository-maintenance-guide.md).

## Crash Prevention

### Crash Pattern Detection (`crash-pattern-detection.sh`)

Detects systematic crash patterns that indicate infrastructure events rather than isolated task failures.

**Quick Start:**
```bash
# Check last 24 hours for crash patterns
./scripts/crash-pattern-detection.sh

# Analyze different time periods
./scripts/crash-pattern-detection.sh --hours=48

# Generate detailed report
./scripts/crash-pattern-detection.sh --verbose --output=crash-report.txt
```

**What It Detects:**
1. **High Crash Rate** - Alerts if crashes/hour exceeds threshold (default: 5/hour)
2. **Crash Clustering** - Identifies concentrated crash events indicating infrastructure issues
3. **System Health** - Checks current memory, CPU, and disk health

**Exit Codes:**
- `0` - No concerning patterns detected
- `1` - Systematic crash pattern detected (take action)
- `2` - Error in execution

**Environment Variables:**
```bash
# Analysis time window in hours
export HOURS=24

# Crash rate threshold (crashes per hour)
export CRASH_RATE_THRESHOLD=5
```

**Integration with Monitoring:**
```bash
# Scheduled via systemd user timer (every 10 min) — not cron; this box has no crontab
systemctl --user list-timers domain-check-monitoring.timer

# Alert if pattern detected
if ! ./scripts/crash-pattern-detection.sh --quiet; then
  echo "WARNING: Systematic crash pattern detected" | mail -s "Alert" admin@example.com
fi
```

**Documentation:** See `docs/crash-mitigation-strategies.md` (Proposal 4.3)

### Crash Classifier (`crash-classifier.sh`)

Classifies a crash alert as `FALSE_POSITIVE`, `SERVICE_FAILURE`, `INFRASTRUCTURE`, `CODE_DEFECT`, or `UNKNOWN` so investigations stop targeting work another bead already finished.

**Quick Start:**
```bash
./scripts/crash-classifier.sh <bead-id>
```

**Trace-slot provenance gate (read before quoting a trace):**
`.beads/traces/<id>/` is a **single slot** — it holds only the most recent run of a bead
id, so after an auto-retry success it no longer describes the crash. For bf-3561g the slot
held the 2026-08-17 success run (`exit_code: 0`) while the crash was 2026-08-16T17:21Z;
quoting it inverted the classification. The classifier therefore derives the incident
window from the bead's `crash` records in `.beads/events.jsonl` and checks
`metadata.json.captured_at` against it before using any trace content:

- `ok` — trace captured inside the incident window; used as evidence
- `mismatch` — slot holds a different run; trace strings are excluded and the crash's
  exit code is read from `.beads/events.jsonl` instead
- `unverified` — no metadata or no derivable window; same exclusion applies

**Exit Codes:**
- `0` - Classified (check stdout for the classification token and provenance verdict)
- `1` - Usage error
- `2` - Missing trace artifacts

**Environment Variables:**
```bash
# Override the incident window instead of deriving it from events.jsonl (ISO8601)
export CRASH_WINDOW_START=2026-08-16T17:00:00Z
export CRASH_WINDOW_END=2026-08-16T18:00:00Z

# Alternative event-stream location (default: .beads/events.jsonl)
export BEADS_EVENTS=/path/to/events.jsonl
```

**Integration:** invoked by `crash-alert-manager.sh` during alert processing; the
provenance verdict and any mismatch warning are written to
`.beads/logs/crash-alert-manager.log`.

**Documentation:** See `docs/crash-root-cause-bf-3561g.md` §6 recommendation 7 (the
bf-3561g trace-slot trap that motivated the gate) and
`scripts/test-trace-slot-provenance.sh` (regression tests).

### Resource Monitor (`resource-monitor.sh`)

Monitors system resources and generates alerts before crashes occur.

**Quick Start:**
```bash
# Single resource check
./scripts/resource-monitor.sh

# Continuous monitoring (5-minute intervals)
./scripts/resource-monitor.sh --continuous

# Custom interval (1 minute)
./scripts/resource-monitor.sh --continuous --interval 60
```

**What It Monitors:**
1. **Memory Availability** - Alert at 10GB warning, 5GB critical
2. **Disk Space** - Alert at 30GB warning, 20GB critical
3. **CPU Load** - Alert at 10 warning, 15 critical
4. **Memory Pressure** - Alert at 70% warning, 80% critical (OOM threshold)

**Alert Logs:**
- Resource alerts: `.beads/logs/resource-alerts.log`
- Metrics data: `.beads/logs/resource-metrics.log`

**Usage Pattern:**
```bash
# Scheduled via systemd user timer (every 5 min): domain-check-resource-monitor.timer
systemctl --user list-timers domain-check-resource-monitor.timer
```

**Documentation:** See `docs/crash-monitoring-implementation.md` (Proposal 4.2)

### Service Monitor (`service-monitor.sh`)

Monitors external service availability and detects outages.

**Quick Start:**
```bash
# Single service check
./scripts/service-monitor.sh

# Continuous monitoring (1-minute intervals)
./scripts/service-monitor.sh --continuous

# Verbose mode with detailed output
./scripts/service-monitor.sh --verbose
```

**What It Monitors:**
1. **Inference Gateway** - https://traefik-ardenone-cluster.tail1b1987.ts.net:8444/health
2. **ArgoCD API** - https://argocd-ro-ardenone-manager-ts.ardenone.com:8444

(The former Argo Workflows UI check against `argo-ci.ardenone.com` is gone with
iad-ci's retirement; CI status is read from the ardenone-cluster `ci` lane.)

**Features:**
- HTTP status code checking with configurable timeout
- Response time tracking
- Consecutive failure detection (3 failures = alert)
- Alert logging to `.beads/logs/service-alerts.log`

**Usage Pattern:**
```bash
# Scheduled via systemd user timer (every 2 min): domain-check-service-monitor.timer
systemctl --user list-timers domain-check-service-monitor.timer
```

**Documentation:** See `docs/crash-monitoring-implementation.md` (Proposal 4.1)

## Usage Examples

### Daily Maintenance
```bash
# Check if gc needed, run if so
./scripts/safe-git-gc.sh --check-only || ./scripts/safe-git-gc.sh

# Monitor progress
./scripts/safe-git-gc-monitor.sh --watch

# Check for crash patterns
./scripts/crash-pattern-detection.sh
```

### After Large Changes
```bash
# Run full gc with deep compression
./scripts/safe-git-gc.sh --full
```

### If Interrupted
```bash
# Resume from last checkpoint
./scripts/safe-git-gc.sh --resume
```

### Health Checks Before Tasks
```bash
# Verify system health before starting agent work
./scripts/preflight-health-check.sh && ./scripts/crash-pattern-detection.sh

# Check resource status
./scripts/resource-monitor.sh

# Verify service availability
./scripts/service-monitor.sh
```

### Continuous Monitoring Setup
```bash
# Resource monitoring (every 5 minutes)
*/5 * * * * /home/coding/domain-check/scripts/resource-monitor.sh --continuous --interval 300

# Service monitoring (every 1 minute)
* * * * * /home/coding/domain-check/scripts/service-monitor.sh --continuous --interval 60

# Crash pattern detection (hourly)
0 * * * * /home/coding/domain-check/scripts/crash-pattern-detection.sh --alert --since "1hour"
```

## Why Not `git gc --aggressive`?

The standard `git gc --aggressive` command:
- ❌ Can consume gigabytes of RAM (unbounded)
- ❌ Runs for hours on large repositories
- ❌ Cannot be resumed if interrupted
- ❌ No progress visibility

Our staged approach:
- ✅ Memory-capped operations (~1-2GB max)
- ✅ Faster execution (10-120 minutes depending on mode)
- ✅ Checkpoint after each stage (resumable)
- ✅ Full progress monitoring and logging

See `docs/safer-git-gc-strategy.md` for detailed comparison.
