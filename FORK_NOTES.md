# Fork: Code Block authenticated-browser fix

This fork tracks upstream **Skyvern v1.0.36** with a single targeted patch that
restores the pre-regression behavior: a workflow **Code Block** (running JS via a
Playwright `page` — `page.goto` / `page.evaluate`) executes in the **same
authenticated BrowserContext** as the AI agent blocks (login / navigation / task
/ extraction).

- Branch: `fix/code-block-authed-browser-context` (off tag `v1.0.36`)
- Upstream remote: `upstream` → https://github.com/Skyvern-AI/skyvern.git
- Patch commit: `fix: run Code Blocks in the agent's authenticated browser context`
- Image built here: `localhost/skyvern-fork:v1.0.36-codeblockfix`

## The bug

After upgrading to v1.0.36, agent blocks authenticate fine, but the next Code
Block's `page.goto(<authed url>)` lands on the sign-in page — the code block ran
in a **separate, unauthenticated** browser context. Reproduced with both
`login → code` and `login → navigation → code`, with `persistbrowsersession`
on **and** off.

## Root cause

The regression came in with the v1.0.34 *"Script execution with browser session
state persistence"* feature. In a workflow run every browser-acquisition path
registers the authenticated `BrowserState` under the **`workflow_run_id`**:

- agent tasks → `RealBrowserManager.get_or_create_for_task` sets `self.pages[workflow_run_id]`
- script bootstrap → `get_or_create_for_workflow_run` sets `self.pages[workflow_run_id]`

But the Code Block runs through `Block.get_or_create_browser_state`
(`skyvern/forge/sdk/workflow/models/block.py`) in **both** live and script mode
(the script path's `skyvern.run_code` calls the same `CodeBlock.execute_safe`).
That method consulted `PERSISTENT_SESSIONS_MANAGER` **first** whenever
`context.browser_session_id` was set, instead of reusing the live browser the
agent had already bound to the run — handing the code block a different,
unauthenticated browser handle.

## The fix (minimal, no flag, no migration)

`Block.get_or_create_browser_state` now:

1. **prefers** the live workflow-run browser (`BROWSER_MANAGER.get_for_workflow_run`)
   — the exact context the agent authenticated into;
2. falls back to the persistent-session lookup only when no live browser exists
   (e.g. a code-only run started from the debugger);
3. otherwise creates one (unchanged).

It is the shared base-class path, so `PrintPageBlock` (renders the live page to
PDF) benefits too. No schema or DB changes.

```diff
-        if browser_session_id and organization_id:
+        # 1. Reuse the agent's live, authenticated browser for this workflow run.
+        browser_state = app.BROWSER_MANAGER.get_for_workflow_run(workflow_run_id)
+
+        # 2. Fall back to a persistent session only when there is no live browser.
+        if not browser_state and browser_session_id and organization_id:
             browser_state = await app.PERSISTENT_SESSIONS_MANAGER.get_browser_state(browser_session_id, organization_id)
-        else:
-            browser_state = app.BROWSER_MANAGER.get_for_workflow_run(workflow_run_id)
```

## Validation (all run locally, no Skyvern server / LLM key needed)

1. **Unit regression test** — `tests/unit/test_code_block_authed_browser_context.py`
   - `uv run pytest tests/unit/test_code_block_authed_browser_context.py -v`
   - Fails on pristine v1.0.36 (code block gets the unauthenticated persistent
     browser), passes with this patch. Locks the ordering so the regression
     cannot silently return.
2. **End-to-end semantic proof** — `scripts/validate_code_block_auth_context.py`
   - `uv run python scripts/validate_code_block_auth_context.py`
   - Stands up an auth-gated mock site and drives real Playwright contexts:
     - fresh context → `/dashboard` → **sign-in page** (reproduces the bug)
     - reuse agent context → `/dashboard` + `page.evaluate()` → **authenticated**
3. **Full unit suite** — `1456 passed`; the only failure
   (`test_workflow_run_timeline_tree::test_timeline_duplicate_block_ids_keep_last`)
   is pre-existing in the upstream `v1.0.36` tag and unrelated to this change.
4. **Image check** — the built image's executable code prefers the live
   workflow-run browser before the persistent session.

> Note: a true production check against your real auth-only URL still needs your
> site + credentials + an LLM key. Use `docs/validate-login-code.md` for the
> exact workflow to run on the deployed image.

## Build & self-host

```bash
# Backend image (this fork)
docker build -t <your-registry>/skyvern-fork:v1.0.36-codeblockfix -f Dockerfile .
# UI image (unchanged from upstream)
docker build -t <your-registry>/skyvern-ui:v1.0.36 -f Dockerfile.ui .
docker push <your-registry>/skyvern-fork:v1.0.36-codeblockfix
```

Point your existing `docker-compose.yml` at the new backend image tag and bring
it up. **Database migrations:** the container entrypoint
(`entrypoint-skyvern.sh`) runs `alembic upgrade head` (then `alembic check`) on
startup by default, so upgrading from your previous version will apply any
pending Skyvern migrations automatically. **Back up Postgres before first
boot** of a new version. This patch itself adds no migration.
(You can set `ALLOWED_SKIP_DB_MIGRATION_VERSION` to the current
`alembic_version` to skip migrations — at your own risk.)

## Fork maintainability

The blast radius is intentionally tiny — **one method, ~6 changed lines of
logic**, no new config, no schema/DB migration, no public API change. That makes
the fork cheap to carry:

- **Rebasing onto a new upstream tag** touches only
  `Block.get_or_create_browser_state`. Conflicts are unlikely and, if they
  occur, are trivial to resolve by re-applying the "prefer live workflow-run
  browser, then persistent session" ordering.
- The regression test guards the behavior on every rebase: if upstream
  reorganizes browser acquisition, the test tells you immediately whether the
  authenticated-context guarantee still holds.
- **Upstreaming:** open a PR against `Skyvern-AI/skyvern` with this commit. It is
  a strict correctness improvement (reuse the run's live authenticated browser
  before any session lookup) and is independent of the persistence feature, so
  it should be acceptable upstream — after which the fork can be dropped.
- **v1.0.37+:** that release is a large refactor (≈1.4k lines in `service.py`)
  and does **not** contain this fix (its browser-manager changes are about
  `cdp_connect_headers`/proxy). If you later move to v1.0.37, re-verify with the
  bundled test before assuming the issue is gone.
