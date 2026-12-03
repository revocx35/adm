# AGENTS.md

Notes for AI agents (and humans) working on ADM, the agentic download manager. Read
[ARCHITECTURE.md](ARCHITECTURE.md) before changing the job loop, the MCP tools, uploads or library code.
Environment-specific details (hosts, IPs, mounts) belong in the git-ignored `CLAUDE.local.md` / `AGENTS.local.md`.

## What this is

A FastAPI app (Python 3.13, Docker) that turns media requests (movie / TV show / book) into tasks for a Claude Code
agent. Agent sessions come from telerouter's Sessions API (`/v1`, telerouter ≥ 0.17); the agent calls back through
ADM's MCP server (`/mcp`) and upload endpoint (`/upload/{id}`) and ADM files the media into mounted library folders.

## Layout

```
adm/
  __main__.py   uvicorn HTTPS            settings.py  ADM_* env          config.py  pydantic config, redact/merge_secrets
  store.py      config.json + SQLite     security.py  argon2/TOTP/throttle/sessions (from telerouter)
  tls.py        local CA (from telerouter)  web.py    FastAPI app + routes       jobs.py    job loop + prompt
  mcp.py        agents' MCP tools        library.py   path checks, tree, place   remote.py  telerouter + Jellyfin clients
  sshrun.py     ADM's own SSH runner (keys, pinned host keys, reverse tunnel, detached turns, stream-json)
  static/       index.html, app.js, app.css, icon.svg (vanilla JS)
tests/          pytest: test_auth.py, test_library.py, test_jobs.py (fake telerouter via httpx.MockTransport),
                test_ssh.py (FakeSsh replaces jobs.ssh)
tools/fake-agent/  disposable SSH host with stand-in `claude`/`hermes` (stream-json, real MCP + curl) for SSH e2e
assets/icon.svg brand mark (same as adm/static/icon.svg)
```

The checkout folder may be called `agm` (an early typo of the name); the product, package and env vars are ADM.

## Commands

```bash
docker build -t adm-dev -f Dockerfile.dev .
docker run --rm -v $PWD:/src -w /src adm-dev python -m pytest -q        # ~8 s, 57 tests
docker build -t adm:dev .                                                # the runtime image
docker run -d --name adm-test --network host --user 1000:1000 --read-only --tmpfs /tmp \
  -e ADM_HTTPS_PORT=18450 -e ADM_BIND=127.0.0.1 -e ADM_SETUP_CODE=TEST-CODE1 -v $PWD/scratch/data:/data adm:dev
# UI screenshots: mcr.microsoft.com/playwright/python:v1.55.0-noble (pip install playwright==1.55.0)
```

Remove test containers when done. Host-specific rules (resource limits, hosts, mounts) are in the git-ignored `CLAUDE.local.md`.

## Conventions

- One asyncio loop. SQLite calls are short and run on it (`Db` has a lock); file copies and tree walks go to
  `asyncio.to_thread`.
- Every `/api/` route gets session + CSRF from the `Guard` middleware; public ones are listed in `PUBLIC`. `/mcp` and
  `/upload/` are outside `/api/` and authenticate with their own bearer tokens (and throttle bad ones per IP).
- Tokens: `security.new_token(prefix)`; store only `token_hash`. Prefixes: `adj_` job (MCP), `adu_` upload.
- Config secrets (`token`, `api_key`) are write-only: add new secret field names to `config.SECRET_FIELDS`.
- UI: no inline script/style (CSP), DOM via `el()` only, never `innerHTML` with data. Keep pages usable at 360 px.
- MCP tools: add them in `McpServer._define()`; raise `ToolError` for messages the agent should read. Every tool acts
  on the token's own request and library only.
- Library writes only through `library.place` (path + type checks, no overwrite).
- When behaviour, API, env vars or the prompt change: update README.md, ARCHITECTURE.md, this file and `.env.example`
  in the same commit. Commit as the GitHub noreply identity with the Co-Authored-By trailer.

## Never

- Disable TLS verification on outbound calls (pin a CA instead), follow redirects blindly, or put a token in a URL or log.
- Give the agent a tool that runs commands on the ADM host or reads/writes outside the request's library.
- Let a library path point outside `ADM_LIBRARY_ROOTS` (that would expose `/data`).
- Overwrite an existing library file, or import a type outside the library kind's allow-list.
- Commit hosts, IPs, domains, credentials or mount paths of the owner's setup.
- Remove "Don't phone, message or announce anything" from the prompt: the agent host's own instructions may tell the
  agent to phone the owner when work is done.

## Gotchas (SSH runner)

- The agent runs the moment `start_turn` launches it: anything it can call (MCP) must not depend on runtime ADM stores
  afterwards. `McpServer._base` derives the tunnel URL from the machine; `Jobs._save_turn` merges `cleanup_after` /
  `owner_messages` that arrived meanwhile, and `_start_ssh` doesn't flip a finished job back to working.
- **Launching a turn (0.3.1)**: `cmd &` + `echo $!` over SSH left a bash subshell holding the exec channel open while
  the agent ran; the call timed out after 30 s, the job was re-queued and started again - three copies of one Hermes job
  on 2026-11-17. The fake agent finished in <1 s and hid it. Now `setsid -f sh run-N.sh` with every fd redirected, the
  script writes `.adm/pid-N` itself (its pid = the process group), a lost answer is resolved by reading the pid file,
  and turn 1 adopts a live pid instead of starting another. A timed-out command no longer drops the connection (that
  took the agents' tunnel down). e2e: the fake agent's `SLOW AGENT` note works for 40 s.
- **Hermes 0.22 `hermes chat` is a gateway client** (`--format stream-json` always goes through
  `launch_gateway_chat`): with the user's gateway running, the job's turn runs *inside that gateway with the gateway's
  config* - not the job's HERMES_HOME config, so no ADM tools and the user's MCP servers instead. Killing the client only
  detaches ("accepted work continues at the gateway"). Since 0.4.0 the job home links only an allowlist
  and never `gateway.lock` ("a per-task overlay home is served by the profile its symlinked lock names"), so the client
  starts its own `gateway run --idle-exit` for the job home with the job's config. `stop()` ends that gateway (matched by
  `HERMES_HOME` in /proc/<pid>/environ) and every process whose cwd is in the job folder.
- Hermes keeps MCP servers only in config.yaml: never edit the user's; the job's HERMES_HOME links an allowlist only
  (never gateway.lock/sock/state, cron, kanban, sessions, memories, platforms, hooks).
- asyncssh's `ChannelOpenError`/`ChannelListenError` are not `asyncssh.Error` subclasses: catch them explicitly (or
  `Exception`) around `forward_remote_port` and channel opens. A job must never stay in *starting* without an agent.
- A tunnel port can stay taken by a dead/foreign SSH session on the agent host (sshd's `ClientAliveInterval` is 0 by
  default, so a vanished client's session lingers): `ss -ltnp | grep <port>` there to find it.
- e2e: `docker build -t adm-fake-agent tools/fake-agent`, run it with `--network host -e SSH_PORT=2222
  -e AUTHORIZED_KEY=...`, run ADM with `ADM_INTERNAL_PORT` set, add machines with distinct tunnel ports.

## Gotchas

- The Debian base image already has a group called `adm`: the container user is `admapp` (uid 1000).
- A global `sed s/AGM/ADM/` once turned `PRAGMA` into `PRADMA`: grep for collateral when renaming.
- The upload `curl` uses `--pinnedpubkey … -k`: the pin is checked on every connection; `-k` only skips the public-CA
  chain check that a self-signed certificate can't pass. With `ADM_TLS_CERT` the pin is dropped and normal
  verification applies.
- telerouter reports a turn as over (`idle`, `turns` + 1) when Claude Code's turn ends; a finished job is closed by
  `complete_request` inside that turn, so `_check` re-reads the request before nudging.
- `TestClient.portal.call(jobs.tick)` runs a tick on the app's loop; tests patch `Jobs.start` so no background loop races.

## Status (0.4.1, 2026-12-03)

0.4.1 (owner: "ADM is stuck in staring"): two Hermes jobs hung in *starting*. The reverse tunnel port (47900) on the
agent machine was held by a leftover manual `ssh -N -R` from the 2026-11-17 debugging; asyncssh raised
`ChannelListenError`, which is a plain `Exception` (not `asyncssh.Error`), so it escaped `Conn.get` (leaking the SSH
connection) and `_start_ssh`, and the job stayed in *starting* with no agent until the job timeout. Now any tunnel
failure is an `SshError` naming the port, any unexpected start error re-queues the job, and `_check_ssh` re-queues a
*starting* job that has no agent pid (e.g. after a crash mid-start). 57 tests.

0.4.0 (owner: "can you try fixing hermes"): isolated Hermes jobs (allowlist home, no gateway lock -> own short-lived
gateway with only ADM's MCP server), stop() ends the job gateway and leftovers, Hermes jobs back on. Verified on the real
Hermes 0.22.4 (CT 123) by hand: a run in such a home was served by a new `gateway run --idle-exit` with HERMES_HOME = the
job home (not the user's gateway), saw no MCP server of the user's ("NONE"), and that gateway exited once idle. Not yet run
as a full ADM job (needs the deploy). 54 tests.


0.3.1 (owner: "i got an timeout error"): the first real Hermes job started three times (see the launch gotcha) and ran
inside the owner's Hermes gateway. Launch fixed (detached, pid file, adopt, no re-start), Hermes jobs switched off with
an explanation. 53 tests; a 40-s fake agent over real SSH with bash as login shell starts exactly once.


0.3.0 (owner: "an default model setting for each machine ... the default for adm only not the hermes/claude code
default and it should have an list off all available models on claude code/hermes"): *Load models from the machine*
(Claude Code: names in the installed CLI; Hermes: its own provider/model picker via `hermes --run-module code`),
*Default model for ADM jobs* picked from it, Hermes models as `provider:model` -> `--provider/--model`, the request
form lists favourites + everything available. Both discovery scripts were run against the real Claude Code 2.1.326
(34 names) and Hermes 0.22.4 (3 providers). 49 tests.


0.2.1 (owner: "Host key is not trusted for host <the agent machine>" after fixing a mistyped IP): the key had been fetched for
the wrong address and kept. Changing a machine's host/port now clears the confirmed key in the form and the API refuses
the old key for a new address; a mismatch says to fetch & confirm again. 43 tests.


0.2.0 (owner: "add support for independent agents than telerouter so the ADM sshs into the machine itself and creates an
session (not tmux since its an temporary session) also ... hermes agent and model selection"): agent machines over
ADM's own SSH (Claude Code or Hermes, detached turns, reverse tunnel), agent + model per request, model passed to
telerouter (>= 0.18). 42 tests. End to end over real SSH against tools/fake-agent (host-key pinning, tunnel, detached
processes, MCP + curl uploads through the tunnel, reminders resuming the session, cleanup, the generated Hermes config);
the flags were checked against the real Claude Code 2.1.325 `--help` and Hermes 0.22.4's source. Not yet run with a
real Claude Code or Hermes over ADM's SSH (needs ADM's key on an agent machine).

## 0.1.0 (2026-11-16)

First version (owner: "make an new app named agentic download manager … the arr stack but agentic … connects to
telerouter via an api … the agent accesses the media folder of the selected service (jellyfin for movie/shows and
bookorbit for book) looks at the folder structure and adds the downloaded media with the same format").
33 tests (folder suggestions, auth paths, library confinement, the job flow with a fake telerouter, uploads with resume, nudges,
cancel/retry, throttling). Verified end to end with a real Claude Code 2.1.325 (Sonnet 5.5, auto mode) against a
running ADM container: it fetched *Alice's Adventures in Wonderland* (Project Gutenberg), read the book library,
uploaded via the pinned curl command and imported it as `Lewis Carroll/Alice's Adventures in Wonderland (1865)/…epub`
matching the existing `Author/Title (Year)/Title (Year).ext` layout; the job token was refused right after
completion. That run launched Claude Code directly with telerouter's per-session files (`claude -p`), not yet through a
real telerouter tmux session. Deployed 2026-11-17 in the owner's homelab behind a reverse proxy with SSO
(details in the git-ignored CLAUDE.local.md); not yet used for a real request there.
