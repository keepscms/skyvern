# Validating the Code Block auth fix on a deployed instance

Use this on a deployed Skyvern instance (Postgres + an LLM key). It confirms
that a Code Block runs in the **same authenticated browser context** as the
agent blocks.

## Workflow definition (YAML sketch)

```yaml
title: validate-codeblock-auth
workflow_definition:
  blocks:
    # 1. Agent logs in (use your real credential parameter)
    - block_type: login
      label: do_login
      url: https://your-app.example.com/login
      # navigation_goal / credential as you normally configure it

    # 2. (optional warm-up) confirm we're signed in
    - block_type: navigation
      label: warm_up
      url: https://your-app.example.com/dashboard
      navigation_goal: Confirm the dashboard shows the signed-in user.

    # 3. Code block: goto an auth-only URL and read a signed-in-only marker
    - block_type: code
      label: check_authed
      code: |
        await page.goto("https://your-app.example.com/account")
        # an element / text that ONLY renders when authenticated:
        marker = await page.evaluate(
            "() => document.querySelector('[data-testid=\"user-menu\"]')?.textContent || document.title"
        )
        url_after = page.url
        return {"marker": marker, "url_after": url_after}
```

## What to assert

- **PASS:** `check_authed.output.url_after` is the `/account` URL (not the
  sign-in URL) and `marker` contains a signed-in-only value (username, account
  email, the user-menu text, etc.).
- **FAIL (the old bug):** `url_after` is the `/login` page and `marker` is the
  sign-in page title.

Run it with `persistbrowsersession` both **on** and **off** — both should PASS
now. Run it a second time too (so a cached script exists and the script-execution
path is exercised, not just the first live run).

## Where to look in logs

Search the run logs for the browser-acquisition decision. With the fix, the Code
Block reuses the run's existing browser rather than creating/fetching a separate
one:

- you should **not** see a fresh `Creating browser state for workflow run`
  immediately before the code block runs;
- in script mode, `Block execution mode resolved ... execution_mode=script` for
  the code block, then the same `workflow_run_id` browser is reused.

If it still lands on the sign-in page, capture the run's full logs (the
`get_for_workflow_run` / `PERSISTENT_SESSIONS_MANAGER` / `Creating browser
state` lines) — they pinpoint which branch was taken.

---

## Goal 2 — seed a reusable browser profile (custom-login 2FA)

### Step 1 — seed the profile with a custom login prompt

Use the **same `navigation_goal` your working `login` block uses** (the one that
clears the site's masked phone-number dropdown or other site-specific 2FA step):

```http
POST /v1/credentials/{credential_id}/test
x-api-key: <jwt>            # plus HTTP basic auth at the proxy
Content-Type: application/json

{
  "url": "https://account.example.com/sign-in",
  "save_browser_profile": true,
  "navigation_goal": "<your login-block navigation_goal: log in, then clear the site-specific 2FA step (e.g. choose a masked phone number with keyboard Down then Enter), enter the TOTP code>",
  "terminate_criterion": "Only terminate if the credentials are explicitly rejected."
}
```

Poll `GET /v1/credentials/{credential_id}/test/{workflow_run_id}` until the run
is `completed`. The 2FA code is delivered as usual via `POST /api/v1/totp`.

**Assert:** the run reaches `completed` (not `terminated`), and afterward
`GET /v1/credentials/{credential_id}` shows a non-null `browser_profile_id` (and
the profile's `modified_at` updates). That proves the profile was saved — which
the generic prompt could never reach, because it terminated at the phone step.

### Step 2 — reuse the profile in an EXTRACT-only run (no login block)

Run a workflow that has **no login block** — only `extraction` + a `code` block —
bound to that credential/profile (pass `browser_profile_id` on the run, or use
the credential the profile is attached to). The `code` block does
`await page.goto("<authenticated-only URL>")` + `page.evaluate(...)`.

**Assert (PASS):** the code block loads the **authenticated** page (signed-in
content), not the sign-in page. This depends on both patches: Goal 2 saved the cookies,
and Goal 1 makes the code block run in the restored, authenticated browser.

A no-account semantic rehearsal of this exact seed→reuse mechanism:
`uv run python scripts/validate_profile_seed_reuse.py`.
