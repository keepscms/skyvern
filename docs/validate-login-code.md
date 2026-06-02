# Validating the Code Block auth fix on a deployed instance

Use this once the fork image (`skyvern-fork:v1.0.36-codeblockfix`) is running
against your Postgres + LLM key. It confirms that a Code Block runs in the
**same authenticated browser context** as the agent blocks.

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
