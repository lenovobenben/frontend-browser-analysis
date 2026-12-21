---
name: frontend-browser-analysis
description: Analyze web applications and make requested changes through the user's logged-in dedicated Chrome profile. Use background CDP to inspect pages and APIs, edit forms, save changes, and verify results without bringing Chrome to the foreground.
---

# Frontend Browser Analysis

## Purpose

Use the user's dedicated Chrome profile to analyze frontend behavior and make requested changes on websites and internal systems. Preserve saved passwords, browser sync, cookies, and long-lived login sessions.

Keep investigations read-only. When the user asks for a change, carry it through and verify the result. A clear request is sufficient for ordinary edits and saves.

## Dedicated Browser

Use the shared dedicated Chrome profile:

```bash
"$HOME/.chrome-agent-debug"
```

This profile carries saved passwords and login state. Avoid fresh browser profiles because they force repeated manual logins and lose the user's prepared state.

Use direct Chrome startup only when no suitable browser is already running. Do not rely on shell aliases or functions.

## Debug Scope Boundary

Limit every browser discovery, selection, and inspection path to the Chrome process listening on
`127.0.0.1:9222` with both of these command-line arguments:

```text
--remote-debugging-port=9222
--user-data-dir=/Users/lihaidong/.chrome-agent-debug
```

The target list exposed by `127.0.0.1:9222` contains only pages in that dedicated debug Chrome. It
does not expose tabs from an ordinary, non-debug Chrome process. Never use AppleScript, System
Events, generic GUI automation, another debug port, or another Chrome profile as a fallback to
discover or switch to ordinary Chrome pages. If the requested page is absent from the verified
`9222` target list, ask the user to open it in the dedicated debug Chrome unless an applicable
workflow provides a known entry URL and authorizes opening it in a background tab. In particular,
for `kdocs-markdown`, open `https://365.kdocs.cn/latest` using that skill's `open-home`
command when no KDocs home tab exists; do not ask the user to open it manually. Keep login and
account selection with the user, and do not navigate an unrelated existing tab.

## Startup And Connection

When reusing an existing browser, do not run `agent-browser connect 9222` or other `agent-browser` commands. The installed version can create or activate a target during attachment or tab switching, bringing Chrome to the foreground. Use the bundled background helpers for inspection, navigation, and edits. Do not bring the browser forward to complete a task. If a step cannot be done without activating it, leave that step to the user.

Start by checking the debug port:

```bash
lsof -nP -iTCP:9222 -sTCP:LISTEN
```

If port `9222` is listening, identify the process:

```bash
ps -fp <pid>
```

Proceed only if it is the intended Chrome using the exact debug port and profile described in
**Debug Scope Boundary**. When the port is already listening, never launch Chrome, never create a
new window, and never open an `about:blank` page.

Before selecting a page, enumerate all page targets exposed by the verified debug process:

```bash
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" list
```

The helper uses only the local `9222` endpoint and sees all windows belonging to the dedicated
debug Chrome. Do not print query strings, fragments, headers, cookies, or target WebSocket URLs
in user-facing output.

If the user says a page is already open or positioned, treat that as authoritative context:

- Find the matching debug target by title and sanitized URL before navigating or opening anything.
- If exactly one plausible non-blank page exists, use it.
- If several pages are plausible and the user's description does not disambiguate them, show only
  bounded title plus sanitized origin/path choices and ask one short question.
- If the list contains both `about:blank` and the requested page, choose the requested page by id.
  Do not ask the user to cycle tabs or launch another Chrome.

Inspect the selected page without activating it:

```bash
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" info <target-id>
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" snapshot <target-id>
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" eval <target-id> '<JavaScript expression>'
```

The helper connects only to the selected existing page's local CDP target. Redact sensitive data. Do
not use `Target.activateTarget`, `Page.bringToFront`, or a DevTools target selector that activates
the page. If an interaction needs a foreground page, let the user bring it forward themselves.

### Background navigation and clicks

Use these commands for navigation and page interactions. The target
must already be selected from `background_inspect.mjs list`; labels must match one visible page
element exactly. No additional user reminder is needed to keep these actions in the background.

```bash
# Open a link found on the selected page in a new background tab.
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_act.mjs" open-link <target-id> '<exact-link-label>'

# Navigate the selected tab to one of its own links without activating it.
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_act.mjs" navigate-link <target-id> '<exact-link-label>'

# Click a button (including a form button), tab, or menu control.
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_act.mjs" click-control <target-id> '<exact-control-label>'
```

`open-link` resolves the URL from the page and calls `Target.createTarget` with
`background: true` and `newWindow: false`. `navigate-link` uses `Page.navigate` on the existing
target. `click-control` uses a target-scoped CDP `Runtime.evaluate` DOM click with
`userGesture: false`. Check what the control does before clicking. For text fields and custom
controls, use targeted `eval` on the selected page. Trigger the events the application expects
and check that the application picked up the new value before saving.
Use `open-link` for links that would create another tab. Do not use coordinate mouse input,
`window.open`, or foreground automation. After navigation or interaction, read `info` and a
targeted snapshot to verify the result and that background tabs remain `hidden`. Stop if a
target or visibility changes unexpectedly.

If the Chrome command contains `--no-startup-window`, treat it as a Chrome background-restart
state, not as headless mode. The browser may have no visible windows while the app remains alive.
Report that state to the user instead of describing it as malware or silently launching a second
Chrome.

If port `9222` is occupied by a wrong process, report the PID and command before disrupting it. Do not launch another competing browser on the same port.

If port `9222` is not listening, verify Chrome and the profile:

```bash
ls -la "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
ls -ld "$HOME/.chrome-agent-debug"
```

If the profile contains stale `SingletonCookie`, `SingletonLock`, or `SingletonSocket`, remove them only after confirming the referenced Chrome process is not alive and no dedicated-profile Chrome is running.

Start Chrome at most once. The dedicated Chrome is a long-lived session: start it once, leave it running across tasks, and inspect existing targets on subsequent invocations rather than launching repeatedly.

On macOS, launch via `open -na` so the process is detached from the agent's short-lived shell:

```bash
open -na "Google Chrome" --args \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.chrome-agent-debug" \
  --disable-features=SmartRestart \
  --no-first-run \
  --new-window \
  about:blank
```

After launching, poll `lsof -nP -iTCP:9222 -sTCP:LISTEN` until the listener appears (typically 3-8 seconds) before inspecting. If startup exits without a listener, diagnose stale profile locks, wrong processes, or profile conflicts before retrying.

An initial `about:blank` page is expected only in this no-listener startup branch. Once the user has
opened or positioned a page, repeat global target discovery and select that page.

`--disable-features=SmartRestart` applies only to this dedicated automation profile. Keep it present so a Chrome update does not relaunch a zero-window debug process with `--no-startup-window`.

## Manual Shutdown

Long-lived means "reuse by default", not "prevent the user from quitting". When the user explicitly asks to close the dedicated browser, run the bundled shutdown helper from the installed skill root:

```bash
"$HOME/.codex/skills/frontend-browser-analysis/scripts/stop_dedicated_chrome.sh"
```

The helper must remain narrowly scoped to port `9222` and `~/.chrome-agent-debug`. It verifies the listener's executable, profile, and debug-port arguments before acting. It first releases the `agent-browser` CDP session and then, if the externally launched Chrome remains alive, sends the normal termination signal `SIGTERM`. It never sends `SIGKILL` and refuses to act when process identity is ambiguous or mismatched.

After the helper returns, verify both conditions:

```bash
lsof -nP -iTCP:9222 -sTCP:LISTEN
pgrep -fl '/Applications/[G]oogle Chrome.app/Contents/MacOS/Google Chrome.*--user-data-dir=.*/.chrome-agent-debug'
```

Do not run the helper merely because an analysis task ended. Run it when the user asks to close the dedicated browser or has stated a close-after-use preference.

## Making changes

Check the account, target, and current value before writing. Change only what the user requested.
Read confirmation dialogs and proceed when they match the request. Ask if the target is ambiguous,
the effect goes beyond the request, or a destructive or irreversible consequence is unclear.
Verify the saved state. If the outcome is uncertain, check before retrying to avoid duplicate writes.

Prefer links, menu hrefs, form actions, or routes already present on the page. Only infer a URL when no page-derived target is available, and say that it is inferred.

## Certificate Gates

Internal, preprod, and integration systems may have broken, self-signed, expired, or mismatched certificates. The task is not complete until the browser can load the real page data.

If Chrome shows a certificate interstitial such as "Your connection is not private" or "忽略风险，继续访问":

- Treat it as a browser access gate, not as product evidence.
- Clear the interstitial and continue when the environment is known to be internal/preprod/integration.
- Wait for the real application to load.
- Re-check URL, route, account/site context, page state, and requests.
- Analyze only after the application page and XHR/fetch requests are actually flowing.

Do not stop at "certificate error" when the user needs data. Try a background-safe, target-scoped CDP approach; if the gate still requires a foreground action, ask the user to clear it manually. Do not fall back to `agent-browser` or bring Chrome forward. Do not treat blank pages, missing UI, or failed XHRs caused by certificate blocking as valid frontend or backend evidence.

For shell-only static checks, `curl -k` is acceptable. For browser analysis, clear the interstitial in Chrome so the actual browser session performs subsequent page requests.

## Analysis Workflow

For any visible field, page section, table, chart, tab, modal, or error:

1. Confirm the current URL, title, route params, account/site context, and target resource id if present.
2. Take a compact snapshot of the visible target area.
3. Inspect runtime state with targeted `eval`: route, store, component names, selected fields, table data, filters, tabs, and error state.
4. Inspect resource timing. Attaching to an existing page does not recover past response bodies:

```bash
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" eval <target-id> '(() => performance.getEntriesByType("resource").filter(e => /xhr|fetch|api|graphql|query|list|describe|get|search/i.test(e.name)).map(e => ({name: e.name.split("?")[0], initiatorType: e.initiatorType, startTime: Math.round(e.startTime), duration: Math.round(e.duration)})).slice(-80))()'
```

5. Map visible UI to component state, then component state to API request/response fields and frontend transforms.
6. Report concise evidence: visible field -> state field -> interface -> request params -> response field.

Do not assume one visible section equals one API. Modern pages often compose one area from multiple APIs, cached state, dictionaries, permissions, and frontend formatting.

## Runtime State Discipline

Do not dump whole framework objects. Vue, React, Angular, and UI component instances contain cycles, DOM nodes, framework internals, and large nested data.

Extract only:

- route/location context.
- store or global state keys that matter.
- component name, short class, and short visible text.
- selected business fields relevant to the marked area.
- array lengths and first 1-3 item samples.
- object keys and a small safe sample.

Skip or redact fields whose names contain `password`, `secret`, `token`, `credential`, `private_key`, `access_key`, `session`, `cookie`, or similar sensitive terms.

Useful Vue pattern:

```bash
node "$HOME/.codex/skills/frontend-browser-analysis/scripts/background_inspect.mjs" eval <target-id> '(() => { const out=[]; for (const el of document.querySelectorAll("*")) { const vm=el.__vue__; if (!vm) continue; const text=(el.innerText||"").trim(); const name=vm.$options && (vm.$options.name || vm.$options._componentTag); if (!text && !name) continue; out.push({name, tag: el.tagName, cls: String(el.className||"").slice(0,80), text: text.slice(0,300), route: vm.$route && {path: vm.$route.path, params: vm.$route.params, query: vm.$route.query}}); if (out.length >= 30) break; } return out; })()'
```

## Page APIs

For analysis, replay only read-only requests using the current page parameters. For requested changes,
you can call the page's write or control APIs through `eval` when you understand their parameters and
effects. Check for autosave or a previous submission before sending a write. Report the result briefly
and redact sensitive data.

## Output Style

For changes, report what changed and how you verified it. For analysis, lead with the conclusion and give the relevant evidence.

- current URL/context.
- key runtime state.
- relevant interface names and request params.
- response field summaries.
- frontend transform or condition if visible.

When context is wrong, stale, certificate-blocked, or missing data, state that directly and do not infer product behavior from invalid evidence.
