# Phase 60: tokenless engine refuses other sites (CSRF and DNS rebinding)

Approach: Direct. Lane 0 (score 2/5: blast radius, review cost; override 2, a bug fix with a
known failing behaviour).

## Diagnosis

With no `AGENTLINE_API_TOKEN` (the default for `agentline serve` on 127.0.0.1), every `/api`
request without a bearer was the local admin (`api/identity.py resolve`). Nothing looked at the
`Host` or `Origin` headers, and the client address is 127.0.0.1 whatever page made the request.
So any web page open in a browser on the same machine could:

- **CSRF**: submit a form to `http://127.0.0.1:8080/api/engine/restart` (or any route with no
  body, such as a retry). The browser can't read the answer, but the action happens.
- **DNS rebinding**: point its own name at 127.0.0.1 and then use the whole API as same-origin
  (read runs, settings, logs; save pipelines with shell steps; start runs). The browser sends
  `Host: evil.example:8080`, and for a GET no `Origin`.

The Mac app was not exposed: it always sends the shared token, on a random port.

## Fix

`api/identity.py loopback_request(host, origin)`: a request without a bearer is the local
admin only when its `Host` is `localhost` or a loopback IP (any port) and, if it has an
`Origin`, that is an `http(s)` page on `localhost` or a loopback IP. Otherwise 403 with a
message that says to set `AGENTLINE_API_TOKEN`. Requests with a bearer are unchanged: no
browser adds one to another site's request, so a token works from any address, behind a proxy
or on a LAN.

Still allowed: the web UI served by the engine, the Vite dev server (`localhost:5173`
proxying to `127.0.0.1:8787`), the CLI, curl and the Mac app.

Behaviour change: a reverse proxy on the same machine in front of an engine **without** a token,
forwarding a public `Host`, now gets 403. That setup gave every visitor admin rights; it needs a
token (decision 82 already asks for one off localhost).

Not changed: `/api/auth/check` and `/api/assistant/attachments/{id}` stay outside the check, as
before (the first only says whether a token is needed, the second needs an unguessable id).
`/webhooks/*` keep their own secrets.

## Tests

`tests/api/test_identity.py`: a cross-site form post to `/api/engine/restart` (also with
`Origin: null`) is refused; a rebound `Host` is refused; loopback hosts and origins (with
ports, IPv6, upper case) still work; a bearer works from any host; `loopback_request` cases.
The first two fail without the fix.

`tests/conftest.py` makes Starlette test clients default to `http://127.0.0.1` instead of
`http://testserver`, like a real local client.

## Verification

Windows 11: `uv run pytest -m "not slow"` passes except the 4 `tests/api/test_editor.py`
round-trip tests, which fail in a checkout made before `.gitattributes` (CRLF working files)
and pass in a fresh clone with this change (`tests/api` and `tests/cli` all pass there). Ruff
clean. The slow chaos/e2e suites were left to CI.
