# Fork: Skyvern v1.0.36 + targeted patches

This fork tracks upstream **Skyvern v1.0.36** with two small, targeted patches:

- **Goal 1 — code-block authenticated browser (regression fix):** a workflow
  **Code Block** (running JS via a Playwright `page` — `page.goto` /
  `page.evaluate`) executes in the **same authenticated BrowserContext** as the
  AI agent blocks (login / navigation / task / extraction).
- **Goal 2 — seedable persistent profiles:** the credential-test profile-seed
  flow can use a **custom login prompt**, so sites whose 2FA the generic login
  can't clear (e.g. Booking.com's masked phone-number dropdown) can still be
  seeded — enabling log-in-once / reuse-for-many.

- Branch: `fix/code-block-authed-browser-context` (off tag `v1.0.36`)
- Upstream remote: `upstream` → https://github.com/Skyvern-AI/skyvern.git
- Commits: `fix: run Code Blocks in the agent's authenticated browser context`,
  `feat: allow custom login prompt when seeding a credential browser profile`
- Image built here: `localhost/skyvern-fork:v1.0.36-codeblockfix`

---

## Goal 1 — code-block authenticated browser (regression fix)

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

---

## Goal 2 — seedable persistent profiles (custom login prompt)

### The problem
"Log in once, reuse for many" needs a saved browser profile. The **only** path
that saves one is the credential test
(`POST /v1/credentials/{id}/test` with `save_browser_profile: true`), which runs
Skyvern's **generic** login. That login's hardcoded prompt
(`LOGIN_TEST_PROMPT`) and `LOGIN_TEST_TERMINATE_CRITERION` both say *terminate
immediately when the page asks for a phone number* — which is exactly
Booking.com's masked phone-number 2FA step. `user_context` was only *appended*,
so it couldn't override the bail-out: the run ended `terminated` (not
`completed`) and `_create_browser_profile_after_workflow` never saved a profile.
You could log in (custom `login` block) **or** persist (credential test), but the
two never met.

### The fix (approach a — smallest, closest to upstream intent)
`TestCredentialRequest` / `TestLoginRequest` accept two optional fields:

- `navigation_goal` — **replaces** the built-in generic login prompt. Pass the
  exact prompt your working `login` block uses (the one that clears BC's 2FA).
  `user_context`, if also provided, is still appended.
- `terminate_criterion` — **replaces** the built-in criterion (which terminates
  on any phone-number request).

When omitted, behavior is identical to upstream. The login then **completes**, so
the existing profile-save path runs and sets `credential.browser_profile_id`.
No new endpoint, no DB migration, no public-API break (fields are optional).

```
POST /v1/credentials/{credential_id}/test
{
  "url": "https://account.booking.com/sign-in",
  "save_browser_profile": true,
  "navigation_goal": "<your working login-block navigation_goal, incl. the masked-dropdown handling>",
  "terminate_criterion": "Only terminate if the credentials are explicitly rejected."
}
```

### Why this is enough (with Goal 1)
Seeding writes the authenticated session into the profile. A later **extract +
code** workflow run bound to that `browser_profile_id` *restores* those cookies
into the workflow-run browser, and Goal 1 makes the code block reuse that same
browser — so `page.goto(<authed url>)` is authenticated with no login block.

### Validation
- **Unit/wiring** — `tests/unit/test_credential_test_custom_login_goal.py`:
  custom `navigation_goal`/`terminate_criterion` drive the generated LoginBlock
  (the built-in phone-number bail-out is gone), defaults are used when omitted,
  `user_context` is still appended. The custom-goal assertions fail on pristine
  v1.0.36 and pass with this patch; 219 existing credential tests still pass.
- **Seed → reuse semantics** — `scripts/validate_profile_seed_reuse.py`:
  a Playwright persistent-profile dir is seeded by logging in once, then a brand
  new context on the same profile loads `/dashboard` **authenticated** with no
  login (an empty profile lands on the sign-in page). This is the seed-once /
  reuse-many mechanism the saved browser profile relies on.
- **Production** (needs your BC account): `docs/validate-login-code.md` §Goal 2.

> Note on approach (b): the brief's alternative — persist a normal workflow run's
> state back into a profile (writeback on `persist_browser_session` +
> `browser_profile_id`) — is a larger change touching the run lifecycle and the
> profile-save plumbing. Approach (a) reuses the existing, tested save path and
> only the login prompt changes, so it is the smaller and lower-risk patch.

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

Both patches are intentionally tiny and additive — a long-lived fork is cheap to
carry, and either can be upstreamed independently.

**Goal 1** — `Block.get_or_create_browser_state` only (~6 changed lines of
logic). No new config, no schema/DB migration, no public-API change.
- Rebasing onto a new upstream tag touches just that one method; conflicts are
  unlikely and trivially resolved by re-applying the "prefer the live
  workflow-run browser, then persistent session" ordering.
- It is a strict correctness improvement independent of the persistence feature,
  so it should be acceptable as an upstream PR — after which the fork can drop it.

**Goal 2** — two optional fields on `TestCredentialRequest`/`TestLoginRequest`
plus a 2-line prompt selection in the `test_credential`/`test_login` routes. No
new endpoint, no DB migration; the API is backward-compatible (omitting the
fields reproduces upstream behavior exactly). This touches one route file and one
schema file, both areas that change rarely, so rebases should be clean. Also a
natural upstream PR ("let credential-test reuse a site-specific login prompt").

**Guard tests** travel with the fork. On every rebase:
`uv run pytest tests/unit/test_code_block_authed_browser_context.py tests/unit/test_credential_test_custom_login_goal.py`
tells you immediately whether both guarantees still hold.

**v1.0.37+:** that release is a large refactor (≈1.4k lines in `service.py`) and
does **not** contain the Goal 1 fix (its browser-manager changes are about
`cdp_connect_headers`/proxy). If you move to v1.0.37 later, re-verify with the
bundled tests before assuming either issue is gone.
