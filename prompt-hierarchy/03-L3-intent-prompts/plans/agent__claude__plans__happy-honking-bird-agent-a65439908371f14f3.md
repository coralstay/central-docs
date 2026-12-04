# AO-33 remaining work (subagent stopped by plan mode)

## Done so far (uncommitted, on task/AO-33)
- NEW src/test/java/com/coralstay/orchestrator/RunCommandTest.java — header + `== AC/DoD ==` / `== Coverage ==` layout; AC#1/B1 tests (HEAD≠main, status≠To Do, dep≠Done, unmerged task/<id>) + coverage tests (unknown card, non-git dir, existing worktree path). Real git repo in @TempDir, fake backlog executor, fake claude shell script that appends to spawn.log.
  - Red confirmed: compileTestJava failed (RunCommand missing).
- NEW src/main/java/com/coralstay/orchestrator/RunCommand.java — constructor(git executor, main BacklogClient, Function<Path,BacklogClient> worktreeBacklog, WorktreeManager, SessionRegistry, AgentSpawner, Duration timeout, out, err); EXIT_SUCCESS 0 / EXIT_FAILURE 1 / EXIT_NOT_RUNNABLE 3; gating (`notRunnableReason`) via isRunnable with recording lambdas; worktree create failure → 3; rest of flow is a stub throwing UnsupportedOperationException. Not yet run green.

## Remaining
1. Run `./gradlew test --tests '*RunCommandTest'` → AC#1 tests green.
2. AC#2/B2 tests (RunCommandTest): order (script prints `git rev-parse --abbrev-ref HEAD` = task/SB-1 in cwd; execute in background thread, poll registry.live() for attached pid; after: live empty, permits restored); spawn exception (nonexistent exe) → exit 1, retire ran, worktree kept; timeout (sleep 30, 300ms) → exit 1, retire ran; duplicate admit (SessionRegistry(2) with pre-admitted SB-1) → exit 1, no spawn, worktree exists; interrupt while blocked in admit (capacity 1 occupied by other task, interrupt thread) → exit 1.
   Implement: admit in try; try { start; attach; await } catch RuntimeException → failure; finally retire.
3. AC#3/B3/B5 tests: Done+all AC checked+commits≥AC → exit 0, worktree removed, branch kept; exit 0 but In Progress → 1 kept; Done but AC unchecked → 1; commits<AC → 1; To Do → "착수 안 됨" 1; main executor saw only `backlog task view` + git (no `task edit`); worktree view throws → 1; remove fails (untracked file) → warn, exit 0.
   Implement judge(Task, commits) + `git rev-list --count main..task/<id>`, summary print (판정, exit code, timedOut, 소요, 커밋/AC, 워크트리), agent stdout under header, stderr to err. Prompt constant (Korean). Timeout env ORCHESTRATOR_TIMEOUT_MINUTES (default 30, invalid → IllegalArgumentException). `forRepo(repoRoot, env, out, err)` + static `backlogAt(Path)`.
4. AC#4/B4 AgentSpawnerTest: argv adds `--output-format json --max-budget-usd <amt> --disallowedTools "Bash(git push:*)"` (disallowedTools last: it is variadic `<tools...>`); default 1.00; env ORCHESTRATOR_MAX_BUDGET_USD injectable (`maxBudgetFrom(Function<String,String>)`), invalid (non positive decimal) → IllegalArgumentException; update size-7 assertion and printed-argv assertion in spawnReturnsExitCodeOutputsAndPid.
5. AC#5 Main: `run(args,out,err,TaskRunner)` seam; production runTask builds RunCommand.forRepo(cwd, System::getenv) and catches IllegalArgumentException → exit 2. Update MainTest:81 and MainCoverageTest:83 (child JVM with directory=@TempDir → `run NOPE-1` exit 3; bad env → exit 2; help → exit 0 for main's code==0 branch).
6. AC#6 marker: MakeSandboxScriptTest (assumeTrue backlog on PATH) runs scripts/make-sandbox.sh into @TempDir with GIT_CONFIG_* env (commit.gpgsign=false, empty hooksPath), checks SB-1 To Do with 1 AC, plan, DoD, commit on main, refuses existing path.
   Script: git init -b main; `backlog init ao-sandbox --defaults --integration-mode none --task-prefix SB`; `backlog config set remoteOperations false` / `autoOpenBrowser false`; `.claude-code-agile-hooks.json`; draft create → draft edit --ac/--dod/--plan(SOAP) → draft promote (draft-first workflow); git add -A; commit; print ID + `git commit --allow-empty -S -m "Plan-Approved: SB-1"`.
7. `./gradlew test check`, installDist, `~/githubs/bin/agent-orchestrator --help`, `run NOPE-1` in temp dir → 3, `python3 ~/githubs/bin/source-header lint --strict .`.

## Findings to report
- require_implementation_plan hook judges `backlog draft promote DRAFT-1` against the session cwd's project, not a `cd` target (false positive when trialing in a scratch dir).
- Hook doc: project `humanSigners` is no longer used for the Plan-Approved verdict (pinned `human-signers` file next to the hook is); sandbox config value is harmless but inert.
- DoD markers AO-33#D1..D4 are required in tests before `-s Done` (none exist yet).
